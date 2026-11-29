# Changelog

## v2.0.5 — 2026-11-29 — 追走廊道亮度、脚步声像、世界观引用闭环

**`chase` 追逐场景「几乎全黑」定性为渲染问题**
- 用像素基线打到 45% 行程复核：`struct 13%`（安卓）/ `11.3%`（iPhone 14），但截图里人影、顶部灯板、终点都正常渲染——判定与触发没问题，是 `light:'dark'` 的材质基色太低
- `buildWalkMesh` 深空配色整体上抬约 40%：`wallC [40,48,64]→[58,70,92]`、`floorC [24,30,42]→[34,42,58]`、`ceilC [16,20,30]→[26,32,46]`
- 复测 `struct` 提升到 **56.7% / 56.8%**，`subject` 57.1% / 58.2%，`lower` 88% / 88.4%；`layers` 与 `corridor`/`gate`/`leave` 三个走位场景指标逐位不变

**脚步音空间化**
- `AU.tone()` 增加 `pan` 参数，`createStereoPanner` 可用时按声像分边，不可用时直连 `destination` 保证旧设备不报错
- 脚步 pan = 左右脚互反 `±0.30` + 贴墙偏移 `(px/hw)*0.45` + 转向角速度 `va*0.12`，夹在 `±0.9` 内
- 新增 `echo-v14/probe-step-pan.mjs`：贴左墙 avg `-0.283`、贴右墙 `+0.283`、居中 `0.000`、持续右转 `+0.139`，三项方向断言全绿

**世界观未引用节点清零**
- `NODE_NO_REF` 7 个（`p0_params`、`b1_habitat2`、`battle_memories`、`e1_annex_force`、`i_rest_fail`、`battle_guard`、`e0_aiden`）全部通过补正文接入实体，零新增节点、零删除标记
- 涉及实体：透镜跃迁、深空打捞业、拒绝者、乐园、引力回波、守墓体、圣坛、意识科学、接口体
- 校验结果 `errors 0 / warns 4 → 3`，`THIN_NODE` 14 → 12，`FAT_NODE` 保持 6；剩余 4 个 `BACKDROP_ONLY` 为百科专属背景，设计允许

**语言包同步**
- `i18n/zh-CN`、`zh-TW`、`en` 三包同步上述 7 个节点的 `text` / `intro`，各 510 条，`generated` 更新至 2026-11-29

**回归**
- `probe-b3` 9/9、`walkall` 20/20、`allscenes` 四档 8 路径、`probe-step-pan` 4 用例、`check-all.sh` `ALL WORLD CHECKS PASSED`
- 新增节点文本冒烟：69 个非战斗节点 `showNode` + 打字机 flush 后正文全部非空，4 个战斗节点 `intro` 非空，渲染异常 0
- 单文件 167,983 B → 169,090 B（220 KB 门槛的 75.0%）

**本地资产（本次未入库，待 i18n 接入主线时一并提交）**
- `tools/check-packs.mjs` 的 `LANGS` 提取改为三写法兜底、无 `LANGS` 时降级告警；`i18n` 三包补齐 `source`/`method` 元字段（文案键本就齐平，各 510 条）

## v2.0.4 — 2026-11-28 — 体验打磨：安装提示、错误降级、死标记回收

**PWA 安装提示**
- 新增 `#pwaBar` 安装提示条：捕获 `beforeinstallprompt` 暂存事件，点击「安装」调用 `prompt()`；`appinstalled` 后自动收起
- 关闭状态持久化到 `localStorage['deep_space_echoes_pwa_dismiss_v1']`，不再反复打扰；`standalone` 运行态或 `file://` 打开时不显示
- 按钮命中区 ≥44×44px，`role=region` + `aria-label`，`prefers-reduced-motion` 下关闭入场动画

**错误边界与降级**
- 新增统一降级入口 `degrade(kind,msg)`，同类问题只提示一次
- **Canvas 不可用**：`cx` 取 2D 上下文失败时不再于 `sizeSky` 抛错中断整页脚本（此前会导致画面全黑），改走纯文字模式 + `html.no-canvas` 深空渐变底色；分享图 `genCard` 同步兜底
- **localStorage 满/被禁**：`save()` 区分配额超限与存储禁用并给出对应提示，不再静默丢档
- **AudioContext 失败**：自动静音并提示，`resume()` 补 `.catch()`，消除未捕获拒绝

**死标记回收**
- `fast` / `slow`（`p0_warp` 跃迁方式）、`keeper_stay`（`m_keeper_1` 留在圣坛）此前只写不读。现以 `alt` 变体文案接入：全速跃迁多一段船壳火花，低速跃迁多一段安睡描写，从守夜人线折返 `e1_sanctum` 时补一句回望，三类选择的心境差异真正落到文本上

**回归**
- smoke-test **63 项全通过、0 warning**（此前 `flags written but never read` 告警清零）；节点数 73 / 结局 9 / 成就 16 / 密录 17 均未变化
- 新增探针实测：三条降级路径注入故障后均正确提示且剧情可继续；三条标记分支文案均按预期渲染

## v2.0.3 — 2026-11-27 — 移动端 3D 步行显示与操作修复

**主廊道「显示很奇怪、无法操作」的根因**
- **近平面丢弃整片三角形**：`renderMesh` 只要三角形有一个顶点在相机后方（`z<0.4`）就整片丢掉。走廊墙面是按 1m 分段的四边形，站在墙边时"自己所在的那一段"必被丢弃——实测贴墙转身看向侧墙时，**屏幕 100% 面积无任何几何，只剩背景纯色**（其它角度 5%~32% 空洞）。改为对三角形做 `z>=0.3` 的 Sutherland-Hodgman 近平面裁剪后再投影，同样机位复测空洞为 **0%**
- **门板/壁灯与天花墙面共面**：门发光板与侧墙、顶灯与天花同深度，画家算法排序不稳定会闪面。分别内缩 12mm / 20mm
- **走过头穿门**：`pz` 上限原为 `len-0.55`，正前方门在 `len-1` 时可走到门板之后，整扇门从视野消失。改为有正前方门时停在门前 0.55m

**布局与适配**
- `html/body/#app` 高度改 `100dvh`，`#sky` 撑满，避免 iOS 地址栏收放时画布与投影错位；新增 `visualViewport` 的 `resize`/`scroll` 与 `orientationchange` 监听重算画布
- `sizeSky` 取值为 0 时原先直接 `return`，会让 `W/H` 保持 0、`FOC` 归零、投影全部 NaN（进走廊后一片纯色）。现回退到 `innerWidth/innerHeight`，并在渲染循环里对 0 尺寸兜底重算
- 步行时 `#stage.walking` 隐藏正文/选项/回声/战斗面板，并去掉正文层的半透明渐变遮罩，3D 场景不再被压暗
- 步行 HUD 贴底并吃 `env(safe-area-inset-bottom)`，进入按钮 `min-height:50px` 落在拇指区
- 晕影 `vignette()` 步行分支只压两侧，不再上下夹黑

**操作**
- 触摸灵敏度按屏高归一（`k=Math.max(300,H)*0.0000105`），手机小幅度滑动即可移动，不再需要拖到屏幕边缘
- 多点触控只跟随第一根手指（`TOUCH.id`），避免多指时视角乱跳
- `touchAction:none` 只作用于 `#sky`/`#app`，设置、档案等遮罩层仍可滚动
- 离开步行的所有路径（`showNode`/`showTitle`/门/退出）统一走 `ensureNotWalking()`，杜绝 HUD 残留与输入抢占导致的"点了没反应"
- 战斗日志 `#bLog` 增加 `max-height:32vh` 与内部滚动，小屏战斗日志不再把按钮顶出屏幕

**回归**
- smoke-test 63 项、probe_fix 24 项、probe_p1 13 项、probe_mobile 32 项全通过；新增渲染几何断言：5 个步行场景在贴墙/居中/门前机位无 NaN 投影、屏幕边缘无空洞

## v2.0.2 — 2026-11-27 — 战斗体验与数值平衡（P1-4 ~ P1-7 / P2）

**战斗可操作性**
- **缺撤离按钮**：三场战斗一旦能量枯竭就无法脱身，只能读档。战斗面板新增「⇤ 撤离战斗」，点击两次确认后撤回 `retreat` 记录的来源节点，并撤销 `stats.battles` 计数、不结算任何奖励
- **护盾白嫖**：`shield` 原先 +25 船体且不耗能，可以无限续命。现改为 `EN-6 · 船体+25`
- **扫描永续增益**：`BS.scanned` 置真后从不清除，文案写「下次攻击 ×1.5」，实际整场战斗受益。改为充能计数（2 次），每次命中递减并在日志播报剩余次数，按钮文案同步
- **能量枯竭软锁**：新增「应急放电」——EN 不足 12 且船体 > 18 时，可消耗 10 船体打出 10~18 伤害，避免战斗彻底卡死；`#bHint`（`aria-live`）会随 EN 分档提示补能 / 应急放电 / 撤离
- **战后回收**：非无人机战斗胜利时拆解残骸，回收 EN +20、船体 +15，缓解连续作战的能量与船体双重赤字

**数值平衡（护盾耗能后的补偿）**
- 敌人数值下调：安保无人机 80/14 → 72/13、记忆体 110/12 → 98/11、守墓体 95/13 → 86/12、回响守卫 105/14 → 84/13
- 回归验证：9 条结局路线全部可通关（此前 4 条因能量枯竭不可达）

**其余修复**
- **章节回放锁死**：`CHAPTERS.c2/c3.flags` 漏 `letter`，回放第三章时 `f4_truth` 的 `flag:letter` 选项不可选。补齐两章 flags
- **资源无上限**：`applyFx` 可让氧气破 100、能量无封顶；现统一 `CAP={o2:100,en:200,hp:130}`，`applyFx` 与 `loadSave` 双向裁剪，HUD 按上限换算百分比（HP 原以 100 为分母，与 130 上限不一致）
- **战斗日志无限增长**：`bLog` 改为最多保留 40 条
- **道具计数顺序**：`useItem` 先校验库存再 `stats.items++`，失败使用不再记账
- **步行门误入**：靠近门即自动传送，无法观察。改为出现「打开舱门」按钮（或 `E` / `Enter`），锁定门显示 🔒 与原因
- **拖动方向**：左半屏上滑前进（原下滑前进），触摸与鼠标统一
- **画布清晰度**：`devicePixelRatio`（1~2）自适应，避免高分屏模糊

**统计口径**
- 结局完成度按 9 个正式结局过滤，未知键不计入
- 回归测试：63 项冒烟检查 + 24 项事件级探针 + 13 项战斗/存档行为探针全通过

## v2.0.1 — 2026-11-27 — 可操作性修复（P0 / P1）

**阻断级修复**
- **桌面端步行卡死**：3D 步行场景原先只监听 `touchstart/touchmove/touchend`，桌面浏览器进入走廊后无法移动。现补 `pointerdown/pointermove/pointerup`（鼠标 / 触控笔，左半屏拖动前进、右半屏拖动环视），并把 `WASD` / 方向键在步行模式下路由为移动与转向（`↑↓` 前后、`←→` 转向），`Esc` 退出不变
- **键盘焦点误触隐藏按钮**：`focusables()` 原先只过滤 `disabled`，`display:none` 的隐藏选项仍可被回车选中。现统一按可见性过滤（`isShown()`）
- **主廊道三扇门不可回头**：舰桥 / 居住区 / 反应堆出口全部只回中央城区，第四扇「中央城区」门的 `flag:vb,flag:vh,flag:vr` 三旗永远无法同时为真。现上述节点均新增「沿原路返回主廊道」选项，中央门可正常开启

**逻辑与数值修复**
- **无人机战奖励双发**：`battle_drone1.winFx` 与胜利节点 `a1_drone_win.fx` 内容完全相同，`endBattleWin` 与 `showNode` 各发一次（能量 +50、备用电池 +2）。删除战斗节点重复的 `winFx`，奖励只发一次（+25 EN、+1 电池）
- **战斗贴图错配**：`startBattle` 用 `[n.id]` 查表，而剧情节点无 `id` 字段，导致三场战斗全部贴 `memories` 模型。改用战斗节点自身的 `id` 入参，并为 `battle_caretaker` 补登记
- **退出步行重复结算**：`exitWalk` 调 `showNode(WALK.back)` 会重放来源节点 `fx` 并再次 `stats.nodes++`（氧气被白扣）。`showNode` 新增静默模式，退出步行只恢复画面、不结算

**统计口径**
- 选项数 100 → 107（新增 7 条「返回主廊道」分支）
- 回归测试：63 项冒烟检查 + 23 项事件级探针全通过

## v2.0 — 2026-11-26 — Second chapter, offline install, accessibility

**内容扩展**
- 新增支线遭遇战「圣坛侧舱」：`e1_annex` 分支（扫描 −8 EN / 撬门 −8 HP / 退回），解锁隐藏舱室与 200 具遗体
- 新增第四场战斗「守墓体」：95 HP / 13 ATK，每 3 回合「墓土覆盖」（伤害 ×1.4 + 吸能 6）
- 新增结局分支与词条：`cx_caretaker`（守墓体）、成就 `gravedigger`（守墓人）、回声独白 `e1_annex_win`
- **两条可选结局分支**：`ending_keeper`「守墓人」（在支线侧舱选择留下，替两百具遗体守灯）、`ending_seed`「播种者」（持外公的罗盘在圣坛重写回响的核心）—— 结局数 7 → 9，成就 14 → 16
- 统计口径：73 节点（60 剧情）、9 结局、4 战斗、16 成就、17 词条、14 回声独白、100 个选项

**体验打磨**
- **PWA / 离线安装**：新增 `manifest.webmanifest`、`sw.js`（导航 network-first、静态资源 cache-first）、`assets/icon.svg` + 192/512 PNG，可添加到主屏幕并断网开玩
- **无障碍**：`prefers-reduced-motion` 全局降级动画、`prefers-contrast: more` 提高对比、按钮最小 44px 触控热区、键盘导航时显示 focus ring、回声区与提示条加 `aria-live` 播报、3D canvas 标记 `aria-hidden`
- **存档 v2**：新增 `SAVE_V=2` 与 `migrateSave()`，v1 老档（数组式 items、缺失 stats 字段）自动迁移并清理旧键，越界资源值钳制

**工程**
- 回归测试扩至 **63 项**：新增存档 v1→v2 迁移、越界钳制、service worker 语法与预缓存清单、manifest 链接、PWA 注册等检查
- 新增 `ci/smoke.yml`（GitHub Actions，20 秒跑完）与 `docs/CI.md` 启用说明 —— 因 token 缺 `workflow` 权限，需在网页手动落一次
- `PUBLISH.md` 重写为可直接复制的中英文发布文案（V2EX / Reddit / HN / itch.io）

## v1.9 — 2026-11-26 — Balance pass & regression harness
- **结局可达性修复**：第三章「谈判」需要 `en>=35`，但任何一条极限路线的能量上限只有 31，该结局实际锁死 → 门槛调至 25
- **最终战平衡**：「回响守卫」130 HP / 16 ATK / 每 3 回合吸能 10，在最优路线下也会弹尽必败 → 105 HP / 14 ATK / 每 4 回合吸能 6
- **叙事标记回报**：`saw_shadow` 解锁「拒绝者」词条、`log_full` 解锁「方舟」词条（此前只写不读）
- **零依赖回归测试** `tools/smoke-test.mjs`：内置 DOM/Audio/Canvas 桩，47 项检查，含 7 个结局的真实通关（资源感知路线规划 + 自动战斗）
- 修正 README：剧情节点 52（原 57）、体积 ~127 KB（原 70/87 KB）、真实 Pages 链接、成就 13（原 11）

## v1.0 — 2026-11-19 — First release
- 7,000-word original sci-fi story, 57 story nodes, 7 endings
- Resource system (O₂ / EN / HP), flags & conditional choices
- 3 turn-based battles, auto-save, ending gallery, sound effects

## v1.1 — Same day — 3D visuals
- From-scratch software 3D renderer on Canvas 2D (no WebGL): low-poly Firefly ship, rotating Eden ark, breathing sanctum, dream sea, danger scenes
- 3D battle models (drone / memories / guardian) with laser beams, explosions, shield rings and hit flashes
- Fixed: battle-loss death check blocking retry; battle node id lost on defeat

## v1.2 — Same day — Sound & battle depth
- Procedural WebAudio ambient soundtrack, per-scene modes (space / ark / sanctum / dream / danger / void)
- Enemy signature skills (burst fire, memory heal, memory flood with energy drain)
- Battle consumables (oxygen tank, spare battery) with pickups
- Chapter replay with auto-unlock

## v1.8 — 2026-11-26 — Fullscreen, settings & controller support
- One-tap fullscreen (HUD button + `F` key + gamepad Ⓧ) with automatic canvas re-layout on change
- Settings panel (HUD ⚙ / gamepad Ⓨ / `Esc`-menu): text speed, graphics quality (battery saver vs HD), screen shake, gamepad rumble — all persisted in localStorage
- Full gamepad navigation: D-pad + left stick to select, Ⓐ confirm, Ⓑ back, analog sticks for walkable scenes (move + look), connection status shown in settings
- Full keyboard support: ↑↓/←→ select, Enter/Space confirm, Esc back, `F` fullscreen, `M` mute, `1-9` quick-pick
- Screen shake feedback on player hits & explosions; haptic rumble on supported controllers

## v1.7 — 2026-11-26 — Journey stats & speedrun records
- Per-run stats on the ending screen: play time, nodes traversed, battles fought, items used
- Personal speedrun records per ending (stored locally), with "first arrival" and "new record" callouts
- Title screen now shows total voyages and cumulative play time
- Chinese README (README.zh-CN.md) + bilingual link in the English README
- First public release pushed to GitHub with Pages enabled

## v1.6 — 2026-11-26 — World bible & in-game Codex
- Full world bible in [docs/CODEX.md](docs/CODEX.md): 2079–2289 timeline, four factions, lens-jump physics ("three iron laws"), consciousness science, the Great Silence paradox, the Forefleet/Ark/Far Shore cosmology, terminology, and 7 future-story hooks
- In-game Codex: 16 lore entries unlocked as the story progresses (default entries + node-triggered unlocks), readable from the title screen
- Every number in the story is now traceable to the bible (5126 souls, 400 lifeboats, 48 hours, 214 refusers, 73,050 awakenings, 2000 distress calls)

## v1.5 — 2026-11-26 — Easter eggs & farewell walk
- Hidden chapter "Whispers of the Echo": tap the title 7 times on the title screen for a secret first-person tale told by the Echo itself
- New walkable scene "The Last Door": the "turn away" route now ends with a first-person walk down a dark corridor toward the glowing airlock
- 2 new achievements (13 total): "First Star" (crack the signal *and* be gentle to Aiden), "Whispers of the Stars" (finish the hidden chapter)
- Node effects can now unlock achievements directly (`ach` key)

## v1.4 — 2026-11-26 — Walkable 3D scenes
- Four playable first-person segments: the ark main corridor (choose doors by walking), the shadow chase, the sanctum gauntlet march, and the sunset pier walk toward grandfather
- First-person camera for the software renderer, touch controls (drag left half to move, right half to look), locked-door hints, per-scene ambient lighting
- Fixed: `flag:` condition prefix parsing (flags never matched before — conditional choices/doors now actually work)

## v1.3 — Same day — Differentiation & virality
- ✦ Echo Mode (New Game+): 13 hidden inner monologues revealed after any ending
- Captain's log: automatic decision journal + one-tap copy-paste recap for sharing
- Share cards: personalized 3:4 ending card generated in-browser (long-press to save)
- 11 achievements with a title-screen gallery
- Repository packaging: README, LICENSE, social preview image, publish playbook
