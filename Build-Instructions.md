```
> make
```

GN_EXTRA_ARGS
-------------

This environment variable enable to pass extra GN arguments to configure the build, such as :

```
enable_ac3_eac3_audio_demuxing
enable_hevc_demuxing
enable_mdns
enable_mse_mpeg2ts_stream_parser
enable_webrtc
enable_widevine
ffmpeg_branding
media_use_ffmpeg
media_use_libvpx
proprietary_codecs
use_alsa
is_debug
target_cpu
arm_version
arm_tune
arm_use_neon
target_sysroot
Please refer to chromium GN files for each argument usage.
```

Cross compiliation
------------------

By default, build is configured for x64. For other targets, set environment variables accordingly.

* CC, CXX, AR, LD for the toolchain
* GN_EXTRA_ARGS for chromium build configuration
* This is an example for an arm target :

```
> export CC=arm-linux-gnu-gcc
> export CXX=arm-linux-gnu-g++
> export AR=arm-linux-gnu-ar
> export LD=arm-linux-gnu-ld
> export GN_EXTRA_ARGS="              \
    target_cpu="arm"                  \
    arm_version="7"                   \
    arm_tune="cortex-a7"              \
    arm_use_neon=true                 \
    target_sysroot="/opt/arm-sysroot" \
  "
> make
```

Examples
--------

```
> make examples
```