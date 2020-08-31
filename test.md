```sh
$ bazel test -c opt //mediapipe/calculators/core:add_header_calculator_test
```

```txt
exec ${PAGER:-/usr/bin/less} "$0" || exit 1
Executing tests from //mediapipe/calculators/core:add_header_calculator_test
-----------------------------------------------------------------------------
[libprotobuf FATAL external/com_google_protobuf/src/google/protobuf/stubs/common.cc:87] This program was compiled against version 2.6.1 of the Protocol Buffer runtime library, which is not compatible with the installed version (3.11.4).  Contact the program author for an update.  If you compiled the program yourself, make sure that your headers are from the same version of Protocol Buffers as your link-time library.  (Version verification failed in "/build/mir-O8_xaj/mir-0.26.3+16.04.20170605/obj-x86_64-linux-gnu/src/protobuf/mir_protobuf.pb.cc".)
terminate called after throwing an instance of 'google::protobuf::FatalException'
  what():  This program was compiled against version 2.6.1 of the Protocol Buffer runtime library, which is not compatible with the installed version (3.11.4).  Contact the program author for an update.  If you compiled the program yourself, make sure that your headers are from the same version of Protocol Buffers as your link-time library.  (Version verification failed in "/build/mir-O8_xaj/mir-0.26.3+16.04.20170605/obj-x86_64-linux-gnu/src/protobuf/mir_protobuf.pb.cc".)
external/bazel_tools/tools/test/test-setup.sh: line 310:    14 Aborted                 (core dumped) "${TEST_PATH}" "$@" 2>&1
```

`bazel-mediapipe/external/com_google_protobuf/src/google/protobuf/stubs/common.cc:87`
- `headerVersion` is `2.6.1`
- `kMinHeaderVersionForLibrary` is `3.11.0`
- `GOOGLE_PROTOBUF_VERSION` is `3.11.4`
- `3.11.4` is `/build/mir-O8_xaj/mir-0.26.3+16.04.20170605/obj-x86_64-linux-gnu/src/protobuf/mir_protobuf.pb.cc`

bazel-mediapipe/external/com_google_protobuf/src/google/protobuf/stubs/common.h:84:
```c
#define GOOGLE_PROTOBUF_VERSION 3011004
```

bazel-mediapipe/external/com_google_protobuf/src/google/protobuf/stubs/common.h:92
```c
static const int kMinHeaderVersionForLibrary = 3011000;
```

```sh
$ cd bazel-out/host/bin/external/com_google_protobuf
$ ./protoc --version
libprotoc 3.11.4
```

```sh
$ protoc --version
libprotoc 2.6.1
$ which protoc
/usr/bin/protoc
```

`/usr/include/google/protobuf`

`/usr/lib/x86_64-linux-gnu/libmirprotobuf.so.3`

```sh
	libEGL.so.1 => /usr/lib/x86_64-linux-gnu/mesa-egl/libEGL.so.1 (0x00007f5c95137000)
	libmirclient.so.9 => /usr/lib/x86_64-linux-gnu/libmirclient.so.9 (0x00007f5c92bd0000)
	libmirprotobuf.so.3 => /usr/lib/x86_64-linux-gnu/libmirprotobuf.so.3 (0x00007f5c9167b000)

	/usr/lib/x86_64-linux-gnu/mesa-egl/libEGL.so.1:
		libmirclient.so.9 (MIR_CLIENT_9) => /usr/lib/x86_64-linux-gnu/libmirclient.so.9
		libmirclient.so.9 (MIR_CLIENT_0.26) => /usr/lib/x86_64-linux-gnu/libmirclient.so.9
		libmirclient.so.9 (MIR_CLIENT_0.26.1) => /usr/lib/x86_64-linux-gnu/libmirclient.so.9
		libmirclient.so.9 (MIR_CLIENT_DETAIL_private_buffer_semantics) => /usr/lib/x86_64-linux-gnu/libmirclient.so.9
	/usr/lib/x86_64-linux-gnu/libmirclient.so.9:
		libmirprotobuf.so.3 (MIR_PROTOBUF_0.22) => /usr/lib/x86_64-linux-gnu/libmirprotobuf.so.3
		libmirprotobuf.so.3 (MIR_PROTOBUF_0.26) => /usr/lib/x86_64-linux-gnu/libmirprotobuf.so.3
		libmirprotobuf.so.3 (MIR_PROTOBUF_3) => /usr/lib/x86_64-linux-gnu/libmirprotobuf.so.3
	/usr/lib/x86_64-linux-gnu/libmirprotobuf.so.3:
```

```sh
$ apt show libegl1-mesa-dev
Depends: libegl1-mesa (= 18.0.5-0ubuntu0~16.04.1), libwayland-egl1-mesa (= 18.0.5-0ubuntu0~16.04.1), libdrm-dev (>= 2.4.74), x11proto-dri2-dev (>= 2.6), x11proto-gl-dev (>= 1.4.14), libx11-dev, libxext-dev, libxxf86vm-dev, libxdamage-dev, libxfixes-dev, libxcb-glx0-dev, libxcb-dri2-0-dev, libxcb-dri3-dev, libxcb-present-dev, libxcb-sync-dev, libxshmfence-dev, libx11-xcb-dev, libwayland-dev (>= 1.11.0), libmirclient-dev (>= 0.26.2)
Homepage: https://mesa3d.org/
```