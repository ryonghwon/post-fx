# Post FX

캐릭터와 배경의 조명, 그림자, 색보정과 화면 효과를 조절하는 After Effects 네이티브 플러그인입니다.

## 다운로드

[v0.1.0 릴리스](https://github.com/ryonghwon/post-fx/releases/tag/v0.1.0)에서 설치 파일과 샘플 프로젝트를 받을 수 있습니다.

| 파일 | 내용 |
| --- | --- |
| `Post-FX-0.1.0-macOS-universal.pkg` | Apple Silicon과 Intel용 Mac 설치 파일 |
| `Post-FX-Project-0.1.0.zip` | 12개 씬과 캐릭터 및 배경 원본이 포함된 AE 프로젝트 |
| `SHA256SUMS.txt` | 다운로드 파일의 SHA-256 체크섬 |

## 주요 기능

- 노출, 대비, 채도와 색온도 조절
- Light Pad를 이용한 광원 방향 설정과 림라이트
- 주광원 방향에 따른 캐릭터 그림자 조절
- 피부색 보호와 배경 색감에 맞춘 보정
- 여러 광원, 그라데이션, 블룸과 화면 효과
- AE 기본 효과 컨트롤과 키프레임 사용

## 효과 컨트롤

<img src="images/color-controls.png" width="46%" alt="Post FX 색보정 속성"> <img src="images/lighting-controls.png" width="46%" alt="Post FX 라이팅 속성">

## 샘플

![Aquarium Haze](images/aquarium.png)

![Rooftop Gold](images/rooftop.png)

## 설치와 사용

1. After Effects를 종료한 후 Mac 설치 파일을 실행합니다.
2. 설치가 끝나면 After Effects를 다시 실행합니다.
3. 샘플 ZIP 전체를 압축 해제하고 `Post-FX-Samples.aep`를 엽니다. `Footage` 폴더를 프로젝트와 함께 유지합니다.
4. 씬의 Character, Background 또는 Scene 레이어에서 Post FX 속성을 조절합니다.

Mac 설치 대상은 사용자 계정의 `~/Library/Application Support/Adobe/Common/Plug-ins/7.0/MediaCore/Post FX/` 폴더입니다.

## 호환성과 확인 범위

- Mac 설치 패키지의 최소 OS는 macOS 12입니다. 사용하는 AE 버전의 시스템 요구 사항도 충족해야 합니다.
- Apple M1, macOS 26.5.1, After Effects 26.5x89에서 기존 렌더 결과, 기본 재설정, Undo와 Redo를 확인했습니다.
- 설치 파일에는 arm64와 x86_64가 포함되어 있습니다. Intel Mac에서의 실행은 별도로 확인하지 않았습니다.
- 샘플 프로젝트는 1920×1080, 24fps의 12개 씬으로 구성되어 있습니다. AE 26.5 이상 사용을 권장합니다.
- Windows에서 프로젝트를 열 때에는 별도의 Windows용 Post FX 플러그인이 필요합니다. 이 릴리스에는 Mac 설치 파일이 포함됩니다.
- 현재 Mac 설치 패키지는 Developer ID 서명과 Apple 공증이 없어 다운로드 후 macOS 확인 경고가 표시될 수 있습니다.

이 저장소는 설치 파일과 샘플 프로젝트 배포용입니다.
