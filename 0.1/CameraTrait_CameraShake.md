**Type:** `Component`  
**Description:** This camera trait allows shaking the camera on an offset using `CameraShakeData` assets.

CameraShake works by randomly generating an AnimationCurve based on the settings in the `CameraShakeData` passed in. Information for what each setting does can be found in the CameraShakeData section.

![CameraShake inspector screenshot](0.1/images/camera/cameratrait_camerashake_inspector.png)

# API
* **Methods:**
  * Shake(`CameraShakeData` shakeData)

# CameraShakeData
**Type:** `ScriptableObject`  
**Asset creation menu:** Create/Gruel/CameraShakeData  
**Description:** This is a scriptable object for storing data related to how a camera shake should behave.  

When calling the CameraShake trait's `Shake` method, a `CameraShakeData` asset must be passed in.

![CameraShakeData inspector screenshot](0.1/images/camera/camerashakedata_inspector.png)

## **Settings**:
* Strength  
  This is the maximum radius that can be applied as an offset to the camera.
* DecreaseFactor  
  Strength will be decrease by this amount for each point in the shake curve.
* Points  
  The amount of points in the shake curve. The more points the more jittery the shake will be.
* Duration  
  How long the shake will last.