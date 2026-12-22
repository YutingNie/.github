# AI model examples and inference tools

## Run models and integrate applications

If you are running a model on a SpacemiT platform for the first time, start with a vision or large language model example. To integrate a model into your application, follow the [AI SDK development guide](https://github.com/spacemit-com/docs-ai/blob/main/en/application_tools/ai-sdk.md).

| What do you want to do? | Repository |
| --- | --- |
| Try vision examples such as object detection and image segmentation on a board | [model-zoo-vision](https://github.com/spacemit-com/model-zoo-vision) |
| Call a large language model from a C++ application for chat or streaming output | [model-zoo-llm](https://github.com/spacemit-com/model-zoo-llm) |
| Call model services over HTTP or WebSocket | [ai-gateway](https://github.com/spacemit-com/ai-gateway) |
| Download ONNX Runtime packages for SpacemiT platforms and read the release notes | [onnxruntime](https://github.com/spacemit-com/onnxruntime) · [Releases](https://github.com/spacemit-com/onnxruntime/releases) |
| Find the components and source repositories included in the AI SDK | [ai-sdk](https://github.com/spacemit-com/ai-sdk) |

## Adapt inference engines and optimize kernels

| What do you want to do? | Repository |
| --- | --- |
| Accelerate inference in ONNX Runtime with SpacemiT-EP and check which nodes it executes | [spacemit-ep](https://github.com/spacemit-com/spacemit-ep) |
| Use the SpineKernel C++ API to benchmark and optimize kernels such as matrix multiplication on RISC-V | [spine-kernel](https://github.com/spacemit-com/spine-kernel) |
| Inspect llama.cpp inference on RISC-V CPUs and locate SpacemiT IME acceleration code | [llama.cpp](https://github.com/spacemit-com/llama.cpp) |
| Develop Triton kernels for RISC-V CPUs and analyze or optimize kernel performance | [spine-triton](https://github.com/spacemit-com/spine-triton) |

[Install an AI Agent application](ai-applications.md) · [Back to the homepage](../README.md)
