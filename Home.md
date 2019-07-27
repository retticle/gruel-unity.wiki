```
   _____   _____    _    _   ______   _      
  / ____| |  __ \  | |  | | |  ____| | |     
 | |  __  | |__) | | |  | | | |__    | |     
 | | |_ | |  _  /  | |  | | |  __|   | |     
 | |__| | | | \ \  | |__| | | |____  | |____ 
  \_____| |_|  \_\  \____/  |______| |______|
```

# About
**Gruel is:**
* A collection of resources and systems needed for building games in Unity.
* Highly experimental (for now).
* Built to be easily added as a submodule into Unity projects.

For now Gruel's development and versioning is based around what I need for my current projects, and when they are completed. As such it may be lacking obvious features you would want for a different project, but I didn't have a need for in mine.

## **Version**
**Current version:** `0.1.0`  
**Version formatting:** `MAJOR.MINOR.PATCH`

* Each release of Gruel will be branched off of master, and the `MINOR` version number will be incremented.
* Breaking changes should only come with each `MINOR` increment.
* `PATCH` releases should always be safe.

# What does Gruel contain?
## **Index:**
* [Actor](#actor)
* [Audio](#audio)
* [Camera](#camera)
  * [CameraController](#cameracontroller)
    * [CameraAspectUtility](#included-camera-traits)
    * [CameraAttachables](#included-camera-traits)
    * [CameraOrthographicScalar](#included-camera-traits)
    * [CameraPanner](#included-camera-traits)
    * [CameraShake](#included-camera-traits)
    * [CameraTracker](#included-camera-traits)
* CoroutineSystem
  * [CoroutineRunner](#coroutinerunner)
  * [ManagedCoroutine](#managedcoroutine)
* [Flipbooks](#flipbook)
  * [SpriteFlipbook](#flipbook)
  * [ImageFlipbook](#flipbook)
  * [SpriteFlipbookData](#flipbook)
* [FlowMachine](#flowmachine)
* [Localization](#localization)
* [ObjectPool](#objectpool)
* [StateMachine](#statemachine)
* [Widget](#widget)
* [VariableObjects](#variableobjects)

## **Actor**
**Documentation:** [Link](Actor)  
Not recommended for use yet.

## **Audio**
**Documentation:** [Link](Audio)  
A simple 2D audio system that can manage both sound effects and music.

**Features:**
* Reusable `SfxData` and `MusicData` data files so specific settings only have to be set once per effect / song.
* Mute SFX / Music.
* Randomize Sfx audio / pitch within ranges.
* Lerp Sfx volume / pitch within ranges.
* Looping Sfx.

## **Camera**
### CameraController
The `CameraController` component has a simple trait system that allows easily accessing different camera traits to add / change camera behaviours like letterboxing or applying camera shake.

### Included Camera traits:
* [CameraAspectUtility](CameraTrait_CameraAspectUtility)
* [CameraAttachables](CameraTrait_CameraAttachables)
* [CameraOrthographicScalar](CameraTrait_CameraOrthographicScalar)
* [CameraPanner](CameraTrait_CameraPanner)
* [CameraShake](CameraTrait_CameraShake)
* [CameraTracker](CameraTrait_CameraTracker)

## **CoroutineRunner**
**Documentation:** [Link](CoroutineRunner)  
CoroutineRunner is a singleton component that manages running coroutines. It can be used in situations where coroutines can't normally be started, like from classes that do not inherit from `MonoBehaviour`.

**Features:**
* Start coroutines from anywhere, even classes that don't inherit from `MonoBehaviour`.
* Offers a coroutine wrapper called `ManagedCoroutine` that offers some convenience properties / methods.

## **ManagedCoroutine**
**Documentation:** [Link](CoroutineRunner)  
ManagedCoroutine is a small coroutine wrapper that offers some convenience properties and methods.

## **Flipbook**
**Documentation:** [Link](Flipbook)  
A simple Flipbook system that can play a series of frames at a set frame rate.

Using Flipbooks means that Unity animations and controllers don't need to be created for simple one off sprite animations. Simply create a `FlipbookData` file, add the frames you want, the FPS, and material, and play it using a flipbook player like `SpriteFlipbook` on a `SpriteRenderer`.

## **FlowMachine**
_To be written._
**Documentation:** [Link](FlowMachine)  
A FlowMachine is kind of like a state machine, except it "flows" through each state in a linear order. Each FlowMachine will have a series of flows (kind of like a state), after a flow is finished the FlowMachine will move on to the next, checking if it should run, or skip to the next one.

## **Localization**
_To be written._

## **ObjectPool**
_To be written._

## **StateMachine**
**Documentation:** [Link](StateMachine)

A simple, flexible state machine.

## **TimeDilation**
_To be written._

## **Widget**
_To be written._

## **VariableObjects**
_To be written._