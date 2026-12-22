# K1/K3 开发板系统与内核

安装系统时先查看 Bianbu 文档。构建系统或修改驱动时，先确认板型和 BSP 版本，再从配套清单中查找 Buildroot 和内核源码。

## 从这里开始

- [K1/K3 芯片资料目录](https://github.com/spacemit-com/docs-chip/blob/main/zh/index.md)
- [BSP / Buildroot 文档](https://github.com/spacemit-com/docs-buildroot/blob/main/zh/index.md)
- [BSP 配套源码清单](https://github.com/spacemit-com/manifests)
- [Bianbu 系统文档](https://github.com/spacemit-com/docs-bianbu/blob/main/zh/index.md)

先确定目标芯片、板型及 BSP 版本，然后用对应的 manifest 选择组件版本。

## 直达项目仓库

| 你要找什么 | 项目入口 | 说明 |
| --- | --- | --- |
| 配套源码版本 | [spacemit-com/manifests](https://github.com/spacemit-com/manifests) | 按产品 BSP 版本查找组件清单 |
| K3 Linux 内核 | [spacemit-com/linux-6.18](https://github.com/spacemit-com/linux-6.18) | 查看 K3 产品内核源码及对应分支 |
| Buildroot 构建源码 | [spacemit-com/buildroot](https://github.com/spacemit-com/buildroot) | 按 BSP 文档选择配套分支 |
| Buildroot 板级扩展 | [spacemit-com/buildroot-ext](https://github.com/spacemit-com/buildroot-ext) | 与 Buildroot 配套的板级配置和扩展 |
| Bianbu 系统资料 | [spacemit-com/docs-bianbu](https://github.com/spacemit-com/docs-bianbu) | 安装、使用与开发文档 |
| OpenHarmony 系统资料 | [spacemit-com/docs-openharmony](https://github.com/spacemit-com/docs-openharmony) | 按芯片和系统版本查阅指南 |

Linux、固件和镜像的推荐版本及适用板型，请以发布资料中的说明为准。

[返回中文首页](../../README_zh.md) · [上游项目与源码](upstream-source.md)

