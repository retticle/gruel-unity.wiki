**Type:** `Component`  
**Description:** This component has a simple trait system that allows easily accessing different camera traits to add / change camera behaviours like letterboxing or applying things like camera shake.

![CameraController inspector screenshot](0.1/images/camera/cameracontroller_inspector.png)

# API
* **Properties:**
  * `CameraController` Instance
  * `float` OrthoSize
  * `Vector3` CameraPosition

* **Methods:**
  * SetPosition(`Vector3` position)
  * AddTrait(`CameraTrait` trait)
  * RemoveTrait(`CameraTrait` trait)
  * `T` GetTrait<`T`>()
  * `bool` TryGetTrait<`T`>(out `T` outTrait)

# Camera Traits
**Description:** Camera traits are small components designed manage different things related to the camera.

Gruel's built in camera traits include:
* [CameraAspectUtility](CameraTrait_CameraAspectUtility)
* [CameraAttachables](CameraTrait_CameraAttachables)
* [CameraOrthographicScalar](CameraTrait_CameraOrthographicScalar)
* [CameraPanner](CameraTrait_CameraPanner)
* [CameraShake](CameraTrait_CameraShake)
* [CameraTracker](CameraTrait_CameraTracker)