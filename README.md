# Computer Graphics

2025년 학교 컴퓨터 그래픽스 1, 2 수업의 과제를 혼자 만든 저장소입니다. 마지막 과제는 C++과 DirectX 11로 만든 배틀로얄 3D 씬입니다.

## 영상

[![배틀로얄 3D 씬 영상](https://i.ytimg.com/vi/3JEstrvBqM0/hqdefault.jpg)](https://youtu.be/3JEstrvBqM0)

그림을 누르면 유튜브에서 열립니다.

https://github.com/user-attachments/assets/c39e6c7d-4f3d-4f86-a0ca-b9f90c45472b

https://github.com/user-attachments/assets/5ade4592-f674-46bd-8244-d02bd93aa3c4

## 구현한 것

- Assimp로 FBX 모델 10종 이상 불러오기
- 큐브 맵 스카이박스
- 퐁 조명
- 노멀 매핑
- 점 조명 3개와 세기 조절
- 본 기반 스키닝 애니메이션(이동, 점프, 공격)
- TPS 카메라
- DirectInput 조작
- AABB 충돌과 디버그 박스 표시(1번 키)
- 타이틀, 조작 설명, 메인 씬
- FPS, CPU 사용률, 폴리곤 수 표시
- 배경음악

## 문제와 해결

- 문제: 충돌은 감지되는데 플레이어가 장애물을 통과했습니다.
- 원인: 충돌 처리로 좌표를 고친 뒤, 카메라를 갱신하는 함수가 입력값으로 좌표를 다시 계산해 덮어썼습니다.
- 해결: 이동 계산과 카메라 갱신을 나눴습니다. X축과 Z축을 따로 검사해 한쪽이 막혀도 벽을 따라 움직이게 했습니다.

## 과제 목록

| 폴더 이름 | 내용 |
| --- | --- |
| Computer Graphics TA1 | Win32 도형 그리기 |
| Computer Graphics TA2 | DirectX 11 초기화, 카메라, 색 셰이더 |
| Computer Graphics TA3 | 텍스처와 바닥 |
| Computer Graphics TA4 | 인스턴싱, 빌보드, 글자 표시, 타이틀 씬 |
| Computer Graphics(2) TA1 | FBX 불러오기, 퐁 조명과 점 조명 |
| Computer Graphics(2) TA2 | 스카이박스, 노멀 매핑, FPS 카메라, 배경음악 |
| Computer Graphics(2) TA3 | 스키닝, TPS 카메라, 충돌 |

## 여는 법

- Windows의 Visual Studio에서 과제 폴더의 `Framework.sln`을 엽니다. `Computer Graphics TA1`은 `CG01.sln`입니다.
- 솔루션 구성은 Release, 플랫폼은 x86으로 설정합니다.
- 문자 집합은 유니코드입니다.
- 링커 하위 시스템은 창(/SUBSYSTEM:WINDOWS)입니다.

## 출처

- 캐릭터와 동작은 Mixamo 등 외부 자료입니다.
- CG-07-04-FBXAni-Control-vs2022 폴더는 수업 참고 예제이며 직접 만든 코드가 아닙니다.
- 수업에서 받은 프레임워크를 바탕으로 과제를 이어 만들었습니다.
