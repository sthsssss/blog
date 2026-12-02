---
title: "Vello 아키텍처 입문: 도형이 GPU의 픽셀이 되는 과정"
slug: "vello-architecture-guide"
pubDate: 2026-12-03
description: "Vello가 맡는 역할부터 Scene → Encoding → Recording → GPU의 흐름까지. 둥근 사각형 하나를 따라가며 렌더러의 구조와 설계 문서를 읽는 순서를 정리합니다."
author: "Tae Shim"
image:
  url: "/images/vello-architecture-guide.svg"
  alt: "Scene에서 Encoding, Recording, WgpuEngine을 거쳐 GPU의 출력 텍스처로 이어지는 흐름"
tags: ["rust", "vello", "graphics", "gpu", "architecture"]
---

Vello는 도형·텍스트·이미지를 화면에 그리는 2D 렌더링 엔진입니다. 애플리케이션이 그릴 내용을 기록하면, Vello는 그 데이터를 처리하여 출력 텍스처의 픽셀을 만듭니다. 따라서 Vello의 구조를 이해하려면 **그릴 내용을 표현하는 데이터가 GPU의 작업으로 바뀌는 과정**을 따라가야 합니다.

이 글에서는 둥근 사각형 하나를 예로 들어 Vello의 역할, 장면 인코딩, GPU 작업 실행을 차례로 연결합니다. Linebender가 저장소에 제공하는 [아키텍처 문서](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/doc/ARCHITECTURE.md)를 바탕으로 작성한 해설이며, 원문 전체의 번역은 아닙니다. 설명과 소스 링크는 **커밋 `e4ba6e2`의 compute 기반 `vello` 크레이트**를 기준으로 합니다. 같은 저장소의 Sparse Strips 렌더러는 별도의 구조이므로 마지막에 구분합니다.

## 1. UI에서 Vello가 맡는 역할

버튼 하나를 화면에 표시하고 클릭에 반응하게 하려면 여러 종류의 작업이 필요합니다. 창에서 마우스 입력을 받고, 마우스 위치가 버튼 안인지 판단하고, 버튼 상태를 바꾼 뒤 그 상태에 맞는 모양을 그려야 합니다. Vello는 이 중 그리기를 담당합니다.

| 필요한 작업 | `winit`과 Vello를 사용하는 작은 앱에서의 담당 |
| --- | --- |
| 창 생성, 마우스·키보드 이벤트 수신 | `winit` |
| 버튼 배치, 클릭 판정, 포커스, 상태 변경 | 앱 또는 상위 UI 프레임워크 |
| 시간에 따른 위치·색 등의 애니메이션 값 계산 | 앱 또는 상위 애니메이션 시스템 |
| 도형·색·변환을 기록하고 픽셀로 렌더링 | Vello |

WPF의 `DrawingContext`를 사용해 봤다면 Vello의 `Scene`을 이해하기 쉽습니다. 둘 다 도형과 색을 지정해 그릴 내용을 기록하는 진입점입니다. 다만 Vello에는 기록된 장면을 GPU로 그리는 `Renderer`도 있으므로, Vello 전체를 `DrawingContext` 하나와 대응시키는 것은 정확하지 않습니다.

이 역할 구분은 애니메이션에도 적용됩니다. 버튼을 1초 동안 오른쪽으로 이동시키려면 시간에 따른 이동량을 계산하는 시스템이 필요합니다. Vello의 `Scene` API는 시작점·끝점·지속 시간을 등록받아 자체 composition thread에서 애니메이션을 진행하는 기능을 제공하지 않습니다. 앱이 매 프레임 변환을 갱신할 수도 있고, 별도 렌더 스레드가 애니메이션과 Vello 호출을 관리하도록 설계할 수도 있습니다. 어느 쪽이든 Vello에는 이번 프레임에 그릴 장면이 전달됩니다.

## 2. 장면 데이터와 실행 명령을 구분합니다

Vello의 아키텍처 문서에서 **Intermediary layers** 절은 도형을 기록하는 API와 GPU 실행 사이의 계층을 설명합니다. 전체 흐름을 먼저 보면 이후의 코드가 어느 역할에 속하는지 판단할 수 있습니다.

```text
Scene.fill()       도형·색·변환을 지정합니다.
    ↓
Encoding           장면을 여러 데이터 버퍼에 기록합니다.
    ↓
Recording          업로드와 셰이더 실행 등의 작업을 구성합니다.
    ↓
WgpuEngine         wgpu를 통해 기록된 작업을 실행합니다.
    ↓
GPU 파이프라인     경로를 처리하고 픽셀을 생성합니다.
    ↓
출력 텍스처        창에 표시할 렌더링 결과입니다.
```

여기서 핵심은 **`Encoding`은 그릴 데이터이고, `Recording`은 그 데이터를 처리할 작업이라는 점**입니다. 사각형의 좌표와 색은 장면 데이터입니다. 그 데이터를 GPU 버퍼에 업로드하고 특정 셰이더를 실행하라는 명령은 작업 기록입니다.

이 둘을 연결하는 내부 코드는 그래픽 API를 호출하는 코드와도 구분됩니다. `WgpuEngine`은 기록된 작업을 받아 실제 wgpu 실행으로 연결합니다. wgpu는 GPU 자원과 명령을 다루는 계층이고, Vello는 그 위에서 2D 도형을 어떻게 처리할지 결정합니다. 이 구분 덕분에 소스를 읽을 때 장면 표현, 렌더링 알고리즘, GPU 실행을 각각 확인할 수 있습니다.

## 3. 둥근 사각형 하나를 기록합니다

`scene`이 `&mut Scene`으로 주어진 그리기 함수 안에서 다음 코드를 실행한다고 가정하겠습니다. 이 코드는 창 생성과 렌더러 초기화를 생략한 그리기 부분입니다.

```rust
use vello::kurbo::{Affine, RoundedRect};
use vello::peniko::{Color, Fill};

let button = RoundedRect::new(400.0, 600.0, 640.0, 680.0, 12.0);

scene.fill(
    Fill::NonZero,
    Affine::IDENTITY,
    Color::new([0.2, 0.4, 0.9, 1.0]),
    None,
    &button,
);
```

`RoundedRect::new()`의 첫 네 인수는 왼쪽·위쪽·오른쪽·아래쪽 좌표입니다. 따라서 폭은 240, 높이는 80이고 마지막 인수는 모서리 반지름입니다. `fill()`에는 채우기 규칙, 변환, 색, 선택적인 브러시 변환, 도형을 전달합니다. 이 예제는 추가 도형 변환 없이 불투명한 파란색 계열로 사각형을 채우도록 기록합니다.

이 호출이 곧바로 GPU에서 사각형을 그리는 것은 아닙니다. [Scene::fill 구현](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/vello/src/scene.rs)은 변환과 채우기 규칙을 기록한 뒤 도형 경로를 인코딩합니다. 유효한 경로가 기록되면 브러시도 인코딩합니다. 브러시는 단색이나 그라데이션처럼 도형에 적용할 색을 표현합니다.

GPU는 Rust의 `RoundedRect` 객체를 직접 읽지 않습니다. 렌더러가 해석할 수 있는 경로와 변환, 브러시 데이터가 필요합니다. 이 표현을 담는 것이 [Encoding](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/vello_encoding/src/encoding.rs)입니다.

| 배열 | 읽을 때 확인할 의미 |
| --- | --- |
| `path_tags` | 경로 요소의 종류와 변환·스타일 등의 변경 표시 |
| `path_data` | 경로를 구성하는 좌표 데이터 |
| `draw_tags`, `draw_data` | 그리기 작업의 종류와 그 작업에 필요한 데이터 |
| `transforms` | 적용할 변환 값 |
| `styles` | 채우기·선 그리기에 필요한 스타일 값 |

이 배열들은 같은 인덱스로 도형 객체를 하나씩 저장하는 목록이 아닙니다. 태그와 데이터 형식의 규칙을 통해 연결되는 스트림입니다. 따라서 `fill()` 한 번이 무엇을 추가하는지와, 다음 단계가 그 데이터를 어떻게 찾아 읽는지를 함께 봐야 합니다.

### 크기가 다른 데이터를 찾는 방법: prefix scan

선분과 곡선은 필요한 좌표 수가 다릅니다. 각 요소에 필요한 크기만큼만 공간을 사용하면 메모리를 절약할 수 있지만, 각 요소가 시작하는 위치를 알아내는 문제가 생깁니다.

[Path segment encoding 문서](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/doc/pathseg.md)는 이 문제를 설명하는 설계 자료입니다. 경로 종류를 나타내는 태그와 실제 좌표를 분리하고, 태그에서 데이터 크기를 구한 뒤 누적 합으로 각 요소의 위치를 계산합니다. 이 문서는 2021년 설계 배경을 설명하므로, 세부 비트 배치는 실제로 읽는 버전의 코드와 대조해야 합니다.

다음은 데이터 크기와 시작 위치의 관계만 보여 주는 예입니다. 숫자는 실제 Vello 경로의 바이트 크기가 아닙니다.

```text
요소                 A    B    C
필요한 데이터 크기    2    3    1
시작 위치            0    2    5
```

B는 A가 사용하는 두 칸 뒤에서 시작하고, C는 A와 B가 사용하는 다섯 칸 뒤에서 시작합니다. 이처럼 자신의 앞에 있는 값들을 누적하는 연산을 **exclusive prefix scan**이라고 합니다. GPU에서는 이 누적 계산도 여러 작업으로 나누어 병렬로 수행할 수 있습니다. 각 작업이 자신의 데이터 위치를 알아낼 수 있어야, 압축된 장면을 나누어 처리할 수 있습니다.

## 4. GPU가 장면을 픽셀로 바꿉니다

인코딩이 끝나면 어떤 자원을 준비하고 어떤 셰이더를 실행할지 구성합니다. [render.rs](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/vello/src/render.rs)에는 여러 처리 단계와 자원을 지정해 `Recording`에 작업을 추가하는 코드가 있습니다. 여기서 **dispatch**는 compute shader를 실행할 작업 그룹을 지정하는 명령입니다. Compute shader는 GPU에서 병렬 계산을 수행하는 프로그램입니다.

Vello에서는 사각형 하나마다 전용 셰이더를 만드는 방식으로 생각하기보다, 장면 데이터가 여러 처리 단계를 통과한다고 보는 편이 정확합니다. 경로 태그를 해석하고, 곡선을 처리하고, 화면 영역별 작업을 준비한 뒤, 최종 픽셀을 만드는 단계로 이어집니다.

이 파이프라인을 읽을 때에는 두 문제를 함께 살펴봐야 합니다. 첫째는 **작업을 어떻게 나눌 것인가**입니다. 화면을 타일 같은 작은 영역으로 나누면 각 영역에 영향을 주는 도형에 집중할 수 있습니다. 모든 픽셀이 모든 도형을 검사하는 방식보다 불필요한 작업을 줄일 여지가 생깁니다.

둘째는 **그리기 순서를 어떻게 보존할 것인가**입니다. 반투명 빨간 도형 위에 초록 도형을 그린 결과는 그 순서를 뒤집은 결과와 다릅니다. 따라서 병렬 작업으로 나누더라도, 같은 픽셀에 영향을 주는 도형의 합성 순서는 올바르게 처리해야 합니다. 타일별로 어떤 도형을 처리하고 그 순서를 어떻게 유지하는지 확인하면 병렬화 구조의 목적을 이해할 수 있습니다.

마지막에는 도형을 픽셀 표현으로 바꾸는 **래스터화**와 색의 합성이 필요합니다. 도형의 경계가 픽셀을 부분적으로 덮을 때 그 영향을 계산해야 곡선과 대각선이 매끄럽게 보입니다. 이 때문에 렌더러의 성능을 볼 때에는 실행 시간뿐 아니라 경계 품질, 겹침 결과, 중간 버퍼 사용량도 함께 확인해야 합니다.

## 5. 문서와 코드를 읽는 순서

처음부터 모든 셰이더를 읽기보다, 앞의 사각형 하나를 유지하면서 데이터가 바뀌는 지점을 추적하는 편이 좋습니다. 색만 바꿨을 때와 위치 변환만 바꿨을 때를 따로 관찰하면, 경로·브러시·변환이 분리된 이유를 코드에서 확인할 수 있습니다.

| 순서 | 자료 | 확인할 질문 |
| --- | --- | --- |
| 1 | [ARCHITECTURE.md](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/doc/ARCHITECTURE.md)의 Intermediary layers | 장면 데이터와 GPU 실행 사이에 어떤 계층이 있는가? |
| 2 | [Scene::fill](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/vello/src/scene.rs)과 [Encoding](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/vello_encoding/src/encoding.rs) | 그리기 호출 하나가 어떤 데이터를 기록하는가? |
| 3 | [pathseg.md](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/doc/pathseg.md) | 가변 크기의 경로 데이터를 어떻게 찾고 읽는가? |
| 4 | [render.rs](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/vello/src/render.rs)와 연결된 셰이더 | 각 단계의 입력 버퍼와 출력 버퍼는 무엇인가? |
| 5 | [blogs.md](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/doc/blogs.md)와 [vision.md](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/doc/vision.md) | 이 구조를 선택한 이유와 교환 조건은 무엇인가? |

`blogs.md`는 Vello와 이전 이름인 piet-gpu의 개발 과정에서 작성된 기술 글을 모은 목록입니다. `vision.md`는 Raph Levien이 2020년에 작성한 설계 비전으로, compute 중심 렌더링을 선택한 동기를 설명합니다. 둘 다 설계 배경을 읽는 데 유용하지만, 과거의 목표가 현재 구현된 기능과 같다고 가정해서는 안 됩니다.

기준 버전의 [Sparse Strips README](https://github.com/linebender/vello/blob/e4ba6e227560e4a3a7660e95e8ff2184e29e97f3/sparse_strips/README.md)는 별도의 CPU 렌더러와 CPU/GPU 혼합 렌더러를 소개합니다. 이 구현은 compute 기반 `vello`와 역할 분담이 다릅니다. 먼저 하나의 파이프라인을 이해한 뒤 비교하면, 어떤 작업을 CPU에 남기고 어떤 작업을 GPU로 옮기는지가 설계 선택이라는 점을 구체적으로 살펴볼 수 있습니다.

첫 실습에서는 사각형 하나의 **좌표·변환·색이 어디에 기록되고, 어떤 GPU 작업을 거쳐 픽셀이 되는지**를 연결해 보면 됩니다. 버튼 클릭은 상태를 바꾸는 입력으로 사용하고, 바뀐 상태가 렌더링 데이터에 어떻게 반영되는지를 관찰하면 작은 화면만으로도 아키텍처를 따라갈 수 있습니다.
