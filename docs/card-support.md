# Card Support

This document lists GPU support requirement for the host system, which is system guesthouse runs on. This applies to both Windows hosts and Linux hosts unless stated otherwise.

> [!NOTE]
> If your within this supported range of cards but guesthouse fails, please open a [bug report](https://github.com/ruxnlabs/guesthouse/issues/new/choose).

## Nvidia

The most stable at the current moment. The target driver version for a windows guest is 617.42. Target driver for linux guests is `nvidia-open`.

All cards and iGPUs starting from the GTX 1650 (`turing`) should work without issue, obviously including all 2000, 3000, 4000, and 5000 series cards, along side workstation cards like the RTX A1000 and A5500. Older cards are unlikely to work as they are discontinued by NVIDIA (except security updates) and not supported by `nvidia-open`.

| API/Feature | Results |
|---|---|
| Desktop | Works |
| HDR | Works |
| Direct3D 11 | Works |
| Direct3D 12 | Works |
| Vulkan | Works |
| OpenGL | Works |
| Hardware Video Decoding | Unknown |

| Testing Card | Results |
|---|---|
| RTX 5090 | Works |
| RTX 5080 | Works |
| RTX 5060 Ti | Works |
| RTX 4090 | Works |
| RTX 4080 | Works |
| RTX 3090 | Works |
| RTX 3050 | Works |
| RTX 2080 | Works |
| GTX 1660 SUPER | Works |
| RTX A1000 | Works |
| RTX A5500 | Works |

## AMD

AMD is generally functional, though still expermental. The target driver version for a windows guest is 26.10.2 (32.0.21045.20006). Target driver for linux guests is `amdgpu`.

All cards from RDNA1 to RDNA4 should work without issue, which includes the RX 5000-9000 series and integrated graphics (Phoenix, Strix, etc). Earlier cards and iGPUs starting from Polaris are not currently supported or handled by guesthouse.

| API/Feature | Results |
|---|---|
| Desktop | Works |
| HDR | Works |
| Direct3D 11 | Works |
| Direct3D 12 | Works |
| Vulkan | Works |
| OpenGL | Works |
| Hardware Video Decoding | Fails, CPU fallback. See [Hardware Decoding AMD](#hardware-decoding-amd) |

| Testing Card | Results |
|---|---|
| RX 9070 XT, RDNA4 | Works |
| RX 7900 XTX, RDNA3 | Works |
| RX 7800 XT, RDNA3 | Works |
| RX 6900 XT, RDNA2 | Works |
| RX 6700 XT, RDNA2 | Works |
| RX 6700, RDNA2 | Works |
| RX 6600 XT, RDNA2 | Works |
| Radeon Graphics (Ryzen 9 9950X3D), RDNA2 | Works |
| RX 5700 XT, RDNA1 | Works |

### Hardware Decoding AMD

Experimental, it can be enabled by passing `GUESTHOUSE_AMD_VIDEO=1` in the environment. This is for Phoenix and Strix iGPUs **only** right now.

When enabled, the AMD driver will list hardware decoders (`hevc_amf`, `h264_amf`, and `av1_amf`). Please keep in mind that that video encoding might cause the video ring to reset on `amdgpu`, taking down everything on the ring. Current builds are more stable, but please keep this in mind.

| Testing Card | Results | Driver |
|---|---|---|
| Radeon 780M, RDNA4 | Works, 1080p 2ms | 32.0.32015.12012 |

#### Additional environment variables

`GUESTHOUSE_AMD_VIDEO_CLOSE=1` | Causes the daemon to close a encode session when the guest driver says it's finished. Recommended with `GUESTHOUSE_AMD_VIDEO=1`

`GUESTHOUSE_AMD_VIDEO_REST=1500` | Holds a encode session first call until the video engine has been idle x milliseconds. This makes RustDesk's codec probe run out of time and misses encoders.

`GUESTHOUSE_UNMAP_AT_UNLOCK=1` | Restores old behavior that causes buffers on the CPU view to not be locked, which will cause crashes with H.264.

`GUESTHOUSE_AMD_GL_COPY=1` | Makes copying OpenGL frames by not calling DXGI via the AMD driver, can fix broken applications.

## Intel

> [!CAUTION]
> Very experimental, prone to causing hangs and GPU driver resets. Testers are needed

As mentioned, unfinished and experimental, and has only has run on one card at the moment. The target driver version for a windows guest is 32.0.101.9175. Linux guests have not been setup yet.

All cards and iGPUs starting from Lunar Lake fall into the supported range, Windows host is not supported at the moment.

| API/Feature | Results |
|---|---|
| Desktop | Works |
| HDR | Unknown |
| Direct3D 11 | Works |
| Direct3D 12 | Works |
| Vulkan | Works |
| OpenGL | Works |
| Hardware Video Decoding | Unknown |

| Testing Card | Results |
|---|---|
| Arc B580 | Buggy, random host freezing |
