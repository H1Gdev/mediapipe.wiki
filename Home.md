# [MediaPipe](https://mediapipe.dev/)

- [GitHub](https://github.com/google/mediapipe)
- [Docs](https://google.github.io/mediapipe/)
- [MediaPipe Visualizer](https://viz.mediapipe.dev/) (use with [Chrome](https://www.google.com/chrome/))

## Environment

- [Install](https://github.com/google/mediapipe/blob/master/docs/getting_started/install.md)
  - [Install Bazel on Ubuntu](https://github.com/bazelbuild/bazel/issues/5274)

### Android

- [Android](https://github.com/google/mediapipe/blob/master/docs/getting_started/building_examples.md#android)
  - [Build with Bazel in Android Studio](https://github.com/google/mediapipe/blob/master/docs/getting_started/building_examples.md#option-2-build-with-bazel-in-android-studio)
    - `/path/to/mediapipe/BUILD` is [here](https://github.com/google/mediapipe/blob/master/mediapipe/BUILD).
- [Android Archive Library](https://github.com/google/mediapipe/blob/master/docs/getting_started/android_archive_library.md)

#### Patch

- For execute in Android 8.1(API Level 27) and earlier.

```diff
diff --git a/WORKSPACE b/WORKSPACE
index 95da437..ef3852d 100644
--- a/WORKSPACE
+++ b/WORKSPACE
@@ -241,6 +241,7 @@ http_archive(
 # You may run setup_android.sh to install Android SDK and NDK.
 android_ndk_repository(
     name = "androidndk",
+    api_level= 27,
 )
 
 android_sdk_repository(
```

### Python

- [PyPI](https://pypi.org/project/mediapipe/)

## Framework

### Graph

- [CalculatorGraph](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator_graph.h)
- [CalculatorGraphConfig](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator.proto#L221) ([Protocol Buffers](#protocol-buffers))
- [CalculatorNode](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator_node.h) ([Calculator](#calculator))

#### Subgraph

- [Subgraph](https://github.com/google/mediapipe/blob/master/mediapipe/framework/subgraph.h)

#### Executor

- [ExecutorConfig](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator.proto#L35) ([Protocol Buffers](#protocol-buffers))
- [Executor](https://github.com/google/mediapipe/blob/master/mediapipe/framework/executor.h)
- [ThreadPoolExecutor](https://github.com/google/mediapipe/blob/master/mediapipe/framework/thread_pool_executor.h)
  - [ThreadPoolExecutorOptions](https://github.com/google/mediapipe/blob/master/mediapipe/framework/thread_pool_executor.proto) ([Protocol Buffers](#protocol-buffers))
  - [ThreadPool](https://github.com/google/mediapipe/blob/master/mediapipe/framework/port/threadpool.h)

#### [Stream Handler](#stream-handler-1)

- [InputStreamHandlerConfig](https://github.com/google/mediapipe/blob/master/mediapipe/framework/stream_handler.proto#L30) ([Protocol Buffers](#protocol-buffers))
- [OutputStreamHandlerConfig](https://github.com/google/mediapipe/blob/master/mediapipe/framework/stream_handler.proto#L40) ([Protocol Buffers](#protocol-buffers))

### Calculator

- [CalculatorBase](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator_base.h)
- [CalculatorContract](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator_contract.h)
- [CalculatorContext](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator_context.h)
- [REGISTER_CALCULATOR](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator_registry.h)

#### Options (using [Protocol Buffers](#protocol-buffers))

- [CalculatorOptions](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator_options.proto)

  - [options](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator.proto#L268)
  ```pb
  options: {
    [mediapipe.MyCalculatorOptions.ext] {
      field_needed_by_my_calculator: "aaa"
      another_field: 0
    }
  }
  ```

  - [node_options](https://github.com/google/mediapipe/blob/master/mediapipe/framework/calculator.proto#L273) (any type)
  ```pb
  node_options: {
    [type.googleapis.com/mediapipe.MyCalculatorOptions] {
      field_needed_by_my_calculator: "aaa"
      another_field: 0
    }
  }
  ```

#### [Calculators](https://github.com/google/mediapipe/tree/master/mediapipe/calculators)

- [FlowLimiterCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/flow_limiter_calculator.cc) or [PacketThinnerCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/packet_thinner_calculator.cc)
- [BeginLoopCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/begin_loop_calculator.h) - [EndLoopCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/end_loop_calculator.h) or [PreviousLoopbackCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/previous_loopback_calculator.cc)
- [MergeCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/merge_calculator.cc), [MuxCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/mux_calculator.cc)([ImmediateMuxCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/core/immediate_mux_calculator.cc))
- [OpenCvImageEncoderCalculator](https://github.com/google/mediapipe/blob/master/mediapipe/calculators/image/opencv_image_encoder_calculator.cc) requires [OpenCV 4 Android SDK](https://github.com/google/mediapipe/issues/713#issuecomment-630308108)

#### GPU

- [GlCalculatorHelper](https://github.com/google/mediapipe/blob/master/mediapipe/gpu/gl_calculator_helper.h) (use **PImpl** design)

### Stream

- [InputStreamShard](https://github.com/google/mediapipe/blob/master/mediapipe/framework/input_stream_shard.h)
- [OutputStreamShard](https://github.com/google/mediapipe/blob/master/mediapipe/framework/output_stream_shard.h)

#### Stream Handler

- [InputStreamHandler](https://github.com/google/mediapipe/blob/master/mediapipe/framework/input_stream_handler.h)
- [InputStreamHandlerConfig](https://github.com/google/mediapipe/blob/master/mediapipe/framework/stream_handler.proto#L30) ([Protocol Buffers](#protocol-buffers))
- [REGISTER_INPUT_STREAM_HANDLER](https://github.com/google/mediapipe/blob/master/mediapipe/framework/input_stream_handler.h#L321)
- [OutputStreamHandler](https://github.com/google/mediapipe/blob/master/mediapipe/framework/output_stream_handler.h)
- [OutputStreamHandlerConfig](https://github.com/google/mediapipe/blob/master/mediapipe/framework/stream_handler.proto#L40) ([Protocol Buffers](#protocol-buffers))
- [REGISTER_OUTPUT_STREAM_HANDLER](https://github.com/google/mediapipe/blob/master/mediapipe/framework/output_stream_handler.h#L206)

##### [Stream Handlers](https://github.com/google/mediapipe/tree/master/mediapipe/framework/stream_handler)

- [BarrierInputStreamHandler](https://github.com/google/mediapipe/blob/master/mediapipe/framework/stream_handler/barrier_input_stream_handler.cc) vs. [ImmediateInputStreamHandler](https://github.com/google/mediapipe/blob/master/mediapipe/framework/stream_handler/immediate_input_stream_handler.cc)

### Packet

- [Packet](https://github.com/google/mediapipe/blob/master/mediapipe/framework/packet.h)
  - [MakePacket](https://github.com/google/mediapipe/blob/master/mediapipe/framework/packet.h#L303)
- [Timestamp](https://github.com/google/mediapipe/blob/master/mediapipe/framework/timestamp.h)
  - `Unset() < Unstarted() < PreStream() < Min() < Timestamp(0) < Max() < PostStream() < OneOverPostStream() < Done()`

#### Side Packet

- [OutputSidePacket](https://github.com/google/mediapipe/blob/master/mediapipe/framework/output_side_packet.h)
- [PacketSet](https://github.com/google/mediapipe/blob/master/mediapipe/framework/packet_set.h)
- [OutputSidePacketSet](https://github.com/google/mediapipe/blob/master/mediapipe/framework/packet_set.h)

### Format

- [ImageFrame](https://github.com/google/mediapipe/blob/master/mediapipe/framework/formats/image_frame.h)
- [GpuBuffer](https://github.com/google/mediapipe/blob/master/mediapipe/gpu/gpu_buffer.h)
- [Matrix](https://github.com/google/mediapipe/blob/master/mediapipe/framework/formats/matrix.h) (powered by [Eigen](https://eigen.tuxfamily.org))

- [Detection](https://github.com/google/mediapipe/blob/master/mediapipe/framework/formats/detection.proto)
- [Classification](https://github.com/google/mediapipe/blob/master/mediapipe/framework/formats/classification.proto)

#### Header

- [VideoHeader](https://github.com/google/mediapipe/blob/master/mediapipe/framework/formats/video_stream_header.h)

### Status

- [Status](https://github.com/google/mediapipe/blob/master/mediapipe/framework/deps/status.h)
- [Errors](https://github.com/google/mediapipe/blob/master/mediapipe/framework/deps/canonical_errors.h)

### Android

- [Packet](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/framework/Packet.java)
  - [PacketGetter](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/framework/PacketGetter.java)
    - cannot get `enum`(C) value as `int`(Java)
  - [AndroidPacketGetter](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/framework/AndroidPacketGetter.java)
  - [AndroidPacketCreator](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/framework/AndroidPacketCreator.java)
    - inherit [PacketCreator](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/framework/PacketCreator.java)

#### Texture and Audio

||Processor|Consumer|Producer|
|:-|:-|:-|:-|
|Texture|[TextureFrameProcessor](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/TextureFrameProcessor.java)|[TextureFrameConsumer](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/TextureFrameConsumer.java)|[TextureFrameProducer](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/TextureFrameProducer.java)|
||↑|↑|↑|
||[FrameProcessor](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/FrameProcessor.java)||[ExternalTextureConverter](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/ExternalTextureConverter.java)|
|Audio|[AudioDataProcessor](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/AudioDataProcessor.java)|[AudioDataConsumer](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/AudioDataConsumer.java)|[AudioDataProducer](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/AudioDataProducer.java)|
||↑|↑|↑|
||[FrameProcessor](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/FrameProcessor.java)||[MicrophoneHelper](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/MicrophoneHelper.java)|

- Texture
  - [CameraXPreviewHelper](https://github.com/google/mediapipe/blob/master/mediapipe/java/com/google/mediapipe/components/CameraXPreviewHelper.java) (use [CameraX](https://developer.android.com/training/camerax))
  - Timestamp **[us]** (get from [SurfaceTexture](https://developer.android.com/reference/android/graphics/SurfaceTexture#getTimestamp()) **[ns]**)
- Audio
  - use [AudioRecord](https://developer.android.com/reference/android/media/AudioRecord)

## Related Technology

### [Bazel](https://bazel.build/)

build tool.

- [GitHub](https://github.com/bazelbuild/bazel)
- [Docs](https://docs.bazel.build/)

#### [Starlark](https://github.com/bazelbuild/starlark)

### [Protocol Buffers](https://developers.google.com/protocol-buffers)

serializing structured data.

### [glog](https://github.com/google/glog)

Google logging module.

- [Docs](https://github.com/google/glog/blob/master/doc/glog.html)
- [LOG LINE PREFIX FORMAT](https://github.com/google/glog/blob/master/src/glog/logging.h.in#L279)

### [Googletest](https://github.com/google/googletest)

Google Testing and Mocking Framework.

### [Abseil](https://abseil.io/)

C++ common libraries.

- [GitHub](https://github.com/abseil/abseil-cpp)
