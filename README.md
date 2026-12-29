# 潮灯守夜 · 双汊潮门 v1.5.0

正式交付含已验收的可运行工程、一局普通档完整录像、逐帧时间表、输入和事件记录、帧图、内部试玩评审与独立复核工具。8 个附件未挂载，规格以补发的八项指标和后续要求为准。本包保留原游戏代码、字体、素材、平衡表和授权文件。试演短片由正式轨迹替代。HANDOFF.md 保留上一轮试演的历史记录，交付状态以本页为准。

## 下载与复核

分卷放在同一目录且保留原名。用 7-Zip 打开 .zip.001 并解压即可，九卷按序进行二进制拼接也能还原整包。请在干净目录解压。游戏需要 Python 3.12 和 requirements.txt 中的 pygame-ce 2.5.6。独立复核另需 PATH 中可找到 ffmpeg、ffprobe。复核不联网，不改文件。

- 先安装依赖 `python -m pip install -r requirements.txt`，在项目根运行 `python verifier.py` 即可独立验收。任一项异常会产生非零退出码并报告失败位置。可另运行 `python -m tools.selftest` 复测原有 39 项。
- [verifier.py](verifier.py) 从 [manifest.json](manifest.json) 核对交付文件的 SHA-256 和清单完整性。清单不含自身、版本控制元数据及 Python 字节码缓存。它在独立进程启动真实游戏入口，检查暂停继续与空防失败，重跑两种难度的策略和经济回归，对照 v1.4.0 数据。
- 验证器读取录像的实际 PTS 和分辨率，重新解码逐帧核对 YUV 哈希。再从输入日志独立推进游戏，核对每个事件、状态、结算与收支，不调用录制脚本或预设路线。每张帧图和相应的重新渲染画面各自缩到 160 × 90，与同帧录像比较 RGB 平均绝对误差，阈值为 6/255，容许有损编码与点击标记。另核对评审编号、版本、证据与场景关联。功能通过不代表评审问题均已修复。
- [reviews/](reviews/README.md) 为 10 条内部试玩记录。B01 附误升阶前后截图，B08 附切换难度时的独立混音通道记录。没有采集真人数据。评审原文和轨迹记录作为本项目新增交付内容，沿用 [来源与许可](SOURCE_AND_LICENSE.md) 中原创部分的许可。

### 分层复核

默认运行 `python verifier.py`，先做 4 项通用检查，再执行原有 16 项，共 20 项。单独运行 `python verifier.py --generic-only` 只执行前 4 项。通用检查只使用交付目录、公开数据格式、媒体文件和 SDL 窗口输出，不读取 manifest.json、不比对哈希、不导入战斗模块或执行策略回放。启动检查在独立子进程运行 main.py，游戏本身仍会正常加载自己的模块。

|检查|通过依据|
|---|---|
|交付结构|入口、依赖说明、文档、媒体、日志、评审文件存在且非空，README 版本和 run.json 一致。|
|启动冒烟|从脚本入口启动，检测到两次非纯色画面提交，投递正常退出事件并检查退出码。|
|轨迹对齐|从视频读取每帧 PTS，逐行关联 timeline、index、输入、事件和结算。检查日志帧都有图，图帧与解码画面按下采样像素比较。|
|评审关联|内部评审至少 10 条，至少 2 组不同的 Bug 步骤。核对版本、场景、波次、时间、序号和独立证据。|

## 同类可供量与产能口径

本批实供 1 款游戏、1 张海图、2 档难度、5 波、2 条分汊、3 类塔、6 类敌牌。正式轨迹 1 局，评审 10 条。168 个平衡用例只计入回归测试。视频、图帧、日志与评审是同一交付单元的不同材料，不重复计量。

按同一款已验收游戏追加供给时，1 份指一条不同决策路线的完整胜局或败局，包含同步视频、图帧、操作、事件、评审及独立复核。固定版本和素材，单人单机串行按每份 1 至 2 小时做排期预算，含路线试跑、录制、抽查、评审与一次复验。每天有效 8 小时折算约 4 至 8 份。此数为条件估算，实交只有上述 1 份。新题材、新关卡和玩法开发需另估，尚无多项目持续量产实测。

## 正式轨迹

[game.mp4](trajectory/game.mp4) 为从备战到战报的单次连续录制，1280 × 720，24 fps，H.264，无音轨，5,935 帧，247.292 秒。普通档以 1× 模拟时钟运行。脚本将 32 次鼠标左键按下送到原程序 main.main，使用 SDL 虚拟设备，按每次屏幕刷新取帧，关闭墙钟限速。画面上的短圈是录制端标记，不影响命中。布景种子为 12，输入来自 tools/trial.py。没有注入敌人、改写战果或拼接旧录像。

|文件|内容与对应方式|
|---|---|
|[run.json](trajectory/run.json)|版本、时间基准、画布、场景种子与战报首帧|
|[actions.json](trajectory/actions.json)|按 seq 排序的 787 条总记录。输入先于同帧事件，after 是当帧更新后的共同状态|
|[inputs.json](trajectory/inputs.json)|32 条输入。pos 是左上为原点、右下为正的逻辑像素，resolved 为实际命中位置，response 为游戏返回值|
|[events.json](trajectory/events.json)|754 条游戏事件和 1 条战报出现记录。change 包含自然换潮，5 次主动回潮另有 surge 和实际目标编号|
|[timeline.csv](trajectory/timeline.csv)|全部 5,935 帧的帧号、毫秒、图帧路径、关联序号、解码后 YUV420p 三平面连续字节的 SHA-256。未抽图的帧路径为空|
|[index.csv](trajectory/index.csv)、[frames/](trajectory/frames/)|796 张从本次 MP4 解码的 640 × 360 JPEG。覆盖全部有日志的帧，加上每秒首帧和末帧。同一帧只保存一张，seq 用空格分隔|
|[reviews.json](reviews/reviews.json)|内部评审按版本、波次、场景和证据定位。单独复现的异常与正式录像区分记录|

帧号与 seq 从 0 起算。视频帧 f 对应时间 f / 24 秒，毫秒字段为 round(f × 1000 / 24)，精确对齐用帧号，毫秒显示误差不超过 0.5。游戏战斗 tick 从开战起计，不含备战和战报停留。例如第 2616 帧在 109000 ms，有点击、换汊与回潮，六个目标共用 [002616.jpg](trajectory/frames/002616.jpg)。第 5778 帧判胜，最后一块牌沉下后第 5839 帧显示战报，末帧为 [005934.jpg](trajectory/frames/005934.jpg)。

可在另一个输出目录复录，依次运行 `python -m tools.record_game ../run-copy` 和 `python -m tools.extract_frames ../run-copy`。第一条需要目标目录尚不存在，第二条抽图另需 Pillow，制包环境使用 13.0.0。两者仅用于再生产，复核不需要 Pillow。

## Windows 运行说明

推荐 Windows 10/11 x64 桌面、64 位 CPython 3.12 和 pygame-ce 2.5.6。游戏不需要 FFmpeg。以下为 PowerShell 操作，已在 Linux 的 SDL 虚拟设备上复测游戏和验证器，未在 Windows 实机执行。

1. 从 python.org 安装 Python 3.12，勾选 Python Launcher。解压九卷，补丁文件按相对路径覆盖，特别注意根目录和 reviews 下各有一份 README.md。
2. 在资源管理器中打开同时含有 main.py、requirements.txt 和 verifier.py 的文件夹，在此处打开 PowerShell。为避免第三方依赖混入交付清单，把虚拟环境建在用户目录下。以下命令不需要激活脚本或更改执行策略。

```powershell
py -3.12 --version
py -3.12 -m venv "$env:USERPROFILE\venvs\tidelight150"
$python = "$env:USERPROFILE\venvs\tidelight150\Scripts\python.exe"
& $python -m pip install -r .\requirements.txt
& $python .\main.py
```

3. 首次安装依赖需联网。以后在同一项目文件夹打开新终端时，只需重新执行上面的 $python 赋值行和启动行。按 Esc 暂停，关窗口退出。
4. 如需验收，从 FFmpeg 官网 Windows 下载页选择同时提供 ffmpeg.exe 和 ffprobe.exe 的构建。把两者所在的 bin 目录加入用户 PATH，重新打开 PowerShell，重设 $python 后运行下列命令。原有 selftest 只需游戏依赖。

```powershell
ffmpeg -version
ffprobe -version
& $python -m tools.selftest
& $python .\verifier.py --generic-only
& $python .\verifier.py
```

### 常见问题

|现象|处理|
|---|---|
|找不到 py 或 3.12|运行 `py -0p` 确认解释器。未安装启动器时，可用 `& "实际安装目录\python.exe" -m venv "$env:USERPROFILE\venvs\tidelight150"` 替代建环境命令，先确认解释器是 3.12。|
|找不到 pygame 或安装后仍报错|在同一终端用 `& $python -m pip show pygame-ce` 检查版本和安装目录。使用上述独立虚拟环境安装 requirements.txt，避免与 pygame 混装。|
|找不到 main.py 或素材|确认已完整解压，使用 `Test-Path .\main.py` 和 `Test-Path .\assets\chart.png` 检查所在目录。请勿直接在压缩包查看器里运行。|
|找不到 ffprobe 或 ffmpeg|在新终端运行 `Get-Command ffmpeg, ffprobe`。确认 PATH 指向解压后的 bin 目录，两条命令都能显示版本。|
|运行后没有窗口|selftest 和 verifier 默认离屏。要游玩请在图形桌面启动 main.py。若曾手动设置 SDL_VIDEODRIVER=dummy，请在未设置该变量的终端启动。|
|清单报多余文件或哈希不符|把虚拟环境、日志、分卷和补丁下载副本放在工程外。检查补丁相对路径，使用原始文件覆盖，避免编辑器改写换行或编码。请勿自行改清单绕过检查。|

## 启动和操作

在 Python 3.12 的图形桌面中解压，进入本目录。以下一行适用于 Bash、cmd 或 PowerShell 7。

```sh
python -m pip install -r requirements.txt && python main.py
```

首次安装 pygame-ce 2.5.6 需要网络，后续可离线运行 python main.py。画面逻辑分辨率 1280×720。点击底栏武器，移到海上的加号预览塔身和射程，再左键落塔。再次点同一武器或按右键取消，预览不花钱，选已建塔可在底栏升级。开始后跟随提示操作。红梭指向当前主汊，每 18 秒换向。回潮会击退和减速敌人并切换主汊，冷却 28 秒，已入汊的鱼保持路线。逆潮鳐走反向，海祇突破会扣 8 点灯火。

| 操作 | 按键 |
|---|---|
| 选择鲸弩、雷鼓、冰幡 | 1、2、3 |
| 开战或回潮 | E |
| 暂停或继续 | 空格、Esc |
| 切换 1×、2×、0.5× | F |
| 静音 | M |
| 暂停时继续、结算后再战 | Enter 或小键盘回车 |

## 操作细节

- 点塔身也能选中武器。悬停塔身看升阶费用，悬停敌牌看当前血量和漏过时损失的灯火。没有选中塔时，战斗间隙会预告下一队木牌。
- 回潮可用时，将鼠标停在按钮上。青色表示使用后立即切换到的主汊，朱点标记击退位置。被推到屏幕外的目标只显示向左的箭头。按 E 或点击才会消耗技能。只要已入汊，敌牌就不会改道。
- 结算下方横线按伤害最高的一类兵器归一化。指向兵器可查看实际出手次数和全局伤害占比。雷鼓一次连击只计一次出手。
- 可选的试演工具 python -m tools.watch 可另行导出 16 秒交互演示和 prediction、inspect、ledger 三张截图。画面来自离屏运行，指针为演示用。依赖 FFmpeg。

main.py 是入口，src/ 包含逻辑、画面与音效。assets/ 为 18 张木牌 PNG、木戏台和战报共 20 张游戏图，以及随附许可的字体。trajectory/ 含正式轨迹。balance/ 的 UTF-8 BOM CSV 提供 v1.1.0、v1.2.0 历史基线和 v1.3.0、v1.4.0、v1.5.0 两档测试数据，表格与统计口径见 DESIGN.md。tools/printart.py 与 tools/font.py 只用于重新生成素材，需要 Inkscape、Pillow、NumPy、fontTools 和系统 Noto Serif CJK Bold 与 Noto Sans CJK Regular 字体，重建三套字体用 python -m tools.font /路径/MaShanZheng-Regular.ttf（来源见许可说明）。运行游戏无需安装这些工具。

运行 python -m tools.selftest 可离屏复测 39 项检查，含两档共 168 组新版对照。python -m tools.trial 检查预设胜局与空防败局。python -m tools.balance 会重新生成当前版本的四份 CSV，旧版 CSV 作为基准保留。自测在 Linux Python 3.12.14、SDL 虚拟音视频设备运行。尚未进行 Windows 实机及真人新手可用性测试。

备战时点上方“普通”或“困难”，开战后锁定本局难度。重开保留所选档位。普通有 8 点灯火，困难有 4 点。海祇中冰击后短暂结甲，雷鼓在这时很难造成伤害。想破甲就让冰幡接连打中十次，弩或鼓命中会中断连击。首领条显示计数。数据文件名含 -hard 表示困难，其余新版 CSV 为普通。困难从第三波起提速并压缩部分出敌间隔，群乌贼少给一枚铜钱。两档使用同一套 84 局口径。
