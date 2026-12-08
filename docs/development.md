# 本地开发

Python 使用 3.11 或更新版本和 [uv](https://docs.astral.sh/uv/)。Go 工具链最低版本见 `native/go.mod`。当前骨架的构建和检查可直接在 Windows 和 Linux 上运行。

在 `packages/vfspy/` 执行以下命令。

```console
uv sync --locked
uv run --no-sync ruff check src
uv run --no-sync ruff format --check src
uv build --no-sources
```

构建在 `packages/vfspy/dist/` 生成 Python sdist 和纯 Python wheel。CI 会把 wheel 安装到独立环境中验证 `import vfspy`。当前版本为 `0.1.0.dev0`，CI 构建产物供下载验证。

在 `native/` 执行以下命令。

```console
gofmt -l .
go test -mod=readonly ./...
go vet -mod=readonly ./...
go build -mod=readonly ./...
```

Go 包目前只有包说明。接入 rclone、gRPC 和 cgofuse 后再加入对应的模块依赖、协议生成和原生二进制打包。
