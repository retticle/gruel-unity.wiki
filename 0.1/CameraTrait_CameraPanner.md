Type: Component  

![CameraPanner inspector screenshot](0.1/images/camera/cameratrait_camerapanner_inspector.png)

This camera trait provides an API to pan the camera around on an offset.

# API
* Methods:
  * Pan(`Vector3` endPosition, `AnimationCurve` curve)
  * Pan(`Vector3` endPosition, `AnimationCurve` curve, float duration)
  * Pan(`Vector3` startPosition, `Vector3` endPosition, `AnimationCurve` curve)
  * Pan(`Vector3` startPosition, `Vector3` endPosition, `AnimationCurve` curve, `float` duration)