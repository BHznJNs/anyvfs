# anyvfs

anyvfs 是面向 Python 动态文件和目录的可挂载虚拟文件系统项目。Python 分发包名和导入名均为 `vfspy`。当前仓库提供可构建的项目骨架，挂载功能尚未实现。

```text
packages/vfspy/           Python 源码、依赖锁和打包配置
native/internal/bridge/   Go bridge 的多挂载生命周期
native/internal/backend/ 实现 rclone fs 接口的 Python gRPC 后端
native/internal/mount/    项目维护的 rclone vfs 到 cgofuse 适配层
proto/                    Python 与 Go 共用的 gRPC 协议目录
docs/                     架构和开发说明
.github/                  GitHub Actions CI 和 Dependabot 配置
```

- [架构设计](docs/architecture.md)
- [本地开发](docs/development.md)
