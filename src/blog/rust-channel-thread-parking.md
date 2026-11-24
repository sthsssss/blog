---
title: "Rust 채널은 어떻게 스레드를 재우고 깨우는가: recv에서 Linux 스케줄러까지"
slug: "rust-channel-thread-parking"
pubDate: 2026-11-25
description: "recv()가 반환하지 않는 동안 스레드에는 어떤 일이 일어날까요? 작은 Rust 예제에서 출발해 park/unpark, futex, task_struct와 문맥 교환을 차례로 따라갑니다."
author: "Tae Shim"
image:
  url: "/images/rust-channel-thread-parking.svg"
  alt: "Rust 채널, 스레드의 Parker, Linux futex와 스케줄러로 이어지는 대기와 깨우기 경로"
tags: ["rust", "concurrency", "linux", "operating-systems"]
---

`rx.recv()`는 메시지가 없으면 기다립니다. 이 설명만으로는 함수 안에서 무슨 일이 벌어지는지 알기 어렵습니다. 함수가 아직 반환하지 않았다면 CPU가 그 함수의 코드를 계속 실행하고 있는 것일까요? 그렇지 않다면, 누가 메시지 도착을 알아내고 실행을 다시 시작할까요?

답을 확인하기 위해 작은 채널 프로그램에서 출발하겠습니다. 먼저 함수 호출의 의미를 확인하고, 같은 대기를 `park()`와 `unpark()`로 분리한 뒤, 운영체제가 실제로 실행 대상을 바꾸는 지점까지 내려갑니다. 앞 단계에서 사용한 함수가 다음 단계에서 어떤 일을 하는지 연결하는 것이 이 글의 목적입니다.

Rust 공식 입문서인 *The Rust Programming Language*, 흔히 Rust Book이라고 부르는 책의 [16.1절](https://doc.rust-lang.org/book/ch16-01-threads.html)과 [16.2절](https://doc.rust-lang.org/book/ch16-02-message-passing.html)은 스레드를 만들고, 값을 보내고, 수신하는 작은 프로그램을 차례로 확장하고 있습니다. 여기서도 그 학습 순서를 출발점으로 삼습니다. 다만 Book은 커널 내부까지 설명하지 않으므로, 이후의 구현 설명은 별도로 표준 라이브러리와 Linux 소스를 확인합니다.

범위도 먼저 정하겠습니다. 공개 API의 의미는 Rust 문서를 기준으로 하고, 내부 함수 경로는 **Rust 1.100.0의 Linux 구현**, 커널 함수는 **Linux v6.12의 일반적인 futex 대기 경로**를 기준으로 합니다. 운영체제나 버전이 바뀌면 내부 경로는 달라질 수 있습니다. 본문의 실행 가능한 예제는 Rust 1.95.0에서도 검증합니다. 여기서 다루는 채널은 `std::sync::mpsc::channel()`이며, 비동기 런타임의 채널과는 마지막에 구분합니다.

## 1. recv가 반환하지 않는 동안을 먼저 관찰합니다

작업 스레드가 잠시 뒤 문자열을 보내고, 메인 스레드가 그 문자열을 받는 프로그램입니다.

```rust
use std::sync::mpsc;
use std::thread;
use std::time::Duration;

fn main() {
    let (tx, rx) = mpsc::channel();

    let sender = thread::spawn(move || {
        thread::sleep(Duration::from_millis(500));
        tx.send(String::from("hi")).unwrap();
    });

    println!("수신을 시작합니다.");
    let message = rx.recv().unwrap();
    println!("받은 메시지: {message}");

    sender.join().unwrap();
}
```

출력은 다음과 같습니다.

```text
수신을 시작합니다.
받은 메시지: hi
```

보통 첫 번째 출력 후 잠시 기다렸다가 두 번째 줄이 출력됩니다. `sleep()`은 전송을 늦춰서 대기를 관찰하기 쉽게 넣었습니다. 메인 스레드가 반드시 먼저 `recv()`에 진입한다는 보장은 아닙니다. 스케줄링에 따라 메시지가 먼저 도착했다면 `recv()`는 대기 없이 값을 받을 수도 있습니다.

`recv()`의 반환 타입은 `Result<T, RecvError>`입니다. 메시지가 있으면 `Ok(T)`를 반환합니다. 메시지가 없고 송신자가 남아 있으면 현재 스레드를 블로킹합니다. 모든 송신자가 사라졌고 남은 메시지도 없으면 `Err`를 반환합니다. 위 코드의 `unwrap()`은 **`recv()`가 반환한 다음에** 그 결과를 처리합니다. 대기는 `unwrap()`이 아니라 `recv()` 안에서 일어납니다. [Receiver API 문서](https://doc.rust-lang.org/std/sync/mpsc/struct.Receiver.html#method.recv)

여기서 블로킹은 호출한 스레드가 그 함수의 완료를 기다리며 다음 문장으로 진행하지 못한다는 의미입니다. 함수가 미완료 상태라는 사실만으로, 그동안 CPU가 계속 같은 함수를 실행한다고 결론 내릴 수는 없습니다. 이제 그 차이를 확인하겠습니다.

## 2. 반복해서 확인하는 대기와 실행을 멈추는 대기는 다릅니다

`recv()` 대신 `try_recv()`를 반복 호출하면 직접 큐를 확인하는 프로그램을 만들 수 있습니다. 앞 예제의 수신 문장을 다음 코드로 바꾼다고 생각하면 됩니다.

```rust
let message = loop {
    match rx.try_recv() {
        Ok(message) => break message,
        Err(mpsc::TryRecvError::Empty) => continue,
        Err(mpsc::TryRecvError::Disconnected) => {
            panic!("메시지 없이 송신자가 종료되었습니다.");
        }
    }
};
```

`try_recv()`는 메시지가 아직 없다는 이유로 도착을 기다리지 않습니다. `Empty`를 받은 루프는 즉시 다시 호출합니다. 따라서 CPU를 배정받는 동안 큐 확인과 분기를 계속 실행합니다. 이런 대기를 바쁜 대기, 또는 busy waiting이라고 부릅니다. [try_recv의 동작](https://doc.rust-lang.org/std/sync/mpsc/struct.Receiver.html#method.try_recv)

루프 안에 짧은 `sleep()`을 넣으면 확인 횟수를 줄일 수 있습니다. 그러나 그 방식은 정해진 시간이 지난 뒤 다시 확인하는 폴링입니다. 메시지가 도착한 순간과 다음 확인 시점 사이에 지연이 생깁니다.

우리가 원하는 것은 조금 다릅니다. 수신자는 처리할 것이 없으면 실행을 멈추고, **메시지를 넣은 송신자가 수신자를 다시 실행할 수 있게 알리는 것**입니다. 이 방식이라면 큐를 감시하는 별도의 스레드가 없어도 됩니다. 메시지를 넣는 코드가 이미 상태 변화를 알고 있기 때문입니다.

## 3. 채널을 잠시 빼고 park와 unpark를 사용합니다

Rust는 현재 스레드의 실행을 대기시키는 `thread::park()`와, 특정 스레드에 깨우기 알림을 남기는 `Thread::unpark()`를 제공합니다. 메시지 보관 기능을 제외하면 다음 예제로 대기와 알림을 살펴볼 수 있습니다.

```rust
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, Ordering};
use std::thread;
use std::time::Duration;

fn main() {
    let ready = Arc::new(AtomicBool::new(false));
    let ready_for_worker = Arc::clone(&ready);
    let waiting_thread = thread::current();

    let worker = thread::spawn(move || {
        thread::sleep(Duration::from_millis(500));
        ready_for_worker.store(true, Ordering::Release);
        waiting_thread.unpark();
    });

    while !ready.load(Ordering::Acquire) {
        thread::park();
    }

    println!("작업이 준비되었습니다.");
    worker.join().unwrap();
}
```

`ready`는 작업 준비 여부입니다. 두 스레드가 접근하므로 원자적 불리언인 `AtomicBool`을 사용하고, `Arc`로 같은 원자 변수의 소유권을 공유합니다. `Release`와 `Acquire`는 준비 상태를 알리는 쪽과 확인하는 쪽의 메모리 접근 순서를 연결합니다. 이 예제에서는 공유 상태 자체가 그 불리언 하나입니다.

메인 스레드가 `false`를 읽으면 `park()`를 호출합니다. 작업 스레드는 준비 상태를 `true`로 바꾸고, 메인 스레드의 핸들에 `unpark()`를 호출합니다. 메인 스레드는 다시 실행될 때 조건을 확인하고 루프를 빠져나옵니다. 이 루프는 매 순간 조건을 검사하는 루프가 아닙니다. Linux에서 실제로 블로킹된 동안에는 루프의 다음 반복 자체가 실행되지 않습니다.

`park()`는 알림 없이 반환할 수도 있습니다. 이를 허위 깨움, spurious wakeup이라고 합니다. 그러므로 `park()`에서 돌아왔다는 사실만으로 작업이 준비되었다고 판단하지 않고, `ready`를 다시 확인합니다. 예제에서 조건 확인과 `park()` 사이에 출력이나 임의의 함수 호출을 넣지 않은 것도 의도적입니다. 그런 호출이 내부적으로 같은 스레드의 parking 토큰을 소비하면 대기 프로토콜에 간섭할 수 있습니다. [park의 계약과 사용 시 주의점](https://doc.rust-lang.org/std/thread/fn.park.html)

이 예제는 채널 구현이 아닙니다. 채널에는 메시지 저장, 송신자 종료, 수신자 등록 등의 처리가 더 필요합니다. 다만 대기 루프 안에 실행을 멈추는 함수가 들어갈 수 있다는 점을 분리해서 보여 줍니다.

## 4. 깨우기 알림은 잠들기 전에 도착할 수도 있습니다

다음 순서를 생각해 보겠습니다.

```text
메인 스레드                          작업 스레드
ready == false 확인
                                     ready = true
                                     unpark()
park()
```

`unpark()`가 그 순간 잠들어 있는 스레드에만 효과가 있다면, 마지막 `park()`는 깨울 사람이 없는 상태로 기다릴 수 있습니다. 이를 막기 위해 Rust의 parking에는 스레드별 **토큰**이라는 개념이 있습니다. `unpark()`는 토큰이 사용 가능하도록 만들고, `park()`는 이미 토큰이 있으면 그것을 소비하고 바로 반환합니다. 알림이 대기보다 먼저 도착해도 효과가 남는 것입니다.

이 토큰은 메시지 큐가 아닙니다. `unpark()`를 세 번 호출했다고 나중에 세 번의 `park()`가 반드시 통과하는 것은 아닙니다. 토큰은 한 개까지 유지됩니다. 작업이 실제로 준비되었는지는 별도 조건으로 판단해야 하고, 알림은 그 조건을 다시 확인할 기회를 제공합니다. [park/unpark의 토큰 규칙](https://doc.rust-lang.org/std/thread/fn.park.html#park-and-unpark)

이제 채널에서 왜 메시지 큐와 깨우기 기능이 모두 필요한지 알 수 있습니다. 큐는 데이터 자체를 보관하고, 깨우기 기능은 그 데이터를 확인할 스레드의 실행을 다시 가능하게 합니다.

## 5. recv 내부에서 대기자를 등록합니다

Rust 1.100.0의 `mpsc::Receiver::recv()`는 내부의 `mpmc` 수신 구현으로 연결됩니다. 내부 모듈 이름에 multi-consumer가 들어가더라도, 외부 `mpsc` API가 제공하는 수신 규칙이 바뀌는 것은 아닙니다. 구현을 공유하는 것입니다. [mpsc 구현](https://github.com/rust-lang/rust/blob/1.100.0/library/std/src/sync/mpsc.rs)

용량 제한이 없는 `channel()`에서는 연결된 블록들로 메시지를 저장하는 `list` 구현을 사용합니다. 대기 경로에서 중요한 순서는 다음과 같습니다. 아래는 설명을 위한 의사 코드이며, 실제 함수 시그니처나 동기화 코드를 옮긴 것은 아닙니다.

```text
반복:
    수신을 시도한다
    결과를 얻었으면 반환한다

    현재 수신 작업을 채널의 대기자 목록에 등록한다
    메시지가 도착했거나 연결이 끊겼는지 다시 확인한다
    계속 기다려야 하면 현재 스레드를 park한다

    깨어난 뒤 수신을 다시 시도한다
```

소스의 `Channel::recv()`는 `receivers.register()`로 대기자를 등록한 뒤, 큐 상태와 연결 종료를 다시 확인합니다. 처음 확인했을 때 큐가 비어 있었더라도 등록하는 사이에 송신자가 메시지를 넣었을 수 있기 때문입니다. 이 재확인은 “송신자는 아직 대기자가 없어서 알리지 않았는데, 수신자는 이미 보관된 메시지를 확인하지 않고 잠드는” 상황을 막는 데 필요합니다. [list 채널의 수신 구현](https://github.com/rust-lang/rust/blob/1.100.0/library/std/src/sync/mpmc/list.rs)

이 경로의 `Context::wait_until()`은 해당 수신 작업의 상태를 확인하고, 여전히 대기 중이면 내부 `Thread::park()`를 호출합니다. 깨어나면 작업 상태를 다시 확인합니다. 따라서 채널 내부의 반복문을 발견했다고 곧바로 바쁜 대기라고 판단해서는 안 됩니다. [Context의 대기 구현](https://github.com/rust-lang/rust/blob/1.100.0/library/std/src/sync/mpmc/context.rs)

내부에는 원자 연산의 경쟁을 처리하거나 쓰기 완료를 기다리는 스핀 경로도 있습니다. 채널이 어떤 상황에서도 한 번도 반복 확인하지 않는다는 뜻은 아닙니다. 지금 추적하는 것은 **큐가 비어 있어서 다음 메시지의 도착을 기다리는 경로**입니다.

## 6. park 아래에는 작은 상태 변수와 futex가 있습니다

앞에서는 `park()`가 실행을 멈춘다고 설명했습니다. 이제 그 함수가 운영체제에 무엇을 요청하는지 내려가 보겠습니다.

Linux에서 사용하는 Rust의 `Parker`는 원자적 상태 변수를 유지합니다. 주요 상태는 `EMPTY`, `PARKED`, `NOTIFIED`입니다. 각각 소비할 알림이 없는 상태, 대기를 준비한 상태, 알림이 남아 있는 상태를 나타냅니다. 이 이름들은 **Rust 라이브러리 내부 상태**이며 커널의 task 상태와는 별개입니다.

`park()`는 알림이 이미 있으면 이를 소비하고 반환합니다. 그렇지 않으면 상태를 `PARKED`로 바꾸고 `futex_wait()`로 내려갑니다. 반대로 `unpark()`는 상태를 `NOTIFIED`로 바꾸며, 이전 상태가 `PARKED`이면 `futex_wake()`를 호출합니다. 이 전환은 경쟁하는 스레드들이 상태 변경을 일관되게 관찰하도록 원자 연산으로 처리됩니다. [Rust의 futex 기반 Parker](https://github.com/rust-lang/rust/blob/1.100.0/library/std/src/sys/sync/thread_parking/futex.rs)

futex는 Linux가 제공하는 주소 기반 대기 수단입니다. 대기 쪽은 커널에 “이 주소의 정숫값이 여전히 예상한 값이면 기다리겠다”고 요청하고, 깨우는 쪽은 “이 주소를 기다리는 스레드를 깨워 달라”고 요청합니다. **커널에 전달하는 주소는 문자열 메시지의 주소나 채널 큐 전체가 아니라, 여기서는 Parker의 상태 변수 주소입니다.**

Rust의 Linux용 `futex_wait()`는 `libc::syscall()`을 통해 futex 시스템 호출을 수행합니다. 확인한 버전에서는 `FUTEX_WAIT_BITSET | FUTEX_PRIVATE_FLAG`와 전체 비트 마스크를 사용하며, 깨우기에는 `FUTEX_WAKE | FUTEX_PRIVATE_FLAG`를 사용합니다. `PRIVATE`는 같은 프로세스 내 대기라는 정보를 주는 플래그입니다. 아래 설명에서는 이 세부 옵션을 줄여 WAIT와 WAKE라고 부르겠습니다. [Rust의 Unix futex 래퍼](https://github.com/rust-lang/rust/blob/1.100.0/library/std/src/sys/sync/futex/unix.rs)

## 7. 시스템 호출은 같은 스레드가 커널 코드로 들어가는 과정입니다

시스템 호출을 한다고 별도의 “운영체제 작업 스레드”에 요청을 보내는 것은 아닙니다. 현재 스레드가 사용자 모드에서 커널 모드로 진입하여 해당 시스템 호출의 처리 코드를 실행합니다. x86-64에서는 시스템 호출 진입 코드가 사용자 공간으로 돌아갈 실행 문맥을 보존하고 커널의 처리 경로로 연결합니다. [Linux x86-64 시스템 호출 진입 구현](https://github.com/torvalds/linux/blob/v6.12/arch/x86/entry/entry_64.S)

따라서 이 시점까지는 메인 스레드가 다음과 같은 호출을 이어서 실행하고 있는 셈입니다. 이것은 의미상의 경로이며, 최적화된 바이너리에서 모든 항목이 별도의 스택 프레임으로 남는다는 뜻은 아닙니다.

```text
main
  → Receiver::recv
    → 내부 채널의 수신 대기
      → Context::wait_until
        → Thread::park / Parker::park
          → futex_wait 래퍼
            → futex 시스템 호출
              → 커널의 futex 대기 처리
```

Linux man-pages는 이 시스템 호출의 사용자 공간 계약을 설명하는 문서입니다. WAIT에서 중요한 계약은 **예상값 확인과 대기 진입이 깨우기 연산과 올바르게 맞물린다**는 것입니다. 이미 값이 달라졌으면 기다리지 않고 돌아옵니다. [FUTEX_WAIT 문서](https://man7.org/linux/man-pages/man2/FUTEX_WAIT.2const.html)

이 확인은 왜 다시 필요할까요? Rust 코드가 `PARKED`로 바꾼 직후, 시스템 호출로 실제 대기하기 전에 송신자가 `NOTIFIED`로 변경할 수 있습니다. 커널이 과거 판단만 믿고 잠들면 깨우기를 놓칩니다. 커널은 현재 값과 대기자 등록을 조정하여, 변경된 상태를 관찰하거나 등록된 대기자로서 깨워지는 쪽으로 진행하게 합니다. futex는 주소의 변화 자체를 자동 감지하는 장치가 아닙니다. 상태를 변경한 쪽의 WAKE 요청이 함께 필요합니다.

## 8. Linux가 스레드를 재운다는 것은 task의 실행 상태를 바꾸는 것입니다

Linux는 스케줄링하는 실행 단위를 `task_struct`라는 구조체로 관리합니다. 같은 프로세스의 스레드들도 각각 스케줄링 대상이므로 각자의 task 정보를 가집니다. 여기서 task는 C#의 `Task`나 Rust 비동기 런타임의 task를 뜻하지 않습니다.

`task_struct`에는 실행 상태, 스케줄링 정보, 실행 문맥과 연결되는 정보 등이 있습니다. `TASK_RUNNING`은 CPU 위에서 실행 중인 경우뿐 아니라 실행 가능한 경우도 포함합니다. 반면 futex를 기다리는 task는 잠시 실행 대상에서 제외될 수 있는 수면 상태로 전환합니다. [Linux task 구조체와 상태 정의](https://github.com/torvalds/linux/blob/v6.12/include/linux/sched.h)

Linux v6.12의 `futex_wait_queue()`에서는 현재 task의 상태를 `TASK_INTERRUPTIBLE | TASK_FREEZABLE`로 설정하고 futex 대기 구조에 등록합니다. 그런 다음 이미 깨워진 상황 등을 확인하여, 계속 기다려야 하면 `schedule()`을 호출합니다. `INTERRUPTIBLE`은 신호 등에 의해 대기가 중단될 수 있다는 뜻이고, `FREEZABLE`은 시스템의 task 동결 처리에 관련된 속성입니다. 여기서 핵심은 이 상태 변경 후 스케줄러에 실행을 넘긴다는 점입니다. [Linux futex 대기 구현](https://github.com/torvalds/linux/blob/v6.12/kernel/futex/waitwake.c)

설명용으로 줄이면 다음 순서입니다.

```text
현재 task를 수면 상태로 표시
해당 futex의 대기 구조에 등록
계속 기다려야 하는지 확인
schedule() 호출
```

이것은 사용자 코드에서 그대로 흉내 내도 되는 알고리즘은 아닙니다. 실제 커널에는 이 단계 사이의 깨우기를 놓치지 않도록 잠금과 메모리 순서 처리가 들어 있습니다.

`schedule()` 아래의 스케줄러는 현재 task가 실제로 대기해야 하면 실행 가능한 task를 선택하고 필요한 문맥 교환을 수행합니다. 이때 기다리는 task는 CPU를 배정할 후보에서 빠집니다. 실행할 일반 task가 없다면 CPU의 idle task가 실행될 수 있습니다. 메시지가 올 때까지 같은 수신 코드를 반복해서 실행하는 것이 아닙니다. [Linux 스케줄러의 schedule 및 __schedule 경로](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c)

## 9. 멈춘 함수의 지역 변수와 실행 위치는 사라지지 않습니다

CPU가 다른 task를 실행하려면 나중에 돌아올 정보를 남겨야 합니다. 이 실행 상태를 바꾸는 작업이 **문맥 교환(context switch)**입니다.

스택 메모리는 task가 CPU에서 내려갔다고 사라지지 않습니다. 사용자 스택에는 진행 중이던 함수 호출과 지역 값이 남아 있고, 커널 안에서의 호출 진행 상태도 보존됩니다. CPU 레지스터와 스택 포인터 등 재개에 필요한 정보는 아키텍처별 전환 코드와 스택 프레임에 나뉘어 보존됩니다. 함수의 지역 변수를 전부 별도의 객체로 복사하는 작업이라고 생각할 필요는 없습니다.

Linux x86-64의 `switch_to()`는 `__switch_to_asm()`으로 연결됩니다. 이 코드는 이전 task의 문맥을 보존하고 다음 task의 스택과 문맥을 사용하도록 바꿉니다. 관련 정의에는 비활성 task의 레지스터와 반환 위치를 담는 프레임도 나타납니다. [x86의 switch_to 정의](https://github.com/torvalds/linux/blob/v6.12/arch/x86/include/asm/switch_to.h), [실제 전환 어셈블리](https://github.com/torvalds/linux/blob/v6.12/arch/x86/entry/entry_64.S)

수신 스레드 입장에서는 `recv()` 호출이 아직 끝나지 않았습니다. 그러나 CPU 입장에서는 다른 task의 명령어를 실행하고 있습니다. **함수 호출이 진행 중인 것과, 그 함수가 지금 CPU에서 실행되는 것은 다른 상태**입니다. 이것이 블로킹을 이해할 때 가장 중요한 구분입니다.

## 10. 송신자는 메시지를 기록한 뒤 수신자를 깨웁니다

이제 송신 스레드로 돌아가겠습니다. `tx.send(message)`는 채널에 메시지를 기록한 뒤 수신 대기자에게 알릴 수 있습니다. 앞서 등록한 대기 정보에는 어떤 수신 작업과 스레드를 깨워야 하는지가 연결되어 있습니다.

채널의 깨우기 구현은 대기 중인 연산을 선택하고 그 연산의 `Context::unpark()`를 호출합니다. 이 메서드는 해당 `Thread`의 `unpark()`로 연결됩니다. 여기에서 사용하는 채널 내부 `Waker`는 뒤에서 설명할 비동기 API `std::task::Waker`와 별도의 구현입니다. [표준 채널의 깨우기 구현](https://github.com/rust-lang/rust/blob/1.100.0/library/std/src/sync/mpmc/waker.rs)

Parker 상태가 실제 대기 상태였다면 futex WAKE 시스템 호출로 이어집니다. 커널은 지정된 futex와 연관된 대기자를 찾아 요청한 수만큼 깨웁니다. Rust의 이 경로는 하나를 깨우도록 요청합니다. 커널이 모든 채널의 큐를 순회하며 데이터가 있는지 검사하는 구조가 아닙니다. [FUTEX_WAKE 문서](https://man7.org/linux/man-pages/man2/FUTEX_WAKE.2const.html)

Linux v6.12의 해당 깨우기 경로는 futex 대기자를 처리한 뒤 `wake_up_q()`를 거쳐 `wake_up_process()` 및 `try_to_wake_up()`으로 연결됩니다. 이 과정은 대상 task를 다시 실행 가능한 상태로 만들고 스케줄링 대상으로 복귀시킵니다. 다른 CPU로의 깨우기 등 실제 처리에는 여러 경로가 있지만, **깨우기 자체가 곧바로 수신 함수의 실행 완료를 뜻하지는 않습니다.** [futex 깨우기 경로](https://github.com/torvalds/linux/blob/v6.12/kernel/futex/waitwake.c), [스케줄러의 깨우기 함수](https://github.com/torvalds/linux/blob/v6.12/kernel/sched/core.c)

수신 스레드는 이후 CPU를 배정받아 실행을 재개합니다. 기다리던 커널 경로에서 돌아오고, futex 래퍼와 Parker의 조건 확인을 거쳐 채널 수신을 다시 시도합니다. 값을 얻으면 `recv()`가 `Ok(message)`를 반환하고, 그제야 메인 함수의 다음 문장이 실행됩니다.

```text
송신 스레드                           수신 스레드
                                      recv() → park() → futex WAIT
                                      [블로킹됨: 수신 코드 실행 없음]
채널에 메시지 기록
unpark() → futex WAKE
                                      [실행 가능: CPU 배정 대기]
                                      [CPU 배정 후 실행 재개]
                                      futex 대기에서 복귀
                                      큐에서 메시지 수신
                                      recv() 반환
```

단일 CPU에서도 이 흐름은 동작합니다. 수신자가 실행을 멈추면 송신자가 실행될 수 있고, 송신자가 수신자를 깨운 뒤에는 스케줄러가 다시 수신자를 선택할 수 있습니다. 둘이 같은 순간에 CPU에서 실행되어야만 메시지를 주고받을 수 있는 것은 아닙니다.

## 11. 서로 다른 큐를 구분하면 전체 경로가 보입니다

지금까지 여러 대기 구조가 등장했습니다. 모두 큐처럼 보일 수 있지만 담고 있는 대상과 관리 주체가 다릅니다.

| 구조 | 보관하거나 추적하는 대상 | 역할 |
| --- | --- | --- |
| 채널의 메시지 큐 | 전송한 Rust 값 | 아직 수신하지 않은 데이터 보관 |
| 채널의 수신 대기자 목록 | 수신 연산과 깨울 스레드 정보 | 데이터가 준비되면 누구에게 알릴지 결정 |
| 커널의 futex 대기 구조 | 특정 futex를 기다리는 task | 주소 기반 깨우기 요청의 대상 관리 |
| 스케줄러의 실행 가능 task 관리 구조 | CPU에서 실행 가능한 task | 다음 실행 대상 선택 |

메시지가 채널 큐에서 커널의 실행 큐로 이동하는 것은 아닙니다. 메시지는 사용자 공간의 채널에 남아 있습니다. 커널은 task의 대기와 실행 상태를 관리하고, 다시 실행된 수신 코드가 메시지를 읽습니다. 스케줄러의 run queue도 반드시 단순 FIFO 큐라는 뜻은 아닙니다. 스케줄링 정책에 맞는 자료구조로 실행 후보를 관리합니다.

또한 다음 상태 이름을 동일하게 취급해서는 안 됩니다.

```text
Rust Parker의 PARKED
    라이브러리가 관리하는 알림·대기 상태

Linux task의 수면 상태
    스케줄러가 현재 실행 대상으로 삼지 않는 상태

Linux TASK_RUNNING
    실행 중이거나 실행 가능한 상태
```

이처럼 단계가 나뉘어 있기 때문에, 이미 메시지가 있거나 알림이 먼저 도착한 경우에는 커널에서 실제로 잠들지 않고 사용자 공간에서 처리를 마칠 수 있습니다. `recv()`를 호출할 때마다 반드시 시스템 호출이나 문맥 교환이 발생하는 것은 아닙니다.

## 12. 비동기 recv().await에서는 무엇을 기다리게 할까요?

여기까지는 운영체제 스레드를 블로킹하는 `std::sync::mpsc`를 살펴봤습니다. 비동기 채널의 `recv().await`에서는 대기의 단위가 다릅니다.

Rust의 `Future::poll()`은 결과가 준비되지 않았을 때 `Poll::Pending`을 반환할 수 있습니다. 그 경우에는 진전할 수 있게 되었을 때 실행기에 다시 실행을 요청할 수 있도록 준비해야 합니다. 비동기 채널은 보통 수신 task의 `Waker`를 저장하고 메시지가 도착하면 깨우기를 요청합니다. [Poll의 Pending 계약](https://doc.rust-lang.org/std/task/enum.Poll.html#variant.Pending)

여기서 `Waker`는 비동기 task를 다시 poll하도록 실행기에 알리는 핸들입니다. 해당 스레드는 `Pending`을 반환받은 뒤 다른 비동기 task를 실행할 수 있습니다. OS가 멈춘 호출 스택을 보존하는 앞의 블로킹 경로와 달리, 비동기 작업의 진행 상태는 Future에 유지되고 실행기는 호출에서 돌아옵니다. [비동기 Waker 문서](https://doc.rust-lang.org/std/task/struct.Waker.html)

따라서 “깨운다”는 표현을 읽을 때에는 그 대상도 함께 확인해야 합니다. 이 글의 `Thread::unpark()`는 스레드의 parking에 알림을 남깁니다. 비동기 `Waker`는 실행기에 task의 재실행을 요청합니다. 구체적인 비동기 런타임은 실행할 작업이 없으면 자신의 스레드도 대기시킬 수 있지만, 메시지를 기다리는 task 하나마다 OS 스레드 하나가 반드시 잠드는 구조는 아닙니다.

## 13. 처음의 recv 한 줄을 다시 읽습니다

이제 다음 한 줄의 의미를 함수 아래까지 연결할 수 있습니다.

```rust
let message = rx.recv().unwrap();
```

먼저 채널에서 값을 받을 수 있는지 확인합니다. 받을 수 없고 앞으로 값이 올 가능성이 있다면 수신 대기자를 등록하고 상태를 다시 확인합니다. 계속 기다려야 할 때 parking으로 내려가고, Linux에서는 futex를 통해 현재 task의 실행을 대기시킬 수 있습니다. 그동안 수신 함수의 호출 상태는 남아 있지만 CPU가 그 함수를 계속 실행하지는 않습니다.

메시지를 기록한 송신 쪽은 등록된 수신자에게 알립니다. 실제로 잠들어 있었다면 커널의 깨우기 경로가 task를 실행 가능하게 만들고, 이후 스케줄러가 CPU를 배정합니다. 수신 코드는 보존된 실행 상태에서 이어져 메시지를 받고 반환합니다. `unwrap()`은 그 반환 결과를 처리합니다.

이 과정에서 메시지 큐를 계속 감시하는 별도의 존재는 필요하지 않습니다. **상태를 바꾸는 송신 코드가 알림을 보내고, 라이브러리와 커널이 그 알림을 놓치지 않도록 대기 전환을 조정합니다.** 채널이 제공하는 것은 값을 저장하는 자료구조와, 그 자료구조를 여러 실행 흐름이 안전하게 사용하도록 연결한 대기 프로토콜입니다.
