Welcome to the VR-Input-Wiki wiki!
# VR Input Wiki

- [VR Input Wiki](#vr-input-wiki)
  - [VR Controllers](#vr-controllers)
  - [VR Input Plugins](#vr-input-plugins)
    - [Unity XR (previously Unity VR)](#unity-xr-previously-unity-vr)
    - [OpenXR](#openxr)
    - [SteamVR 2.x plugin](#steamvr-2x-plugin)
    - [SteamVR 1.x (legacy)](#steamvr-1x-legacy)
    - [OpenVR UnityXR Plugin](#openvr-unityxr-plugin)
    - [Oculus Plugin](#oculus-plugin)
    - [Oculus UnityXR Plugin](#oculus-unityxr-plugin)
    - [Google plugin](#google-plugin)
  - [VR Input Tools](#vr-input-tools)
    - [VIVE Input Utility (VIU)](#vive-input-utility-viu)
    - [VRTK](#vrtk)
    - [NewtonVR](#newtonvr)
    - [SimpleVR](#simplevr)
  - [Other Tools and Plugins](#other-tools-and-plugins)
    - [VRTP](#vrtp)
    - [Unity Super Science](#unity-super-science)
    - [VIVE Foveated Rendering](#vive-foveated-rendering)
    - [VIVE Stereo Rendering Toolkit](#vive-stereo-rendering-toolkit)
    - [Easy Input for Gear VR and Oculus Go](#easy-input-for-gear-vr-and-oculus-go)
  - [Sample Code](#sample-code)
  - [VR keyboards](#vr-keyboards)
    - [VRKeys](#vrkeys)
    - [Punchkeyboard](#punchkeyboard)
    - [VRKeyboard](#vrkeyboard)


## VR Controllers

* VIVE Controller (wands)
* VIVE Cosmos Controller
* Oculus Touch
* Valve Index Controller (knuckles)
* Windows Mixed Reality Controller (wmr holographic controller)

* Oculus GearVR Controller
* Google Daydream Controller
* VIVE Focus Controller
* VIVE Focus Plus Controller

* Hololens
* Magic Leap

* Xbox 360 Gamepad
* Playstation Dual Shock 4 (DS4)

* Razer Hydra
* Sixense Stem
* etee

[Unity OpenVR](https://docs.unity3d.com/2017.4/Documentation/Manual/OpenVRControllers.html)
[Unity Oculus](https://docs.unity3d.com/2017.4/Documentation/Manual/OculusControllers.html)
[Unity Daydream](https://docs.unity3d.com/2017.4/Documentation/Manual/DaydreamControllers.html)
[Unity WMR](https://docs.unity3d.com/2017.4/Documentation/Manual/Windows-Mixed-Reality-Input.html)

[Unity Input (New)](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/index.html)

## VR Input Plugins

### Unity XR (previously Unity VR)
[Official Docs](https://docs.unity3d.com/Manual/XR.html)

[XR Plug-in Framework](https://docs.unity3d.com/Manual/XRPluginArchitecture.html)


### OpenXR
[Official Site](https://www.khronos.org/openxr/)

### SteamVR 2.x plugin

[SteamVR Unity Plugin GitHub](https://github.com/ValveSoftware/steamvr_unity_plugin)

[Asset Store](https://assetstore.unity.com/packages/tools/integration/steamvr-plugin-32647)

[Documentation](https://valvesoftware.github.io/steamvr_unity_plugin/)

[Latest Release Download](https://github.com/ValveSoftware/steamvr_unity_plugin/releases/latest)

Added support for input binding and skeletal input system.


### SteamVR 1.x (legacy)

[SteamVR v1.2.3](https://github.com/ValveSoftware/steamvr_unity_plugin/releases/tag/1.2.3)

Original SteamVR input system for Unity.

Used for OpenXR plugin?


### OpenVR UnityXR Plugin

[Beta on GitHub](https://github.com/ValveSoftware/steamvr_unity_plugin/tree/UnityXRPlugin)


### Oculus Plugin

[Oculus Unity Plugin Download](https://developer.oculus.com/downloads/package/unity-integration/)

[Asset Store](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022)


### Oculus UnityXR Plugin

[Oculus XR Plugin](https://docs.unity3d.com/Packages/com.unity.xr.oculus@1.3/manual/index.html)

[Oculus XR Plugin Unity Docs](https://docs.unity3d.com/Manual/com.unity.xr.oculus.html)

Note: Available via the package manager


### Google plugin
Warning: Deprecated

[Google VR Unity SDK GitHub](https://github.com/googlevr/gvr-unity-sdk)

[Google VR Developer Site](https://developers.google.com/cardboard)


Note: Unity 2017.4 or newer.

Supports
* Google Cardboard (Android & iOS)
* Google Daydream


## VR Input Tools

### VIVE Input Utility (VIU)

[VIU GitHub](https://github.com/ViveSoftware/ViveInputUtility-Unity)

[Asset Store](https://assetstore.unity.com/packages/tools/integration/vive-input-utility-64219)

[VIVE Plugins](https://developer.vive.com/resources/knowledgebase/vive-plugins/)

[Latest Release Download](https://github.com/ViveSoftware/ViveInputUtility-Unity/releases/latest)

Cross platform VR input.

Note: Unity 5.3.6 or newer

Supports
* VIVE/VIVE Pro
* VIVE Cosmos
* VIVE Focus / Focus Plus
* Oculus Rift/Rift S
* Oculus Go
* Oculus Quest
* Google Daydream
* Windows Mixed Reality

 
Features
* Input simulator
* API to access device input/tracking by role (eg. LeftHand/RightHand), instead of device index
* UI Pointer (Unity EventSystem compatible)
* Teleport
* Object Grabbing/Throwing example
* Controller role binding system (supports multiple tracked devices)


+ Supports many platforms
+ Balance of lightweight & features
+ Recently updated and maintained
+ Accepts code contributions
+ Active support
- Some bugs


### VRTK

[VRTK GitHub](https://github.com/ExtendRealityLtd/VRTK)

[Asset Store](https://assetstore.unity.com/packages/tools/integration/vrtk-virtual-reality-toolkit-vr-toolkit-64131)

[VRTK Documentation](https://vrtoolkit.readme.io/)

[VRTK Website](https://www.vrtk.io/)

Note: Requires the Unity software version 2018.3.10f1 (or above).


Features
* VR Simulator allowing building for VR without the need of VR hardware
* Laser Pointers on controllers and headset
* Curved Pointers on controllers and headset
* Play area cursors
* Pointer interactions
* Snap drop zones for objects
* Body Physics that supports leaning over objects
* Teleporting
* Dash Movement
* Touchpad Movement
* Move in place/Run in place Movement
* Climbing
* Object interactions: touching, grabbing using objects
* Two hand manipulation of objects: hold guns with two hands, resize objects, etc.
* Highlighting objects
* Controller haptic feedback
* Controller effects: highlighting, opacity, visibility
* 3D controls such as buttons, levers, doors, drawers, sliders, knobs. etc
* Panel menus
* Radial menus
* Interacting with Unity3d UI elements with pointers or real world collisions
* Drag and drop Unity3d UI elements around canvases and into special drop zones

+ Oculus & SteamVR support
+ Many features
- Not frequently updated
- Doesn't accept code contributions
- Complicated setup
- Buggy
- Incomplete features



### NewtonVR

[NewtonVR GitHub](https://github.com/TomorrowTodayLabs/NewtonVR)

[Asset Store](https://assetstore.unity.com/packages/tools/newtonvr-75712)

[NewtonVR Documentation](https://newtonvr.readme.io/)

Features
• Velocity based item movement
• Collision sound framework
• World space UI interaction
• Editor player/playspace representation
• Unity 5.4.2 and 5.5 compatible


+ Oculus & SteamVR support
+ Documentation
- No updates (3 years)


### SimpleVR

Unity3D VR lightweight framework
Note: Requires SteamVR 2.x plugin

[SimpleVR GitLab](https://gitlab.com/dacaes/SimpleVR)

Features

* Locomotion and Teleportation
* Object Manipulation
* Management of walls and obstructions

+ Lightweight
- Not frequently updated.
- Doesn't support Oculus and mobile VR platforms.



## Other Tools and Plugins

### VRTP

[VR Tunnelling Pro (VRTP)](https://github.com/sigtrapgames/VrTunnellingPro-Unity)

Plug-and-play VR comfort for Unity.

[VRTP Website](http://www.sigtrapgames.com/vrtp/)


### Unity Super Science

[Unity Super Science](https://github.com/Unity-Technologies/SuperScience)

Features

* Stabilizr : Object Stabilization for XR
* GizmoModule: Gizmos for EditorXR/Runtime
* PhysicsTracker: Bridging the gap between game code and physics simulation
* RunInEditHelper: Manage what is running in edit mode
* HiddenHierarchy: Find hidden scene objects
* SceneMetadata
* MissingReferences: Track down references to missing assets

### Unity List View Framework

[BitBucket](https://bitbucket.org/Unity-Technologies/list-view-framework/src/master/)

### VIVE Foveated Rendering

[GitHub](https://github.com/ViveSoftware/ViveFoveatedRendering)

[Asset Store](https://assetstore.unity.com/packages/tools/particles-effects/vive-foveated-rendering-145635)

### VIVE Stereo Rendering Toolkit


### Easy Input for Gear VR and Oculus Go
[Asset Store](https://assetstore.unity.com/packages/tools/input-management/easy-input-for-gear-vr-and-oculus-go-88829)


## Sample Code

#### [Detect VR HMD and controller](https://gist.github.com/corycorvus/5e4f76f24b77eef111c28ebdb32edf36)


## VR keyboards


### VRKeys

[Asset Store](https://assetstore.unity.com/packages/tools/input-management/vrkeys-99222)

[GitHub](https://github.com/campfireunion/VRKeys)


Note: Unity 2019.x

Features

* Works with both Oculus Touch and HTC Vive
* Drum-style keyboard input
* Grab to adjust position and scale
* Shift key for capitalization and special characters
* Special @ and .com keys
* Easy input validation, info, and confirmation messages
* Ability to enable/disable input while validating or submitting
* Alternate keyboard layouts for i18n (Dvorak & Azerty for French included)
* Demo scene shows how to integrate into your own projects.



### Punchkeyboard

[GitHub](https://github.com/rjth/Punchkeyboard)

[Blog](https://uxdesign.cc/keyboard-input-for-virtual-reality-d551a29c53e9?gi=6a5ba004ecb#.wwksmmdq6)


### VRKeyboard

Note: Requires Leap Motion

[GitHub](https://github.com/jcorvinus/VRKeyboard)

