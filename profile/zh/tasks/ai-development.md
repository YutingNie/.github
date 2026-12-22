# AI 模型示例与推理工具

## 运行模型与集成应用

第一次在进迭时空平台上运行模型，可以先从视觉或大语言模型示例开始。将模型接入自己的应用时，可参考 [AI SDK 开发指南](https://github.com/spacemit-com/docs-ai/blob/main/zh/application_tools/ai-sdk.md)。

| 你想做什么 | 项目仓库 |
| --- | --- |
| 在开发板上试跑目标检测、图像分割等视觉示例 | [model-zoo-vision](https://github.com/spacemit-com/model-zoo-vision) |
| 在 C++ 应用中调用大语言模型，实现对话或流式输出 | [model-zoo-llm](https://github.com/spacemit-com/model-zoo-llm) |
| 通过 HTTP 或 WebSocket 调用模型服务 | [ai-gateway](https://github.com/spacemit-com/ai-gateway) |
| 下载进迭时空适配的 ONNX Runtime 软件包，查看版本说明 | [onnxruntime](https://github.com/spacemit-com/onnxruntime) · [版本下载](https://github.com/spacemit-com/onnxruntime/releases) |
| 查找 AI SDK 中的组件及其源码仓库 | [ai-sdk](https://github.com/spacemit-com/ai-sdk) |

## 适配推理引擎与优化算子

| 你想做什么 | 项目仓库 |
| --- | --- |
| 在 ONNX Runtime 中使用 SpacemiT-EP 加速推理，查看哪些节点由插件执行 | [spacemit-ep](https://github.com/spacemit-com/spacemit-ep) |
| 通过 SpineKernel 的 C++ 接口测试和优化矩阵乘法等算子在 RISC-V 上的性能 | [spine-kernel](https://github.com/spacemit-com/spine-kernel) |
| 查看 llama.cpp 在 RISC-V CPU 上的推理实现，定位进迭 IME 加速代码 | [llama.cpp](https://github.com/spacemit-com/llama.cpp) |
| 为 RISC-V CPU 编写 Triton 算子，分析和优化算子性能 | [spine-triton](https://github.com/spacemit-com/spine-triton) |

