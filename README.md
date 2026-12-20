# 激战小日本 · 兵工厂营救行动

**FPS-GAME — Arsenal Rescue Operation**

Unreal Engine 5.7 · Windows 64-bit · 单机第一人称 / 第三人称射击

[中文说明](#中文说明) | [English](#english)

---

## 中文说明

### 游戏简介

《激战小日本》（FPS-GAME）是一款以抗战为背景的剧情向射击游戏。当前版本收录关卡 **「黑石岭兵工厂 · 营救与爆破」**：玩家将孤身潜入敌军重兵把守的兵工厂，营救被关押的女主角 Ada，掩护她安放炸弹，并在撤离途中与守备指挥官山本大佐展开一场只能赢不能输的刀术决斗。

主要特色：

- **潜行与强攻兼备**：蹲行接近、背后暗杀夺取步枪，或正面突入。
- **第一 / 第三人称随时切换**：潜行与枪战沉浸感、刀战临场感兼顾。
- **双阶段 Boss 拼刀战**：闪避、格挡、弹反与拼刀 QTE，终结一击定胜负。
- **三档难度、三个存档位**：F5 / F9 快速存读档。
- **完整过场动画与中文字幕**。

### 剧情背景

> 故事、人物与地点均为虚构。以下为当前版本（v1.0.0）实际收录的章节内容。

**潜入** —— 黑石岭上坐落着一座戒备森严的兵工厂。主角奉命潜入，通讯中传来消息：女主角 **Ada** 被关押在进门右侧大仓库的二楼，沿途有敌兵巡逻，也有物资补给可以搜刮。任务目标很明确：先救出 Ada，再彻底炸毁这座兵工厂。

**营救** —— 在仓库二楼找到 Ada。她早已听到枪声，确信同伴一定会来。因伤无法独自行动的她，把炸毁兵工厂的计划告诉了主角。

**爆破准备** —— 只炸一处不够。Ada 说明，必须**在南侧车间（防区 A）与西侧核心发电机（防区 B）分别安放一颗 C4**。玩家需护送她穿过厂区前往两个防区，并掩护她完成定时起爆器的安装：

- **防区 A · 南侧车间**：第一颗 C4 启动倒计时后，日军哨兵发现了异常，警报送出「全员包围」——玩家必须守住阵地，直到 Ada 完成安装。
- **防区 B · 西侧核心发电机**：第二颗炸弹需要约三十秒装药，西区敌军蜂拥而至，成败取决于玩家能否挡住这波围攻。

**伏击与决斗** —— 两颗炸弹全部就位，二人沿中央前院向东大门撤离。前院早已埋伏重兵，守备指挥官 **山本大佐** 亲自拦下去路。他鄙夷枪械，只认刀法，以引爆器为赌注要求主角收起枪来一场一对一的决斗：

> 山本大佐：「想走？听说你的刀法很不错——收起枪，用刀和我单挑！赢了我，引爆器归你！」
> 主角：「如你所愿。你的刀，最好比你的嘴快。」

决斗中禁止使用枪械，只能用军用长刀。山本分为两个阶段：

- **一阶段 · 军刀连斩**：三连横斩、突进刺击、回旋斩，节奏清晰但招招致命。
- **二阶段 · 双刀狂暴**：血量降至阈值后，山本亮出双刀流的家传刀法，攻势更快，弹反窗口更窄。

攻击、格挡、弹反，并在拼刀 QTE 出现时按提示按键；终结拼刀成功即可打出致命一击：

> 山本大佐：「原来……你的刀，是这么走的……」

**突围与引爆** —— 山本倒下后，从他身上取得【炸弹引爆器】。但引爆只有一分钟，且必须等 Ada 抵达东大门才有效——玩家要在倒计时归零前，护送她杀出重围、冲出东大门。

> 轰——！！整座黑石岭兵工厂在连环爆破中化作火海。
> Ada：「我们……真的活着出来了。」

### 下载游戏

#### 方式一：Release 附件（推荐）

1. 打开 [Releases](https://github.com/Lyles2163/FPS-GAME/releases/latest) 页面，进入最新版本 **v1.0.0**。
2. 下载附件 `Windows.rar`（约 **1.53 GB**）——即完整打包目录的压缩包。
3. 解压到任意目录（保持目录结构完整）。
4. 双击运行 `激战小日本.exe`。

> 注意：`FPS/` 与 `Engine/` 目录是运行所必需的资源与运行库，请勿只单独移动或删除它们。

#### 方式二：从仓库克隆（Git LFS）

仓库中的游戏文件通过 **Git LFS** 托管。直接点击网页上的 "Download ZIP"，或在未安装 Git LFS 的情况下克隆，只会得到约 130 字节的 LFS 指针文件，游戏无法运行。

```bash
git lfs install
git clone https://github.com/Lyles2163/FPS-GAME.git
cd FPS-GAME
git lfs pull        # 如克隆时已自动下载全部二进制，可跳过
```

克隆完成后直接运行 `激战小日本.exe` 即可。完整克隆体积约 1.6 GB，需要 Git 2.x 与 Git LFS 3.x。

### 运行说明

- 系统：Windows 10 / 11（64 位）。
- 显卡：支持 DirectX 12 的显卡；建议 8 GB 及以上内存；预留约 3 GB 磁盘空间（解压后）。
- 首次运行若提示缺少运行库，可手动安装 `Engine/Extras/Redist/en-us/vc_redist.x64.exe`。
- 游戏为离线单机，无需联网。
- 主菜单：开始游戏 / 选择难度 / 存档 / 游戏设置 / 退出游戏。
- 游戏设置：全屏、无边框窗口、窗口模式、分辨率、帧率上限（30 / 60 / 90 / 120 / 144 / 不限）、总音量与背景音乐音量。

### 操作说明

| 操作 | 按键 |
| --- | --- |
| 移动 / 视角 | `W` `A` `S` `D` / 鼠标 |
| 跳跃 | `Space` |
| 蹲行（潜行） | 按住 `Ctrl`（左 / 右均可） |
| 攻击 / 开火 | 鼠标左键 |
| 格挡 / 弹反（拼刀 QTE、Boss 决斗） | 鼠标右键 |
| 互动 / 背后暗杀 | `F` |
| 切换缴获步枪 | `1` |
| 切换军用长刀 | `3` |
| 使用草药 | `H` |
| 打开 / 关闭背包（装填、使用物品） | `B`（`Esc` / `Tab` 亦可关闭） |
| 切换第一 / 第三人称 | `T` |
| 暂停菜单 | `Esc` 或 `P` |
| 跳过过场动画 / 失败后重试本关 | `Enter` |
| 快速保存 / 快速读取 | `F5` / `F9` |

> 提示：决斗与拼刀过程中只能使用长刀，按提示在恰当时机按下鼠标右键完成格挡或弹反。

### 玩法与系统

- **潜行与暗杀**：按住 `Ctrl` 蹲行接近巡逻敌兵，从其背后按 `F` 可无声暗杀；暗杀持枪敌兵后缴获步枪，按 `1` 切换使用。
- **武器**：军用长刀（默认近战武器，第三人称刀战）、左轮手枪（随身枪械）、缴获步枪（战后缴获，弹匣容量 30 发，可在背包装填）。
- **敌人**：持枪步哨负责巡逻与警戒，近战刀卫则是刀法娴熟的精英；被完整发现会拉响警报，引来增援。
- **补给与生存**：地图中可拾取草药，按 `H` 快速使用或按 `B` 在背包中使用；草药有携带上限。主角拥有独立生命值系统。
- **视角**：按 `T` 可在第一人称与第三人称之间切换；过场动画与决斗会自动切换镜头。
- **存档**：主菜单提供 3 个战役存档位；游戏中 `F5` 快速保存、`F9` 快速读取；失败后按 `Enter` 立即重试本关。

### 难度

| 难度 | 特点 |
| --- | --- |
| **简单** | 潜入从容，拼刀窗口宽裕，容错最高 |
| **普通** | 标准压力，按计划潜入、营救、突围 |
| **困难** | Boss 高血量即进入狂暴阶段，弹药稀少，一步错满盘输 |

难度会影响：Boss 进入第二阶段的血量阈值、营救后的增援规模、敌人命中率、拼刀弹反判定窗口与弹药补给量。可在「选择难度」界面点击卡片选择，或按数字键 `1` / `2` / `3` 直选，方向键切换后回车确认。

### 仓库结构

```text
FPS-GAME/
├─ 激战小日本.exe                          # 游戏启动器
├─ FPS/
│  ├─ Binaries/Win64/                     # 游戏主程序（Shipping 版）与 DirectX / 运行库组件
│  └─ Content/                            # 关卡数据（.ucas/.pak/.utoc）、界面、启动图与图标
├─ Engine/
│  ├─ Config/                             # 打包配置（StagedBuild_FPS.ini）
│  ├─ Binaries/ThirdParty/                # 音频、网络、NVIDIA Aftermath 等第三方库
│  ├─ Extras/Redist/                      # Visual C++ 运行库安装包
│  └─ Plugins/                            # ONNX Runtime 等插件二进制
├─ Manifest_NonUFSFiles_Win64.txt         # 非 UFS 文件清单
├─ Manifest_UFSFiles_Win64.txt            # UFS 文件清单
├─ .gitattributes                         # Git LFS 跟踪规则
├─ LICENSE                                # MIT License
└─ README.md
```

仓库中的 `Engine/`、`FPS/`、`Manifest_*.txt` 与 `*.exe` 均由 Git LFS 跟踪；直接通过 Release 附件下载的 `Windows.rar` 与克隆得到的文件内容一致。

### 说明与版权

- 游戏基于 Unreal Engine 5.7 制作并打包为 Windows Shipping 版本。
- 故事、人物与地点均为虚构，仅用于游戏叙事。
- 仓库内源代码与文档遵循 [LICENSE](LICENSE) 中的 MIT 协议；第三方引擎组件、插件及素材版权归各自权利人所有。

---

## English

### Overview

**FPS-GAME** is a story-driven shooter set during the Chinese War of Resistance. The current release ships with one playable chapter — **"Blackstone Arsenal: Rescue & Demolition"**. You infiltrate a heavily guarded arsenal alone, rescue the captured heroine **Ada**, cover her while she plants the charges, and face the garrison commander **Colonel Yamamoto** in a sword duel on your way out.

Highlights:

- **Stealth or assault** — crouch past patrols, take enemies down silently from behind to seize a rifle, or go in guns blazing.
- **Instant first / third-person switching** — a cinematic gun feel and an up-close melee feel in one game.
- **Two-phase sword duel boss fight** — dodge, block, parry, and win the clash QTE to land the finishing blow.
- **Three difficulty levels, three save slots** — plus quick save / load on `F5` / `F9`.
- **Full cutscenes with Chinese subtitles.**

### Story

> All characters, places and events are fictional. The following describes the chapter included in the current build (v1.0.0).

**Infiltration** — High on Blackstone Ridge stands a heavily fortified arsenal. You slip inside, and a radio message crackles in: the heroine **Ada** is held on the second floor of the large warehouse on the right just past the gate. Guards patrol the grounds, with supplies to grab along the way. Your orders are simple: get Ada out first, then blow the arsenal to the ground.

**Rescue** — You find Ada on the warehouse's second floor. She knew you would come. Unable to move on her own, she lays out the demolition plan.

**Planting the charges** — One bomb is not enough. Ada explains that two C4 charges must be placed: one in the **south workshop (Sector A)** and one on the **west core generator (Sector B)**. You must escort her to both sectors and cover her while she arms the timers:

- **Sector A, South Workshop** — The first C4 begins its countdown, but a sentry raises the alarm: "All units, surround them!" Hold the line until Ada finishes.
- **Sector B, West Core Generator** — The second charge needs about thirty seconds. Enemy troops pour in from the west; whether Ada finishes depends on how long you can hold them off.

**Ambush and duel** — With both charges in place, the two of you cross the central courtyard toward the east gate. It is an ambush. The garrison commander, **Colonel Yamamoto**, blocks the way in person. He scorns firearms and lives by the sword — and offers you the detonator as the stake in a one-on-one duel:

> Yamamoto: "You thought you could just walk out? I hear your blade work is something special — holster your gun and face me with steel! Beat me, and the detonator is yours!"
> Protagonist: "As you wish. I hope your sword is quicker than your tongue."

Firearms are locked for the duel; only the military broadsword is allowed. Yamamoto fights in two phases:

- **Phase 1 — Saber Combo**: three-hit horizontal slashes, a lunging thrust, and a spinning slash. Clear rhythms, deadly if you are slow.
- **Phase 2 — Twin-Blade Fury**: once his health drops to the difficulty's threshold, he draws a second blade and unveils his family's twin-sword style — faster attacks, a tighter parry window.

Strike, block, parry, and hit the prompt when the clash QTE appears. Win the final clash for the finishing blow:

> Yamamoto: "So... that is how your blade walks..."

**Breakout and detonation** — With Yamamoto down, claim the **detonator** from him. It gives you only one minute, and it is useless until Ada reaches the east gate — so escort her through the encirclement and out before the countdown hits zero.

> BOOM — the entire Blackstone Arsenal is swallowed by a chain of explosions.
> Ada: "We... really made it out alive."

### Download

#### Option 1 — Release asset (recommended)

1. Open the [Releases](https://github.com/Lyles2163/FPS-GAME/releases/latest) page and go to **v1.0.0**.
2. Download the `Windows.rar` asset (about **1.53 GB**) — a compressed archive of the complete packaged build.
3. Extract it anywhere, keeping the folder structure intact.
4. Run `激战小日本.exe`.

> Note: the `FPS/` and `Engine/` folders contain required assets and runtime libraries. Do not move or delete them.

#### Option 2 — Clone the repository (Git LFS)

Game binaries in this repository are stored with **Git LFS**. Downloading the repository as a ZIP from the web page, or cloning without Git LFS installed, will only give you ~130-byte LFS pointer files — the game will not run.

```bash
git lfs install
git clone https://github.com/Lyles2163/FPS-GAME.git
cd FPS-GAME
git lfs pull        # skip if all binaries were downloaded during clone
```

Then run `激战小日本.exe`. A full clone is about 1.6 GB and requires Git 2.x and Git LFS 3.x.

### How to Run

- OS: Windows 10 / 11 (64-bit).
- GPU: DirectX 12 capable; 8 GB+ RAM recommended; ~3 GB free disk space after extraction.
- If a runtime error appears on first launch, install `Engine/Extras/Redist/en-us/vc_redist.x64.exe`.
- Single-player and offline.
- Main menu: Start Mission / Difficulty / Save Slots / Settings / Exit.
- Settings: fullscreen, borderless, windowed, resolution, frame-rate cap (30 / 60 / 90 / 120 / 144 / unlimited), master and music volume.

### Controls

| Action | Input |
| --- | --- |
| Move / look | `W` `A` `S` `D` / mouse |
| Jump | `Space` |
| Crouch (stealth) | Hold `Ctrl` (left or right) |
| Attack / fire | Left mouse button |
| Block / parry (clash QTE, boss duel) | Right mouse button |
| Interact / stealth takedown | `F` |
| Equip captured rifle | `1` |
| Equip military broadsword | `3` |
| Use herb | `H` |
| Backpack (reload, use items) | `B` (`Esc` / `Tab` also closes) |
| Toggle first / third person | `T` |
| Pause menu | `Esc` or `P` |
| Skip cutscene / retry after failure | `Enter` |
| Quick save / quick load | `F5` / `F9` |

> Tip: during the duel and clash QTEs only the sword is available — press the right mouse button at the right moment to block or parry.

### Gameplay & Systems

- **Stealth & takedowns** — Hold `Ctrl` to crouch-walk up to patrolling guards and press `F` behind them for a silent kill. Stealth-killing a rifleman lets you capture his rifle; press `1` to equip it.
- **Weapons** — Military broadsword (default melee weapon, third-person), revolver (sidearm), captured rifle (30-round magazine, reload from the backpack).
- **Enemies** — Rifle-carrying sentries patrol and raise the alarm; katana guards are elite melee fighters. Being fully spotted triggers alerts and reinforcements.
- **Supplies & survival** — Herbs can be picked up and used with `H` or from the backpack (`B`); carry capacity is limited. The protagonist has his own health system.
- **Perspective** — Press `T` to toggle between first and third person; cutscenes and the duel switch cameras automatically.
- **Saving** — Three campaign slots in the main menu; `F5` / `F9` for quick save / load in-game; press `Enter` to retry immediately after failing.

### Difficulty

| Difficulty | Description |
| --- | --- |
| **Easy** | Forgiving stealth, generous parry window, highest margin for error |
| **Normal** | Standard pressure — infiltrate, rescue and break out as planned |
| **Hard** | The boss enters his frenzy phase at high health, ammo is scarce, one mistake ends the run |

Difficulty affects the boss's Phase 2 health threshold, reinforcement count after the rescue, enemy accuracy, parry timing window and ammo supply. Pick a difficulty card with the mouse, or press `1` / `2` / `3`, switch with the arrow keys and confirm with Enter.

### Repository Layout

```text
FPS-GAME/
├─ 激战小日本.exe                          # Game launcher
├─ FPS/
│  ├─ Binaries/Win64/                     # Shipping executable and DirectX / runtime components
│  └─ Content/                            # Level data (.ucas/.pak/.utoc), UI, splash and icons
├─ Engine/
│  ├─ Config/                             # Packaging config (StagedBuild_FPS.ini)
│  ├─ Binaries/ThirdParty/                # Audio, networking, NVIDIA Aftermath and other libraries
│  ├─ Extras/Redist/                      # Visual C++ redistributable installers
│  └─ Plugins/                            # ONNX Runtime and other plugin binaries
├─ Manifest_NonUFSFiles_Win64.txt         # Non-UFS file manifest
├─ Manifest_UFSFiles_Win64.txt            # UFS file manifest
├─ .gitattributes                         # Git LFS rules
├─ LICENSE                                # MIT License
└─ README.md
```

`Engine/`, `FPS/`, `Manifest_*.txt` and `*.exe` are tracked by Git LFS; the `Windows.rar` release asset contains exactly the same files as a clone.

### Notes & Credits

- Built with Unreal Engine 5.7 and packaged as a Windows Shipping build.
- All characters, locations and events are fictional and used for storytelling only.
- Source code and documentation in this repository are released under the MIT License (see [LICENSE](LICENSE)); third-party engine components, plugins and assets remain the property of their respective owners.
