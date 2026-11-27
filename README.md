# watchexec for TerraMaster TOS

在终端使用 watchexec 在文件变更时重新执行命令。上游开发者为 The Watchexec developers，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-watchexec/releases)

进入已有的文档项目，监听 `docs` 目录。每次文件改变后重新统计指定文件的行数，可用 Ctrl+C 停止。

```sh
watchexec --watch ./docs --shell=none -- wc -l ./docs/README.md
```

## 隐私与来源

文件监听在 TNAS 本地执行。触发后的命令以当前用户权限运行，其文件读写或联网行为取决于你传入的命令。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://watchexec.github.io) · [对应版本源码](https://github.com/watchexec/watchexec/tree/v2.8.0) · [上游源码](https://github.com/watchexec/watchexec)
