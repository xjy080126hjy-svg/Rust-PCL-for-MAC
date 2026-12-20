[README.md](https://github.com/user-attachments/files/36609162/README.md)
# Rust-PCL-for-MAC
# PCL Rust for macOS

## 当前入口：Horizon 启动器

工程已切换到 [horizon-rust/horizon](https://github.com/horizon-rust/horizon) 的官方启动器，由它提供完整的下载、安装、准备与启动接口：

- **应用**：`build/Horizon.app`（来自官方 `horizon-launcher-macos-arm64.dmg`，版本 `launcher@0.2.111`，arm64，`CFBundleIdentifier=dev.horizon.launcher`，最低 macOS 12）
- **源码**：`horizon/`（官方 main 分支全量源码，255 MB；`horizon/launcher` 为独立 Cargo workspace，15 个内部 path 依赖齐全）
- **启动器接口**：`build/Horizon.app/Contents/MacOS/horizon-launcher` 的 CLI，包含 `versions`、`install`、`prepare`、`play`、`account`、`settings`、`instance`、`worlds`、`packs`、`java`、`mods`、`update`、`proxy` 等；无子命令时打开 GPUI 图形界面
- **运行**：`open "build/Horizon.app"`；命令行用 `build/Horizon.app/Contents/MacOS/horizon-launcher --help`
- **接口桥接**：`src/horizon.rs` 把官方 CLI 的 `--json` 输出接入工程 JSON 协议；`build/PCL Rust.app` 的「Horizon」页面可直接调用版本、安装、准备、启动、账号、实例、Java、资源包、世界、存储、更新、日志等接口，并支持输入任意子命令。参数以 argv 传递（不经 shell），查询类调用带超时保护。
- **完整包**：`bash scripts/package-macos.sh` 会把两个 app、源码与文档打进 `build/PCL-Rust-Horizon-0.1.0-arm64.zip`，同时整理出 `dist/PCL-Rust-Horizon-0.1.0-arm64/` 文件夹。

Horizon 自带 reqwest/tokio 异步下载器（并发、进度、取消、重试退避、断点续传、SHA1 校验、代理与环境变量配置）、Mojang 文件下载与微软账号体系，因此本工程原有的 `curl` 下载层与 SwiftUI 界面不再是主入口。

> 应用为官方 adhoc 签名、未经公证。首次运行若被 Gatekeeper 拦截，可在「系统设置 → 隐私与安全性」中允许，或用 `xattr -cr build/Horizon.app` 清除隔离属性（已执行）。源码许可为 LGPL-3.0-or-later，详见 `horizon/LICENSE` 与 `horizon/THIRD_PARTY_NOTICES.md`。

原有的 PCL Rust 实现（`src/` 与 `macos/`）**完整保留**，作为独立的历史实现与参考，可继续用 `bash scripts/build-macos.sh` 构建 `build/PCL Rust.app`。

---

一个以 Rust 实现游戏核心、使用 SwiftUI 原生界面的 Minecraft 启动器。最低支持 macOS 14。

## 构建

安装 Rust（含 cargo）和 Xcode 命令行工具后运行：

```sh
bash scripts/build-macos.sh
open "build/PCL Rust.app"
```

运行 `bash scripts/package-macos.sh` 可生成当前架构的完整交付包（含 `Horizon.app`、`PCL Rust.app`、源码与文档），并在 `dist/` 输出整理好的同名文件夹。此构建未进行发行签名或公证。

## 使用

在下载页获取版本目录，选择原版、Fabric、Quilt、Forge 或 NeoForge 安装。启动页选择实例和玩家身份后启动：默认是离线玩家档案，也可在设置页登录微软账号后切换为正版身份（自动同步正版 UUID 与令牌）。未指定 Java 时会优先使用内置的对应版本，再查找系统 Java。可在设置页管理 Java，或启用 GameStub。游戏日志写入实例目录的 `launcher-game.log`，可在实例页查看和保存末尾日志。

默认使用独立的游戏目录。可在设置中选择已有的 Minecraft 目录。实例设置可切换共享目录，切换不会迁移已有文件。实例页支持复制、移到废纸篓、补全资源及管理本地模组、资源包、光影和数据包。

实例页可检查 Modrinth 正式版模组更新，预览前置并保留原文件备份。也可从 Modrinth 或 CurseForge 搜索并安装资源；CurseForge 需在设置页填入个人 API Key（在 CurseForge 开发者控制台免费申请，密钥仅存本机）。导出 .mrpack 时可选择包含配置、世界存档和 Modrinth 下载链接。使用链接会向 Modrinth 发送模组文件的 SHA-1 标识。分享前请检查配置和存档内容。

## 当前范围

已实现版本目录与安装、Fabric 和 Forge 系加载器安装入口、实例发现、离线与微软正版启动、模组启停、Modrinth 与 CurseForge 资源搜索安装、必需模组依赖计划、Modrinth 整合包导入、Java 管理、日志查看和 GameStub 包装器入口。Forge 和 NeoForge 使用其官方安装程序。微软登录采用设备码流，令牌缓存在本地并自动续期；CurseForge 依赖用户自行提供的 API Key。

实例设置支持单独指定 Java、内存、窗口尺寸、Dock 名称、JVM 参数和游戏参数。

SwiftScaffolding 联机尚未迁移（依赖其独立服务端）。旧版库格式、部分系统版本规则及不同加载器版本的兼容性仍需完善。详见 [迁移记录](MIGRATION.md)。

## 参考

参考 PCL、PCL for Mac 非官方版和 GameStub 的功能组织。界面依据 dickwu/apple-design-skill 的 macOS 布局、侧栏、系统颜色和辅助功能原则设计。项目未复制上游资源；使用或分发上游代码及资源时须分别遵守其许可和署名要求。

内置 GameStub 来源为 CylorineStudio/GameStub，提交 `7e66e0b`，MIT 许可见 `vendor/GameStub/LICENSE`。内置副本补充了日志消息分帧、输出结束顺序和独立临时路径。

## 工程结构

Rust 核心（`src/`）：

- `src/main.rs`：请求分发与 JSON 协议
- `src/auth.rs`：微软正版登录（设备码流、令牌缓存与续期）
- `src/curseforge.rs`：CurseForge 搜索、版本与安装
- `src/minecraft.rs`：版本解析、原版安装与游戏启动
- `src/loaders.rs`：加载器安装与加载器版本查询
- `src/content.rs`：模组和整合包管理
- `src/horizon.rs`：Horizon CLI 接口桥接（`--json` 转发、超时保护与错误诊断）
- `src/files.rs`：文件、下载、镜像映射与库任务收集
- `src/runtime.rs`：内置 Java 管理
- `src/updates.rs`：Modrinth 模组更新与备份
- `src/packs.rs`：整合包导出
- `src/progress.rs`：下载进度与取消

SwiftUI 界面（`macos/`，遵循 Apple HIG 模块化拆分）：

- `macos/PCLRustApp.swift`：应用入口与标准菜单
- `macos/RootView.swift`：`NavigationSplitView` 侧栏导航、工具栏与状态栏
- `macos/DesignSystem.swift`：语义色、间距、圆角与通用组件（深浅模式自适应）
- `macos/Models.swift`、`macos/Core.swift`：数据模型与核心通信
- `macos/LauncherModel.swift`：全局状态与业务逻辑
- `macos/LaunchView.swift`、`macos/DownloadView.swift`、`macos/InstancesView.swift`、`macos/SettingsView.swift`：各页面
- `macos/Sheets.swift`、`macos/SettingsSheets.swift`：各类模态面板
- `macos/MicrosoftLoginSheet.swift`、`macos/CurseForgeSheet.swift`：正版登录与 CurseForge 面板
- `macos/HorizonModel.swift`、`macos/HorizonView.swift`：Horizon 接口页（状态、版本、常用接口与任意命令调用）

界面使用系统强调色与动态字体，支持 Dynamic Type、深浅模式与键盘导航；进度与破坏性操作采用系统状态栏与声明式确认对话框。
