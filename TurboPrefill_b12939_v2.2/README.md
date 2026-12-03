# TurboPrefill_b12939_v2.2

Replacement set for llama.cpp b12939, commit 0df40737cdbfc607aab2f21a5b75eec6d36be656.

## Installation

Copy the seven files below over the exact b12939 source tree, preserving their paths:

- `ggml/include/ggml-backend.h`
- `ggml/src/ggml-backend.cpp`
- `src/llama-batch.cpp`
- `src/llama-batch.h`
- `src/llama-context.cpp`
- `src/llama-context.h`
- `tools/server/server-context.cpp`

No parallel model loading changes are included.

## Enable

To enable TurboPrefill, set the environment variable:

```bash
TURBOPREFILL=1 ./llama-server <your existing model and GPU arguments>
```

Use `TURBOPREFILL=0` for the normal scheduler path. 


