`unreal engine version 5.5`

# 언리얼 C++ 멀티플레이어 마스터 : 중급 게임 개발

### 3. 두 플레이어 연결하기

Unreal Project 를 github 로 버전 관리할 때, gitignore 파일을 매번 직접 만들었다.
그런데 이 강의 보니 다운로드 받아서 쓰네. 생각해보니 당연히 그럴 듯... 왜 매번 만들었을까. ㅎㅎ
https://github.com/github/gitignore/blob/main/UnrealEngine.gitignore

### 4. 활동적인 수강생이 되는 법

[강의 예제 github 주소](https://github.com/UnrealMultiplayer)

### 6. 클라이언트-서버 모델

* 탐색기에서 파일을 우클릭한 한 후, '경로 복사'를 누르면 해당 파일의 절대경로가 클립보드로 복사된다. 몰랐네.
* 콘솔창에서 [Ctrl + Shift + F] 를 누르면, 찾기 탐색창이 뜬다.  몰랐네.
* 언리얼 실행 방법
  * [언리얼 에디터 실행 파일 경로] [언리얼 프로젝트 파일 경로] [맵경로|IP] -[game|server] [-log]
  * [맵경로|IP] 는 없어도 된다.
  * 맵경로는 /Game/ 을 root 로 하는 경로를 가진다.

### 9. 권한 및 복제

* 언리얼에서는 Moving 하는 Actor 에 Pawn 이 탑승하면, 해당 Actor 가 Authority 가 없더라도 Moving Actor 에 움직임에 의해 Pawn 이 이동하는 것처럼 보인다.
* 그리고 Moving Actor 에서 떨어지는 순간, 서버 기준으로 Pawn 의 위치가 즉시 동기화 된다.

### 12. 간단한 퍼즐 설정하기

* Pawn 의 CharacterMovement Component - Jump/Falling 에서 점프와 관련된 게임성을 밸런싱
* 게임 밸런스 측면에서 MovePlatform 만 배치하면 피로도가 높고, 중간에 쉬어갈 수 있는 안정적인 고정 플랫폼도 있어야 한다.

### 13. 인터넷으로 플레이하기

* [VPN 가상 네트워크 구성 - Hamachi 프로그램 안](https://www.vpn.net/)
* 위 프로그램을 설치하면 WAN 너머로 가상으로 LAN 을 구성할 수 있음

### 17. GameInstance를 사용할 때

GameInstance 의 Init 함수는 에디터 view 상에서는 실행되지 않고, standalone 으로 실행해야 호출된다.

> "C:\Program Files\Epic Games\UE_5.5\Engine\Binaries\Win64\UnrealEditor.exe" "D:\projects\unreal_sample\Unreal5Project\PuzzlePlatforms\PuzzlePlatforms.uproject" -game -log -windowed -ResX=1280 -ResY=720

### 18. Exec을 사용한 콘솔 명령

UPROPERTY(Exec) 를 추가할 수 있는 Class
* PlayerControllers
* Possessed Pawns
* HUDs
* Cheat Managers
* Game Modes
* Game Instances

### 19. ServerTravel로 서버 호스팅하기

다수의 PlayerController 가 연결되어 있는 상태에서 서버가 ServerTravel 을 하면

연결되어 있는 클라이언트들도 함께 레벨 이동한다.

### 21. Itch.io에서 게임 공유하기

[인디게임을 배포할 수 있는 사이트](https://itch.io/)

스토브와 비슷한 업로드 매커니즘을 가지고 있다.

게임 아이디어를 찾아볼 때도 참고가 될 것 같다.

### 31. 커스텀 버튼 및 폰트

[Style 있는 UMG](https://dev.epicgames.com/documentation/unreal-engine/umg-styling-in-unreal-engine?application_version=5.6)

Round-Rect 와 같은 이미지 형식을 가진 Button 의 경우, 각 사변 귀퉁이는 전체 버튼이 resize 되더라도 원래 이미지를 유지하고 있어야
해상도 문제나 이미지의 열화 표시를 겪지 않는다. 혹은 기울여진 UI 표시라던가 여러가지 옵션에 대한 설명을 제공하므로
나중에 필요할 때 찾아쓸 수 있다.

### 63. Steam OSS 활성화 하기

Tilt key 로부터 Log Category 활성화 하기
>Log LogOnline VeryVerbose

OnlineSubsystemSteam 을 활성화 하려면, 컴퓨터에 Steam App 도 실행 중이어야 한다.

### 92. 지연 및 패킷 손실 시뮬레이션

#### FPS 게임에서 자주 사용하는 네트워크 테스트 조합

| 테스트 환경 | 콘솔 명령 |
|--------------|-----------|
| **50ms Ping** | `NetEmulation.PktLag 50` |
| **100ms Ping** | `NetEmulation.PktLag 100` |
| **200ms Ping** | `NetEmulation.PktLag 200` |
| **100ms Ping + Jitter** | `NetEmulation.PktLag 100`<br>`NetEmulation.PktJitter 20` |
| **100ms Ping + 2% Packet Loss** | `NetEmulation.PktLag 100`<br>`NetEmulation.PktLoss 2` |
| **200ms Ping + 5% Packet Loss** | `NetEmulation.PktLag 200`<br>`NetEmulation.PktLoss 5` |
| **80~150ms 랜덤 Ping** | `NetEmulation.PktLagMin 80`<br>`NetEmulation.PktLagMax 150` |
| **100ms ±30ms Jitter(Variance)** | `NetEmulation.PktLag 100`<br>`NetEmulation.PktLagVariance 30` |
| **네트워크 에뮬레이션 해제** | `NetEmulation.Off` |

#### 참고

- `PktLag` : 고정 지연(ms)을 추가합니다.
- `PktLagVariance` : `PktLag`를 기준으로 ±값만큼 랜덤 지연을 추가합니다.
- `PktLagMin` / `PktLagMax` : 최소/최대 지연 범위를 지정합니다.
- `PktJitter` : 패킷마다 추가적인 지연 변동(Jitter)을 발생시킵니다.
- `PktLoss` : 지정한 비율(%)만큼 패킷을 손실시킵니다.
- `NetEmulation.Off` : 모든 네트워크 에뮬레이션을 비활성화합니다.

### 99. 서버 타임 VS 로컬 타임

GetWorld()->GetTimeSeconds()를 사용해서 움직임을 비교했습니다. 로컬 타임이 크게 다른 경우 문제가 될 수 있습니다. 
보다 강력한 접근 방식은 AGameStateBase::GetServerWorldTimeSeconds()로 자동으로 랙을 예측하고 현재 서버 타임을 제공하는 방식을 사용하는 겁니다.

### 102. 무브먼트 컴포넌트 추출

Blueprint Actor 의 parent native c++ class 를 수정했는데, BP 에 반영되어 있지 않은 경우가 있다.

  1. 그럴 때는 컨텐츠 브라우저로 이동해서
  2. 해당 블루프린트 에셋을 찾은 후
  3. 우클릭해서 Context menu 로 들어가
  4. asset actions > reload 를 적용하면 된다.

### 109. 속도를 위한 FMath::CubicInterp

허밋 3차 스플라인 보간 함수를 적용하면 심하게 떨림.
서버에서의 이동 시뮬레이션과 구현이 많이 달라서 생기는 문제인가?
이 강의는 Unreal 4.5 정도에서 작성된 듯 한데, Unreal 5.6 기준으로 이 챕터의 내용만 의도대로 동작하지 않아서
github GoKart 코드에 적용하지 않았음.