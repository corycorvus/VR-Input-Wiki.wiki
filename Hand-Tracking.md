
![hand anatomy](https://user-images.githubusercontent.com/3579516/82358673-b2727100-99bb-11ea-93d3-bd6c731d3ca7.jpg)

Note: It is called "Hand Tracking" NOT "Finger Tracking" 🙂

# Hand Tracking ✋



- [Hand Tracking ✋](#hand-tracking-)
  - [Oculus Hand Tracking](#oculus-hand-tracking)
    - [Features](#features)
    - [Applications](#applications)
    - [Guides](#guides)
  - [VIVE Hand Tracking](#vive-hand-tracking)
    - [VR Support](#vr-support)
    - [Features](#features-1)
    - [Tracking Modes](#tracking-modes)
  - [Magic Leap Hand Tracking](#magic-leap-hand-tracking)
  - [Leap Motion Hand Tracking](#leap-motion-hand-tracking)
  - [Hololens](#hololens)



## Oculus Hand Tracking
Note: Supports Oculus Quest

[Documentation](https://developer.oculus.com/documentation/unity/unity-handtracking/?locale=en_US)

[Design Intro](https://developer.oculus.com/design/hands-design-intro/)

[OC6: Hand Tracking Deep Dive](https://www.youtube.com/watch?v=gpQePH-Ffbw)

[Best Practices](https://developer.oculus.com/design/hands-design-bp/)

[OVRHand Class Reference](https://developer.oculus.com/reference/unity/v16/class_o_v_r_hand)

[Unofficial UE4 Plugin](https://github.com/rfsheffer/QuestHands)

### Features
* Left/Right hand detection
* Interactions
* User Interface components
* Pinch detection

### Applications
* [Hand Physics Lab](https://sidequestvr.com/app/750/hand-physics-lab)
* Waltz of the Wizard
* Elixir
* The Curious Tale of the Stolen Pets
* Gloomy Eyes
* The Line

### Guides

[Hand Tracking Gesture Detection Tutorial](https://www.youtube.com/watch?v=lBzwUKQ3tbw)

[Hand Tracking in The Curious Tale of the Stolen Pets](https://medium.com/@kristoffer.benjaminsson/hand-tracking-in-the-curious-tale-of-the-stolen-pets-d7d27231f2d1)


## VIVE Hand Tracking
[SDK Download](https://developer.vive.com/resources/knowledgebase/vive-hand-tracking-sdk/)

[Documentation](https://hub.vive.com/storage/tracking/index.html)

[Forum](https://forum.vive.com/forum/73-vive-hand-tracking-sdk/)

[FAQ](https://developer.vive.com/us/support/sdk/category_howto/vive-hand-tracking.html)

### VR Support
| PC          | Mobile          |
|-------------|-----------------|
| VIVE        | VIVE Focus      |
| VIVE Pro    | VIVE Focus Plus |
| VIVE Cosmos | Android Phones  |

### Features
* Left/Right hand detection
* Gesture recognition
* Tracking modes for hand positions (restricted by OS/hardware capability)

### Tracking Modes

2D point:	
Supported on all platforms. A 2D point (x and y) with a fake z is returned for each detected hand. The point is always in the plane that is 25cm in front of camera.

3D point:	
Supported on all dual-camera platforms. A 3D point is returned for each detected hand.

Skeleton:	
Supported on Windows and WaveVR. Returns 21 key points for each detected hand, which can form a skeleton of the hand. The locations of the key points are illustrated in the image below:

![skeleton](https://user-images.githubusercontent.com/3579516/82356460-74278280-99b8-11ea-9714-50b157dca17e.png)



## Magic Leap Hand Tracking

[Guide](https://developer.magicleap.com/en-us/learn/guides/hand-tracking-key-points-unity)


## Leap Motion Hand Tracking

[Developer Site](https://developer.leapmotion.com/)

[Unity Documentation](https://developer-archive.leapmotion.com/documentation/v2/unity/unity/Unity_VR.html)

[App Gallery](https://gallery.leapmotion.com/)

## Hololens

[Mixed Reality Toolkit Hand Tracking](https://microsoft.github.io/MixedRealityToolkit-Unity/Documentation/Input/HandTracking.html)