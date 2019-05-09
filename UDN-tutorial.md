`unreal engine version 4.21`

## QuickStart
Sin graph 를 이용한 Floating Actor 구현

## HowTo_AutoCamera
둥둥 떠 다니는 카메라 액터와 카메라를 관리하는 CameraDirector 를 만들어
여러 Camera 로 시점 이동 구현 ( SetViewTarget / SetViewTargetBlend )

CameraDirector 는 필요한 카메라 관리에 필요한 속성들을 UPROPERTY 로 관리해
에디터에서 편집할 수 있도록 했다.

CameraDirector 는 화면에 렌더링되지는 않지만, 
월드 상에 배치되어야 CameraDirector 의 속성 편집을 통해 원하는 기능을
활용할 수 있기 때문에 Actor 를 상속 받는다.

## HowTo_PlayerCamera
Pawn 에 Camera 가 Attach 된 SpringArm 을 붙여서 조작하는 예제.

Input 을 통한 Pawn 이동, Camera Yaw, Pitch 회전, ZoomIn/Out 구현

## HowTo_PlayerCamera2
Pawn 에 Camera 가 Attach 된 SpringArm 을 붙여서 조작하는 예제.

Input 을 통한 Pawn 이동, Pawn 에 부착된 StaticMesh 의 확대/축소 (Scale)기능 구현