# Android

## Build android example app

[mediapipe/examples/android
](https://github.com/google/mediapipe/tree/master/mediapipe/examples/android)

```sh
APP=facedetectiongpu
APPLICATION_PATH=mediapipe/examples/android/src/java/com/google/mediapipe/apps/$APP
bazel build -c opt --config=android_arm64 $APPLICATION_PATH
adb install bazel-bin/$APPLICATION_PATH/$APP.apk
```

## [Using MediaPipe with Gradle](https://mediapipe.readthedocs.io/en/latest/building_examples.html#option-2-build-with-bazel-in-android-studio)

mediapipe root BUILD file.

## [MediaPipe Android Archive Library](https://mediapipe.readthedocs.io/en/latest/android_archive_library.html#mediapipe-android-archive-library)

[mediapipe/docs/android_archive_library.md](https://github.com/google/mediapipe/blob/master/mediapipe/docs/android_archive_library.md)

### [Steps to build a MediaPipe AAR](https://mediapipe.readthedocs.io/en/latest/android_archive_library.html#steps-to-build-a-mediapipe-aar)

- added `--host_crosstool_top=@bazel_tools//tools/cpp:toolchain` option.

### [Steps to use a MediaPipe AAR in Android Studio with Gradle](https://mediapipe.readthedocs.io/en/latest/android_archive_library.html#steps-to-use-a-mediapipe-aar-in-android-studio-with-gradle)

```sh
APP_ROOT=~/works/mediapipe_face_detection_aar_example

cp bazel-bin/mediapipe/examples/android/src/java/com/google/mediapipe/apps/aar_example/mp_face_detection_aar.aar $APP_ROOT/app/libs/

# convert text graph(*.pbtxt) into binary graph(*.binarypb).
bazel build -c opt mediapipe/examples/android/src/java/com/google/mediapipe/apps/facedetectiongpu:binary_graph

# graph
cp bazel-bin/mediapipe/examples/android/src/java/com/google/mediapipe/apps/facedetectiongpu/facedetectiongpu.binarypb $APP_ROOT/app/src/main/assets/
# model
cp mediapipe/models/face_detection_front.tflite $APP_ROOT/app/src/main/assets/
cp mediapipe/models/face_detection_front_labelmap.txt $APP_ROOT/app/src/main/assets/
```
[facedetectiongpu:binary_graph](https://github.com/google/mediapipe/blob/024f7bf0f1e74149ea92b942cf168ccddf317073/mediapipe/examples/android/src/java/com/google/mediapipe/apps/facedetectiongpu/BUILD#L38-L43) -> [face_detection:mobile_gpu_binary_graph](https://github.com/google/mediapipe/blob/024f7bf0f1e74149ea92b942cf168ccddf317073/mediapipe/graphs/face_detection/BUILD#L67-L72)

### [Protocol Buffers](https://developers.google.com/protocol-buffers)

- `.proto` files

### issues

- ~~[#609](https://github.com/google/mediapipe/issues/609)~~ merged!
- [#608](https://github.com/google/mediapipe/issues/608)

https://github.com/google/mediapipe/blob/master/third_party/opencv_android.BUILD

### debug using android studio

- [#608](https://github.com/google/mediapipe/issues/608)
- [#648](https://github.com/google/mediapipe/issues/648)

Check points
- `Edit Configurations`
  ```
  -c dbg
  --strip=never
  --config=android_arm64
  --sandbox_debug
  -s
  ```
- check `Enable native debugging`
- uncheck `Use mobile-install`
- select `Do not launch Activity`
- [File]-[Profile or debug APK]

not link symbol to source file...

## [Bazel](https://bazel.build/)

- `bazel build`
- `bazel info`
- `bazel query`

# Memo

GPU thread.
```
options: {
    [mediapipe.GlContextOptions.ext]: {
        gl_context_name: 'test'
    }
}
```
