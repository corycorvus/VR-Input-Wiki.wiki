
  - [Unity Sample Code](#unity-sample-code)
      - [Haptic Pulse Vibration](#haptic-pulse-vibration)
      - [Detect VR HMD and controller](#detect-vr-hmd-and-controller)
      - [Reset head position](#reset-head-position)
      - [Detect system button press (SteamVR Overlay) and enable/disable gameobject](#detect-system-button-press-steamvr-overlay-and-enabledisable-gameobject)
      - [Get VIVE controller trigger full down/click](#get-vive-controller-trigger-full-downclick)
      - [Simple Laser Pointer](#simple-laser-pointer)
      - [Move objects to hand's position](#move-objects-to-hands-position)
      - [Power off SteamVR device](#power-off-steamvr-device)
      - [VR Player Controller](#vr-player-controller)
      - [Subscribe to Action (SteamVR 2.x)](#subscribe-to-action-steamvr-2x)
      - [Poll Action (SteamVR 2.x)](#poll-action-steamvr-2x)
  - [Unreal Engine Sample Code](#unreal-engine-sample-code)
      - [VIVE Tracker without HMD in Unreal Engine](#vive-tracker-without-hmd-in-unreal-engine)



## Unity Sample Code

#### Haptic Pulse Vibration
[Link](https://gist.github.com/corycorvus/2b0788719f06fc162a8d5466ba58ac4d)

#### Detect VR HMD and controller
[Link](https://gist.github.com/corycorvus/5e4f76f24b77eef111c28ebdb32edf36)

#### Reset head position
[Link](https://gist.github.com/rainlet/ec1df423de937724c9ba8b1cf2f2a410)

#### Detect system button press (SteamVR Overlay) and enable/disable gameobject
[Link](https://gist.github.com/jackbrookes/5a0f8e86c10161955a76fa47e1733856)

#### Get VIVE controller trigger full down/click
[Link](https://gist.github.com/hon454/83b54708ee066e44af4d0b68a6862f02)

#### Simple Laser Pointer
[Link](https://gist.github.com/seanbiganski/aa1f712928a6666f7bbbec320e7a6448)

#### Move objects to hand's position
[Link](https://gist.github.com/PrincipleZ/68afd7d1cb774debeb26e03d0b57a247)

#### Power off SteamVR device
[Link](https://gist.github.com/corycorvus/2bcfc6c95285200fa9931b10fdf78a22)

#### VR Player Controller
[Link](https://gist.github.com/mikkopa/3d69cec4e0ddc2fdbea2c67183467c19)

[Video Tutorial](https://www.youtube.com/playlist?list=PLmc6GPFDyfw83KiqUHZceuThGKoyO4hkt)

#### Subscribe to Action (SteamVR 2.x)

```csharp
public void SubscribeToPlayerAction(SteamVR_Action_Boolean action, SteamVR_Action_Boolean.ChangeHandler onAction)
{
    action.AddOnChangeListener(onAction, SteamInputSource); //SteamInputSource can be Left Right or Any
}
```


#### Poll Action (SteamVR 2.x)

```csharp
public bool CheckForPlayerAction(SteamVR_Action_Boolean action, ButtonAction buttonState = ButtonAction.PressDown)
{
    if (buttonState == ButtonAction.PressDown) return action.GetStateDown(SteamInputSource);
    if(buttonState == ButtonAction.IsPressed) return action.GetState(SteamInputSource);

    return action.GetStateUp(SteamInputSource);
}
```

## Unreal Engine Sample Code



#### VIVE Tracker without HMD in Unreal Engine
[Link](https://gist.github.com/Adamcbrz/087d5d9393064d2bfe71bb7927a3f1a1)