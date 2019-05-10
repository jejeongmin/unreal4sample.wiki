`unreal engine version 4.21`

## QuickStart
- Sin graph 를 이용한 Floating Actor 구현

## HowTo_AutoCamera
- 둥둥 떠 다니는 카메라 액터와 카메라를 관리하는 CameraDirector 를 만들어 여러 Camera 로 시점 이동 구현 ( SetViewTarget / SetViewTargetBlend )
- CameraDirector 는 필요한 카메라 관리에 필요한 속성들을 UPROPERTY 로 관리해 에디터에서 편집할 수 있도록 했다.
- CameraDirector 는 화면에 렌더링되지는 않지만, 월드 상에 배치되어야 CameraDirector 의 속성 편집을 통해 원하는 기능을 활용할 수 있기 때문에 Actor 를 상속 받는다.

## HowTo_PlayerCamera
Pawn 에 Camera 가 Attach 된 SpringArm 을 붙여서 조작하는 예제.

- Input 을 통한 Pawn 이동, Camera Yaw, Pitch 회전, ZoomIn/Out 구현

## HowTo_PlayerCamera2
Pawn 에 Camera 가 Attach 된 SpringArm 을 붙여서 조작하는 예제.

- Input 을 통한 Pawn 이동, Pawn 에 부착된 StaticMesh 의 확대/축소 (Scale)기능 구현

## HowTo_Components
Pawn Movement Component 를 이용해 Pawn 이동을 처리하는 예제

- Pawn 에 Camera 가 Attach 된 SpringArm 을 붙여서 조작하는 기능을 주석을 통해 자세히 설명
- StaticMeshComponent, Particle 등을 editor 가 아닌, 코드 상에서 직접 Attach
- Particle 효과 on / off 구현
- PawnMovementComponent 를 재정의해 물체에 부딪히면 부드럽게 지나가도록 처리
- Default Pawn Movement 에서 지원하지는 않는 중력 적용을 간단히 구현

## HowTo_UMG
PlayerController 에서 UI 입력을 위한 입력 모드로 변경 구현

- UserWidget 을 블루프린트 함수 호출로 변경할 수 있는 GameMode 객체를 c++ 로 구현
- 위의 GameMode 를 블루프린트 클래스로 다시 재상속 받은 객체 구현
- Slate 를 이용한 GameMenu 클래스 구현
- 블루프린트 호출을 통해 Button Click, Input Validator 구현

## HowTo_VTE

타이머로 카운트다운 출력을 하고 종료되면 폭발 효과를 보여주는 예제

- 카운트다운을 위한 타이머 처리 구현
- 화면에 텍스트를 출력하는 기능 구현
- 위의 카운트 다운 객체를 상속받은 블루프린트 클래스에서 c++ 의 NativeEvent를 블루 프린트 이벤트로 받아 폭발 효과를 구현

