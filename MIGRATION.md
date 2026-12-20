# macOS Rust 启动器迁移

以 PCL 的版本、下载和实例模型为参考，以 SwiftUI 提供 macOS 原生窗口，Rust 实现核心逻辑。通过标准输入输出交换 JSON；游戏进程独立运行。

## 阶段

1. 建立 Rust 核心、原生界面和应用打包流程。
2. 实现官方版本目录、原版安装、实例发现、Java 启动和本地模组管理。
3. 扩展加载器、整合包和资源平台，完善账号与联机能力。
4. 完善日志、主题、兼容性与发行流程。

当前实现包含版本目录、原版安装、Fabric、Quilt、Forge、NeoForge 安装入口、实例管理、离线玩家档案、离线启动、资源补全、日志查看、Java 管理、模组启停与更新、Modrinth 资源搜索与安装及 .mrpack 导入导出。

另已接入微软正版登录（设备码流：MSA → Xbox Live → XSTS → Minecraft 令牌，含本地令牌缓存与自动续期，正版身份用于启动参数）与 CurseForge 资源平台（搜索、版本列表、模组安装，含必需依赖解析；需用户在设置中填写个人 API Key）。

已在隔离目录验证 26.3 原版安装和 Java 渲染、音频初始化，验证了公开 Fabric 模组更新及备份，以及本地整合包导入导出。其他加载器的完整游戏运行仍需在对应版本环境验证。

参考 PCL-for-Mac-Unofficial 的页面和实例流程；GameStub 可作为可选的外部游戏启动包装器。SwiftScaffolding 的联机功能尚未迁移（依赖其独立服务端协议，非本地启动器职责）。PCL 源码中的 Windows UI 不直接移植。

## 切换到 Horizon 启动器

用户要求把下载接口全面替换为 horizon-rust/horizon 的启动器接口并选择「引入 horizon 源码彻底替换」。已落地：

- 官方发布产物 `launcher@0.2.111` 的 `horizon-launcher-macos-arm64.dmg` → `build/Horizon.app`（arm64、adhoc 签名、CLI 完整可用）。
- 官方 main 分支全量源码 → `horizon/`（255 MB，含 `launcher/` 独立 workspace、`crates/`、`third_party/`）；`launcher/Cargo.toml` 的 15 个 path 依赖全部存在。
- `horizon/launcher` 用 GPUI Fast 实现图形界面，`downloads.rs`/`mojang.rs`/`download_retry.rs` 提供 reqwest + tokio 异步下载器（并发、进度、取消、重试退避、断点续传、分段、SHA1 校验、代理与 `HORIZON_DOWNLOAD_*` 环境变量配置），`sources.rs` 从其他启动器安装中复用已有游戏文件。

技术说明：horizon 是 Minecraft 26.4 的 Rust 重写（游戏本体 + 服务器 + 独立启动器应用），不是可发布的下载库；`launcher` 有独立 workspace 且依赖几十个内部 path crate 与 GPUI，无法作为 Cargo 依赖引入，因此采用「官方源码 + 官方应用」整体替换而非库依赖。其下载目标为 Mojang 原版文件与 Horizon 原生构建，与旧工程下载 Mojang 游戏文件及 Modrinth/CurseForge 资源的职责不同。

旧 PCL Rust 实现（`src/`、`macos/`、`scripts/`、原 `build/PCL Rust.app`）完整保留，作为历史实现与参考，不再是主入口。

## 接口桥接（当前工程）

在保留旧实现的同时，把官方 CLI 作为可调用接口接回工程：`src/horizon.rs` 定位 `Horizon.app/Contents/MacOS/horizon-launcher`（支持 `HORIZON_LAUNCHER` 覆盖、同级 `build/Horizon.app`、`/Applications` 与 PATH），以 `--json` 加 argv 数组调用，stdout 解析为 JSON，stderr 末尾片段作为诊断；顶层 `null` 包装成对象以免 Swift 把 `"data": null` 误判为失败。`main.rs` 增加 `horizon`（通用转发，支持 `config.args` / `config.json` / `config.timeout`）与 `horizon_status`、`horizon_versions`、`horizon_install`、`horizon_prepare`、`horizon_play`、`horizon_settings`、`horizon_account`、`horizon_instance`、`horizon_update_check`、`horizon_links`、`horizon_storage`、`horizon_logs` 等语义封装。

SwiftUI 新增「Horizon」页面（`HorizonView.swift` / `HorizonModel.swift`）与通用 `JSONValue` 解码，覆盖状态、版本、常用接口与任意子命令调用。首屏只走 `versions --installed` 等离线接口；官方 `versions` 联网命令可能同时补齐约 618 MB 游戏资源、`update --check` 实测约 6 分钟，故改为用户主动触发并单独放宽超时，查询类默认 120 秒、在线目录与更新检查 600 秒，安装/准备/启动不限时。超时用独立线程读取管道并终止子进程，避免孙进程持有管道时二次阻塞。

`scripts/package-macos.sh` 现在输出完整交付包（两个 app + 源码 + 文档）与 `dist/` 整理文件夹，替代原先只含单个 app 的压缩包。
