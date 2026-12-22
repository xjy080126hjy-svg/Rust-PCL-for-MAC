[README.md](https://github.com/user-attachments/files/36691288/README.md)
# PCL Rust for macOS

**纯 Rust 实现**：核心逻辑与图形界面全部由 Rust 编写（egui/eframe），不再依赖 SwiftUI。最低支持 macOS 14。

## 架构

- **核心库** `pcl_mac_core`（`src/lib.rs`）：11 个模块，涵盖版本目录、安装、实例、加载器、微软登录、CurseForge、资源更新、整合包与 Horizon 接口桥接。GUI 直接调用库函数，不经过子进程。
- **图形界面** `pcl-mac-ui`（`src/bin/ui.rs`、`src/bin/pages.rs`、`src/bin/gui_core.rs`、`src/bin/design.rs`）：借鉴 PCL.Mac 的页面组织，侧栏导航含启动、下载、实例、资源搜索、已安装资源、整合包、联机、工具箱、设置、任务、Horizon 接口、关于 12 页，视觉遵循 Apple HIG。
- **协议入口** `pcl-mac-core`（`src/bin/core.rs`）：保留 stdin/stdout JSON 协议，供脚本与外部工具复用同一核心。
- **官方 Horizon 启动器**：`build/Horizon.app`（`launcher@0.2.111`，arm64），由 `src/horizon.rs` 把其 CLI 的 `--json` 输出接入工程；「Horizon 接口」页可直接调用版本、安装、准备、启动、账号、实例、Java、资源包、世界、存储、更新、日志等接口，并支持输入任意子命令（argv 传递，不经 shell，查询带超时保护）。

旧 SwiftUI 界面源码已归档到 `legacy/swift/`，不参与构建与交付。

## 构建与运行

需要 Rust（含 cargo）与 macOS 命令行工具；**不需要 Xcode 或 Swift**。

```sh
bash scripts/build-macos.sh
open "build/PCL Rust.app"
```

`bash scripts/package-macos.sh` 会生成完整交付包（两个 app + Rust 源码 + 文档），并在 `dist/` 输出整理好的同名文件夹。当前构建未进行发行签名或公证。

质量闸门（均需通过）：

```sh
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test --all-targets
```

## 使用

- **启动**：选择实例、玩家名、Java 与内存；可切换微软正版身份。游戏进程独立运行。
- **账号**：点「设备码登录」后界面显示验证码与授权地址，可一键复制或打开浏览器；后台按服务器给定间隔自动轮询授权结果，成功后直接刷新账号卡片（不依赖主任务队列），可随时取消；退出登录会同时清理进行中的授权并更新状态。首屏不阻塞。
- **下载**：获取官方版本目录，安装原版或 Fabric / Quilt / Forge / NeoForge；加载器需先查询并选择具体版本（官方接口不接受 `latest`）；切换目标版本会清空旧的加载器候选并重新查询。
- **实例**：查看本地实例，读取模组与世界，经核心判定打开游戏/资源目录、修复资源；切换实例会清空上一实例的配置/模组/世界/日志，避免串数据；编辑实例级 JVM / 游戏参数、分辨率、独立目录、专属 Java、内存覆盖与 Dock 名称（草稿修改即时可见、未保存时提示并启用保存，保存时携带全部字段）；查看游戏日志、查询依赖实例。安装/导入/复制完成后自动选中新实例。
- **资源**：从 Modrinth 或 CurseForge 搜索模组 / 资源包 / 光影 / 整合包 / 数据包，选中项目后列出可用版本再安装；Modrinth 用版本 ID，CurseForge 用「项目 ID（`file`）+ 文件 ID（`config.file_id`）」，含依赖解析；加载器筛选（原版 / Fabric / Quilt / Forge / NeoForge）独立于下载页安装加载器，缺失时给出明确引导，数据包需先读取并选择目标世界；CurseForge 需在设置页填写个人 API Key（密钥以 0600 权限仅存本机）。
- **已安装资源**：启停模组（传实例 ID + 模组文件名），检查 Modrinth 更新并在列表中逐项应用（保留备份、失败回滚）；操作后自动回读列表。
- **整合包**：导入 .mrpack 时指定新实例名，可先检查并查看名称/版本/游戏版本，按需勾选可选文件后一并导入；导出当前实例时指定 .mrpack 路径、名称、版本及是否包含配置/世界/下载链接，并提示当前所选实例；文件选择走后台系统面板，不阻塞界面。
- **工具箱**：列出/下载安装 Mojang Java 运行时（8/11/17/21/25），复制当前实例为新实例；打开 Horizon 启动器由核心解析可执行路径，不依赖先访问 Horizon 页。
- **Horizon 接口**：读取连接状态（4 项只读探测并行执行）、本地/在线版本目录，安装/移除版本、准备资源、用所选版本启动；查看/切换 Horizon 实例与账号，读取并修改常用设置（写入后自动回读），查看游戏/崩溃/启动器日志、链接、存储占用，检查更新，或输入任意 CLI 子命令（按引号拆分 argv，不经 shell）；版本选择与「下载」页相互独立。在线目录会触发 Horizon 补齐游戏资源（约 618 MB），更新检查实测可达数分钟，故均为主动触发并放宽超时。
- **任务**：顶栏实时显示当前任务状态、下载/安装进度百分比与可取消时的「取消任务」按钮；任务页展示当前任务进度条、历史记录与 Horizon 最近返回的原始 JSON；被取消的任务以状态与「已取消」记录呈现，不计为错误。
- **设置**：游戏目录（支持 `~` 展开，保存前校验绝对路径并重新加载实例）、Java、玩家、内存、下载源（官方 / BMCLAPI）与账号操作。下载源与正版开关修改后即时生效并保存；设置保存在 `~/.pcl-rust-ui.json`（0600）。明暗外观跟随系统，不再提供应用内开关。

## 设计系统（Apple HIG）

界面视觉由 `src/bin/design.rs` 统一定义（卡片、嵌入区、统计块、分段控件、动画开关、状态徽章、空状态、整行列表项与全套按钮/输入组件），依据 [apple-design-skill](https://github.com/dickwu/apple-design-skill) 的 Apple HIG 规范，egui 为非原生框架，已按 `cross-platform.md` 做术语转换：

- **语义色**：`label` / `secondary` / `accent` / `warning` / `success` / `danger` 等每种颜色都有浅色与深色两套，不硬编码系统色值。所有正文组合按 WCAG 公式核算，浅色与深色均 ≥ 4.5:1（如 `secondary` 对底色 6.28:1 / 6.61:1，强调色填充上白字 4.59:1）。
- **字号**：桌面默认 13pt、最小 11pt（`typography.md › Ensuring legibility`）；控件命中高度约 28pt（`accessibility.md › Mobility`）。
- **间距 / 圆角**：统一 scale 4/8/12/16/20/24/32 与圆角 10/14/22（`tokens.md`）。
- **导航**：侧栏按「游玩 / 资源 / 连接 / 应用」分组，带单色符号图标、强调色选中态，不在底部放信息（`sidebars.md`）。
- **无障碍**：状态用「颜色 + 文字 / 符号」双通道传达，不只靠颜色（`color.md › Inclusive color`）；空状态给出下一步操作引导（`writing.md`）；错误以界面内联条反馈而非模态弹窗（`feedback.md`）。
- **外观**：明暗跟随 macOS 系统设置，不提供应用内开关（`color.md`、`dark-mode.md`）。
- **外壳**：212pt 分组侧栏（可滚动导航 + 固定底部账号摘要）、顶栏标题/刷新/任务状态、界面内可关闭错误横幅、底部状态栏；字体优先苹方并为等宽族追加中文回退。
- **页面**：启动、下载、实例（配置/模组/世界/日志/依赖）、资源搜索（Modrinth / CurseForge）、已安装资源、整合包、联机、工具箱、设置、任务、Horizon 接口、关于 12 页均按统一组件体系实现，不可用操作显示禁用态。

## 当前范围

已实现版本目录与安装、加载器安装入口、实例发现、离线与微软正版启动、模组启停与更新、Modrinth 与 CurseForge 搜索安装、整合包导入导出、Java 管理、日志查看及 Horizon 全部 CLI 接口的 GUI 调用。

SwiftScaffolding 联机依赖独立服务端，尚未迁移。旧版库格式、部分系统版本规则及加载器兼容性仍需完善。详见 [迁移记录](MIGRATION.md)。

## 参考与许可

页面组织参考 PCL.Mac 与 PCL for Mac 非官方版；Horizon 为 [LGPL-3.0-or-later](horizon/LICENSE)。项目未复制上游资源；分发上游代码及资源时须分别遵守其许可与署名要求。

## 工程结构

```
src/
  lib.rs              核心库入口与 JSON 协议分发
  auth.rs             微软正版登录（设备码流、令牌续期）
  minecraft.rs        版本解析、安装与启动
  loaders.rs          Fabric/Quilt/Forge/NeoForge
  content.rs          模组、整合包与资源搜索
  curseforge.rs       CurseForge 接口
  files.rs            下载、镜像与文件安全
  updates.rs          模组更新与备份
  packs.rs            整合包导出
  runtime.rs          Java 运行时
  progress.rs         进度与取消
  horizon.rs          Horizon CLI 接口桥接
  bin/
    ui.rs             egui 应用入口、导航与任务调度
    pages.rs          12 个页面
    design.rs         HIG 设计 token 与组件样式
    gui_core.rs       设置持久化与后台调用
    core.rs           JSON 协议入口
scripts/
  build-macos.sh      纯 Rust 构建
  package-macos.sh    完整包与整理文件夹
macos/Info.plist      应用清单
legacy/swift/         历史 SwiftUI 源码（不参与构建）
horizon/              官方 Horizon 源码（参考）
```
