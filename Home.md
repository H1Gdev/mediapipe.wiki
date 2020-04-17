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

- ~~[#609](https://github.com/google/mediapipe/issues/609)~~ merged!
- [#608](https://github.com/google/mediapipe/issues/608)

add `--host_crosstool_top=@bazel_tools//tools/cpp:toolchain` option.

```sh
bazel build -c opt --fat_apk_cpu=arm64-v8a,armeabi-v7a --host_crosstool_top=@bazel_tools//tools/cpp:toolchain //mediapipe/examples/android/src/java/com/google/mediapipe/apps/aar_example:mp_face_detection_aar

APP_ROOT=~/works/mediapipe_face_detection_aar_example
cp bazel-bin/mediapipe/examples/android/src/java/com/google/mediapipe/apps/aar_example/mp_face_detection_aar.aar $APP_ROOT/app/libs/

bazel build -c opt mediapipe/examples/android/src/java/com/google/mediapipe/apps/facedetectiongpu:binary_graph

cp bazel-bin/mediapipe/examples/android/src/java/com/google/mediapipe/apps/facedetectiongpu/facedetectiongpu.binarypb $APP_ROOT/app/src/main/assets/
cp mediapipe/models/face_detection_front.tflite $APP_ROOT/app/src/main/assets/
cp mediapipe/models/face_detection_front_labelmap.txt $APP_ROOT/app/src/main/assets/
```