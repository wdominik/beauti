# Linux CUDA setup for Pascal

This port adds an optional Linux CUDA execution provider for NVIDIA Pascal GPUs such as the GeForce GTX 1070 (SM 6.1). CPU remains available as the fallback backend.

## Runtime selected for Pascal

The build is pinned to:

- CUDA 12.6 system libraries
- ONNX Runtime 1.18.0 CUDA 12 package
- cuDNN 8.9.7 inference libraries
- CUDA provider: `libonnxruntime_providers_cuda.so`

The Windows TensorRT RTX path is not used. The Linux path calls ONNX Runtime's `CUDAExecutionProvider` and selects device 0. Face detection and landmarks remain CPU sessions, while the retouch and skin models use CUDA when the provider loads successfully.

## Build

```sh
cmake -S . -B build/linux-cuda -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DBUILD_TESTING=OFF \
  -DBEAUTI_BUILD_PLUGIN=ON \
  -DBEAUTI_BUILD_OBS_TESTS=OFF \
  -DBEAUTI_ENABLE_TENSORRT=OFF \
  -DBEAUTI_ENABLE_CUDA=ON \
  -DBEAUTI_ORT_INCLUDE_DIR=/path/to/onnxruntime-1.18.0/include \
  -DBEAUTI_ORT_LIBRARY=/path/to/onnxruntime-1.18.0/lib/libonnxruntime.so.1.18.0 \
  -DBEAUTI_ORT_CUDA_PROVIDER=/path/to/onnxruntime-1.18.0/lib/libonnxruntime_providers_cuda.so \
  -DBEAUTI_ORT_SHARED_PROVIDER=/path/to/onnxruntime-1.18.0/lib/libonnxruntime_providers_shared.so \
  -DCMAKE_INSTALL_PREFIX="$PWD/dist/linux-cuda"
cmake --build build/linux-cuda -j"$(nproc)"
```

The CUDA provider, shared provider, ONNX Runtime core, and cuDNN inference libraries must be installed in a directory named `beauti-runtime` below `beauti.so`. This is intentional. OBS scans the top-level plugin directory and would otherwise try to load the provider as an OBS module.

## Installed layout

```text
/usr/lib64/obs-plugins/beauti.so
/usr/lib64/obs-plugins/beauti-runtime/libonnxruntime.so.1.18.0
/usr/lib64/obs-plugins/beauti-runtime/libonnxruntime_providers_cuda.so
/usr/lib64/obs-plugins/beauti-runtime/libonnxruntime_providers_shared.so
/usr/lib64/obs-plugins/beauti-runtime/libcudnn*.so.8
```

The plugin and provider use `$ORIGIN` RPATHs. No global `LD_LIBRARY_PATH` change is required for OBS.

## Verification

A successful provider smoke test should create a CUDA session and run the optimized retouch model:

```text
CUDA session and inference succeeded
```

A direct engine initialization can be checked with the installed worker:

```sh
/usr/lib64/obs-plugins/beauti-bench --backend cuda \
  --models /usr/share/obs/obs-plugins/beauti/models </dev/null
```

The command should exit with status 0 after creating the CUDA sessions. If the provider or one of its dependencies is unavailable, Beauti keeps the CPU choice and reports the CPU fallback status. The provider is advertised first only in a CUDA-enabled Linux build.

## Limitations

- The current implementation uses CUDA device 0.
- Detector and landmark sessions are intentionally CPU sessions.
- TensorRT RTX is not used and is not supported by the GTX 1070.
- CUDA 12.x is required for this Pascal target. Do not switch this build to the CUDA 13 ORT package.
