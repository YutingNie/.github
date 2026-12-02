# K1/K3 board software and kernels

For installation, start with the Bianbu guide. To build a system image or change a driver, identify the board and BSP release, then use the matching manifest to locate the Buildroot and kernel sources.

## Start here

- [K1/K3 chip documentation index](https://github.com/spacemit-com/docs-chip/blob/main/zh/index.md)
- [BSP / Buildroot documentation](https://github.com/spacemit-com/docs-buildroot/blob/main/zh/index.md)
- [BSP source manifests](https://github.com/spacemit-com/manifests)
- [Bianbu documentation](https://github.com/spacemit-com/docs-bianbu/blob/main/zh/index.md)

Choose the chip, board and BSP version, then use the matching manifest to select components.

## Repositories

| Find | Project | Purpose |
| --- | --- | --- |
| Matching source versions | [spacemit-com/manifests](https://github.com/spacemit-com/manifests) | Component manifests by product BSP version |
| K3 Linux kernel | [spacemit-com/linux-6.18](https://github.com/spacemit-com/linux-6.18) | K3 product kernel source and branches |
| Buildroot source | [spacemit-com/buildroot](https://github.com/spacemit-com/buildroot) | Select the matching branch from the BSP guide |
| Buildroot board extensions | [spacemit-com/buildroot-ext](https://github.com/spacemit-com/buildroot-ext) | Board configuration and extensions |
| Bianbu documentation | [spacemit-com/docs-bianbu](https://github.com/spacemit-com/docs-bianbu) | Installation, usage and development guides |
| OpenHarmony documentation | [spacemit-com/docs-openharmony](https://github.com/spacemit-com/docs-openharmony) | Guides by chip and system version |

Recommended versions and supported boards for kernels, firmware and images must be checked against release documentation.

[Back to homepage](../README.md) · [Upstream projects and source](upstream-source.md)
