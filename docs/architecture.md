# 架构设计

Python 提供所有动态文件和目录的内容、元数据与目录项，是文件系统数据的唯一真源。来自操作系统的变更经后端交给 Python。Go 侧可以保留挂载状态、打开句柄和 rclone 运行所需的缓存。缓存刷新和写入确认语义随协议设计确定。

```text
操作系统 → cgofuse → anyvfs 挂载适配层 → rclone vfs → anyvfs fs 后端 → gRPC → Python
```

## 文件系统后端与挂载

`native/internal/backend` 将实现 `fs.Fs` 及所需的对象接口，把目录枚举、元数据和文件操作转发给 Python。bridge 通过 rclone 的后端注册机制构造后端实例，并评估 `fs/cache` 的实例复用机制。`vfs.New` 接收 `fs.Fs` 并提供 VFS 操作。[rclone fs](https://pkg.go.dev/github.com/rclone/rclone/fs) · [rclone fs/cache](https://pkg.go.dev/github.com/rclone/rclone/fs/cache) · [rclone vfs](https://pkg.go.dev/github.com/rclone/rclone/vfs)

`native/internal/mount` 维护 `vfs` 到 `cgofuse` 的适配，涉及 FUSE 回调、挂载和卸载。rclone 的 `cmd/cmount` 提供上游参考。[rclone cmd/cmount](https://github.com/rclone/rclone/tree/master/cmd/cmount)

## 同一 bridge 进程内的多挂载

同一 Python 进程内的 VFS 实例共享一个 Go bridge 子进程。Python 的 `vfspy.process` 管理共享子进程的生命周期，`vfspy.server` 为各挂载提供 gRPC 数据服务。Go 的 `native/internal/bridge` 管理挂载标识、系统挂载路径及其对应的后端、VFS 和挂载句柄。rclone 管理后端实例，bridge 管理操作系统挂载的生命周期。

每个挂载请求有独立的标识。选取 rclone 的后端标识和根路径时要确保不同 Python 数据源能各自寻址。卸载一个挂载点时只释放其关联资源，其余挂载继续使用同一个 bridge。bridge 退出和 Python 连接中断时的清理规则随生命周期实现定义。

## 协议边界

控制请求由 Python 发给 Go，负责创建和释放挂载。数据请求由 Go 后端发给 Python，负责读取目录和元数据、传输文件内容及提交变更。协议定义集中在 `proto/`。具体 RPC 方法、流式传输、错误映射和一致性语义留待实现阶段确定。
