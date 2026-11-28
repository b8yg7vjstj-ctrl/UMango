# UMango（Uneven Mango Application）

跨平台**包管理器图形界面**。用图形界面管理 `npm` / `pnpm` / `git` / `scoop` / `winget` / `Homebrew`。

交互设计对标 PCL-CE，业务代码自研。所采用的 PCL-CE 代码逐文件标注了来源与变更，分两类：

- **`PCL.Core/`（Apache-2.0）** —— 提示/对话框契约、动画 API、配置与网络基础设施等，可安全复用；
- **`Plain Craft Launcher 2/`（《PCL 分发有限许可》，受限层）** —— 目前是
  `src/UMango.App/Pcl/ModAnimation.cs` 一处逐字采用（上游 1517 行动画引擎；
  它依赖 WPF 类型，无法放进平台中立的 Core），文件头已声明其许可与全部采用改动。

> 受限层采用的合规影响（是否构成指南所称的「重度使用」、进而触发改名/开源义务）
> 见 [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) §4，README 不复述结论。

> **后端完全不含 Minecraft 逻辑。** 这不只是架构取向 —— 它同时是合规前提：
> 《PCL 存储库合理使用指南》把"启动或下载 Java 版 Minecraft、下载或管理 Mod"列为「重度使用」，
> 重度使用会强制要求**改名**（名称须以 `Plain Craft Launcher (PCL)` 开头）与**公开源代码**。
>
> 注意指南把「基于本存储库进行修改」也归入该区间 —— 所以上面提到的受限层逐字采用
> 不能因为"功能不重叠"就自动豁免，每一处都需单独评估。这不是法律结论，
> 完整义务清单与项目当前立场见 [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) §4。

---

## 技术栈

**两个界面壳共享同一个业务与界面逻辑层**：
`UMango.Core`（业务）+ `UMango.Shell`（界面逻辑）是**平台中立**的（`net10.0`），
WPF 壳（`net10.0-windows`）与 Avalonia 壳（`net10.0`）都消费它们 ——
同一份实现使 macOS/Linux 上也能跑起来（那边原生的是 Avalonia 壳）。

```
（以下仅列主要目录，不是完整清单）

src/UMango.Core/            平台中立业务库（多目标 net10.0 + net10.0-windows，无 WPF 依赖）
  ├─ PackageManagers/       六个包源适配器 + 注册表 + 能力声明
  ├─ Download/              aria2 / eD2k / 内置 HttpClient 三引擎
  ├─ Install/               安装执行器：按下载方式拆子项、解析进度、写记录
  ├─ Terminal/              终端集成桥（原生回传，非黑底嵌入终端）
  ├─ UI/Svg/                SVG 图标解析（平台中立路径模型）
  ├─ Animation/             缓动表 + 方向矢量策略（镜像 PCL / PCL 兼容）
  ├─ Configuration/         描述符驱动的设置体系（含迁移与容错）
  ├─ Records/               管理记录与次数记录
  ├─ Platform/              系统判断（平台/架构/家目录集中判定）
  └─ Execution/             进程运行器（流式输出，终端桥的基础）

src/UMango.Shell/           两壳共用的界面逻辑层（net10.0，无任何 UI 框架依赖）
  ├─ ViewModels/            可移植 ViewModel（组合根、页面逻辑、诊断页）
  ├─ Icons/                 图标包加载器（内嵌 .svg）+ 导航 Key → 图标映射
  ├─ Assets/IconPacks/      图标资源（lucide，ISC；两个壳共用一份）
  ├─ Localization/          界面文案真相源（纯文本 .txt）+ 语言目录 + 编排层
  ├─ Capabilities/          壳能力接口（剪贴板/灰度/音频输出等由各壳注入）
  ├─ Theming/               主题状态机（跨壳共用，画刷由各壳解析）
  └─ Services/              组合根（AppServices）与平台无关的服务

src/UMango.App/             WPF 界面（外壳 + 页面 + 4 套主题字典 + 动画播放器）— 当前开发主线
  ├─ Controls/              SvgIcon（SVG 图标）、AnsiTextBlock（ANSI 着色）、WaterfallPanel
  ├─ ViewModels/            仅 WPF 用的 ViewModel（终端窗口）
  └─ Views/                 主页/下载/进度/设置/工具 + 下载器/日志/反馈/音乐 + 终端窗口
src/UMango.Avalonia/        Avalonia 界面（macOS / Linux；功能冻结，不再扩展）
src/UMango.Core.Tests/      Core 测试
src/UMango.Shell.Tests/     Shell 层测试（跨平台）
src/UMango.App.Tests/       WPF 壳测试
tools/XamlAudit/            XAML 静态审计工具（绑定/资源键/事件处理器/主题一致性）
tools/LocalizationAudit/    本地化占位符审计工具（语言间漂移 + 调用点实参数）
scripts/                    构建/审计/同步脚本（见下文「脚本速查」，注意区分遗留脚本）
docs/                       设计与对照文档（见文末「文档」表）

specs/                      工作区杂项记录（不属于本项目，请勿提交）
ui/ core/ native/           第一版的残留源码（Flutter + Rust + C++），已废弃、不要在其上开发
```

> **开发范围**：项目当前**只维护 WPF 壳**（`src/UMango.App`）。
> Avalonia 壳保持可用但不继续加功能 —— 它的存在意义是证明 Core/Shell 确实平台中立，
> 新增能力一律落在 WPF 侧；需要改共享层时会先确认不会破坏 Avalonia 的既有行为。

**`UMango.Core` 刻意不设 `UseWPF`，并多目标编译 `net10.0`。** 这不只是声明：
`net10.0` 那一支是"平台中立"的**编译期证明** —— 一旦有人往 Core 里塞 Windows 专用 API，
该目标立刻编译失败，而不是等到跨平台重构时才发现。

---

## 界面与能力

五个顶部选项卡，左栏子页随选项卡变化（下表的「能做什么」都已在代码里实现）：

| 页面 | 能做什么 |
|------|---------|
| **主页** | 系统概览（平台/架构/是否 Windows）、六个包源可用状态、安装次数统计。支持一份**声明式 JSON 自定义主页**与**远程公告**，两者留空即完全不联网 |
| **下载** | 左栏按包源分类（第一行=包管理器名、第二行=安装目录）；搜索 → 结果卡片 → 一键安装（可关掉二次确认）；切到「已安装」列出本机已装包并可导出 JSON |
| **进度** | 父任务 + **按下载方式拆分的子项进度**；每个子项下方内联该步骤的 CLI 输出；下方另有全量终端区（过滤/清空/导出）。可打开**独立终端窗口**直接执行任意命令 |
| **设置** | 主题（PCL 经典 / Win10 Fluent × 浅/深 + 跟随系统 + 灰度）、语言、动画方向与速度、高级材质、动态背景、窗口外观、下载限额、网络代理、DNS over HTTPS、公告源、行为开关、调试模式、记录管理 |
| **工具** | 下载器（aria2 / eD2k / 内置 HTTP 三引擎）、日志（导出诊断包）、系统诊断、合规与许可、反馈、音乐播放器、关于 |

左栏项带 SVG 图标与悬停缩放动画，鼠标悬停时右侧出现该页的快捷按钮（例如日志页的「打开日志目录」）。

**运行前提**：.NET 10 SDK（WPF 壳还需 Windows）。各包源只在你本机装了对应 CLI 时才可用 ——
缺失的源默认被自动隐藏，不会报错；想排查为什么某个源不可用，到设置页打开「显示当前平台不支持的包源」。

如果只是想在 Windows 上试用，用**单文件版**更省事：一个 `UMango.exe` 自带运行时，双击即可，
不需要预装 .NET（见下文「发布 Windows 单文件版」）。

---

## 当前状态

### 已完成并验证

| 能力 | 实现位置 | 验证方式 |
|------|---------|---------|
| 六个包源适配器 | `Core/PackageManagers/Adapters/` | 单测 + npm/pnpm/brew **真机验证**（winget/scoop 只能在 Windows 验） |
| 平台门控（不支持的平台不执行 CLI） | `Core/PackageManagers/CliPackageManagerBase.cs` | 单测（macOS 上对 winget/scoop 断言） |
| 搜索 / 版本列表 / 依赖解析 | 各适配器 | 单测 + 真机（npm/pnpm/brew/git） |
| **按下载方式列子项进度** | `Core/Install/InstallExecutor.cs` + `StepNames` | 单测（假 CLI 输出驱动全链路） |
| 安装执行（真跑 CLI） | `Core/Install/` | 单测 |
| **安装前二次确认** | `Shell/ViewModels/DownloadViewModel.cs`（`behavior.confirmBeforeInstall`） | 单测（同步/异步两种对话框宿主各一条） |
| **终端集成桥**（原生回传，非黑底终端） | `Core/Terminal/TerminalBridge.cs` | 单测 |
| **独立终端窗口**（输入命令 → 流式输出） | `App/Views/TerminalWindow.xaml` + `App/ViewModels/TerminalViewModel.cs` | 单测（在 macOS 上真跑 `echo`） |
| **终端输出 ANSI 着色**（SGR 颜色/加粗，非终端模拟器） | `App/Controls/AnsiTextBlock.cs` | 进度页内联/终端区两处使用 |
| 下载引擎：aria2 / eD2k / 内置 HttpClient | `Core/Download/` | aria2 **真机下载**单测；eD2k 仅检测与降级路径实测，**投递未真机验证**（本机无 amule/mldonkey） |
| 应用列表读取（参考 UniGetUI） | Core `ListInstalledAsync` + 下载页「已安装」 | 单测 + **真机读取本机已安装包** |
| 管理记录与次数记录 | `Core/Records/InstallRecordStore.cs` | 单测 |
| 系统判断 | `Core/Platform/SystemInfo.cs` | 单测 |
| 设置体系（描述符驱动、可迁移、容错） | `Core/Configuration/` | 单测 |
| 动画系统（31 种缓动 + 方向镜像 + 全局切换） | `Core/Animation/` | 单测（含与 PCL 公式的定点校验） |
| 主题：4 套 token 字典（PCL经典/Win10 Fluent × 浅/深） | `App/Themes/` | 审计工具校验四套 key 完全一致 |
| 顶部 5 个 banner 选项卡 + 左栏菜单 + 三大金刚键 | `App/MainWindow.xaml` | 审计 + ViewModel 单测 |
| 左栏 SVG 图标 / 悬停缩放 / 项右侧快捷按钮 | `Shell/Icons/` + `App/MainWindow.xaml` | 单测（17 个导航图标全部可解析） |
| **两壳共用的界面逻辑层**（设置/音乐/反馈/工具/下载页） | `Shell/ViewModels/` | Shell 单测 + Avalonia 壳在 macOS 上启动验证 |
| **界面文案真相源**（纯文本 `.txt`，两壳共用同一份） | `Shell/Localization/Languages/` | 单测 + 本地化静态审计 + `.txt↔.xaml` 一致性检查 |
| 合规声明 | 工具页 + `THIRD-PARTY-NOTICES.md` | — |

### 自动化验证

```bash
bash scripts/xaml-audit.sh              # XAML 静态审计：绑定路径/资源键/事件处理器/四套主题一致性
bash scripts/localization-audit.sh      # 本地化审计：语言间占位符漂移 + 调用点实参数
bash scripts/parity-stats.sh            # 功能对照完成度（按 docs/PCL_CE_FEATURE_PARITY.md 表格统计）
python3 scripts/sync-language-xaml.py --check   # .txt ↔ .xaml 一致性
dotnet test src/UMango.slnx             # 2597 项（Core 2261 + Shell 221 + App 115）
```

| 手段 | 覆盖 |
|------|------|
| Core 单测 2261 项 | 业务逻辑、适配器、下载引擎（含真机 aria2 下载） |
| Shell 单测 221 项 | 可移植 ViewModel、语言目录、文案模板契约、外壳导航、图标资源 |
| App 单测 115 项 | ViewModel 逻辑、跨页面设置一致性、外壳导航、已安装列表、终端 |
| XAML 静态审计 | 22 个 XAML 文件、751 个资源键、四套主题键一致性、事件处理器存在性 |
| 本地化静态审计 | 345 个文案调用点的实参数、614 键在 zh-CN/en-US 间的占位符漂移 |
| **真机渲染** | 未做：WPF 只能在 Windows 上运行，开发机是 macOS |

### 进展（截至 2026-11-28）

最近一个阶段集中做 WPF 壳的收尾，每一项都已通过构建 + 上述自动化验证：

| 主题 | 做了什么 |
|------|---------|
| 设置项补齐 | DoH 配置界面（上游 / 缓存 TTL / 超时）；「行为」卡（显示当前平台不支持的包源、安装前二次确认）。两个开关都写穿到设置服务并落盘，且下载页与设置页实时互相同步 |
| 终端 | 新增独立终端窗口（输入命令 → 流式输出，支持停止 / 过滤 / 导出到桌面）；进度页终端区接入 ANSI 着色，并补了关键字过滤与完整导出 |
| 左栏 | 接入 lucide SVG 图标、悬停缩放动画、项右侧快捷按钮（首个落地动作：日志项的「打开日志目录」） |
| 工程 | 图标资源与加载器上移到 `UMango.Shell`（两壳共用一份）；Shell 测试用模块初始化器把数据目录重定向到临时目录，避免测试写入落到真实 `settings.json` |
| Windows 分发 | 单文件自包含发布（`dist/win-x64/UMango.exe`，约 73 MB，免装 .NET）；修掉 `OnStartup` 里 `ConfigureAwait(false)` 导致主窗口可能在非 UI 线程创建的隐患；`Main` 加启动期崩溃兜底（弹窗 + `startup-crash-*.log`） |
| 文档 | README 按代码实况逐项校准：测试数、功能对照口径、下载引擎清单、许可范围、脚本速查、单文件发布 |

功能对照清单已无「部分完成 / 未做」项，剩下的都是需要外部条件或需要决策的事。

### 下一步 / 待定

| 事项 | 状态 | 阻塞点 |
|------|------|--------|
| WPF 真机渲染与交互验证 | 待做 | 需要一台 Windows 机器；本机 macOS 只能交叉编译 |
| 受限层代码（`App/Pcl/ModAnimation.cs`）的合规处理 | **待决定** | 三条路：接受「重度使用」义务（改名 + 开源）/ 自研替换 / 改为独立进程引用。见 `THIRD-PARTY-NOTICES.md` §4 |
| 本项目自身的 `LICENSE` | **待决定** | 仓库目前没有许可文件，需项目持有者选定 |
| Avalonia 壳跟随新功能 | 不做 | 已冻结（见上方「开发范围」），保持可用即可 |

---

## 与 PCL-CE 的功能对照

[`docs/PCL_CE_FEATURE_PARITY.md`](docs/PCL_CE_FEATURE_PARITY.md) 是逐项实测的对照清单。
按 `scripts/parity-stats.sh` 的口径（只统计 2.A–2.K 的功能表，状态取第 4 列）：

| 维度 | 数量 | 说明 |
|------|-----:|------|
| 数据行总数 | 174 | 2.A–2.K 各节功能表的全部数据行 |
| — 已完成 | 92 | 逐个给出实现文件与行号 |
| — 不适用 | 82 | 绝大多数是 MC 专属页面，按「剥离 MC」红线不迁移 |
| — 部分完成 / 未做 | **0 / 0** | 已无遗留项 |
| 其中 MC 专属 | 78（另 3 项部分涉 MC） | 迁移即触发重度使用义务（改名 + 开源），与项目定位冲突 |

> 两个维度是独立统计的（同一行既可能「已完成」也可能「MC 专属」），不要相加。
> 复算方式：`bash scripts/parity-stats.sh`，统计口径写在脚本头部注释里。

---

## 开发

```bash
# 路径注意：OneDrive 挂载名会变（OneDrive-个人 ↔ OneDrivePersonal），务必动态解析
P=$(ls -d /Users/jonathan/Library/CloudStorage/*/"Deepseek Harness"/UMango | head -1)

export PATH="$HOME/.dotnet:$PATH"          # .NET SDK 装在 ~/.dotnet（无需 sudo）

dotnet build "$P/src/UMango.slnx"           # 交叉编译：macOS 上可编译 WPF（EnableWindowsTargeting）
dotnet test  "$P/src/UMango.slnx"
bash "$P/scripts/xaml-audit.sh"
bash "$P/scripts/localization-audit.sh"
bash "$P/scripts/parity-stats.sh"

# 改了 Shell/Localization/Languages/*.txt 之后必须同步到 WPF 资源字典
python3 "$P/scripts/sync-language-xaml.py"          # 生成
python3 "$P/scripts/sync-language-xaml.py" --check  # 校验一致

# 跑 Avalonia 壳（macOS / Linux；功能已冻结，仅用于验证共享层平台中立）
dotnet run --project "$P/src/UMango.Avalonia"

# 跑 WPF 壳只能在 Windows 上：
#   dotnet run --project src\UMango.App
```

> 本机是 macOS，所以「构建通过」只证明 WPF 壳能编译，**不证明界面观感正确** ——
> 涉及布局/动画/交互的改动，需要到 Windows 上人工看一眼。

**改动前的三条约定**（都是踩过坑才写下来的）：

1. **界面文案只改 `src/UMango.Shell/Localization/Languages/*.txt`**，
   `src/UMango.App/Localization/Languages/*.xaml` 是脚本生成的派生产物，手改会被覆盖。
2. **图标资源在 `src/UMango.Shell/Assets/IconPacks/`**（内嵌资源），
   新增图标只需放 `.svg`，再在 `Shell/Icons/NavIconMap.cs` 里登记 Key。
3. **共享层（Core / Shell）改动要看 Avalonia 是否受影响**：它的行为不允许被无意改变，
   需要新的界面能力时优先用「宿主接口 + 无宿主降级」的形态（参见 `PclUiBridge.DialogHost`）。

### 脚本速查

`scripts/` 里混有第一版（Flutter + Rust + C++）的遗留脚本，**用错会白跑几十分钟**，所以分开列：

| 脚本 | 用途 | 状态 |
|------|------|------|
| `xaml-audit.sh` | XAML 静态审计（资源键/事件处理器/主题一致性） | 常用 |
| `localization-audit.sh` | 语言间占位符漂移 + 调用点实参数 | 常用 |
| `sync-language-xaml.py [--check]` | `.txt` 真相源 → WPF `.xaml` 资源字典 | 改文案后必跑 |
| `parity-stats.sh` | 按对照文档的表格统计完成度 | 常用 |
| `sync-theme-tokens.py` | WPF token 字典 → Avalonia token 字典（WPF 侧是权威定义） | 改主题时跑 |
| `compare_screenshots.py` | 截图与 PCL-CE 参照数值比对（需 ffmpeg） | 需真实截图 |
| `convert-lang-xaml-to-txt.py` | 一次性迁移：把 WPF 语言字典转成 Shell 的 `.txt` | 历史工具 |
| `build.sh`、`env.sh` | **第一版的 Rust/Flutter 构建入口** | 已废弃，勿用 |
| `_vm_ps.ps1` | Windows 事件日志排查（SideBySide/崩溃） | 排障用 |

### 发布 Windows 单文件版

在 macOS 上交叉发布即可（无需 Windows 机器）：

```bash
export PATH="$HOME/.dotnet:$PATH"
dotnet publish src/UMango.App -c Release -r win-x64 -o dist/win-x64
```

产物只有一个 `UMango.exe`（约 73 MB，**自包含 .NET 10 Desktop Runtime**）——
拷到 Windows 双击就能跑，不需要预装 .NET、也不需要旁边的 DLL。

输出放在项目内的 `dist/`（已被 `.gitignore` 忽略，不进版本库），
是为了借 OneDrive 把它同步到 Windows 机器上直接双击。

| 为什么这样配 | 说明 |
|-------------|------|
| `SelfContained` | 用户机器不一定装了 .NET 10 Desktop Runtime；框架依赖的单文件仍会提示"需要安装 .NET" |
| `IncludeNativeLibrariesForSelfExtract` | WPF 依赖 `PresentationNative`、`D3DCompiler_47_cor3` 等原生 DLL，不随单文件解压就会启动即报"找不到 xxx.dll" |
| `PublishTrimmed=false` | **WPF 不支持裁剪**，开了会在运行期炸（配置里显式关掉） |

这些属性写在 `UMango.App.csproj` 里，但带 `Condition="'$(RuntimeIdentifier)' != ''"` ——
普通的 `dotnet build` / `dotnet test` 不带 RID，因此完全不受影响。

发布目录里可能带 `.pdb`（来自 Core/Shell 工程），**分发时不用带**，只拷 `UMango.exe`。
首次启动会比常驻运行慢几秒（单文件要自解压到临时目录），之后正常。

**打不开时怎么查**：`Main` 对启动期异常做了兜底 —— 崩溃会弹窗给出原因，
并把完整堆栈写到 `%AppData%\UMango\logs\startup-crash-<时间>.log`。
若连弹窗都没有（进程在更早阶段就退了），看同目录下的常规日志。

### 已知环境约束

- **WPF 运行时在 macOS 上不存在**。因此：
  - 测试工程的 `runtimeconfig` 不能要求 `Microsoft.WindowsDesktop.App`，
    否则测试宿主直接起不来 → 用 `<DisableTransitiveFrameworkReferences>` 关掉传递框架引用；
  - 任何可能在没有 WPF 运行时的宿主里被 JIT 的代码，都**不能有编译期的 WPF 类型引用**
    （哪怕包在 try/catch 里 —— JIT 失败发生在方法能执行之前）。
    需要跨壳访问 UI 线程时走反射：见 `Shell/Services/AppServices.cs` 的 `UiDispatch`
    （取不到 Dispatcher 就退化为直接执行，因此 ViewModel 能在 macOS 上被单测覆盖）。
- `dotnet build` 产出的 `bin/`、`obj/` 已由 `.gitignore` 全局忽略（`**/bin`、`**/obj`）。

---

## 文档

| 文档 | 内容 |
|------|------|
| [`docs/PCL_CE_FEATURE_PARITY.md`](docs/PCL_CE_FEATURE_PARITY.md) | PCL-CE 功能逐项对照与迁移状态（174 行，实测） |
| [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) | 许可证与合规（含重度使用义务 B5–B9） |
| [`docs/DESIGN_UI_DOTNET.md`](docs/DESIGN_UI_DOTNET.md) | UI 层规格（多 Agent 并行的契约） |
| [`docs/DESIGN_PCL_CE.md`](docs/DESIGN_PCL_CE.md) | 从左栏项高、留白到圆角的 PCL 设计数值提取 |
| [`docs/XAML_AUDIT.md`](docs/XAML_AUDIT.md) | XAML 审计工具的原理、能力与不覆盖范围 |
| [`docs/ANIMATION.md`](docs/ANIMATION.md) | 动画设计 |
| [`docs/APP_MANIFEST.md`](docs/APP_MANIFEST.md) | `app.manifest` 的结构约束（真机踩坑记录：为什么必须保持极简） |

### 已废弃文档与源码

`docs/ARCHITECTURE.md`、`docs/ROADMAP.md`、`docs/PROGRESS.md`、`docs/SCREENSHOT_CHECK.md`
描述的是**已废弃的第一版（Flutter + Rust + C++）**，保留仅作历史参考。
对应源码在根目录的 `ui/`、`core/`、`native/`，**不要在其上继续开发**。
它们的构建入口 `scripts/build.sh` / `scripts/env.sh` 同样已废弃（见「脚本速查」）。

---

## 许可证

- **本项目自身的许可尚未声明**（仓库里没有 `LICENSE` 文件）。
- 所采用的第三方代码与资源（`PCL.Core/` 的 Apache-2.0 部分、受限层的 `ModAnimation.cs`、
  lucide 图标 ISC、NAudio MIT 等）逐项列在 [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md)；
  与 PCL 相关的义务清单（B1–B9）也在该文件 §4。
