# v0.3.5-baiwang.1 · 百旺 QDC507 语音识别修复

基于上游 CellDock 0.3.5。部分大疆一代 4G 模块使用百旺 QDC507，USB 厂商名为 `BAIWANG`，产品名为 `EG25G_QDC507` 或 `EG25G-QDC507`。旧版会显示“设备类型：未识别”，导致拨号时无法选择语音后端。本版识别这两种组合，并使用已有的 QDC507 动态语音后端。

两种 USB 产品名均已加入回归测试，项目自测已通过。应用已在 Apple Silicon Mac 上启动。运营商实拨、双向音频和 Intel Mac 启动仍待验证。

## 安装

适用于 macOS 14 或更高版本，包含 Apple Silicon 和 Intel 两种架构。退出正在运行的 CellDock，打开 DMG，将 CellDock 拖到“应用程序”后启动。在“SIM 管理 → 模块信息”中检查语音后端和初始化状态。

本 fork 使用本地开发证书签名，未经 Apple 公证。其他 Mac 上的 Gatekeeper 可能会阻止首次打开。应用内版本号沿用 0.3.5，GitHub 发布标签为 `v0.3.5-baiwang.1`。
