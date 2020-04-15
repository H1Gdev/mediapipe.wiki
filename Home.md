# Android

## Build android example app

```sh
APP=facedetectioncpu
bazel build -c opt --config=android_arm64 mediapipe/examples/android/src/java/com/google/mediapipe/apps/$APP
adb install bazel-bin/mediapipe/examples/android/src/java/com/google/mediapipe/apps/$APP/$APP.apk
```