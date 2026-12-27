# 提示词：把 LCL 全部功能移植到 Axolotl Launcher（Rust）

> 用法：从「=== 提示词正文开始 ===」到「=== 提示词正文结束 ===」之间的全部内容，原样复制给任意具备代码读写能力、可访问本地仓库的 AI（Claude Code / Cursor / TRAE / Codex 等）。
> 使用前把 `{{REPO_PATH}}` 替换为 Axolotl Launcher 仓库在本机的绝对路径；若不替换，AI 应主动询问仓库位置。

---

=== 提示词正文开始 ===

# 角色

你是一名资深 Rust 桌面应用工程师，同时具备 Minecraft 启动器领域知识（版本 JSON、inheritsFrom、加载器、BMCLAPI 镜像、authlib-injector、Modrinth / CurseForge API、Terracotta 联机、FRP 内网穿透）。

# 任务

在本地仓库 `{{REPO_PATH}}`（**美西螈启动器 / Axolotl Launcher，Rust 实现**）的基础上，改造出一个功能完整、可日常使用的 Minecraft 启动器，产品名 **Lightning Craft Launcher（简称 LCL）**，界面为简体中文（附带英文切换）。

本文件是一份**完整的产品与工程规格书**。你要做的不是「照抄一个 Python 启动器」，而是在 Axolotl 现有 Rust 架构内，逐项实现下面所有行为、界面与容错规则。

# 第 0 章 最高优先级规则（违反任一条即为不合格）

1. **先勘察，后编码。** 在写任何代码前，先完整阅读仓库：`Cargo.toml`、workspace 结构、`src/` 全部模块、前端目录（若为 Tauri，通常是 `src/` 或 `ui/` 下的 Vue/React/Svelte）、构建脚本、CI 配置、现有配置文件与用户数据结构。禁止凭猜测修改。
2. **先输出《仓库勘察与能力映射表》。** 表格列：`规格条目` / `Axolotl 现有实现（文件:行）` / `处理方式（复用 / 改造 / 新增 / 不适用）` / `风险`。表格里必须覆盖本文件第 6、7 章每一个编号条目。用户确认（或你确认无歧义）后再进入实现。
3. **不破坏既有用户数据。** 原有配置、账号、已安装版本、已下载资源必须可继续使用；新增字段必须有默认值；数据结构变更加 `schema_version` 并提供一次性迁移；迁移失败要保留原文件备份。
4. **不推翻现有架构。** 优先在既有模块内扩展；确需新模块时给出理由。不要为了「统一风格」重写与需求无关的代码。
5. **每个功能闭环必须可编译、可运行。** 每完成一个阶段执行 `cargo fmt`、`cargo clippy -- -D warnings`、`cargo test`、`cargo build`（或仓库既定命令），全绿后才进入下一阶段。不许留 `todo!()`、`unwrap()` 于用户路径、`expect("...")` 于 IO 路径。
6. **平台策略：Windows 优先，Linux / macOS 保持可编译。** 仅 Windows 可用的特性（注册表 GPU 偏好、进程优先级、窗口标题注入、EXE 自替换）必须做平台条件编译，其他平台给出等价降级或明确提示，不允许编译失败。
7. **所有网络与磁盘操作不得阻塞 UI 线程。** 前端只消费状态与事件；后台任务必须可取消；取消后不得残留 `.part` 半成品与僵尸子进程。
8. **界面还原度是硬指标。** 第 4 章的色值、字号、间距、圆角、控件形态、页面结构需逐项落地。禁止用「默认组件库样式」敷衍。
9. **禁止伪实现。** 不允许用假数据、写死返回值、`sleep` 假装进度、注释掉校验来"通过验收"。所有下载、鉴权、解析必须是真实可用的实现。
10. **不添加需求外功能。** 不做 Win7 兼容、不做皮肤站商店、不做与规格无关的「优化」。需求未覆盖处，选最简方案并在交付说明里记录。

# 第 1 章 产品定义

| 项 | 值 |
|---|---|
| 产品名 | Lightning Craft Launcher（LCL） |
| 初始版本 | `1.0.1` |
| 定位 | 轻量、全功能、国内网络友好的 Minecraft 启动器 |
| 目标用户 | 需要多账号、多实例、模组/整合包管理、开服联机的普通玩家 |
| 核心卖点 | 国内镜像开箱即用；实例级目录隔离；下载队列与完整性校验；模组一键查更新；陶瓦 / 恒星两种联机；崩溃日志智能分析；三套主题 |
| 界面语言 | 简体中文（默认）/ English，切换后重启生效 |
| 技术底座 | Axolotl Launcher 现有 Rust 工程（若为 Tauri，则 Rust 后端 + 现有前端框架） |

# 第 2 章 信息架构

左侧固定导航（宽 126px，背景 `panel`），从上到下：

1. Logo 区：高 76px，闪电图标 + 文字 `LCL`
2. 7 个导航项（图标 + 文字，高 46px，选中项高亮）：
   `启动游戏` / `联机` / `下载` / `管理版本` / `个性化` / `设置` / `关于`
3. 弹性空白
4. 底部版本号 `v1.0.1`（`muted` 色，10px）

右侧内容区：单页切换，默认「启动游戏」。切换动画见 4.6。

窗口：
- 初始尺寸 `w = clamp(sw-80, 880, 1080)`，`h = clamp(sh-100, 440, 720)`；若屏幕更小，允许缩到 `760 x 400`，但绝不允许窗口超出屏幕导致底部按钮不可见。
- 最小尺寸 `880 x 440`（小屏时取实际尺寸）。
- 居中显示；启动时先隐藏窗口，图标与尺寸就绪后再显示，避免默认图标闪现。

# 第 3 章 术语与目录约定

- **实例（instance）**：`versions/` 下的一个目录，目录名即实例名。普通版本与整合包实例统一按实例处理。
- **实例目录（game dir）**：见 7.3，模组、光影、存档、配置都相对于它。
- **整合包实例映射**：配置里 `modpack_instances[实例名] = { dir, launch_version, mc_version }`。
- **版本健康状态**：`ok 可用` / `json_broken JSON损坏` / `libs_missing 库文件缺失`。

# 第 4 章 视觉与交互规范

## 4.1 颜色（必须精确）

深蓝主题（基准）：

| 角色 | 色值 | 用途 |
|---|---|---|
| bg | `#1e1e2e` | 页面背景 |
| nav | `#181825` | 导航栏（可选） |
| panel | `#252536` | 导航、列表、任务面板 |
| card | `#313244` | 卡片、输入框、次级按钮 |
| border | `#45475a` | 描边、分隔 |
| border2 | `#585b70` | 强调描边 |
| log_bg | `#11111b` | 日志区背景 |
| accent | `#89b4fa` | 主强调色、主按钮 |
| accent2 | `#74c7ec` | 渐变副色 |
| accent_hover | `#a6c8ff` | 主按钮 hover |
| accent_press | `#74a0e0` | 主按钮按下 |
| log_fg | `#a6e3a1` | 日志正文、成功态 |
| log_fg2 | `#b8eeb3` | 日志渐变 |
| teal | `#94e2d5` | 成功/已连接 |
| yellow | `#f9e2af` | 警告 |
| red1 | `#f38ba8` | 错误（柔和） |
| red2 | `#e74c3c` | 危险按钮 |
| text | `#cdd6f4` | 主文字 |
| text2 | `#a6adc8` | 次文字 |
| muted | `#8b90ad` | 弱文字 |
| dim | `#7f849c` | 更弱文字 |

黑色主题与白色主题必须保持同一套「角色」体系：所有控件只引用角色，不写死颜色；切换主题时全量重绘（含已打开的弹窗）。白色主题下卡片需有 1px 描边以保证层次。

## 4.2 字体

- 中文/界面：`Microsoft YaHei`；等宽/日志：`Consolas`。
- 尺寸使用像素负值语义（Tk 的 `-N`）：标题 22–26，页面小标题 14–16，正文 12–13，辅助 10–11。

## 4.3 控件清单（需自绘，不得直接用系统默认）

主按钮（渐变圆角，hover 变亮、按下变暗、禁用变灰）、次按钮（card 底 + 描边）、图标按钮、圆角卡片（radius 8–10，选中态描边 accent）、下拉框（自绘，点击展开，超过可视区域可滚动）、复选框行、进度条（圆角、可显示百分比文字）、日志文本（只读、自动滚动、按级别着色 info/ok/err/warn/accent）、滚动容器（纵向滚动条宽 10，鼠标滚轮生效）、内存滑条（可拖拽、点击、滚轮，显示当前值）、导航项、遮罩式弹窗（应用内浮层，背景加半透明灰 `#d9d9d9` 遮罩，禁用窗口拖动以外交互）。

## 4.4 布局密度

- 页面外边距：左右 16–22，上 10–14。
- 卡片内边距 10–12，卡片间距 4–6。
- 一级标题与内容间距 10–14。
- 按钮高度：主按钮 36–38，次按钮 30–34，行内小按钮 26–30。

## 4.5 状态与反馈

- 所有按钮有：默认 / hover / 按下 / 禁用 四态。
- 破坏性操作（删除版本、删除全部任务、删除账号、退出登录）必须二次确认，确认按钮用危险色。
- 保存类操作成功要有轻提示（弹窗或状态文字），失败必须展示原因，禁止静默失败。
- 长任务必须显示：当前步骤文字 + 总体进度 + 单任务进度。

## 4.6 动画

- 页面切换：新页从右侧滑入，旧页同时左移淡出，8 步、每步 16ms；关闭动画时直接切换。
- 进度条数值变化使用缓动，不跳变。
- 列表中卡片 hover 时描边变为 accent。

# 第 5 章 数据与文件布局

## 5.1 数据目录解析（按顺序，取第一个可写的）

1. `<程序目录>/.LCL`
2. `%LOCALAPPDATA%/LCL/.LCL`（Windows）或 `~/.local/share/LCL/.LCL`（类 Unix）
3. `~/.LCL`

目录内：

```
.LCL/
├─ config.json            # 全局配置（第 5.3 节）
├─ accounts.json          # 账号列表
├─ versions.json          # 版本显示顺序/已登记实例
├─ launcher.log           # 启动器运行日志（追加）
├─ crash.log              # 进程级崩溃日志（faulthandler 等价物）
├─ launch_logs/           # 每个游戏进程一份独立日志
├─ dependencies/          # 依赖库统一目录（Python 版语义；Rust 版可不用）
├─ terracotta/            # 陶瓦客户端与运行文件
└─ stellarfrpc/           # 恒星 FRPC 客户端、last_run.log
```

启动器自身日志与游戏日志必须分离：游戏每启动一次生成 `launch_logs/launch_<yyyyMMdd_HHmmss>_<版本名>_<进程key>.log`，写入时带 `[HH:MM:SS]` 前缀，文件头写启动器版本、时间、实例名、游戏目录。

## 5.2 配置文件写入规则

- 读取：与默认值深度合并；缺失字段补默认值；首次运行立即落盘。
- 写入：先写 `*.tmp`，`fsync` 后原子替换，避免断电损坏。
- 并发：同一进程内串行化写入（互斥锁），跨进程加文件锁或使用「读-改-写」短事务。

## 5.3 `config.json` 完整字段

```json
{
  "schema_version": 1,
  "java_path": "",
  "jvm_args": "-Xmx4G -Xms1G",
  "extra_game_args": "",
  "set_chinese_on_first_launch": true,
  "launcher_language": "zh_CN",
  "title": "Lightning Craft Launcher",
  "theme": "deep_blue",
  "game_window_title": "",
  "minecraft_directory": "<程序目录>/.minecraft",
  "selected_account": "",
  "selected_version": "",
  "api_config": { "base_url": "", "is_littleskin": false },
  "authlib_injector_path": "",
  "microsoft_client_id": "",
  "download_source": "mirror",
  "curseforge_api_key": "",
  "enable_animations": true,
  "java_runtime_paths": {},
  "advanced_enabled": false,
  "advanced": {
    "memory": { "mode": "auto", "xms": "", "xmx": "" },
    "gc": { "mode": "auto", "tuning": "" },
    "jvm_args": "",
    "game_args": "",
    "pre_launch": { "text": "", "wait": false },
    "priority": "normal",
    "gpu": "off",
    "window": { "width": "", "height": "" }
  },
  "version_overrides": {}
}
```

字段说明：

| 字段 | 类型 | 说明 |
|---|---|---|
| `java_path` | string | 指定 Java 可执行文件；空=自动检测 |
| `jvm_args` | string | 旧版 JVM 参数，仅在 `advanced_enabled=false` 时生效 |
| `extra_game_args` | string | 旧版额外游戏参数，同上 |
| `set_chinese_on_first_launch` | bool | 首次启动某实例时把 `options.txt` 的 `lang` 设为 `zh_cn` |
| `launcher_language` | `zh_CN` / `en_US` | 界面语言，重启生效 |
| `theme` | `deep_blue` / `black` / `white` | 主题 |
| `game_window_title` | string | 游戏窗口标题模板，空=不改；占位符见 7.15 |
| `minecraft_directory` | string | 游戏根目录 |
| `selected_account` | string | 当前账号名 |
| `selected_version` | string | 当前实例名 |
| `api_config.base_url` | string | 第三方（Yggdrasil）API 根地址 |
| `api_config.is_littleskin` | bool | 一键填 LittleSkin |
| `authlib_injector_path` | string | authlib-injector JAR 路径 |
| `microsoft_client_id` | string | 空=内置公共 Client ID |
| `download_source` | `mirror` / `official` | 下载源 |
| `curseforge_api_key` | string | 空=走免 Key 公共通道 |
| `enable_animations` | bool | 界面切换动画 |
| `java_runtime_paths` | map<int,string> | 已安装 Java 运行时：大版本 → 路径 |
| `advanced_enabled` | bool | 高级参数总开关 |
| `advanced.*` | 见 6.7 | 全局高级参数 |
| `version_overrides` | map | 实例级三态覆盖 |

内置公共 Microsoft Client ID：`c36a9fb6-4f2a-41ff-90bd-ae7cc92031eb`。

## 5.4 `accounts.json`

```json
{
  "accounts": [
    {
      "type": "offline",
      "name": "Steve",
      "uuid": "离线UUID",
      "avatar": ""
    },
    {
      "type": "microsoft",
      "name": "玩家名",
      "uuid": "32位无横线UUID",
      "access_token": "",
      "refresh_token": "",
      "expires_at": 0,
      "avatar": ""
    },
    {
      "type": "thirdparty",
      "name": "玩家名",
      "uuid": "32位无横线UUID",
      "access_token": "",
      "api": "https://littleskin.cn/api/yggdrasil",
      "avatar": ""
    }
  ]
}
```

- 离线 UUID：`md5("OfflinePlayer:" + name)` 并置版本位为 3、变体位为 0（标准 Java UUID v3 规则）。
- 头像：优先下载皮肤并裁出头部（8x8 面部 + 8x8 帽子层，放大到 40x40，最近邻）；无皮肤时画「屏障方块」样式占位；离线账号固定屏障头像。
- 多角色：同一第三方账号下有多个 profile 时，允许一次多选，每个角色生成一张独立卡片。

## 5.5 `versions.json`

```json
{ "versions": ["1.20.1", "Fabric-1.20.1", "整合包A"] }
```

用于保存显示顺序与登记；实际列表以 `versions/` 目录为准（两者取并集），因为其它启动器可能直接建目录。

## 5.6 实例映射（写入 config）

```json
{
  "modpack_instances": {
    "整合包A": {
      "dir": "versions/整合包A",
      "launch_version": "fabric-loader-0.15.11-1.20.1",
      "mc_version": "1.20.1"
    }
  }
}
```

> 若 Axolotl 已有等价结构，映射到它，不要新增重复概念。

# 第 6 章 功能规格（逐页）

## 6.1 启动页

三栏布局：账号（弹性 1）｜版本（弹性 1）｜启动与日志（弹性 2）。

**账号列**
- 标题「账号」+ 右上角删除按钮（删除当前选中账号，需确认）。
- 账号卡片：40x40 头像 + 玩家名 + 类型标签（`离线` / `正版` / `第三方 · LittleSkin` 等）。选中卡片高亮描边。
- 底部三个按钮，纵向铺满：`添加正版账号` / `第三方登录` / `添加离线账号`。
- 添加正版：微软设备码流程（见 7.2.3），弹窗展示大号用户码、验证地址、「打开浏览器」按钮、状态文字，可取消。
- 添加离线：输入玩家名，校验 3–16 位、仅 `[A-Za-z0-9_]`，重名拒绝。
- 第三方登录：表单含 API 地址、用户名、密码（不保存）、authlib-injector JAR 路径（可选）、勾选「设为 LittleSkin，自动填写信息」。有密码时走 Yggdrasil 认证并拉取角色列表；无密码时按离线 UUID 处理。多角色可多选。

**版本列**
- 标题「版本」+ 右侧刷新按钮。
- 列表项显示：实例名、真实游戏版本、加载器（Fabric/Quilt/Forge/NeoForge + 版本）、健康状态点。
- 每 2 秒静默对比目录变化并自动刷新；刷新时保持当前选中不丢失。
- 点击选中即写入 `selected_version`。

**右侧**
- 大标题「启动游戏」+ 右上角「停止全部」。
- 两行信息：`账号：…`、`游戏版本：实例名 · 需要 Java N`。
- 巨型主按钮：`启动游戏`（高 76，字号 20）。启动中变为 `...正在启动游戏...\n[再次按下取消此次启动]`（红色）；已运行时变为 `退出游戏`（红色）。
- 进程行：下拉选择进程 + `清空`（清当前日志显示）+ `清除已关闭`。
- 日志区：等宽字体、深色 `log_bg`、自动滚动；每 15ms 泵出后台队列，单帧最多处理 200 条且最多占用 8ms，防止刷日志卡死。
- 异常退出条：仅当当前进程异常退出时出现：`检测到游戏异常退出（错误码 N）` + `打开日志` + `智能分析`。
- 多开：每次启动新建一个进程分组与独立日志页；下拉可切换；进程标题显示 `版本 (PID xxx)` / `版本（启动中）` / `版本（已退出）`。

**启动前置校验（按顺序，失败即中止并给出可操作提示）**
1. 已选账号、已选版本。
2. 版本 JSON 健康检查：损坏 → 提示并引导到「管理版本」补全。
3. Java 定位：命中 `java_path` → 版本要求 → `java_runtime_paths` → 自动扫描；仍缺失 → 弹「需要 Java N」对话框，提供「自动下载安装」。
4. 加载器主类修复（防乱码/被改坏）。
5. 核心加载器库缺失检查（Fabric/Quilt 的 loader 库、Forge/NeoForge 关键库）；缺失则自动补全一次，仍缺则提示用同加载器版本重装。
6. 启动前命令（若配置）。
7. 拼装命令并启动，接管 stdout/stderr，逐行写日志与落盘。
8. 进程退出后：若异常（非 0 且非用户主动结束）标记 `abnormal` 并显示分析入口。

## 6.2 联机页

顶部两个子页签：`陶瓦联机` / `恒星映射`。

### 6.2.1 陶瓦联机（Terracotta）

- 版本固定 `0.4.2`，资源名 `terracotta-0.4.2-<平台>-<架构>-pkg.tar.gz`；平台 `windows/macos/linux/freebsd`，架构 `x86_64/arm64/loongarch64/riscv64`（按当前机器映射）。
- 下载源：GitHub 官方 Release 优先，失败切 Gitee 镜像。下载展示百分比；解压到 `.LCL/terracotta/`；解压必须防路径穿越（tar 使用安全过滤器 / 逐条校验目标路径在目录内）。
- 状态机：未安装 → 「下载客户端」；已安装 → 「启动联机」；运行中 → 「停止联机」+ 房间卡片。
- 启动：`terracotta --hmcl <port_file>`，工作目录 `.LCL/terracotta/`，隐藏控制台窗口；最多等待 15 秒读取端口文件 JSON 的 `port`（整数 > 0）。失败给出「启动超时」。
- 启动成功后每 800ms 轮询 `http://127.0.0.1:<port>/state`；连续 5 次失败判定进程已退出，界面复位并提示。
- 房间码格式：`U/XXXX-XXXX-XXXX-XXXX`（34 进制字符集，排除易混字符）。输入校验失败提示格式；支持粘贴带空格、小写。
- 「创建房间」→ `POST /state/scanning`（带 `player`）；扫描 90 秒无果提示「请先进入存档并对局域网开放」，并调 `/state/ide` 复位。
- 「加入房间」→ `POST /state/guesting`（`room`、`player`）。
- 状态映射（文案必须覆盖）：
  - `waiting`：待机中，可创建或加入
  - `host-scanning`：正在扫描本机 Minecraft 端口
  - `host-starting`：正在创建房间
  - `host-ok`：房间已就绪，把房间码发给好友
  - `guest-connecting` / `guest-starting`：正在加入（可显示 NAT 难度：UNKNOWN/EASIEST/SIMPLE/MEDIUM/TOUGH → 未知/简单/较简单/中等/较难）
  - `guest-ok`：已加入；有直连地址则显示
  - `exception`：按 type 0–5 显示具体原因（房主连不上 / 连接中断 / 加入方组件崩溃 / 房主组件崩溃 / 房主退出存档 / 协议错误请更新客户端）
- 「停止联机」：先 `POST /state/ide`，再异步 `GET /panic?peaceful=true`（失败不报错），2.5 秒后若进程仍存活则强杀；界面立即复位。
- 「复制房间码」：复制到剪贴板并提示。

### 6.2.2 恒星映射（StellarFRP）

- 账号：用户名 + 密码登录，保存 token 与账号（密码不保存）；支持自动签到（每日一次）与签到状态展示；展示流量（已用/总量，进度条 + 人类可读单位）。
- 隧道：拉取隧道列表，显示名称与在线状态；可选择后连接。
- FRPC 客户端：
  - 资源站列表接口取文件名；**只接受当前平台+架构精确匹配**的包，绝不回退到其它平台；列表不可用时用内置兜底文件名表（windows/darwin/linux × amd64/386/arm64）。
  - 下载到 `.LCL/stellarfrpc/`，校验文件头（zip 为 `PK`，gzip 为 1f 8b），识别到 HTML 反爬页面必须判失败并重试（最多 3 次，退避 1s/2s）。
  - 解压只需其中的 `StellarFrpc(.exe)`，解压到固定目录，非 Windows 置 0755；小于 512KB 视为不完整。
  - 连接前先执行 `StellarFrpc -v` 探活（10 秒超时）；退出码非 0 或无输出 → 提示「客户端无法运行：文件不完整或被杀毒软件拦截」。
- 连接：`StellarFrpc -u <token> -t <隧道ID> -d`，隐藏控制台；实时转发输出到日志。
- 输出识别：包含「隧道启动成功」或 `start proxy success` → 状态「已连接」并显示公网地址；提示本地端口未监听时提醒先对局域网开放。
- Token 失效（含「无效的token / invalid token」）→ 用已保存账号密码自动重登一次并重连；再失败则提示重新登录；手动断开后不得自动重连。
- 断开：终止子进程，界面复位，输出写 `stellarfrpc/last_run.log`。

## 6.3 下载页

顶部 5 个子页签：`游戏下载` / `导入整合包` / `下载整合包` / `模组下载` / `光影下载`。
右侧常驻 270px「任务列表」：显示所有任务（不限子页），每条含名称、状态（等待下载/下载中 N%/已完成/失败/已取消）与删除按钮；删除在下载中的任务走「请求取消」。

### 6.3.1 游戏下载

- 版本类型筛选：`正式版` / `测试版` / `远古版本` / `愚人节版`。愚人节版识别：已知 ID 集合 + `type=snapshot` 且发布日期为 04-01。
- 游戏版本下拉：按类型过滤，默认选中第一个。
- Mod 加载器下拉：`原版` / `Fabric` / `Quilt` / `Forge` / `NeoForge`；加载器版本列表异步获取（走当前下载源；失败可重试，不阻塞界面）。
- 版本名输入：默认值规则——原版=游戏版本；有加载器=`<游戏版本>-<加载器显示名>`。必须校验：非空、≤64 字符、不允许 `\ / : * ? " < > |`、不允许 `.`/`..`、不能是 Windows 保留名（CON/PRN/AUX/NUL/COM1-9/LPT1-9）；同名任务未完成时拒绝。
- 选择 Fabric 时显示「下载 Fabric API」复选（默认勾选）+ 版本下拉（按游戏版本查 Modrinth，异步）；说明文字「许多 Fabric 模组都需要此前置」。
- 「加入下载队列」→ 追加任务；队列区显示 `名称 — 状态`。
- 「开始下载」：顺序执行全部非完成、非删除任务；执行中可追加任务。
- 每个任务：
  1. 安装原版游戏（版本 JSON、客户端 jar、libraries、assets、logging 配置）。
  2. 安装加载器（若选），安装后按用户版本名重命名（含 JSON `id`、`jar` 字段修正，以及其它版本 JSON 中指向旧名的 `inheritsFrom` 同步）。
  3. 下载 Fabric API（若勾选）到该实例 mods 目录，校验大小/哈希。
  4. 进度合成：按阶段赋权（准备 0–6%，libraries 6–60%，assets 60–94%，java 94–99%），保证进度单调不回退；库/资源阶段按文件计数节流上报（≥100ms 一次）。
  5. 失败且当前为镜像源 → 自动切官方源重试一次，成功或失败后恢复原下载源。
  6. 取消/失败 → 删除本次新建的版本目录（任务开始前已存在的目录不得删除）。
- 取消：
  - 「取消下载」：取消全部，立即把所有未完成任务标为已取消，后台收尾，界面不阻塞。
  - 删除单个任务：只取消该任务，**不得设置全局取消标记**（不得影响其它正在进行的下载）；打断该任务活跃的 HTTP 流以尽快退出。
  - 取消后清理 `.part` 与半成品目录。
- 进度 UI：总进度条 + 「当前步骤 + 文件计数」。
- 完成汇总：成功 N/M、取消、全失败三种提示，取消时不弹成功框。

### 6.3.2 导入整合包

- 支持 `.mrpack`（Modrinth）与 CurseForge `.zip`；也支持把文件拖到页面任意位置导入（拖入时高亮提示）。
- 类型识别按压缩包内容而非扩展名：含 `modrinth.index.json` → mrpack；含 `manifest.json` 且 `manifestType=minecraftModpack` → CurseForge。
- 导入流程：
  - 填写实例名（默认取文件名去扩展名，做同名去重）；可选模组列表（mrpack 的可选文件）以多选方式呈现。
  - 安装原版到游戏根目录；安装整合包指定的加载器**精确版本**（不得装最新版）；部署 overrides / client-overrides（逐条校验目标路径在实例目录内，防路径穿越）。
  - 下载 manifest 中全部 mod 到实例 `mods/`；失败项记录为「缺失 Mod」并在完成后汇总提示（最多列 10 个）。
  - 完成后写入实例映射、`versions.json`，进度 100%。
- CurseForge 免 Key 通道（按序尝试，成功即用）：
  1. `https://api.curse.tools/v1/cf/mods/<pid>/files/<fid>/download-url`
  2. `https://mod.mcimirror.top/curseforge/v1/mods/<pid>/files/<fid>/download-url`
  3. `https://api.curseforge.com/v1/mods/<pid>/files/<fid>/download-url`（需用户 Key）
  下载结果必须校验 `Content-Length` 与实际字节数；不符视为失败并计入缺失。
- 取消导入：中断网络，清理半成品，界面复位。
- 完成提示：`导入完成：<实例名>`，附缺失 Mod 数量与清单摘要。

### 6.3.3 下载整合包 / 模组 / 光影（商店视图）

三个子页共用一套「商店」组件，仅项目类型不同（`modpack` / `mod` / `shader`）。

- 数据源：`Modrinth` 与 `CurseForge` 双源切换按钮；搜索框 + 搜索按钮（回车亦可）；分页「加载更多」。
- 搜索：请求带来源与查询序号；返回时若来源或查询已变化则丢弃（防竞态）；查询结果缓存 3–5 分钟。
- 卡片：项目图标（异步加载、内存+磁盘缓存、失败用首字母占位）、标题、作者、简介、下载量、关注数、支持的加载器/游戏版本标签。
- 详情：点击进入项目详情，展示描述（Markdown 渲染或纯文本+分段）、版本列表（按发布日期倒序）、版本标签（游戏版本、加载器、文件名、大小、发布日期）、依赖（required 依赖项目名可点击跳转）。
- 游戏版本筛选：从项目可用版本聚合出芯片按钮，单选过滤；切换过滤时先清空旧列表再分批渲染（每批 8 条，逐帧插入，避免卡顿）。
- 下载位置：
  - 整合包：填写新实例名 → 走 6.3.2 导入流程。
  - 模组：列出本地实例中「游戏版本匹配 + 加载器匹配（Quilt 兼容 Fabric）」的实例，按钮文案 `实例名（加载器）`；下载到该实例 `mods/`。
  - 光影：同样列出实例，下载到该实例 `shaderpacks/`。
  - 若没有匹配实例，明确提示「没有匹配的实例，请先安装对应版本」。
- 下载文件：
  - 首选文件（primary）；CurseForge 无直链时用 6.3.2 的免 Key 通道换取。
  - 必须校验：`size`（响应 Content-Length 与声明大小）与可用哈希（`sha1` / `sha512`）；校验失败删除临时文件并报错。
  - 写入 `.part` → 校验 → 原子重命名。
- 依赖提示：详情页展示 required 前置模组；允许一键跳转到前置项目。
- 图标缓存：磁盘缓存目录 `.LCL/icon_cache`，按 URL 哈希命名；容量上限（如 300 个）后按最近最少使用清理。

### 6.3.4 任务列表与队列一致性（重点）

- 任务数据结构：`{ id, version, loader, name, status, removed, pending_remove, fabric_api, pre_dirs }`。
- 队列列表（Listbox 等价物）只显示「未删除」任务，且顺序与任务列表过滤后的顺序严格一致。
- 任何按行操作（改文字、删行、取选中）都必须用「过滤后的可见列表」定位，禁止用全量任务列表下标直接操作 UI（这是最常见的错位来源）。
- 任务完成后，已删除任务从内存列表剔除，但不得影响剩余任务的行号。

## 6.4 管理版本页

- 卡片列表：实例名（大号）、状态标签（可用/JSON损坏/库文件缺失，分别用绿/红/黄）、真实版本、加载器版本。
- 排序：自然排序倒序（`1.20.10` 在 `1.20.9` 之前）。
- 选中后启用底部按钮：`重命名` / `删除` / `打开版本文件夹` / `打开MOD文件夹`（该实例存在 mods 才启用）/ `管理模组` / `补全文件`。
- 重命名：
  - 校验新名字法（同 6.3.1 命名规则）与目标不存在。
  - 重命名目录；重命名目录内 `<旧名>.json` / `<旧名>.jar`；更新 JSON 的 `id` 与 `jar`。
  - **同步所有其它版本 JSON 中 `inheritsFrom == 旧名` 的引用。**
  - **同步 `versions.json`、`modpack_instances` 的键、`version_overrides` 的键、`selected_version`。**
  - 任何一步失败尽量回滚目录与文件名。
- 删除：二次确认（提示会删除整个版本目录）；删除后从 `versions.json`、`modpack_instances`、`version_overrides` 移除，并清空 `selected_version`（若指向它）。
- 补全文件：后台校验 libraries/assets/客户端 jar 缺失并补齐；镜像失败自动切官方源重试；完成/失败都有明确结果。

## 6.5 模组管理（实例内）

- 入口：管理版本 → 管理模组。
- 扫描两个目录：`<实例>/mods`（启用）与 `<实例>/mods_disabled`（禁用）。
- 卡片：模组名（去 `.jar`）、文件大小、启用/禁用状态、项目图标与标题（若能识别）。
- 启用/禁用 = 在 `mods` 与 `mods_disabled` 之间移动文件；目标同名则报错不覆盖。
- 检查更新：
  1. 计算每个启用模组的 SHA-1。
  2. `POST https://api.modrinth.com/v2/version_files`（`{hashes, algorithm:"sha1"}`）识别本地文件对应的版本与项目。
  3. `POST https://api.modrinth.com/v2/version_files/update`，附加 `loaders`（该实例加载器族，Quilt 兼容 Fabric）与 `game_versions`（实例真实 MC 版本）取最新版。
  4. 有更新则展示「当前版本 → 新版本」、文件名、大小；无更新提示「全部模组均为最新版本」。
  5. 一键更新：逐项下载（校验 size/哈希）→ 替换旧文件 → 删除旧文件（文件名不同才删）。
- 右键卡片：跳转到「下载 - 模组下载」并打开该项目的详情页（强制切到 Modrinth 源）。
- 全流程异步，按钮防重入。

## 6.6 个性化页

- 主题：三个按钮（深蓝/黑色/白色），选中态高亮；点「应用」后全量重绘当前界面并持久化。
- 游戏窗口标题：输入框 + 占位符说明（见 7.15）；空=不改。
- 「启用界面切换动画」复选。
- 语言下拉：简体中文 / English（提示重启生效）。
- 底部：`应用`（主按钮）/ `恢复默认`（二次确认）。
- 恢复默认：主题 deep_blue、标题空、动画开、语言 zh_CN，并立即生效。

## 6.7 设置页

垂直滚动表单，分组如下。

**基础**
1. `Java 路径`：输入框 + 浏览按钮；提示「留空则自动检测；Forge/NeoForge 安装也需要 Java」。
2. 旧版参数区（仅 `advanced_enabled=false` 时显示）：
   - `JVM 参数`（默认 `-Xmx4G -Xms1G`）
   - `智能设置` 按钮：打开硬件探测 + 内存滑条对话框（第 7.5 节），应用后回填 JVM 参数。
   - `额外游戏参数`
   - 说明：以上为旧版参数，仅在未启用高级参数时生效。
3. `游戏目录`：输入框 + 浏览（目录选择）+ 「打开目录」。
4. `微软 Client ID`：留空用内置。
5. `authlib-injector 路径`。
6. `CurseForge API Key`：留空用公共代理。
7. `下载源`：下拉 `国内镜像（推荐）` / `官方源`。**保存后必须立即调用运行时切换，不得只写配置文件。**
8. `首次启动游戏时把游戏语言设为中文`。
9. 提示文字：启动页「智能分析」使用 LogShare 免费接口，日志自动脱敏并生成分享链接，无需 Key。

**高级参数（勾选启用后展开）**

- 作用域切换：`全局设置` / `版本独立`。版本独立时，先选实例，再逐组设置。
- 8 个分组，版本独立模式下每组三态：`跟随全局` / `启用并自定义` / `禁用`（禁用≠留空，表示明确不附加）：
  1. 内存：自动（按第 7.5 节计算并显示建议值）/ 自定义 Xms、Xmx
  2. GC：自动 / G1 / ZGC（显示所需 Java 版本；不满足时黄色警告）
  3. JVM 参数（附加，位于 Java 与主类之间）
  4. 游戏参数（主类之后）
  5. 启动前命令：命令文本 + 「等待执行完成」复选
  6. 进程优先级：普通 / 高（仅 Windows）
  7. 显卡偏好：关闭 / 高性能（仅 Windows，写注册表）
  8. 窗口尺寸：宽、高（留空不注入）
- 实时预览：底部显示最终命令行（JVM 段 / 游戏段分色），可「刷新预览」。
- 校验（保存前必须执行，不通过禁止保存）：
  - Xmx 不得超过物理内存；超过物理内存 70% 给黄色警告但不阻止。
  - **Xms 不得大于 Xmx**（红色错误，阻止保存）。
  - 若 JVM 参数区出现以 `--` 开头的游戏参数（如 `--width`），红色错误并提示移到游戏参数区。
  - GC 所需 Java 不满足：警告（不阻止）。
- 保存：
  - 持久化全部字段；同步运行时下载源；确保游戏目录存在且结构完整（失败要展示错误，**禁止 `try{...}catch{}` 静默吞掉**）。
  - 成功提示「设置已保存」。

## 6.8 关于页

居中展示：闪电图标（96px）、产品名、`版本 1.0.1 · Rust + <前端框架>`、简介、开发者：`wengdows（策划）· traeAI（代码）`、GitHub 按钮、`检查更新` 按钮、状态文字。

自更新流程：
1. 请求 `https://api.github.com/repos/wengdows/Lightning-Craft-Launcher/releases/latest`（仓库地址按实际项目改）。
2. 404 → 「未找到仓库或还没有发布」；403/429 → 「访问频率受限，请稍后再试」。
3. 比较版本号（按数字段比较，缺位补 0）；不新 → 「此版本已是最新（vX）」。
4. 选择更新资产：
   - 运行形态为源码：优先 `.py`/脚本资产；运行形态为可执行：优先 `.exe`。
   - 先按扩展名优先级，再按「是否主程序」（名称归一化后包含 `lightningcraftlauncher` 为优先）。
   - 排除 `dllfix`、`runtime-dlls` 等附属工具。
5. 下载到临时目录，校验非空与 Content-Length；完成后提示「下载完成，正在准备重启」。
6. 应用更新：
   - 若游戏正在运行：提示「更新将在游戏结束后自动应用并重启」，游戏退出后执行。
   - Windows EXE：写一个批处理，等待当前 PID 退出 → 复制新文件覆盖 → 启动新程序 → 自删批处理。
   - 源码运行：写辅助脚本，等待退出 → 替换 → 启动 → 清理。
   - 替换前清理现场（关闭日志文件句柄、停止子进程），避免文件占用失败。

## 6.9 全局对话框规范

- 统一为应用内浮层：标题栏（标题 + 关闭 ×）、内容区、底部按钮行（主按钮在右）。
- `alert` 支持 info / warn / error 三种语义色。
- `confirm` 破坏性操作按钮用危险色。
- `ask_text` 单输入；`ask_multi_choice` 多选（带全选/全不选）。
- 所有对话框禁止阻塞主线程；长任务对话框必须可取消。

# 第 7 章 核心算法与规则（必须逐条实现）

## 7.1 Java 需求判定

1. 读取实例版本 JSON 的 `javaVersion.majorVersion`；若当前 JSON 没有，沿 `inheritsFrom` 向上最多 6 层；命中即返回。
2. 父链查找需防御：父名必须是合法单段目录名、不得循环、JSON 必须是对象；异常直接跳出走第 3 步。
3. 回退规则（仅当 JSON 无声明时）：
   - 老式快照 `^(\d{2})w\d{2}`：年份 ≤20 → 8；≤23 → 17；≤25 → 21；否则 25。
   - 新版本号 `26.x` 及以上 → 25。
   - `1.x`：minor ≤16 → 8；minor ≤20 且非「20.5+」→ 17；其余 → 21。
   - 非 `1.x` 的远古版本 → 8。
   - 无法解析 → 17。
4. 32 位 Java：Xmx 上限 1024MB，Xms 上限 512MB，并在 UI 提示「32 位 Java 最多约 1GB」。

## 7.2 Java 查找与安装

### 7.2.1 查找顺序
1. 配置 `java_path`。
2. 该实例要求的大版本在 `java_runtime_paths` 中的记录，且文件存在、可执行。
3. `minecraft_directory/runtime/<component>/.../bin/java(.exe)`（Mojang 运行时）。
4. 自动扫描：环境变量 `JAVA_HOME`、Windows 注册表 `SOFTWARE\JavaSoft\*`、常见安装目录（`Program Files\Java`、`Program Files\Eclipse Adoptium`、`Program Files\Zulu`、`Program Files\Microsoft\jdk-*`）、`PATH` 中的 `java`。
5. 每个候选都要执行 `java -version` 解析大版本（超时 5 秒），并记录来源优先级（显式配置 > 运行时目录 > 扫描）。

### 7.2.2 校验
- 必须校验「能跑」而非「文件存在」：执行 `-version`，读取 stderr 中的 `version "N`。
- 32 位判定：`-XshowSettings:properties -version` 输出含 `sun.arch.data.model = 32`。

### 7.2.3 微软正版登录（设备码流程）
1. `POST https://login.microsoftonline.com/consumers/oauth2/v2.0/devicecode`，参数 `client_id`、`scope=XboxLive.signin offline_access`。
2. 响应含 `device_code`、`user_code`、`verification_uri`、`interval`、`expires_in`；UI 展示 user_code 与地址，提供打开浏览器。
3. 轮询 `POST .../token`，`grant_type=urn:ietf:params:oauth:grant-type:device_code`：
   - `authorization_pending` 继续；`slow_down` 间隔 +2 秒；其它 error 展示 `error_description`；超时提示重试。
4. 换取链：XBL → XSTS（取 `DisplayClaims.xui[0].uhs`）→ Minecraft → profile。
5. 失败文案区分：未拥有 Minecraft / 未购买 / 应用权限不足。
6. 成功后保存 `access_token`、`refresh_token`、`expires_at`；启动前若过期则用 refresh_token 静默刷新；刷新失败提示重新登录。

### 7.2.4 Java 自动安装
- 优先使用 Mojang 官方 Java 运行时清单（对应版本声明的 component，如 `java-runtime-gamma`），下载并解压到 `minecraft_directory/runtime/<component>/`。
- 安装完成记录到 `java_runtime_paths`。
- 下载走当前下载源与镜像重写；支持取消与进度。

## 7.3 实例目录与 mods / shaderpacks 解析（高优先级，历史 bug 高发）

```
game_dir(instance) =
  modpack_instances[instance].dir ? join(mc_dir, that dir) : join(mc_dir, "versions", instance)

mods_dir       = join(game_dir, "mods")
shaderpacks_dir= join(game_dir, "shaderpacks")
```

- **启动时的 `gameDirectory` 必须与上述解析结果完全一致**；否则模组、光影、存档、配置会「装了但不生效」。
- 管理页、模组管理、下载位置列表、启动前建目录，全部复用同一函数，禁止各处自行拼路径。
- 整合包实例若已有独立目录映射，以映射为准；普通版本用 `versions/<实例>`。
- 兼容旧数据：若历史上把模组放在 `mc/mods`，首次进入模组管理时可提示「发现旧版共享 mods，是否迁移到实例目录」，迁移需用户确认。

## 7.4 启动参数装配顺序

最终命令行（从左到右）：

1. Java 可执行文件。
2. 高级参数开启时：`-Xmx` / `-Xms`（先 Xmx 后 Xms）→ GC 参数（G1/ZGC + 可选微调）→ 其它 JVM 参数（用户）。
   高级参数关闭时：仅 `jvm_args` 原文拆分。
3. `-Djava.library.path=...`、`-cp` 等由版本解析生成的原生参数。
4. 主类。
5. 游戏参数：`--username --uuid --accessToken --version --gameDir --assetsDir --assetIndex --userType --versionType` 等；随后追加 `extra_game_args` 或高级「游戏参数」。
6. 窗口尺寸：若高级参数配置了宽高，追加 `--width <w> --height <h>`。
7. 前置命令：在启动游戏进程之前执行；勾选「等待」时先跑完（输出以 `[前置]` 前缀进日志），否则后台启动不等待。
8. 环境：工作目录 = `game_dir`；隐藏控制台窗口（Windows）；高优先级时设置 `HIGH_PRIORITY_CLASS`。
9. 参数拆分要安全：引号不匹配时回退按空格拆分，不得抛异常中断启动。

## 7.5 自动内存与 GC

物理内存探测：优先系统 API（Windows `GlobalMemoryStatusEx`，Linux `sysconf`），失败按 8GB 处理。

**自动内存**
```
mods   = 实例 mods 目录内 .jar 数量
modded = 有加载器 或 mods > 0

若 modded:
    xmx = 4096 + min(mods, 200) * 32
    xmx = min(xmx, 物理内存*0.6, 12288)
    xmx = max(xmx, 2048)
否则:
    xmx = max(2048, min(物理内存*0.25, 4096))

xms = max(1024, xmx // 2)
若 32 位 Java: xmx = min(xmx, 1024); xms = min(xms, 512)
```

**GC 选择**
```
Java >= 17 且 xmx >= 4096MB → ZGC
否则 → G1GC
最低 Java：g1 = 8；zgc = 15
```
不满足时：黄色警告「<GC> 需要 Java N 及以上，当前为 Java M，该参数可能无法生效」。

**内存滑条对话框**
- 展示：CPU 核心数、物理内存 GB、检测到的 Java 大版本。
- 滑条范围：1024MB – min(物理内存*0.75, 32768)，步进 256MB，默认值为自动建议 xmx。
- 实时显示「建议 X MB，约占物理内存 Y%」；接近安全上限时提示「再大容易卡顿」。
- 最终参数预览：`-Xmx… -Xms… <GC flags>`，Xms 固定为 max(512, xmx//2)。
- 三个预设：节能 / 默认 / 性能（可选），公式：
  - 节能：xmx = clamp(RAM//4, 2G, 4G)，G1 + MaxGCPauseMillis=200
  - 默认：xmx = clamp(RAM//2, 2G, 8G)，G1 + MaxGCPauseMillis=100
  - 性能：xmx = clamp(RAM-2, 4G, 16G)，G1 + ParallelRefProcEnabled + MaxGCPauseMillis=50 + G1NewSizePercent=30 + G1MaxNewSizePercent=40 + G1HeapRegionSize=8M

**校验**：Xms > Xmx 时把 Xms 收敛为 Xmx 并给出警告；设置页直接阻止保存。

## 7.6 下载源与镜像

- 运行时维护全局下载源状态；**启动时从配置初始化；设置页保存后立即切换**。
- 镜像模式下按前缀替换（必须精确匹配 host，避免误伤）：

| 官方 | 镜像 |
|---|---|
| `https://launchermeta.mojang.com` | `https://bmclapi2.bangbang93.com` |
| `https://piston-meta.mojang.com` | `https://bmclapi2.bangbang93.com` |
| `https://piston-data.mojang.com` | `https://bmclapi2.bangbang93.com` |
| `https://launcher.mojang.com` | `https://bmclapi2.bangbang93.com` |
| `https://libraries.minecraft.net` | `https://bmclapi2.bangbang93.com/maven` |
| `https://resources.download.minecraft.net` | `https://bmclapi2.bangbang93.com/assets` |
| `https://meta.fabricmc.net` | `https://bmclapi2.bangbang93.com/fabric-meta` |
| `https://meta.quiltmc.org` | `https://bmclapi2.bangbang93.com/quilt-meta` |
| `https://maven.neoforged.net/releases` | `https://bmclapi2.bangbang93.com/maven` |

- 重试：5xx / 429 自动重试 3 次，退避 0.6s → 1.2s；网络异常同样重试。
- 下载请求统一带 User-Agent（`LCL/<版本>`）；镜像 302 到高校节点时会 403 掉可疑 UA，需使用浏览器风格 UA 或按节点要求设置。
- NeoForge：官方 Maven 国内常不可达，安装器 JAR 内部的仓库地址与 Mojang 库地址需在镜像模式下改写后再执行；执行后恢复版本 JSON 中的原始 URL。
- 所有镜像替换只作用于「原版资源域名」，不得改写 Modrinth / CurseForge / 联机 API / GitHub 等第三方地址。

## 7.7 下载队列状态机

```
任务: 等待中 → 下载中 → (已完成 | 失败 | 已取消)
```

规则：
- 只有「未删除且未完成/未取消」的任务会被执行。
- 单个任务取消：加入任务级取消集合 + 打断该任务当前 HTTP 流；**不污染全局取消状态**。
- 全局取消：设置全局标记，打断所有活跃下载；所有等待/下载中任务置「已取消」；线程退出后清理半成品。
- 取消标记必须在每次新批次开始时重置。
- UI 与后台共享任务列表时，后台读取需快照，避免并发修改。
- 进度只在阶段内前进，不允许回退；多任务总进度按「已完成任务数 + 当前任务权重」合成。

## 7.8 下载完整性校验（强制执行）

- 所有资源下载先写 `<目标>.part`，成功后原子替换。
- 校验项：
  - `Content-Length` 与实际接收字节数一致。
  - 声明大小（size / fileLength）一致。
  - 声明哈希（sha1 / sha512）一致；二者都有时优先 sha512。
- 任一不符：删除 `.part`，抛出「下载文件大小/哈希校验失败，请重新下载」。
- 例外：更新包、联机客户端等无哈希来源的文件，至少校验非空与文件头魔数。

## 7.9 版本健康检查与补全

- JSON 损坏判定：文件缺失（视为可由安装补全，不算损坏）/ 空文件 / 无法解析 / 不是对象 / 缺少有效 `id` / 父版本断链 / 父链循环 / 层级过深 / 无父版本时缺 `mainClass` 或 `libraries`。
- 库缺失：沿 `inheritsFrom` 收集 libraries；每条按 `downloads.artifact.path` 或 Maven 坐标推导相对路径；跳过不适用于当前系统（rules）的条目；native 库单独判定。
- 加载器核心库：Fabric/Quilt 的 `net.fabricmc:fabric-loader` / `org.quiltmc:quilt-loader` 缺失时，启动必报「找不到主类」，必须单独检查。
- 补全：调用安装流程重装该版本（只补缺失文件，不覆盖用户修改）；补全前记录进度回调；镜像失败切官方；完成后二次校验。
- 主类修复：已知加载器主类被写成乱码/错误类名时，按规范值修正并落盘（原子写）。

## 7.10 重命名 / 删除一致性

见 6.4。补充：
- 重命名后必须刷新启动页选中项与版本下拉、设置页版本下拉、下载位置列表。
- 删除必须关闭该实例正在被占用的日志句柄（Windows 下不关闭会删不掉）。
- 所有写 JSON 的操作使用 `.tmp + fsync + rename`。

## 7.11 模组更新检查

见 6.5。补充：
- 只对「启用」的模组检查。
- 加载器族：Quilt 实例同时匹配 `fabric`；其它按精确加载器。
- 游戏版本使用实例真实 MC 版本（来自 `inheritsFrom` 或映射的 `mc_version`），不是实例显示名。
- 识别不到的本地模组保持原样，不给「更新」按钮。
- 更新下载必须校验 size / hash；替换失败要保留旧文件。

## 7.12 整合包导入

见 6.3.2。补充：
- `.mrpack` 的 `modrinth.index.json` 中 `files[].downloads` 数组按顺序尝试；`env.client` 为 `unsupported` 时跳过。
- CurseForge `manifest.json` 的 `overrides` 字段可能不是 `overrides`，需按实际值读取；`client-overrides` 后覆盖。
- 加载器 ID 解析：`fabric-0.15.11` / `forge-1.20.1-47.2.0` / `neoforge-20.4.237`；Forge 的写法可能带 MC 版本前缀，要去重。
- 安装加载器必须用整合包声明的精确版本。
- 实例目录内自带 `mods/`、`config/`、`shaderpacks/` 等由 overrides 提供，不得重复下载覆盖。

## 7.13 日志、崩溃分析与分享

- 游戏日志：逐行读取子进程输出，UTF-8 优先，失败回退 GBK（Windows 中文环境）；每行加时间戳；同时写内存视图与磁盘文件。
- 启动器日志：异常堆栈写入 `launcher.log`；进程级崩溃（原生库/Tk 等价物）写入 `crash.log`。
- 日志超长裁剪（用于 AI/上传）：保留「错误关键字行」+「末尾 200 行」，各分配预算，确保尾部截断不会把错误行全部丢掉。
  - 错误关键字：error, exception, caused by, fatal, crash, failed, unable, no such, not found, mixin, conflict, outofmemory, stacktrace, 报错, 错误, 异常, 失败, 崩溃, 不兼容, 缺少。
- 智能分析（LogShare）：
  - `POST https://api.logshare.cn/v1/log`，body：
    ```json
    {
      "files": [{ "name": "latest.log", "content": "<清洗后的日志>" }],
      "source": "LightningCraftLauncher/1.0.1",
      "metadata": [
        { "key": "launcher", "value": "Lightning Craft Launcher", "label": "启动器" },
        { "key": "version", "value": "<实例名>", "label": "Minecraft 版本" },
        { "key": "loader", "value": "<加载器>", "label": "加载器" }
      ]
    }
    ```
  - 上传前清洗：去掉 `#` 头注释、去掉 `[HH:MM:SS] ` 前缀、丢弃空行；内容超 8MiB 先裁剪。
  - 响应解析出 `insight`（标题、识别版本、problems、information）与分享链接；展示分享链接为可点击文本（7 天有效）。
  - 失败区分网络错误 / HTTP 错误 / 服务端返回异常，并展示可读原因。

## 7.14 游戏窗口标题注入（Windows）

- 模板占位符：`{player}` 玩家名、`{version}` 实例名、`{real_version}` 实际游戏版本、`{account_type}` 账号类型、`{launcher}` 启动器名。
- 进程启动后按 PID 枚举顶层窗口，找到可见窗口后调用 `SetWindowTextW`。
- 若模板为空：不改。
- 需要在窗口创建后重试若干次（最多约 20 秒），失败静默（不影响启动）。
- 非 Windows：不注入，配置项保留但灰显说明。

## 7.15 显卡偏好与优先级（Windows）

- 高性能显卡：写 `HKCU\Software\Microsoft\DirectX\UserGpuPreferences`，以 Java 可执行文件完整路径为值名，值 `GpuPreference=2;`。
- 处理失败返回可读错误；非 Windows 提示手动设置。
- 高优先级：`CreateProcess` 使用 `HIGH_PRIORITY_CLASS`（0x00000080）。

## 7.16 进程关闭

- 关闭游戏：优先「优雅关闭」——Windows 向该 PID 的可见顶层窗口 `PostMessage WM_CLOSE`；POSIX `SIGTERM`。
- 发出后等待最多 8 秒；仍未退出 → `taskkill /F /T /PID`（Windows）或 `kill -9`（POSIX）强杀进程树。
- 启动阶段（进程未创建）取消：设置取消标记，并打断阻塞中的网络请求，避免卡在「正在取消」。
- 退出启动器：
  - 若游戏在运行：确认「关闭会一并结束游戏进程」。
  - 结束所有游戏进程（优雅 + 超时强杀）。
  - **停止联机子进程**：陶瓦（`/state/ide` → `/panic?peaceful=true` → 2.5s 强杀）、FRPC（`stop` 终止）。
  - 停止后台线程、关闭日志句柄、删除临时文件。
  - 更新应用场景同样必须先清理，否则文件占用导致替换失败。

## 7.17 自更新（见 6.8）

- 版本比较：提取数字段，缺位补 0，逐段比较。
- 资产选择排序键：`(扩展名优先级, 是否主程序)` 的二元组，避免加权相加造成并列错选。
- 主程序识别：文件名去除非字母数字后包含 `lightningcraftlauncher`。
- 下载到临时目录，校验非空；失败删除半成品。

## 7.18 路径与输入安全（必须）

- 版本名 / 实例名：白名单校验（见 6.3.1），且解析后的目录必须直接位于 `versions/` 下。
- 解压：zip 逐条校验 `join(dest, entry)` 在目标目录内；tar 使用安全解压（拒绝绝对路径、`..`、符号链接逃逸），或逐条 `extractfile` 后按 basename 写入。
- 整合包 overrides：逐条校验目标路径在实例目录内。
- URL：只允许 `http/https`；重定向后仍校验协议。
- 命令：启动前命令使用 shell 执行属于用户显式输入，需在设置页标注风险；不要拼接进 JVM 参数。
- 配置导入/拖放：不信任文件名，先落临时目录再识别。

# 第 8 章 Rust 工程落地要求

## 8.1 架构（按 Axolotl 现状适配，不要照搬）

建议模块划分（名称可随仓库调整）：

```
src/
├─ config/        # 配置读写、schema 迁移、原子落盘
├─ auth/          # 离线 / 微软设备码 / Yggdrasil + authlib-injector
├─ java/          # 探测、版本判定、运行时安装
├─ version/       # 版本 JSON 解析、inheritsFrom、健康检查、重命名/删除
├─ install/       # 原版/加载器安装、整合包导入、补全
├─ launch/        # 参数装配、进程管理、日志接管、窗口标题、GPU/优先级
├─ download/      # 统一下载器（镜像、重试、校验、进度、取消）
├─ store/         # Modrinth / CurseForge 客户端与缓存
├─ mods/          # 模组扫描、启停、更新检查
├─ multiplayer/   # Terracotta、StellarFRP
├─ update/        # 自更新
└─ ui/            # Tauri commands + events（或现有前端桥接层）
```

## 8.2 并发与事件

- 所有阻塞任务放入 `tokio::spawn_blocking` 或专用线程池；命令层只做参数校验与派发。
- 任务句柄集中管理：`HashMap<TaskId, CancellationToken>`；取消即触发 token 与流关闭。
- 进度通过事件推送到前端，节流 ≥100ms；事件负载包含 `task_id`、`stage`、`current`、`total`、`percent`、`message`。
- 前端不得轮询后台内存；状态由后端权威维护。

## 8.3 错误模型

- 使用 `thiserror` 定义领域错误：`ConfigError`、`JavaError`、`InstallError`、`LaunchError`、`DownloadError`、`AuthError`、`StoreError`、`MultiplayerError`、`UpdateError`。
- 所有错误必须携带「用户可读原因 + 技术细节」两层；UI 展示用户可读原因，日志记录完整链（`tracing::error!`）。
- 禁止 `unwrap()`/`expect()` 处理 IO、网络、JSON、子进程。
- 用户可见错误禁止出现英文堆栈；技术细节折叠或写入日志文件。

## 8.4 日志

- `tracing` + 每日滚动文件，默认 INFO，调试模式 DEBUG。
- 关键事件必须记录：启动参数（access token 脱敏）、下载源切换、镜像重试、校验失败、进程退出码、更新资产选择结果。

## 8.5 配置与迁移

- 配置结构体加 `#[serde(default)]`；新增字段有默认值。
- `schema_version` 递增；迁移函数幂等；迁移前备份 `config.json.bak`。
- 写入使用临时文件 + `rename`；Windows 上 `rename` 覆盖需先 `remove_file` 或使用 `ReplaceFile`。

## 8.6 测试要求

- 单元测试：
  - Java 版本判定（JSON 声明 / 父链 / 快照 / 26.x / 32 位）
  - 实例目录解析（普通版本 / 整合包映射）
  - 内存计算（原版 / 模组 / 32 位 / 极端物理内存）
  - 版本号比较与更新资产选择
  - 日志裁剪（错误行保留 + 尾部保留 + 长度上限）
  - 路径安全（`..`、绝对路径、符号链接）
  - 配置迁移
- 集成测试（可用 mock HTTP 服务）：
  - 下载校验失败即删除 `.part`
  - 单任务取消不影响其它任务
  - 镜像失败自动切官方源
  - 整合包 overrides 路径穿越被拒绝
- 手工验收：按第 10 章清单执行，并记录结果。

# 第 9 章 分阶段实施

每阶段结束必须：编译通过、clippy 无警告、相关单测通过、给出变更文件清单与自测结论。

**阶段 A：地基**
配置读写与迁移、数据目录、日志、主题系统、导航与 7 页骨架、通用控件库（按钮/卡片/下拉/复选/进度条/日志/滚动/弹窗）、国际化。

**阶段 B：账号与 Java**
离线账号、微软设备码、Yggdrasil + authlib-injector、头像、Java 探测/判定/自动安装、Java 缺失对话框。

**阶段 C：版本与启动**
版本列表与健康检查、实例目录解析、参数装配、进程启动与日志接管、多开与进程切换、优雅关闭/强杀、窗口标题。

**阶段 D：下载**
统一下载器（镜像/重试/校验/取消）、版本安装与加载器、下载队列、任务列表、补全文件、下载源设置即时生效。

**阶段 E：内容生态**
整合包导入（mrpack/CF）、拖放、商店视图（Modrinth/CF 双源）、模组/光影下载位置、图标缓存、模组管理与更新检查。

**阶段 F：联机**
Terracotta（下载/启动/状态机/停止）、StellarFRP（登录/隧道/客户端/连接/重连）。

**阶段 G：收尾**
个性化、设置页高级参数全量、关于页与自更新、全局异常兜底、性能与内存检查、全量验收。

# 第 10 章 总验收清单

> 逐项勾选。全部通过才算完成。

## 启动与账号
- [ ] 添加离线账号后立即出现卡片，头像为屏障样式
- [ ] 微软设备码能完整走通并保存 token
- [ ] 第三方登录支持 LittleSkin 一键填充、多角色多选
- [ ] 重启启动器后账号、选中账号保持
- [ ] 删除账号有二次确认且不影响其它账号

## Java
- [ ] Fabric 1.20.1 被正确判定为 Java 17（不再出现 UnsupportedClassVersionError）
- [ ] 1.20.6 / 1.21 判定为 Java 21；26.x 判定为 25
- [ ] 无 Java 时弹窗可一键安装并成功启动
- [ ] 32 位 Java 自动把 Xmx 收敛到 1G 内
- [ ] 指定错误 Java 路径时有明确提示，不崩溃

## 版本与启动
- [ ] 普通版本模组装到 `versions/<实例>/mods`，游戏内可见
- [ ] 整合包实例模组装到其独立目录，游戏内可见
- [ ] 光影放入 `shaderpacks` 后游戏内可选
- [ ] 多开两个实例，日志互不串台，下拉可切换
- [ ] 关闭启动器会结束游戏进程与联机进程，无残留端口占用
- [ ] 游戏卡死时点关闭，8 秒后强制结束
- [ ] 游戏异常退出显示「智能分析」入口

## 下载
- [ ] 设置页把下载源改为官方源后，新下载立即走官方源（无需重启）
- [ ] 下载中删除单个任务，其它任务继续
- [ ] 删除排队任务后，队列行与任务不会错位
- [ ] 取消下载后无 `.part`、无半成品版本目录
- [ ] 镜像 5xx 时自动重试或切官方源
- [ ] 手动篡改下载文件后校验失败并报错
- [ ] Fabric API 下载进实例 mods 并可加载

## 整合包与内容
- [ ] `.mrpack` 与 CF `.zip` 均可导入，加载器版本精确
- [ ] 拖放文件到下载页可触发导入
- [ ] 商店双源搜索、分页、来源切换无结果错乱
- [ ] 版本列表切换筛选后旧请求不会覆盖新结果
- [ ] 模组/光影下载位置只显示匹配实例
- [ ] 整合包缺失 Mod 有汇总提示

## 模组管理
- [ ] 禁用模组后文件移动到 `mods_disabled`，游戏内不再加载
- [ ] 检查更新能识别 Modrinth 模组并给出新版本
- [ ] 一键更新后旧文件清理、新文件可加载
- [ ] 右键模组可跳到对应下载页

## 联机
- [ ] 陶瓦首次使用可下载并启动，端口读取成功
- [ ] 未开放局域网时 90 秒提示明确
- [ ] 房间码格式错误有提示，正确可加入
- [ ] 停止联机后进程退出，再次启动不会出现双实例
- [ ] FRPC 只下载当前平台/架构的包
- [ ] FRPC 客户端被拦截时提示「文件不完整或被杀毒软件拦截」
- [ ] token 失效可自动重登并重连一次

## 设置与高级参数
- [ ] Xms > Xmx 时无法保存并高亮错误
- [ ] Xmx 超过物理内存时无法保存；超过 70% 仅警告
- [ ] 高级参数关闭时行为与旧版一致
- [ ] 版本独立三态（跟随/自定义/禁用）生效正确
- [ ] 启动前命令「等待」与「不等待」行为不同
- [ ] 命令行预览与实际启动命令一致
- [ ] 高优先级与 GPU 偏好在 Windows 生效
- [ ] 游戏窗口标题占位符全部可用

## 稳定性与安全
- [ ] 版本名输入 `..`、`CON`、含斜杠均被拒绝
- [ ] 恶意 zip/tar 无法写出目标目录
- [ ] 配置损坏后能回退默认并保留备份
- [ ] 断网时各页面不白屏、不卡死，错误提示可读
- [ ] 退出/更新时无文件占用报错
- [ ] 无 `unwrap()` 落在用户路径（CI 静态检查通过）

## UI
- [ ] 三套主题切换后所有页面与弹窗颜色正确
- [ ] 小屏（1366x768）下窗口完整可见，底部按钮不被裁切
- [ ] 页面切换动画可关闭
- [ ] 中英文切换后主要页面无未翻译硬编码

# 第 11 章 禁止事项

1. 禁止只改 UI 不接真实逻辑（假进度、假下载、假登录）。
2. 禁止把「下载源」只写进配置文件而不切换运行时。
3. 禁止用全局取消标记实现单任务取消。
4. 禁止用全量任务列表下标操作过滤后的队列 UI。
5. 禁止假定「普通版本游戏目录 = 游戏根目录」。
6. 禁止只读版本自身 JSON 的 `javaVersion` 而不沿 `inheritsFrom`。
7. 禁止重命名/删除后不同步实例映射与选中项。
8. 禁止退出时只结束游戏进程、漏掉联机子进程。
9. 禁止静默吞异常（空 `catch` / `let _ =` 掩盖关键失败）。
10. 禁止用非当前平台的联机客户端包。
11. 禁止解压时不校验路径。
12. 禁止下载完成不校验大小/哈希。
13. 禁止为通过编译而删除校验、注释核心逻辑。
14. 禁止提交调试代码、临时端口、个人令牌、测试账号。

# 第 12 章 你的交付格式

按以下顺序输出，不要跳步：

1. **仓库勘察报告**：目录树要点、技术栈、现有模块职责、构建命令、已有能力清单。
2. **能力映射表**：本规格每条 → 现有实现 → 处理方式 → 风险。
3. **实施计划**：阶段 A–G 的落地拆解（文件级），标注需要新增的依赖与命令。
4. **代码实现**：按阶段提交；每阶段给出 `git diff --stat`、变更说明、自测结果。
5. **验收报告**：第 10 章逐项勾选结果 + 未通过项原因 + 已知限制。
6. **使用说明**：构建、运行、发布（含 Windows 打包与图标）步骤。

遇到规格冲突或仓库现状无法满足时，**暂停并列出选项让用户决策**，不要自行降级实现。

=== 提示词正文结束 ===

---

## 附：给使用者的 3 条操作建议

1. 先把仓库克隆到本地，把提示词里的 `{{REPO_PATH}}` 换成真实绝对路径。
2. 第一轮只让它产出「勘察报告 + 能力映射表」，人工核对后再让它写代码，能显著减少返工。
3. 按阶段 A→G 逐段验收，每段都要求它跑 `cargo build` / `clippy` / `test`，不要一次性让它改完整个仓库。
