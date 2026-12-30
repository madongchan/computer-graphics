# Computer Graphics

게임 엔진 없이 C++과 DirectX 11로 만든 3인칭 배틀로얄 장면입니다. 충돌, 노멀 매핑, 조명, 카메라를 직접 구현했습니다.

<img src="docs/collision.gif" width="800" alt="3인칭 시점으로 이동하며 빨간 선으로 표시한 충돌 상자를 확인하는 모습">

- **개발 기간** 2025년
- **개발 환경** C++, DirectX 11, HLSL
- **개발 범위** 대학교 컴퓨터 그래픽스 1, 2 수업 과제. 수업에서 받은 기본 프레임워크 위에 혼자 만들었습니다.

아래 1~4번은 마지막 과제인 `Computer Graphics(2) TA3`의 구현입니다.

## 1. 충돌 판정과 벽을 따라 미끄러지는 이동

모델의 꼭짓점 8개를 월드 좌표로 변환합니다. 각 축의 최솟값과 최댓값으로 월드 좌표축에 정렬된 충돌 상자(AABB)를 구합니다. (코드: [GetWorldAABB](https://github.com/madongchan/computer-graphics/blob/main/Computer%20Graphics%282%29%20TA3/Framework/graphicsclass.cpp#L885-L917))

X축과 Z축 이동을 따로 검사합니다. 벽에 비스듬히 부딪히면 충돌한 축의 이동만 막아 벽을 따라 미끄러지게 합니다. (코드: [축별 충돌 검사](https://github.com/madongchan/computer-graphics/blob/main/Computer%20Graphics%282%29%20TA3/Framework/graphicsclass.cpp#L532-L571))

숫자 패드 `1`을 누르면 위 화면처럼 충돌 상자를 빨간 선으로 표시합니다. (코드: [RenderDebugAABB](https://github.com/madongchan/computer-graphics/blob/main/Computer%20Graphics%282%29%20TA3/Framework/graphicsclass.cpp#L847-L883))

### 충돌을 감지해도 장애물을 통과하던 문제

충돌 처리에서 플레이어 좌표를 수정했지만, 이후 카메라 갱신 함수가 입력값을 바탕으로 좌표를 다시 계산해 덮어썼습니다.

이동 계산과 카메라 갱신을 분리했습니다. 카메라는 충돌 처리가 끝난 플레이어 좌표를 기준으로 갱신합니다.

## 2. 노멀 매핑

| 노멀 매핑 적용 전 | 노멀 매핑 적용 후 |
|:---:|:---:|
| <img src="docs/normal-off.jpg" width="400" alt="노멀 매핑을 적용하기 전의 평평한 풀밭"> | <img src="docs/normal-on.jpg" width="400" alt="노멀 매핑을 적용해 표면의 굴곡이 보이는 풀밭"> |

바닥의 폴리곤 수를 그대로 유지하면서 풀밭에 굴곡이 보이도록 구현했습니다. 숫자 패드 `0`으로 켜고 끕니다.

탄젠트, 바이노멀, 노멀로 TBN 행렬을 만듭니다. 이 행렬로 노멀 맵에서 읽은 법선 방향을 월드 공간으로 변환한 뒤 조명을 계산합니다. (코드: [bumpmapShader.hlsl](https://github.com/madongchan/computer-graphics/blob/main/Computer%20Graphics%282%29%20TA3/Framework/data/bumpmapShader.hlsl#L138-L146))

## 3. 퐁 조명과 점 조명

| 전체 조명 | 정반사만 | 텐트 안 빨간 점 조명 |
|:---:|:---:|:---:|
| <img src="docs/light-all.jpg" width="265" alt="모든 조명을 적용한 장면"> | <img src="docs/light-specular.jpg" width="265" alt="정반사 성분만 표시한 장면"> | <img src="docs/light-point.jpg" width="265" alt="텐트 내부를 빨갛게 비추는 점 조명"> |

픽셀 셰이더에서 주변광, 난반사, 정반사를 합산하는 퐁 조명과 점 조명 3개를 계산합니다. 점 조명은 광원에서 멀어질수록 거리의 제곱에 따라 약해집니다.

숫자 패드 `5`, `6`, `7`로 주변광, 난반사, 정반사를 각각 켜고 끌 수 있습니다. (코드: [phongLightShader.hlsl](https://github.com/madongchan/computer-graphics/blob/main/Computer%20Graphics%282%29%20TA3/Framework/data/phongLightShader.hlsl#L95-L172))

## 4. 3인칭 카메라

플레이어의 머리 높이를 회전 중심으로 잡습니다. 마우스 입력에 따라 카메라를 회전하고 중심에서 일정 거리만큼 뒤에 배치합니다.

카메라가 뒤집히지 않도록 상하 회전 각도를 위아래 각각 81도로 제한합니다. (코드: [UpdateFollowCamera](https://github.com/madongchan/computer-graphics/blob/main/Computer%20Graphics%282%29%20TA3/Framework/cameraclass.cpp#L56-L116))

## 5. 카메라를 향하는 체력 막대

<img src="docs/billboard.gif" width="520" alt="카메라가 회전해도 체력 막대가 카메라를 향하는 모습">

컴퓨터 그래픽스 1의 TA4에서 카메라가 어느 방향에 있어도 체력 막대의 앞면이 보이도록 빌보딩을 구현했습니다.

[컴퓨터 그래픽스 1 TA4 시연 영상](https://youtu.be/3JEstrvBqM0)

## 그 밖의 구현

- Assimp를 이용한 FBX 모델 로딩
- 큐브 맵 스카이박스
- 타이틀 화면과 조작 설명 화면
- FPS, CPU 사용률, 폴리곤 수 표시
- 배경음악 재생

## 구현 한계

- 스키닝 애니메이션은 모델 로딩과 셰이더 코드까지 작성했습니다. 장면에 연결하지 못해 캐릭터가 팔을 벌린 자세로 이동합니다.
- 카메라가 바닥 아래로 내려가는 것을 막는 처리가 없습니다.

## 과제별 폴더와 실행 방법

| 폴더 이름 | 내용 |
| --- | --- |
| Computer Graphics TA1 | Win32 도형 그리기 |
| Computer Graphics TA2 | DirectX 11 초기화, 카메라, 색 셰이더 |
| Computer Graphics TA3 | 텍스처와 바닥 |
| Computer Graphics TA4 | 빌보드, 글자 표시, 타이틀 씬 |
| Computer Graphics(2) TA1 | FBX 불러오기, 퐁 조명과 점 조명 |
| Computer Graphics(2) TA2 | 스카이박스, 노멀 매핑, FPS 카메라, 배경음악 |
| Computer Graphics(2) TA3 | 3인칭 카메라, 충돌, 충돌 상자 표시 |

## 여는 법

- Windows의 Visual Studio에서 과제 폴더의 `Framework.sln`을 엽니다. `Computer Graphics TA1`은 `CG01.sln`입니다.
- 솔루션 구성은 Release, 플랫폼은 x86으로 설정합니다.
- 문자 집합은 유니코드입니다.
- 링커 하위 시스템은 창(/SUBSYSTEM:WINDOWS)입니다.

## 출처

- 캐릭터와 동작은 Mixamo 등 외부 자료입니다.
- CG-07-04-FBXAni-Control-vs2022 폴더는 수업 참고 예제이며 직접 만든 코드가 아닙니다.
- 수업에서 받은 프레임워크를 바탕으로 과제를 이어 만들었습니다.
