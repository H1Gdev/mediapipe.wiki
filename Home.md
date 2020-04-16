# Android

## Build android example app

[mediapipe/examples/android
](https://github.com/google/mediapipe/tree/master/mediapipe/examples/android)

```sh
APP=facedetectiongpu
bazel build -c opt --config=android_arm64 mediapipe/examples/android/src/java/com/google/mediapipe/apps/$APP
adb install bazel-bin/mediapipe/examples/android/src/java/com/google/mediapipe/apps/$APP/$APP.apk
```

## MediaPipe Android Archive Library

[mediapipe/docs/android_archive_library.md](https://github.com/google/mediapipe/blob/master/mediapipe/docs/android_archive_library.md)

### issues

- [#609](https://github.com/google/mediapipe/issues/609)
- [#608](https://github.com/google/mediapipe/issues/608)
