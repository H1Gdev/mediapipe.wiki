# Android

## Build android example app

[mediapipe/examples/android
](https://github.com/google/mediapipe/tree/master/mediapipe/examples/android)

```sh
APP=facedetectiongpu
bazel build -c opt --config=android_arm64 mediapipe/examples/android/src/java/com/google/mediapipe/apps/$APP
adb install bazel-bin/mediapipe/examples/android/src/java/com/google/mediapipe/apps/$APP/$APP.apk
```