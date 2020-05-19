## VR Plugins

Plugins for adding VR support to Unity.

  - [VR Plugins](#vr-plugins)
    - [OpenXR](#openxr)
    - [UnityXR](#unityxr)
    - [SteamVR 2.x Plugin](#steamvr-2x-plugin)
    - [SteamVR 1.x (legacy)](#steamvr-1x-legacy)
    - [OpenVR UnityXR Plugin](#openvr-unityxr-plugin)
    - [Oculus Plugin](#oculus-plugin)
    - [Oculus UnityXR Plugin](#oculus-unityxr-plugin)
    - [Google Plugin](#google-plugin)
  - [SteamVR Support Chart](#steamvr-support-chart)
    - [SteamVR Input FAQ ](#steamvr-input-faq-)


### OpenXR

Open standard API for cross-platform VR support.

Note: Currently in preview for UE4

Note: Unclear support for Unity, possibly via UnityXR Plugin Framework

[Official Site](https://www.khronos.org/openxr/)

### UnityXR

Built in native support for VR.

*Note: Unity.XR was previously Unity.VR (before 2017.2)*

Note: As of Unity 2019.3 VR is supported via the "XR Plug-in Framework" and the previous system of native support & plugins was removed.


[Official Docs](https://docs.unity3d.com/Manual/XR.html)


[XR Plug-in Framework](https://docs.unity3d.com/Manual/XRPluginArchitecture.html)

[UnityXR Project Configuration](https://forum.unity.com/threads/improving-project-configuration-for-ar-vr.864457/)

[Forum Thread for new XR framework](https://forum.unity.com/threads/xr-plugins-and-subsystems.693463/)

[Signup for XR SDK access to create plugins](https://create.unity3d.com/vsp-signup-form)


### SteamVR 2.x Plugin

Version 2.X Added support for input binding and skeletal input system.

[SteamVR Unity Plugin GitHub](https://github.com/ValveSoftware/steamvr_unity_plugin)

[Asset Store](https://assetstore.unity.com/packages/tools/integration/steamvr-plugin-32647)

[Documentation](https://valvesoftware.github.io/steamvr_unity_plugin/)

[Latest Release Download](https://github.com/ValveSoftware/steamvr_unity_plugin/releases/latest)



### SteamVR 1.x (legacy)

Original SteamVR input system for Unity.

Note: Currently used for OpenVR UnityXR plugin

[SteamVR v1.2.3](https://github.com/ValveSoftware/steamvr_unity_plugin/releases/tag/1.2.3)

### OpenVR UnityXR Plugin

Note: Uses SteamVR Input or Unity XR Input. The two systems are currently mutually exclusive.

[Beta on GitHub](https://github.com/ValveSoftware/steamvr_unity_plugin/tree/UnityXRPlugin)


### Oculus Plugin

[Oculus Unity Plugin Download](https://developer.oculus.com/downloads/package/unity-integration/)

[Asset Store](https://assetstore.unity.com/packages/tools/integration/oculus-integration-82022)


### Oculus UnityXR Plugin

Note: Available via the package manager

Note: Oculus XR Plugin is failing some publishing validation tests

[Oculus XR Plugin](https://docs.unity3d.com/Packages/com.unity.xr.oculus@1.3/manual/index.html)

[Oculus XR Plugin Unity Docs](https://docs.unity3d.com/Manual/com.unity.xr.oculus.html)



### Google Plugin
Warning: Deprecated

Unity Versions: 2017.4 - 2019.2

Supports
* Google Cardboard (Android & iOS)
* Google Daydream


[Google VR Unity SDK GitHub](https://github.com/googlevr/gvr-unity-sdk)

[Google VR Developer Site](https://developers.google.com/cardboard)



---


## SteamVR Support Chart



|                       | Unity Versions       | Status      | Skeletal Input & Input Binding | Max Tracked Devices | HDRP    | Version   | OpenVR SDK |
|-----------------------|----------------------|-------------|--------------------------------|---------------------|---------|---------|------------|
| Unity XR              | 5.4.6 - 2019.2       | Deprecating | No                             | 16                  | No      | Native  |            |
| OpenVR UnityXR Plugin | **2019.3 and newer** | Beta        | No                             | 16                  | **Yes** | v2.6.0b | v1.11.11   |
| SteamVR 2.x Plugin    | 5.4.6 - 2019.2       | Deprecating | **Yes**                        | 16                  | No      | v2.5.0  | v1.8.19    |
| SteamVR 1.x Plugin    | 5.4.6 - 2019.2       | Legacy      | No                             | **64**              | No      | v1.2.3  |            |





*Note: Unity.XR was previously Unity.VR (before 2017.2)*

*Note: SteamVR 1.x aka SteamVR Legacy Input*

### SteamVR Input FAQ 

Want to use Unity 2019.3 or newer?
> OpenVR UnityXR Plugin & Unity 2019.3 and newer

Want to use HDRP?
> OpenVR UnityXR Plugin & Unity 2019.3 and newer

Want to use Skeletal Input or Input Binding?
> SteamVR 2.x Plugin & Unity 5.4.6 - 2019.2

Want to use more than 16 tracked devices?
> Not SteamVR 2.x Plugin

---
