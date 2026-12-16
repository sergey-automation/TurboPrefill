# TurboPrefill_b13361_v2.2m

For llama.cpp b13361 (`96ffc6887ffc1661383339799b5ec9133230cc09`).

TurboPrefill v2.2 with optional parallel CUDA weight loading. Copy these files over the b13361 source tree, preserving paths:

- `ggml/include/ggml-backend.h`
- `ggml/src/ggml-backend.cpp`
- `src/llama-batch.cpp`
- `src/llama-batch.h`
- `src/llama-context.cpp`
- `src/llama-context.h`
- `tools/server/server-context.cpp`
- `common/arg.cpp`
- `common/common.cpp`
- `common/common.h`
- `include/llama.h`
- `src/llama-model.cpp`
- `src/llama-model-loader.cpp`
- `src/llama-model-loader.h`

## Parallel weight loading

`--parallel-load` requires `--split-mode layer` and file-backed mmap loading. Each eligible CUDA context uploads in a separate worker while the remaining buffers are prepared. Loading finishes before inference starts. The default is off; `LLAMA_ARG_PARALLEL_LOAD=1` also enables it.

Without TurboPrefill:

```bash
./llama-server -m model.gguf --split-mode layer --tensor-split 1,1,1 --load-mode mmap --parallel-load
```

With TurboPrefill:

```bash
TURBOPREFILL=1 ./llama-server -m model.gguf --split-mode layer --tensor-split 1,1,1 --load-mode mmap --parallel-load
```

When upload workers start, the log contains:

```text
TurboPrefill_b13361_v2.2m: parallel GPU weight loading active: N layer-split worker(s)
```

```
cd ~/workspace/versions/TurboPrefill_llama.cpp_b13361_v2.2m

MODEL_DIR="/mnt/pm981/models/Huihui-Qwen4-35B-A3B/unsloth"
TEST_DIR="$HOME/workspace/KV_save_tests/$(basename "$PWD")"

mkdir -p "$TEST_DIR"

env -u LD_PRELOAD TURBOPREFILL=1 \
CUDA_VISIBLE_DEVICES=0,1,2,3,4,5 \
LD_LIBRARY_PATH="$PWD/build/bin" \
"$PWD/build/bin/llama-server" \
-m "$MODEL_DIR/Q8_0/Qwen4-35B-A3B-Q8_0-00001-of-00002.gguf" \
--ple "$MODEL_DIR/BF16/Qwen4-35B-A3B-BF16-00003-of-00003.gguf" \
--mmproj "$MODEL_DIR/mmproj-BF16.gguf" \
--lazy-mode on \
--load-mode mmap \
--parallel-load \
--spec-type draft-mtp \
--spec-draft-n-max 3 \
--host 0.0.0.0 --port 8083 \
-lv 4 \
-ngl 999 \
-c 240000 \
-b 4096 \
-ub 32 \
-np 1 \
-ctk f16 \
-ctv f16 \
-sm layer \
-ts 1/1/1/1/1/1 \
--no-warmup \
--metrics \
--slot-save-path "$TEST_DIR/" \
2>&1 | tee "server-CTX240K-TP1-parallel-$(date +%Y%m%d-%H%M%S).log"
```
