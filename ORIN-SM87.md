# Orin (sm_87) patch series for llama.cpp

11 patches on top of upstream llama.cpp commit `e412c6f468b7`, in `patches/`, applied with `git am`. Run on Jetson Orin (sm_87), CUDA backend.

## What is in the series

| Patch | Change |
|---|---|
| 1 | ggml-cuda: `GGML_CUDA_PROF` per-op timer |
| 2 | ggml-cuda: tiled dim0 concat with transposed src1 |
| 3 | ggml-cuda: fattn-vec GQA-grouped decode, tuned for sm_87 |
| 4 | ggml-cuda: q8_0 K flash-attention MMA kernels and template instances |
| 5 | ggml-cuda: sm_87 small-K mat-vec kernel and mmvq tuning |
| 6 | ggml-cuda: q4mma/q6mma integer tensor-core kernels for Q4_K and Q6_K |
| 7 | ggml-cuda: wire up q4mma/q6mma and sm_87 paths; `GGML_CUDA_Q4MMA` / `GGML_CUDA_Q6MMA` (on by default, `0` switches off, needs compute capability 8.0 or higher) |
| 8 | ggml: allocator and backend changes, including a buffer return fix |
| 9 | server, mtmd: slot scheduling and multimodal subcontext changes |
| 10 | ggml-cuda: flash attention uses the cp_async q8_0 K/V loader from llama.cpp PR #31802, replacing the loader from patch 4 (sm_87: nwarps=2, rpb=1) |
| 11 | ggml: fix double free of shared buffers in `release_buffers` (adds `tests/test-alloc.cpp`) |

The final tree uses one attention path: the PR #31802 loader from patch 10.

## Usage

The q4mma and q6mma kernels are controlled at run time by the environment variables `GGML_CUDA_Q4MMA` and `GGML_CUDA_Q6MMA`. Both are enabled by default; set the variable to `0` to disable.

The kernels use the PTX instruction `mma.sync` (m16n8k32 / m16n8k16, u8.s8) and require an NVIDIA GPU with compute capability 8.0 or higher. Tuning is specific to compute capability 8.7. Tested hardware: Jetson Orin (sm_87).

## Build

Cross-build for aarch64 / sm_87 (flags used):

```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87-real \
  -DBUILD_SHARED_LIBS=OFF -DGGML_STATIC=ON -DGGML_NATIVE=OFF \
  -DGGML_CPU_ARM_ARCH=armv8.2-a+dotprod+fp16 \
  -DLLAMA_CURL=OFF -DLLAMA_OPENSSL=OFF -DLLAMA_BUILD_EXAMPLES=OFF
cmake --build build --target llama-server
```
