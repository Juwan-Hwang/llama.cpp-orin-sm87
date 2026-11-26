# llama.cpp patches for Jetson Orin (sm_87)

A series of 11 CUDA and server patches for llama.cpp, written for and run on an NVIDIA Jetson Orin board (sm_87, unified memory, about 29 GB RAM). The tests in [JuwanH/Ornith-1.5-35B-A3B-abliterated-MTP-Vision-GGUF](https://huggingface.co/JuwanH/Ornith-1.5-35B-A3B-abliterated-MTP-Vision-GGUF) were run on the same board.

- Format: `git am` patch files (this repo holds the patches only, not a copy of llama.cpp)
- Base: llama.cpp commit `e412c6f468b7`
- Contents: 11 patches in `patches/`, listed below
- Notes on the kernels and cross-build flags: [ORIN-SM87.md](ORIN-SM87.md)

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

## Build

Cross-build for aarch64 / sm_87 (flags used):

```bash
git clone https://github.com/ggml-org/llama.cpp && cd llama.cpp
git checkout e412c6f468b7
git am /path/to/this/repo/patches/*.patch
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87-real \
  -DBUILD_SHARED_LIBS=OFF -DGGML_STATIC=ON -DGGML_NATIVE=OFF \
  -DGGML_CPU_ARM_ARCH=armv8.2-a+dotprod+fp16 \
  -DLLAMA_CURL=OFF -DLLAMA_OPENSSL=OFF -DLLAMA_BUILD_EXAMPLES=OFF
cmake --build build --target llama-server
```

## Switches

| Variable | Default | Effect |
|---|---|---|
| `GGML_CUDA_Q4MMA` | 1 | `0` switches the Q4_K kernel off |
| `GGML_CUDA_Q6MMA` | 1 | `0` switches the Q6_K kernel off |

## License

Same license as llama.cpp (MIT).
