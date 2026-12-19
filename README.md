# Nirlan — MQGA QQ 防撤回定制构建

本仓库基于 [Hakuin123/MQGA](https://github.com/Hakuin123/MQGA)，尝试构建不需要 Root 的 LSPatch 版本。

## 目标配置
- QQ：9.1.52 ARM64（下载地址需由 GitHub Actions 实际验证）
- 仅启用 QAuxiliary
- 关闭 XAutoDaily、TSBattery、QQCleaner 和自定义模块
- LSPatch：JingMatrix/LSPatch
- 不要求 Root

## 获取安装包
提交配置后，GitHub Actions 会尝试自动构建；成功后在本仓库 Releases 页面提供 APK：
https://github.com/Indigo-Blue1/Nirlan/releases

## 重要提醒
- 这不是官方 QQ 或官方 QAuxiliary 安装包。
- 不保证 Android 17 / 澎湃 OS 4.0 兼容，必须以实际构建和设备测试为准。
- QAuxiliary 是功能集合；安装后只开启防撤回，其他功能保持关闭。
- 第三方 Hook/修改客户端可能触发 QQ 风控、功能限制或账号封禁，请自行评估。
- 若原 QQ 与修补版签名不同，安装时可能需要先备份聊天数据并卸载原版；不要在未备份前操作。
