The artoolkitX tracking pipeline fully supports use of stereo video sources, allowing capture from dedicated and pre-calibrated stereo video cameras, or ad-hoc combinations of one or more individual cameras. Generally stereo video is most useful when the video sources provide synchronised video frames of the same size and pixel format.

The trackers may be able provide improved pose estimation when supplied with stereo video. This is the case with the square marker tracker and the legacy natural feature tracker, both of which support stereo pose estimation. This is in addition to the potentially large field-of-view that comes with multiple cameras.

## Calibration

Calibration is critical in using stereo video. As well as accurately obtaining lens calibration for each individual camera (camera intrinsics, including lens model and distortion parameters) using the artoolkitX camera calibration app, a separate spatial calibration is required to capture the relative position and orientation offsets (relative pose) between the cameras (i.e. camera extrinsics). This latter calibration is performed using the `artoolkitx_calib_stereo` tool, and it works by measuring the pose of a target from the two cameras and calculating the relative pose. This pose is stored in a text file, e.g. `transL2R.dat` as supplied in the artoolkitX samples.

When two cameras are used in artoolkitX, they are generally referred to as part of a left-camera/right-camera stereo pair. All tracking information is delivered with respect to the *left* camera. If a tracking pose is required with respect to the right camera, it can be obtained by multiplying the transformation matrix obtained from the left camera pose by the transformation matrix contained in the stereo calibration data (e.g. `transL2R.dat` or similar).

