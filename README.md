# Replay UI / 回放界面

English · 中文

> **维护冻结 · Maintenance frozen** — 仅面向 Minecraft **1.21–1.21.1** + Flashback **0.39.x**。请先读「项目状态」。

让 Flashback 回放里，玩家当时打开的界面重新出现。录制时把界面**输入状态**写进回放文件，回放时由原版 Screen 自己把界面重建出来。

---

## English

### Status — read this first

- Upstream Flashback **0.50.0** (2026-11-28, **Minecraft 26.3 only**) now natively shows *recorded containers / chat / death screens when spectating a player*. The **1.21–1.21.1 branch is still on 0.39.10** and has not received that feature ([version list](https://modrinth.com/mod/flashback/versions?g=1.21.1&l=fabric)). On 1.21.1 this mod still fills the gap.
- **No new features are planned.** This project is frozen, not deleted and not deprecated: the published jar stays available, the repo stays up.
- **Do not install alongside** FlashbackContainers, Flashback Inspector, Flashback Inventories, or a Flashback build with native container replay. Both sides intercept screen input and call `setScreen`; running two together produces duplicate screens or clobbered state.
- **Honest verification note.** The container core (inventory `E`, chests, slots, carried stack, read-only input, restoring the viewer's own inventory) has had partial in-game observation. The extended states (progress bars, enchanting/beacon data, non-container screens, F3+F4, widget text, overlay input pass-through, sub-tick cursor) **exist in code but have never passed one complete in-game regression**. Test in a throwaway world before trusting an important recording.

### Go elsewhere if you can (recommended)

This project is frozen. On any newer branch there are more mature options — please use them instead of this mod:

- **Minecraft 26.3** → [Flashback 0.50.0](https://modrinth.com/mod/flashback/version/0.50.0) already shows recorded containers, chat and death screens natively. No addon needed.
- **26.2 / 26.3** → [FlashbackContainers](https://modrinth.com/mod/flashbackcontainers/version/0.5.0) (Dinaster85, GPL-3.0). Real vanilla screens, furnace flames / enchant costs / beacon levels, recorded mouse and held item, item animations, tooltips, JEI freeze fix, 18 translations, and replays still open without the mod installed. [中文资料页](https://mcmod.cn/class/32845.html).
- **1.21.6–1.21.8** → **Flashback Inspector** (GitHub, requires Flashback 0.39.0+). Writes inventory/container state into the replay packet stream, with full snapshots so seeking works.
- **1.21.11–26.3** → **Flashback Inventories** (Casual_DAV1D). Inspector-style view of hotbar, inventory, armour, offhand and opened menus.

**Minecraft 1.21–1.21.1 is the exception.** Flashback keeps that branch on 0.39.10 with crash/compatibility fixes only, and none of the addons above publish a 1.21.1 build. That is the only reason this mod still exists — if you are on 1.21.1, stay here; otherwise, go upstream.

### Design

We record **inputs**, not screenshots and not a field-by-field snapshot:

- Container protocol state (MenuType registry key, slots, carried stack, `dataSlots`, title) + generic widget text + sub-tick cursor samples
- Playback calls `MenuScreens.create` exactly once; layout, buttons, labels and textures are computed by vanilla itself — so modded containers that behave like vanilla ones need **no per-mod adapter**
- Nothing already handled by Flashback is duplicated: world, entities, skins, hotbar, equipment, camera, sounds, mob effects, boss bars, scoreboard, titles
- Rebuilt screens are read-only: no interaction reaches the replay server, and the viewer's own inventory is restored on close

### Implemented in code

| Area | What is there |
|---|---|
| Containers | All vanilla + modded containers; player inventory (`E`); MenuType resolved by registry key |
| State | Slots / carried / `dataSlots` / title / widget text / sub-tick cursor / recipe book open-close |
| Non-container | Book & quill, written book, sign, command block, structure block, creative inventory, F3+F4 switcher |
| Overlays | Input pass-through for JEI / REI / EMI widgets attached to a Screen; their text fields follow the recording |
| Config | In-game config screen; cursor recording can be switched off; `-Dreplayui.debug=true` for verbose logs |
| Optional | 3D floating panels when Spatial GUI is installed |
| Test | `/replayui testui`, see below |

### Limitations

- **Old replays cannot gain new state.** Screen data must be written while recording; it cannot be reconstructed afterwards. The format stays compatible, but newly added states only show up in freshly recorded replays.
- JEI/REI runtime singletons (bookmarks, history, currently viewed recipe page) are not restored — only widgets attached to a Screen and the player's input traces are.
- Custom non-vanilla widgets and containers whose mod is missing on the playback machine are skipped.
- F3+F4 uses a read-only custom screen: the vanilla one issues a game-mode command on key release, which would alter the replay world.
- Mob effects / boss bars / scoreboard / titles are left to Flashback and are not reimplemented here; if they are missing, the cause is upstream.
- **Conflicts** with Flashback 0.50.0 native container replay and with any third-party container replay mod.

### Test command

In a **singleplayer world or LAN host**, while a Flashback recording is running:

```
/replayui testui
```

Walks 35 states (31 real screens + 4 HUD states): clears and places a block in front of you, pre-fills the container, puts test items into hotbar slots 0–2 (**overwriting whatever is there**), opens the screen with a real right-click, then advances when you close it. `next` skips, `stop` stops and cleans up, `list` prints the checklist.

> It overwrites three hotbar slots and modifies the world — use a test save. On a remote server there is no integrated server and the command does not start.

### Requirements & install

- Minecraft 1.21–1.21.1
- Fabric Loader + Fabric API
- Flashback 0.39.x (required)

Put this mod's jar, Flashback and Fabric API together in `mods/`. Spatial GUI is optional, same folder. No configuration needed.

### Usage

Start a Flashback recording as usual, open your inventory or any container, then open the replay. Screens appear and close on their own as the timeline moves. They are read-only; `Esc` / `E` dismisses the current screen temporarily and it stays gone until the recorded state changes.

### Building

No Gradle installation is needed — the wrapper is committed:

```
gradlew.bat build    # Windows
./gradlew build      # Linux / macOS
```

Output lands in `build/libs/`. Use the same JDK as your IDE (Java 21 for MC 1.21.1). The wrapper pins Gradle 9.5.1 and downloads it on first run, so the first build needs network access.

Flashback is ARR-licensed and not on Maven, so it cannot be redistributed: drop its jar into `libs/` first (see the note in that folder). The `libs/` directory is git-ignored (only `libs/README.txt` is kept), and the built jar contains only this mod's own code.

### Troubleshooting

1. Make sure the replay was recorded **with this mod installed** — older files hold no screen data.
2. Search `replayui` in `logs/latest.log`; add the JVM argument `-Dreplayui.debug=true` for verbose output (off by default, it floods the log).
3. Do not run together with upstream native container replay or a third-party equivalent.

### Version support

Single Minecraft version (1.21.1). For multi-version builds, Stonecutter with a shared source tree is worth a look. This mod only uses Flashback APIs that have been stable for a while, but upstream 0.50.0 has moved container replay into Flashback itself — treat the official build as authoritative on newer branches.

### Licence

MIT

---

## 中文

### 项目状态（先读）

- 上游 Flashback **0.50.0**（2026-11-28，**仅 Minecraft 26.3 分支**）已原生支持「旁观玩家时看到录制过的容器 / 聊天 / 死亡屏」。而 **1.21–1.21.1 分支最新仍是 0.39.10**，该能力未下放（[版本列表](https://modrinth.com/mod/flashback/versions?g=1.21.1&l=fabric)）。因此在 1.21.1 上本模组仍有存在意义。
- **不再新增功能**。项目进入冻结维护：不删库、不标废弃、不接新需求；已发布的 jar 继续可用，仓库保持在线。
- **不要和** FlashbackContainers、Flashback Inspector、Flashback Inventories，或带原生容器回放的 Flashback 版本**同时安装**。双方都会拦截界面输入、都会 `setScreen`，同时跑会出现双界面或互相覆盖。
- **如实说明验证程度**：容器主链（背包 `E`、箱子、槽位、手持物、只读输入、关闭后还原观看者背包）有过部分真机观察；扩展状态（进度条、附魔/信标数据、非容器屏、F3+F4、widget 文本、叠加层放行、光标子帧）**代码已实现，但从未完成一次完整真机回归**。重要录制请先用测试存档自测。

### 更成熟的选择（推荐先用这些）

本项目已冻结。**只要不是 1.21.1，请优先用下列更成熟的方案，不要装本模组**：

- **Minecraft 26.3** → [Flashback 0.50.0](https://modrinth.com/mod/flashback/version/0.50.0) 已原生支持录制过的容器 / 聊天 / 死亡屏，不需要任何附属。
- **26.2 / 26.3** → [FlashbackContainers](https://modrinth.com/mod/flashbackcontainers/version/0.5.0)（Dinaster85，GPL-3.0）：真实原版界面、熔炉火焰与附魔花费与信标等级、录制鼠标与手持物、物品动画、物品提示、修复 JEI 冻结、18 语言，卸载后回放仍能正常打开。[MC百科资料页](https://mcmod.cn/class/32845.html)。
- **1.21.6–1.21.8** → **Flashback Inspector**（GitHub，需 Flashback 0.39.0+）：把背包与容器状态写进回放包流，并写入完整快照，拖动进度条也不会空。
- **1.21.11–26.3** → **Flashback Inventories**（Casual_DAV1D）：以检视界面查看快捷栏、背包、装备、副手和打开过的菜单。

**只有 Minecraft 1.21–1.21.1 是例外**：Flashback 这一分支停在 0.39.10，只收崩溃与兼容性修复；上面几个附属都没有发布 1.21.1 构建。这就是本模组还留着的唯一理由——你是 1.21.1 就留在这儿，否则请去上游。

### 设计

录的是**输入**，不是截图，也不是逐字段快照：

- 容器协议状态（MenuType registry key、槽位、手持物、`dataSlots`、标题）+ 通用 widget 文本 + 光标子帧
- 回放只调一次 `MenuScreens.create`，布局、按钮、标签、纹理由原版自己算 → 按常规方式工作的模组容器**无需逐个适配**
- 不重复 Flashback 原生已负责的部分：世界、实体、皮肤、快捷栏、装备、相机、声音、状态效果、Boss 血条、计分板、Title
- 重建出的界面只读：回放界面内的操作不会到达回放服务端；关闭后还原观看者自己的背包

### 已实现（代码层）

| 范围 | 内容 |
|---|---|
| 容器 | 原版全部 + 模组容器；背包 `E`；按 registry key 定位 MenuType |
| 状态 | 槽位 / 手持物 / `dataSlots` / 标题 / widget 文本 / 光标子帧 / 配方书开合 |
| 非容器 | 书本与笔、成书、告示牌、命令方块、结构方块、创造物品栏、F3+F4 游戏模式切换 |
| 叠加层 | 放行 JEI / REI / EMI 挂在 Screen 上的输入；其文本框跟随录像 |
| 配置 | 游戏内配置界面；光标录制可单独关闭；`-Dreplayui.debug=true` 开详细日志 |
| 可选 | 装 Spatial GUI 时以 3D 悬浮面板呈现 |
| 测试 | `/replayui testui`，见下 |

### 已知限制

- **旧回放读不出新状态**：界面数据必须录制时写入，无法事后补。格式保持兼容，但后续新增的状态只有重录才看得到。
- JEI / REI 自身单例里的书签、历史、当前查看的配方页不还原；只覆盖挂在 Screen 上的 widget 与玩家输入痕迹。
- 模组自绘的非原版 widget、以及回放机未安装对应模组的容器，会被跳过。
- F3+F4 使用只读自绘屏：原版屏松手会发命令改变回放世界。
- 状态效果 / Boss 血条 / 计分板 / Title 交由 Flashback 原生，本模组不重复实现；若回放里缺失，原因在上游。
- 与 Flashback 0.50.0 的原生容器回放、或任一第三方同类模组**同时安装会冲突**。

### 测试指令

在**单人世界或局域网主机**、开着 Flashback 录制时输入：

```
/replayui testui
```

自动巡测 35 项（31 个真界面 + 4 个 HUD 状态）：面前清格并放方块、预填容器、把测试用具放进快捷栏前 3 格（**占用即替换**）、真实右键开界面，关掉后进入下一项。`next` 跳过、`stop` 停止并清理、`list` 看清单。

> 会覆盖快捷栏前 3 格并改动世界，请用测试存档。联机服务器没有集成服务端，指令不会启动。

### 依赖与安装

- Minecraft 1.21–1.21.1
- Fabric Loader + Fabric API
- Flashback 0.39.x（必需）

把本模组 jar、Flashback、Fabric API 一起放进 `mods/`；Spatial GUI 可选，同样平级放置。无需配置。

### 使用

正常开 Flashback 录制 → 打开背包 / 箱子 / 任意界面 → 回放时界面随进度条自动出现、自动关闭。界面只读，`Esc` / `E` 可临时关掉，录制状态变化前不会再弹出。

### 构建

无需安装 Gradle，仓库已带 Wrapper：

```
gradlew.bat build    （Windows）
./gradlew build      （Linux / macOS）
```

产物在 `build/libs/`。JDK 与 IDE 中保持一致（MC 1.21.1 用 Java 21）。Wrapper 锁定 Gradle 9.5.1，首次运行会自动下载，需要联网。

Flashback 为 ARR 许可、不在 Maven，不能随项目分发：构建前先把它的 jar 放进 `libs/`（目录内有说明）。`libs/` 已被忽略（只保留 `libs/README.txt`），产物只含本模组自身代码。

### 排查

1. 确认回放是**装着本模组录的**，旧文件没有界面数据。
2. 看 `logs/latest.log` 里 `replayui` 相关行；加 JVM 参数 `-Dreplayui.debug=true` 可开详细输出（默认关闭，会刷屏）。
3. 不要同时装上游原生容器回放或第三方同类模组。

### 版本适配

单版本（1.21.1）。多版本可考虑 Stonecutter 共用源码树。本模组只用 Flashback 中较稳定的 API，但上游 0.50.0 已把容器回放收进原生，后续分支请以官方为准。

### 许可

MIT
