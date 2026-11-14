# Flatpak GPU capture dependencies

The release and local manifests must contain the same GPU runtime modules.
GStreamer's `hip` plugin is supplied by `org.freedesktop.Platform` 26.08, but
its presence alone does not make `hipupload`, `hipscale` and `hipconvert`
available. The plugin loads the vendor libraries at runtime.

On x86_64, the manifests bundle:

- NVIDIA CUDA 13.3: NVRTC 13.3.33 and CUDART 13.3.29. NVRTC compiles kernels;
  CUDART is also required by the NVIDIA backend of the HIP plugin. Keep the
  unversioned `libcudart.so` symlink: GStreamer loads that name explicitly.
  The NVIDIA driver remains supplied by Flatpak's matching GL extension.
- AMD ROCm 7.2.4: HIP, HIPRTC (including builtins), COMGR, HSA, the profiler
  registration library and ROCm core. These are extracted from AMD's pinned
  Ubuntu 24.04 packages; package installation scripts are not executed.
- libnuma 2.0.19, built from source for the Flatpak runtime.

The AMD libraries are installed together in `/app/lib`, preserving their
relative symlinks and `$ORIGIN` lookup paths. The runtime supplies the other
system dependencies. `--device=all` already permits GPU device access; it does
not supply userspace libraries from the host. These added modules are limited
to x86_64; no HIP runtime is added to the aarch64 package.

When updating CUDA, select NVRTC and CUDART from the same NVIDIA
[redistribution manifest](https://developer.download.nvidia.com/compute/cuda/redist/redistrib_13.3.0.json).
When updating ROCm, update all five package URLs and SHA256 hashes together
from AMD's [package index](https://repo.radeon.com/rocm/apt/7.2.4/dists/noble/main/binary-amd64/Packages.gz),
and update the extraction paths. Apply changes to both Firefly manifests.

The Flatpak command and desktop entry use the `firefly-luciferin` wrapper.
It selects a GStreamer registry named for the bundled ROCm/CUDA versions before
executing the original jpackage launcher with all arguments preserved. This
avoids reusing a registry that recorded zero HIP elements before the libraries
were available. Update the registry filename in both manifests when changing
the GPU runtimes. An explicit `GST_REGISTRY` override is respected.

## Verification after rebuilding

Run this on a machine with a supported GPU and driver. A temporary GStreamer
registry ensures a previous scan with missing libraries is not reused.

```sh
flatpak run --command=sh org.dpsoftware.FireflyLuciferin -c '
  set -eu
  registry=$(mktemp)
  trap '\''rm -f "$registry"'\'' EXIT
  export GST_REGISTRY="$registry" GST_DEBUG_NO_COLOR=1 GST_DEBUG=hip*:4
  gst-inspect-1.0 hip
  gst-launch-1.0 -v videotestsrc num-buffers=30 \
    ! video/x-raw,format=BGRx,width=1920,height=1080,framerate=60/1 \
    ! hipupload ! hipscale ! hipconvert \
    ! "video/x-raw(memory:HIPMemory),format=BGR,width=320,height=180" \
    ! hipdownload ! video/x-raw,format=BGR ! fakesink sync=false
'
```

The plugin should register its six elements and the pipeline should reach EOS.
This exercises GPU upload, scaling, conversion, runtime kernel compilation and
download without opening a screen-sharing portal. Validate actual screen
capture separately in Firefly Luciferin. AMD GPU execution needs an AMD test
machine; successful library loading or offline HIPRTC compilation alone does
not verify it.
