# K1/K3 board software and kernels

When installing an operating system, start with the Bianbu documentation. Before building a system or modifying a driver, confirm the board and BSP version, then use the matching manifest to find Buildroot and kernel sources.

## Start here

- [K1/K3 chip documentation](https://github.com/spacemit-com/docs-chip/blob/main/en/index.md)
- [BSP and Buildroot documentation](https://github.com/spacemit-com/docs-buildroot/blob/main/en/index.md)
- [BSP source manifests](https://github.com/spacemit-com/manifests)
- [Bianbu system documentation](https://github.com/spacemit-com/docs-bianbu/blob/main/en/index.md)

First identify the target chip, board and BSP release. Then use the corresponding manifest to select component revisions.

## Go directly to a repository

| What are you looking for? | Repository | Description |
| --- | --- | --- |
| Matching source revisions | [spacemit-com/manifests](https://github.com/spacemit-com/manifests) | Find component manifests by BSP release |
| K3 Linux kernel | [spacemit-com/linux-6.18](https://github.com/spacemit-com/linux-6.18) | K3 product kernel source and branches |
| Buildroot source | [spacemit-com/buildroot](https://github.com/spacemit-com/buildroot) | Select the matching branch from the BSP guide |
| Buildroot board extensions | [spacemit-com/buildroot-ext](https://github.com/spacemit-com/buildroot-ext) | Board configuration and extensions for Buildroot |
| Bianbu system documentation | [spacemit-com/docs-bianbu](https://github.com/spacemit-com/docs-bianbu) | Installation, usage and development guides |
| OpenHarmony system documentation | [spacemit-com/docs-openharmony](https://github.com/spacemit-com/docs-openharmony) | Guides organized by chip and system release |

Use the release documentation to confirm recommended versions and supported boards for Linux, firmware and images.

[Back to the English homepage](../README.md) · [K1/K3 upstream support](upstream-source.md)
