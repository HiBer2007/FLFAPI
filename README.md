# FLF API

FLF API 是 HMCL 的稳定扩展层，独立于 FLFHMCL 发布。

版本号保持：

```text
FLFAPI主.FLFAPI次.FLFHMCL大.HMCL次级
```

## 文档

- [中文文档](docs/zh/index.mdx)
- [English documentation](docs/en/index.mdx)

文档按读者分为：

- 用户：安装、可见功能、版本与排障
- 整合包作者：模块选择、依赖、打包与测试
- 开发者：事件、注册表、任务、游戏模型、UI/账户/下载/启动/整合包接口

## 说明

本仓库当前承载 FLF API 的独立文档。API 源码模块位于 FLFHMCL 工作区的 `mods/flf-api*`，后续按独立仓库计划迁移；文档与发布口径已经独立，版本策略不变。

本仓库不包含 NSum Bridge、SSO 等业务模组文档。
