# Codex Pet for Claude Code

一个 macOS 透明置顶浮窗宠物，跟随 Claude Code 的实时状态切换动画、显示思考气泡与会话信息。多会话共享同一个宠物窗口，会话状态互相独立。

> 本仓库只包含框架代码。角色美术素材、会话运行数据与本地配置不在公开库中，需自备精灵表后构建。

## 快速开始

```zsh
git clone https://github.com/DylanYeung0929/codex-pet-framework.git ~/.claude/pet
cd ~/.claude/pet
# 把 Codex hatch-pet V2 精灵表放到 source/atlas.webp
./install.sh
```

安装脚本会构建 `bin/CodexPet`、合并 `~/.claude/settings.json` 的 hooks、向 `~/.zshrc` 写入带标记的 `claude()` 包装函数。完成后新开终端运行 `claude` 即可。

- 自定义位置：`CODEX_PET_DIR=~/somewhere ./install.sh`（安装器会把该路径写进 zshrc）
- 启停：`~/.claude/pet/petctl.sh start|stop|restart|show|hide|toggle|status`（`hide` 隐藏并暂停动画省电，`show` 恢复显示，`toggle` 在两者间切换）
- 卸载：`~/.claude/pet/uninstall.sh`，加 `--purge` 一并删除统计与窗口状态
- 临时禁用（不卸载）：`export CODEX_PET_DISABLED=1`

## 预览

以下动图直接由精灵表帧生成，展示各状态对应的动作：

| 待机 | 思考 | 搜索（照片轮盘） |
|:---:|:---:|:---:|
| <img src="demo/idle.gif" width="130"> | <img src="demo/review.gif" width="130"> | <img src="demo/running.gif" width="130"> |

| 运行工具 | 等待回复 | 完成 |
|:---:|:---:|:---:|
| <img src="demo/debug.gif" width="130"> | <img src="demo/waiting.gif" width="130"> | <img src="demo/waving.gif" width="130"> |

| 失败 | 拖动骑行 |
|:---:|:---:|
| <img src="demo/failed.gif" width="130"> | <img src="demo/running-right.gif" width="130"> |

## 功能

- **状态动作**：思考 / 搜索 / 工具 / 等待 / 完成 / 失败 / 空闲分别映射到不同动画，可在右键「动画 → 状态动画」中逐项自定义，映射持久化，也可一键恢复默认。
- **多会话聚合**：同时运行多个 `claude` 会话时按优先级（等待输入 > 工具 > 失败 > 思考 > 完成 > 空闲）展示最需关注的会话，置顶会话活跃时优先展示；悬停徽章逐行列出各会话「聊天名 · 状态 · 上下文%」。
- **气泡**：宽度按字号固定（不随内容或动画变化，默认 300pt），非悬停最多 3 行、悬停最多 5 行；显示聊天名、状态、上下文占用、思考内容、工具命令摘要或通知消息；多会话超出时末行标注「还有 N 个」。气泡、悬停徽章与统计卡使用系统液态玻璃（macOS 26+，深色衬底保证可读性）。
- **悬停徽章**：玻璃卡显示所用模型、上下文占用、API 余额、火山引擎余额（读取 `~/.config/ark/env`）、今日 tokens（扫描 `~/.claude/projects` 当日 transcript，按 message.id 去重累计）。
- **余额预警**：余额低于阈值时气泡提示并播放提示音（只提醒一次，充值回落后重置）。上下文交给 Claude Code 自动压缩，宠物不再另行提醒。
- **红点角标**：存在等待输入或失败的会话时右上角显示红点。
- **工具超时提醒**：单条工具连续运行超过阈值时气泡提示并播放提示音，每次工具调用只提醒一次。存在等待输入的会话时，其他会话超时只响铃、不改写等待气泡，避免覆盖更紧急的提示。右键「会话 → 工具超时阈值」可切换关闭 / 5 / 10 / 15 / 30 / 60 分钟，菜单选择优先并持久化，未设置时使用 `config.json` 的 `toolTimeout`（默认 10 分钟，非预设值会在子菜单顶部显示「自定义」并勾选）；「声音 → 工具超时」单独选音。
- **空闲半透明**：无活跃任务且未悬停时按「空闲透明度」淡出（默认 60%，右键菜单可选 25%–100%），待机动画半速播放、刷新降至 15fps。
- **提示音**：完成 / 失败 / 等待回复 / 余额不足 / 工具超时五组可分别选音，选中即试听；音量 10%–200%，超过 100% 用采样增益突破系统上限。勿扰模式只静音提醒，视觉提示照常。
- **字号**：右键「字号」可选小 / 标准 / 大 / 特大，作用于气泡、悬停徽章与统计卡；内边距、圆角与行距随字号等比缩放，选择持久化。
- **全屏渲染**：右键「外观 → 全屏渲染」切换 Claude Code 的 `/tui fullscreen`（Alt Screen 渲染），写入 `~/.claude/settings.json` 的 `tui` 键（`fullscreen` / `default`），只改这一行、保留其余内容与格式。新会话生效；当前会话可输入 `/tui fullscreen` 立即切换（会重启并恢复会话）。`settings.json` 的 env 或当前 shell 环境设置了 `CLAUDE_CODE_NO_FLICKER` / `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN`（1 / true / yes / on）时菜单项禁用并提示。
- **运行计时**：思考 / 运行工具 / 等待时，气泡在状态标题前实时显示计时（mm:ss，位置固定不随标题跳变）；多会话气泡逐行显示各自用时，悬停徽章表格新增用时列（完成后显示上轮用时）。完成气泡保留本轮从提交到 Stop 的总耗时。
- **思考力度**：会话子菜单打开滑块，松开后立即向该会话发送原生 `/effort`，即时生效、无需重启。
- **历史统计**：按天归档完成数、失败数、活跃时长与 tokens，保留 30 天；今日统计卡附 7 天走势，右键「近 7 天统计」可查看逐日完成 / 失败 / tokens 列表卡。
- **互动**：双击宠物随机播放欢呼动作；⌥⌘P 全局显示 / 隐藏宠物，可在右键菜单关闭该快捷键；注册失败时自动关闭并在菜单标注；右键「隐藏宠物」可直接隐藏浮窗。
- **交互**：左键点击按 tty 聚焦对应终端标签；拖动时按水平方向播放左右骑行动画；右键菜单调节大小、字号、动画速度、显示项、锁定位置等。
- **低开销**：动画按每帧实际时长单次调度（空闲约 5 次/秒、运行约 7 次/秒，不再固定 60fps）；transcript 未变化时复用缓存只做 stat；今日 tokens 未悬停时每 30 秒扫描，悬停或打开统计卡立即刷新；空闲且未悬停时跳过终端标题轮询。
- **隐藏与省电**：隐藏宠物后动画帧定时器停止，仅保留 0.3s 状态轮询；`petctl.sh hide|toggle` 与菜单、⌥⌘P 共用同一套隐藏状态，`show` 恢复后动画继续。
- **单例**：通过 `run/pet.pid` 锁保证只有一个宠物进程；所有会话消失前挥手告别，8 秒后自动退出。

### 右键菜单

顶层按用途分组，常用功能一目了然；把光标停在任一菜单项上会显示该功能的详细说明（持久化、快捷键、副作用等）：

| 菜单 | 内容 |
| --- | --- |
| 回到待机 | 立即停止当前动作 |
| 隐藏宠物 | 立即隐藏浮窗，用 ⌥⌘P 或 `petctl.sh show` 恢复 |
| 动画 | 手动播放动作，或为每种状态指定对应动画 |
| 会话 | 新建会话、最近对话、工具超时阈值，以及各会话的上下文、力度、静音、恢复、审查等操作 |
| 生图模型 | 火山方舟图像模型、价格与刷新 |
| 外观 | 大小、字号、动画速度、空闲透明度、气泡、徽章、只显示当前会话、全屏渲染 |
| 声音 | 提示音开关、五组音效、音量、勿扰模式 |
| 统计 | 今日统计、近 7 天统计 |
| 窗口 | 锁定位置、始终置顶、⌥⌘P、重置位置、重新载入素材、打开数据目录 |

### 会话管理

右键「会话」顶部为「新建会话…」：选择工作目录后，在前台终端的新标签页运行 `cd <目录> && claude`（iTerm2 走新窗口）；包装函数照常接管，无需手动开终端。

其下为「最近对话」：读取 `~/.claude/history.jsonl` 尾部，按 sessionId 去重后取最近 8 个（排除正在运行、目录已不存在或 transcript 已被清理的会话），标题显示相对时间、项目名与首条提示词。点击后在新终端标签页运行 `cd <目录> && claude --resume <UUID>`；若该会话仍被标记为关闭个人审查，包装函数会自动追加 `--dangerously-skip-permissions`。

其下列出所有活跃会话，子菜单内：

- **上下文**：显示该会话当前上下文占用百分比与 used / window，下一行显示所用模型与本轮已运行时长（完成后改为上一轮用时）。
- **聚焦终端**：按 tty 选中对应的 Terminal 或 iTerm2 标签页。
- **在 Finder 中打开目录**：直接打开该会话的工作目录，便于查看文件。
- **复制会话 UUID**：把该会话的 resume UUID 写入剪贴板。
- **复制恢复命令**：按所选模型生成 `cd <目录> && claude --resume <UUID> [--model …]` 并写入剪贴板；该会话已关闭个人审查时附带 `--dangerously-skip-permissions`。
- **置顶会话**：把该会话固定在其他会话之前展示，状态为空闲或完成时不抢占优先级；选择持久化，再次点击取消。
- **静音提醒**：只关闭该会话的完成 / 失败 / 等待 / 工具超时提示音，右上角红点照常显示；按 resume UUID 持久化，再次点击恢复。
- **思考力度**：显示该会话当前力度，点击「调整思考力度…」打开滑块（低 / 中 / 高 / 超高 / 最高）。松开后立即向该会话的终端标签发送原生 `/effort <level>`，与手动输入等效，无需重启；会话正在等待权限确认或计划审批时不会注入。
- **恢复会话**：运行 `claude --resume <UUID>`，可选择最近使用过的模型；「官方模型」小节列出当前 API 供应商 `/v1/models` 返回、但最近未用过的模型（10 分钟后台缓存，失败静默忽略）。新窗口优先开在当前前台终端，否则用最近会话对应的终端。执行前会提示先在旧终端退出，避免两个进程同时写入同一份会话记录。
- **个人审查**：逐会话控制工具权限确认，只影响你修改的那一个会话。关闭后把该会话 UUID 写入 `review_off.txt`；确认重启后，宠物会结束该会话的 Claude 进程，并由包装函数在同一终端自动 `claude --resume <UUID>`（保留模型与力度）。包装函数在 `--resume <该 UUID>` 或 `claude -c/--continue`（按当前目录最新 transcript 解析 UUID）命中记录时追加 `--dangerously-skip-permissions`，其他会话不受影响。不带 UUID 的 `--resume` 选择器无法预判，此时宠物会在「个人审查」标注「当前进程未生效」，并提供「重启并应用无审查」入口；从宠物菜单恢复会话也会自动补上参数。该开关不改变计划审批与你主动发起的提问。若该会话由旧版包装函数启动，宠物会提示无法自动重启且不会结束进程；请换到新开的终端会话。

### 生图模型

右键「生图模型」从 `~/.config/ark/env` 读取 `ARK_IMAGE_MODEL`，列出火山方舟图像模型、官方价格与下线状态；选择后写回该文件，并提供手动刷新与官方定价链接。缺少凭证文件时菜单显示提示，不影响其他功能。

## 目录结构

```
CodexPet.swift     AppKit 浮窗主程序（单文件）
pet_hook.py        Claude Code hooks → 状态文件桥
pet_wrapper.zsh    zsh claude() 包装函数（由 install.sh 写入 ~/.zshrc）
install.sh         一键安装：构建 + hooks + zshrc
uninstall.sh       卸载 hooks 与包装函数（--purge 删除整个目录）
petctl.sh          宠物进程控制：start / stop / restart / show / status
build_assets.py    精灵表切帧工具（生成 assets/manifest.json 与逐帧 PNG）
build.sh           构建脚本
config.json        上下文窗口、余额预警与工具超时阈值
LICENSE            MITNC-1.1
source/            放置 atlas.webp（不入库）
```

## 依赖

- macOS 26+（使用 `NSGlassEffectView` 液态玻璃；若需支持旧系统，可移除玻璃分支改用深色卡片回退）
- Xcode Command Line Tools（`swiftc`）
- Python 3 + Pillow
- `webpmux`（可选，仅逐动作 webp 回退流程需要）

## 构建

```zsh
cd ~/.claude/pet
python3 -m pip install pillow   # 如未安装
./build.sh
```

产物为 `bin/CodexPet`。

### 素材

把 Codex hatch-pet V2 格式的精灵表放到 `source/atlas.webp`：8 列 × 11 行、单元 192×208，行序与帧数定义见 `build_assets.py` 的 `ATLAS_ROWS`（idle、右骑、左骑、招手、跳跃、失败、等待、照片轮盘、思考、调试机械臂、look）。`build_assets.py` 会按各行动画的联合透明包围盒裁剪并对齐，输出 `assets/<动作>/NNN.png` 与 `manifest.json`。

也可省略 atlas，改为在 `source/` 下按动作名放置独立 webp（`idle.webp`、`waving.webp` 等），脚本会走回退流程。

## 接入 Claude Code

`./install.sh` 会自动完成下面的 Hook 桥与包装函数配置，并保留原文件为 `.pet-backup`。如需手动配置或排查问题，见下。

### 1. Hook 桥

在 `~/.claude/settings.json` 注册以下 hooks（命令里的路径按实际位置修改）：

```json
{
  "hooks": {
    "SessionStart":     [{ "hooks": [{ "type": "command", "command": "[ -n \"$CODEX_PET_ID\" ] && /usr/bin/python3 /Users/<you>/.claude/pet/pet_hook.py; true", "timeout": 5 }] }],
    "UserPromptSubmit": [{ "hooks": [{ "type": "command", "command": "[ -n \"$CODEX_PET_ID\" ] && /usr/bin/python3 /Users/<you>/.claude/pet/pet_hook.py; true", "timeout": 5 }] }],
    "PreToolUse":       [{ "matcher": "", "hooks": [{ "type": "command", "command": "[ -n \"$CODEX_PET_ID\" ] && /usr/bin/python3 /Users/<you>/.claude/pet/pet_hook.py; true", "timeout": 5 }] }],
    "PostToolUse":      [{ "matcher": "", "hooks": [{ "type": "command", "command": "[ -n \"$CODEX_PET_ID\" ] && /usr/bin/python3 /Users/<you>/.claude/pet/pet_hook.py; true", "timeout": 5 }] }],
    "Notification":     [{ "hooks": [{ "type": "command", "command": "[ -n \"$CODEX_PET_ID\" ] && /usr/bin/python3 /Users/<you>/.claude/pet/pet_hook.py; true", "timeout": 5 }] }],
    "Stop":             [{ "hooks": [{ "type": "command", "command": "[ -n \"$CODEX_PET_ID\" ] && /usr/bin/python3 /Users/<you>/.claude/pet/pet_hook.py; true", "timeout": 5 }] }],
    "SessionEnd":       [{ "hooks": [{ "type": "command", "command": "[ -n \"$CODEX_PET_ID\" ] && /usr/bin/python3 /Users/<you>/.claude/pet/pet_hook.py; true", "timeout": 5 }] }]
  }
}
```

`[ -n "$CODEX_PET_ID" ]` 守卫保证非宠物会话只启动一个 shell、零 Python 开销。

### 2. Shell 包装函数

在 `~/.zshrc` 末尾添加一行（`pet_wrapper.zsh` 会按 `CODEX_PET_DIR` 定位，默认 `~/.claude/pet`）：

```zsh
source ~/.claude/pet/pet_wrapper.zsh
```

安装器写入的是带 `# >>> CodexPet >>>` / `# <<< CodexPet <<<` 标记的块，卸载时可精确移除。若 `~/.zshrc` 里已有其他来源的 `claude()` 函数，安装器只提示不覆盖，需手动合并。

包装函数还支持宠物写入的一次性 `run/<id>.restart` 标记：Claude 退出后在原终端按标记自动执行 `claude --resume <UUID>`，可带 `--model`、`--effort` 与 `--dangerously-skip-permissions`；只影响该会话。新版包装函数会写 `run/<id>.restartable` 就绪标记，缺少该标记的旧会话不会被自动重启。`claude -c/--continue` 会按当前目录最新的 transcript 解析出会话 UUID，命中 `review_off.txt` 时同样自动补上 `--dangerously-skip-permissions`。

已打开的旧终端不会自动加载新函数，需新开终端或 `source ~/.zshrc`。

## 配置

`config.json`：

| 键 | 默认 | 说明 |
| --- | --- | --- |
| `contextWindow` | 200000 | 上下文百分比的分母。Claude Code 对未识别模型按 200k 压缩，建议保持一致 |
| `balanceAlert` | 5 | 余额低于该值（元）提醒一次 |
| `toolTimeout` | 10 | 工具连续运行超过该分钟数提醒一次；0 关闭。仅作菜单未设置阈值时的默认值 |

余额接口：读取 `~/.claude/settings.json` 里 env 的 `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_BASE_URL`，host 含 `deepseek` 时请求 `/user/balance`，60 秒缓存。

Claude Code 2.1.x 只有在同时设置 `DISABLE_COMPACT` 时才读取 `CLAUDE_CODE_MAX_CONTEXT_TOKENS`，否则未识别模型一律按 200k 计算，并在约 180k 时自动压缩。因此 `contextWindow` 应与 200k 对齐，宠物百分比才和真实压缩进度一致。若确认供应商支持更大窗口并愿意自行管理压缩，可同时设置 `DISABLE_COMPACT=1` 与 `CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000`，并把 `contextWindow` 改为相同值；关闭自动压缩后超出窗口会直接报错。

其他状态（窗口位置、大小、速度、动画映射、音效、显示开关）保存在 `window.json`，运行数据在 `run/`、`stats.json`，均不入库。

## 启动

```zsh
~/.claude/pet/petctl.sh start     # 也支持 stop / restart / show / status
```

手动启动时不要用 `open`——会弹出终端窗口，关窗时宠物一并被杀：

```zsh
nohup ~/.claude/pet/bin/CodexPet >/dev/null 2>&1 & disown
```

## 说明

- Hook 事件来自 stdin 的 `hook_event_name`；配置里的 `args` 不会转发。
- Notification 中「Claude is waiting for your input」是回合结束后的空闲提醒，映射为完成；只有权限请求类才映射为等待。
- 聊天名取自 Terminal 标签的 custom title 或 iTerm2 标签名，每 8 秒刷新；无 tty 信息时回退项目目录名。

## 隐私

公开仓库不包含：角色美术素材（`source/*.webp`、`assets/`）、会话运行数据（`run/`）、统计与窗口状态（`stats.json`、`window.json`）、个人审查开关记录（`review_off.txt`）、构建产物与缓存。代码本身不含个人标识信息。

## 许可证

[MITNC-1.1](LICENSE)

本仓库中由 DylanYeung0929 有权重新授权的原创内容采用 [MITNC-1.1](LICENSE)。第三方的代码、依赖、数据集、赛题、游戏内容、图片、字体及其他素材，以及合作成果，仍适用各自的原有许可与权利声明。MITNC-1.1 是源代码可用许可证，不是 OSI 认可的开源许可证。

Original material in this repository that DylanYeung0929 has the right to relicense is available under [MITNC-1.1](LICENSE). Third-party code, dependencies, datasets, problem statements, game content, images, fonts and other materials, as well as jointly authored works, remain subject to their own licenses and rights. MITNC-1.1 is source-available, not an OSI-approved open-source license.

此前按 [MIT 许可证发布的版本](https://github.com/DylanYeung0929/codex-pet-framework/blob/e0ca174eefac0b29761d47556074ae4bc3e559b8/LICENSE)仍受其原有许可约束；本次变更不撤销既有授权。

Previously released versions under the [MIT License](https://github.com/DylanYeung0929/codex-pet-framework/blob/e0ca174eefac0b29761d47556074ae4bc3e559b8/LICENSE) remain subject to their original terms; existing grants are not revoked.
