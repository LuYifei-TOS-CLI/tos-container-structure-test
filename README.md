# container-structure-test for TerraMaster TOS

运行 container-structure-test，检查 NAS 容器镜像中预期的文件、内容和配置。上游开发者为 GoogleContainerTools，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 `SHA256SUMS`，核对摘要后在应用中心手动安装。 [TOS 包发布](https://github.com/LuYifei-TOS-CLI/tos-container-structure-test/releases)

```sh
container-structure-test test --driver tar --image ./image.tar --config ./rules.yml
```

示例离线检查归档中的文件，规则文件需列出预期路径或内容。

## 来源

安装包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [官方 Release](https://github.com/GoogleContainerTools/container-structure-test/releases/tag/v1.22.1) · [对应版本源码](https://github.com/GoogleContainerTools/container-structure-test/tree/v1.22.1)
