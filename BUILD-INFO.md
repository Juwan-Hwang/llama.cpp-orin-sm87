# BUILD-INFO

Base: llama.cpp commit `e412c6f468b7`
Series: the 11 patches in `patches/`, applied with `git am`
Resulting tree hash after `git am`: `256feb8a8c164cf86aae61f8c217c75b67722c0a`

## Build

Cross-build for aarch64 / sm_87 on x86_64 Linux.

- CUDA 12.2.140 (nvcc), aarch64-linux-gnu-gcc 9.4.0, CMake 3.30.5, Ninja 1.10.0
- Configure flags:

```
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_SYSTEM_NAME=Linux -DCMAKE_SYSTEM_PROCESSOR=aarch64 \
  -DCMAKE_C_COMPILER=aarch64-linux-gnu-gcc -DCMAKE_CXX_COMPILER=aarch64-linux-gnu-g++ \
  -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc -DCMAKE_CUDA_HOST_COMPILER=aarch64-linux-gnu-g++ \
  -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=87-real \
  -DBUILD_SHARED_LIBS=OFF -DGGML_STATIC=ON -DGGML_NATIVE=OFF \
  -DGGML_CPU_ARM_ARCH=armv8.2-a+dotprod+fp16 \
  -DLLAMA_CURL=OFF -DLLAMA_OPENSSL=OFF -DLLAMA_BUILD_TESTS=OFF -DLLAMA_BUILD_EXAMPLES=OFF \
  -DLLAMA_USE_PREBUILT_UI=OFF -DLLAMA_BUILD_UI=OFF
cmake --build build --target llama-server
```

(plus the CUDA toolkit root and library paths of the cross environment)

## Build check

The series was applied with `git am` to a clean checkout of `e412c6f468b7`; the resulting tree hash is the one above.

## Patch checksums (sha256)

```
bea443c7a41dfc19c7c2fad40286c74ab0d7a2aa98198a32d89a5027f1d9beec  0001-ggml-cuda-add-GGML_CUDA_PROF-per-op-timer.patch
d3ef4ca4a8a7f407ffffbf6c47bca5fef9aab44065b8fc0372a930635421b7ee  0002-ggml-cuda-tiled-dim0-concat-with-transposed-src1.patch
18329541ec4f114ed9e2824dd08b8a37df22481902f3607734491a06ae1195bf  0003-ggml-cuda-fattn-vec-GQA-grouped-decode-and-sm_87-tun.patch
800787bf04e1b37e017b81c49feee8b7e534f58f47387e1d568d329dc0fd2b53  0004-ggml-cuda-q8_0-K-flash-attention-MMA-kernels-and-tem.patch
169dfb4492b7bfd2f127ccbe02feda1170d3ff36472caa11467731ab71a466f0  0005-ggml-cuda-sm_87-small-K-mat-vec-kernel-and-mmvq-tuni.patch
d9342290d51842bf548fe561abfcf5a2386d47d1a3623ae6efc2c25ba7c01efb  0006-ggml-cuda-q4mma-q6mma-integer-tensor-core-kernels-fo.patch
9eec36ee00a69060d2b1d8d8c053af183d10b89b59822be9ab7365f88a4eb479  0007-ggml-cuda-wire-up-q4mma-q6mma-and-sm_87-paths-GGML_C.patch
929bac69e6f414f9656f1fb4ebf1e85b67ed910014d7390030dd508772458f0f  0008-ggml-allocator-and-backend-changes-buffer-return-fix.patch
3833b9f998ef77f8b4359c68262101e133c9dc8ecc5a866d9ea26e4a0ca408ee  0009-server-mtmd-slot-scheduling-and-multimodal-subcontex.patch
3fd30dc312a39610a9b96f55871db15c20159b6a3d4bd755ec021aca3f348c27  0010-ggml-cuda-use-the-async-cp_async-q8_0-K-V-loader-fro.patch
5d31838e0851b3bb6c108d7b752344ebb1a7bb0a2a21a98787af4fd6753c991a  0011-ggml-alloc-fix-double-free-of-shared-buffers-in-rele.patch
```
