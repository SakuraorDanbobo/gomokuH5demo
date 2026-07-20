# 五子棋 H5 项目文档

> 纯前端五子棋游戏（黑白对弈），玩家执黑先手对战电脑 AI。原生 HTML/CSS/JS，无框架、无构建步骤，双击 `index.html` 即可运行。

---

## 一、快速上手

- **运行**：直接用浏览器打开 `gomoku/index.html`。无需 Node、无需服务器、无需安装依赖。
- **技术栈**：原生 ES5 风格 JavaScript（IIFE 模块）、HTML5 Canvas 渲染棋盘、Web Audio API 合成音效、localStorage 持久化。
- **兼容**：桌面与移动端浏览器（含触摸事件处理，消除移动端点击延迟与 touch→click 重复触发）。

## 二、目录结构

```
gomoku/
├── index.html        # 页面结构：首页 / 难度选择 / 游戏 / 排行榜 四视图
├── css/
│   └── style.css     # 全部样式（约 750 行），含深色主题、木纹棋盘、回放条、模式卡片
└── js/
    ├── ai.js         # AI 引擎：三档难度 + Boss + 地形危险区（主线程与 Worker 共用）
    ├── ai-worker.js  # Web Worker 入口：importScripts('ai.js') 后台跑深度搜索
    ├── game.js       # 对局逻辑与 Canvas 渲染：落子/胜负/复盘/地形/落子动画/AI 调度
    └── app.js        # 界面编排：视图切换、难度选择、排行榜、结算弹窗
```

**依赖关系**：`app.js` → `game.js`（`GomokuGame`）→ `ai.js`（`GomokuAI`）。三者通过全局对象挂在 `window` 上，`index.html` 按 ai → game → app 顺序引入。`ai-worker.js` 是独立线程入口，由 `game.js` 按需创建，通过 `importScripts('ai.js')` 复用同一份 AI 代码——因此 ai.js 以 `self`（Worker 无 `window`）作为全局对象暴露 `GomokuAI`。

## 三、模块职责

### 3.1 ai.js — AI 引擎

对外暴露 `window.GomokuAI`：

| 导出 | 说明 |
| --- | --- |
| `chooseMove(board, size, difficulty)` | 常规难度选点，返回 `{row, col, tactic, reason}` |
| `chooseBossMove(board, size)` | Boss（影子分身）选点，一回合可被连调两次 |
| `setDangerZone(cells)` | 地形吞噬：告知 AI 即将塌陷的危险格，AI 会规避 |
| `isWin / hasLine` | 胜负判定（`hasLine` 支持自定义连子目标数） |
| `HUMAN=1 / AI=2 / EMPTY=0 / BLOCKED=3` | 棋盘格状态常量 |

**棋盘表示**：二维数组，`0` 空、`1` 黑(玩家)、`2` 白(AI)、`3` 熔岩(地形吞噬专用，等同于墙)。

**三档难度**：
- **easy**：大部分随机就近落子，30% 概率做基础成五/堵五检查。
- **medium**：贪心——先查必胜/必堵，否则取综合评分（进攻 + 0.9×防守）最高点，含少量随机避免雷同。
- **hard**：Minimax + Alpha-Beta 剪枝（目标深度 6）+ 迭代加深 + 软时限（900ms）+ 静态搜索威胁延伸（quiescence）+ **VCF 算杀**（连续冲四威胁空间搜索，最多 12 步冲四 ≈ 向后推演 24 手），并含防守算杀（拆解对手 VCF 杀路）。

**棋型评分体系**：连五 / 活四 / 冲四 / 活三 / 眠三 / 活二 / 眠二 / 单子，并识别组合杀（双冲四、四三、双活三）。`comboRank` 用于比较攻守主次，`isKiller` 判定杀棋级别。

### 3.2 game.js — 对局逻辑与渲染

`new GomokuGame(canvas, options)`，`options` 为回调集合：

| 回调 | 触发时机 |
| --- | --- |
| `onStatus(text, cls)` | 状态提示文字变化 |
| `onStep(count)` | 玩家步数变化 |
| `onGameOver({winner, steps})` | 对局结束（`winner`: `human`/`ai`/`draw`） |
| `onMove(record)` | 每手落子（供落子记录面板追加） |
| `onAIReason(info)` | AI 落子思路（战术标签 + 说明） |
| `onReset()` | 棋盘复位 |
| `onReplay(state)` | 回放状态推送（控制条渲染） |

**核心方法**：`setDifficulty` / `setMode` / `reset` / `playHuman` / `undo` / `setMuted`，以及回放系列 `startReplay / exitReplay / replaySeek / replayNext / replayPrev / replayFirst / replayLast / replayToggle`。

**渲染**：Canvas 内部固定 450px 绘制，按 `devicePixelRatio` 缩放适配高分屏；CSS 负责显示缩放。绘制网格、星位、棋子（径向渐变立体感）、最近一手橙圈标记、获胜连线红色高亮。

**音效**：`Sound` 用 Web Audio 实时合成（落子、胜、负），无音频文件；首次交互才创建 `AudioContext`（遵循浏览器自动播放策略）。

### 3.3 app.js — 界面编排

- **四视图切换**：`view-home` / `view-difficulty` / `view-game` / `view-leaderboard`，通过 `data-goto` 属性通用跳转。
- **排行榜**：localStorage 键 `gomoku_leaderboard_v1`，仅记录玩家胜局 `{name, difficulty, steps, date}`，按步数升序排名，支持按难度/模式筛选。
- **结算弹窗**：胜/负/平三态，按模式给出不同文案；提供「再来一局」「查看棋局(进入复盘)」「排行榜」。
- **音效开关**：状态持久化到 localStorage 键 `gomoku_muted_v1`。
- **难度标签**：`DIFF_LABELS = { easy:'简单', medium:'中等', hard:'困难', boss:'影子分身', terrain:'地形吞噬' }`。

## 四、玩法模式

### 4.1 常规模式（easy / medium / hard）
标准五子棋，双方五连即胜。玩家执黑先手。

### 4.2 影子分身 Boss（`mode: 'boss'`）
不平等对局：
- 电脑拥有「双子天赋」，**每两回合落两子**（第 2、4、6… 回合），其余回合落一子（留给玩家铺设双活三的空间）。
- 平衡机制：**玩家四连即胜**，电脑仍需五连。
- 电脑防守目标相应下调为「阻止玩家凑四连」（把玩家三连视作致命威胁）。

### 4.3 地形吞噬（`mode: 'terrain'`）★ 最新
活动战场是一个正方形区间 `[terrainMin, terrainMax]`，会逐圈坍塌：
- **每 4 手（玩家）**最外圈塌陷为**熔岩(BLOCKED)**，圈上的棋子连同空格一并被吞噬。
- 一直收缩到最小跨度 `MIN_SPAN=6`（即 7×7 核心区）后停止塌陷。
- **危险圈提示**：下一次将塌陷的最外圈以橙色底标示；AI 通过 `setDangerZone` 得知后，会把这些格的落子价值乘以 0.15，主动规避在此经营棋形。
- **判负/判和**：任一方先五连即胜；活动区被填满无空位则判和（"战场被熔岩吞没"）。
- **悔棋禁用**：塌陷不可逆，本模式隐藏悔棋按钮（`app.js` 中 `mode==='terrain'` 时 `btnUndo` 隐藏，`game.undo()` 也直接返回 false）。
- **参数常量**（`game.js` 顶部）：`SHRINK_EVERY=4`、`MIN_SPAN=6`。

**AI 集成要点**：熔岩(BLOCKED)对 AI 天然是墙——`candidateMoves` 只围绕真实棋子(HUMAN/AI)扩展空格，`lineInfo` 把非同色格当作被堵端，因此 BLOCKED 永远不会被当作落点，也会正确阻断连线。危险区规避是额外的评分惩罚。

## 四·五、AI 后台线程（Web Worker）

hard 难度的深度搜索（Minimax/VCF，最长约 1s）会阻塞主线程造成界面卡顿，故将其移入后台线程：

- **`js/ai-worker.js`**：`importScripts('ai.js')` 复用同一份 AI 引擎（ai.js 的 IIFE 入参改为 `typeof self !== 'undefined' ? self : this`，同时兼容主线程 window 与 Worker 的 self）。收 `{board, size, difficulty, danger}`，回 `{move}` 或 `{error}`。
- **调度层 `_computeMove(board, size, difficulty, cb)`**（game.js）：把"计算落子"与"应用落子"解耦。仅 hard 走 Worker（easy/medium 计算极快，同步即可）；`_applyAIMove` 供同步/异步两条路径共用。
- **同步兜底**：`_ensureWorker` 惰性创建并复用 Worker，`new Worker` 抛错（如 `file://` 协议下浏览器禁用）或运行期 `onerror` 时置 `_worker = null`，本次及以后自动退回主线程 `GomokuAI.chooseMove`（即原有行为）。**因此双击 index.html 仍可运行**，只是 hard 难度回到同步计算。
- **异步竞态防护**：`_aiTurn` 回调里重新校验 `over` / `current === AI`，`_applyAIMove` 落子前校验目标格仍为 EMPTY，避免计算期间复位/悔棋导致的错乱。
- **危险区跨线程同步**：危险圈是主线程状态，Worker 是独立上下文拿不到，故 `_computeMove` 用 `_dangerCells()` 把危险格随消息带给 Worker，Worker 内先 `setDangerZone` 再计算，使后台搜索与主线程行为一致（地形吞噬 + hard 时 AI 仍会规避外圈）。

## 五、复盘回放系统

对局结束后（`btn-replay` / 弹窗「查看棋局」进入）：
- 通过**前向重演**重建棋盘（`_rebuildBoardTo(n)`：清空后摆入前 n 手），而非逐步 undo，从而保留终局记录。
- 控制条：⏮首手 / ◀上一手 / ▶⏸播放暂停 / ▶▶下一手 / ⏭末手 / 进度滑块 / ✕退出；自动播放每 700ms 推进一手。
- 落子记录面板同步高亮当前手（`highlightMove`），末帧显示获胜连线。
- **地形吞噬回放确定性**：塌陷事件记录为 `terrainEvents[] = {ply, min, max}`；重建到第 n 手时，取「ply ≤ n 的最后一次塌陷」的活动范围，范围外格子标记为熔岩。因熔岩永不被落子，「先摆子再覆盖熔岩」的顺序天然正确。回放帧用独立的 `_replayDanger` 计算危险圈，不污染真实对局的 AI dangerSet。
- **回放不触发落子动画**：回放走 `_rebuildBoardTo` 静态重建，不经过 `_place`，因此拖动进度条/自动播放始终流畅。

## 五·五、落子动画

- `_place` 落子后调 `_animStone(row, col)` 启动一枚子的弹入动画（约 200ms），用 `requestAnimationFrame` 驱动（缺失时回退 `setTimeout`）。
- 缓动 `easeOutBack`：末尾轻微过冲再回落，模拟落子手感；从 scale 0 弹到 1。
- `draw` 渲染时只对正在动画的那枚子按当前 scale 缩放（`_drawStone` 新增可选 `scale` 参数），其余正常。
- **边界处理**：`reset` / `undo` / `startReplay` 三处都调 `_stopAnim()` 停掉未播完的动画，避免残留 `_anim` 干扰静态重绘。

## 六、数据持久化（localStorage）

| 键 | 内容 |
| --- | --- |
| `gomoku_leaderboard_v1` | 玩家胜局记录数组 `[{name, difficulty, steps, date}]` |
| `gomoku_muted_v1` | 音效静音偏好 `'1'`/`'0'` |

排行榜的 `difficulty` 字段对特殊模式取模式名（`boss` / `terrain`）作为独立难度分类。筛选标签：全部 / 简单 / 中等 / 困难 / Boss / 地形。

## 七、开发约定与注意事项

- **优先用标准逻辑，避免不必要的复杂度**；棋盘状态、胜负、地形都是纯数据运算，渲染与逻辑解耦（回调驱动）。
- **坐标格式**：列 A–O（字母），行 1–15（数字），如 `H8`。
- **`_place`** 是唯一落子入口，负责写棋盘、记 history、标记 lastMove、重绘、播音、触发 onMove。
- **胜负判定**通过 `_winTarget(player)` 返回该方所需连子数（Boss 模式玩家为 4，其余为 5），使 Boss 的不平等规则集中一处。
- 修改棋盘尺寸只需改 `SIZE`（当前 15），星位 `_starPoints` 为 15 路硬编码，改尺寸需一并调整。
- **AI 计算调度**：`_computeMove(board, size, difficulty, cb)` 是 AI 计算的统一入口，hard 难度优先走 Worker，其余同步；`_aiTurn` 只负责发起计算，落子逻辑集中在 `_applyAIMove`（同步/异步两条路径共用）。

## 七·五、AI 后台线程（Web Worker）

- `js/ai-worker.js` 用 `importScripts('ai.js')` 复用同一份 AI 引擎（ai.js 结尾 `(typeof self !== 'undefined' ? self : this)` 兼容 window 与 Worker 两种全局对象）。
- **仅 hard 难度**走 Worker（深搜最久，最长约 1s）；easy/medium 计算极快，仍主线程同步。
- **同步兜底**：`_ensureWorker` 惰性创建 Worker，`file://` 协议下浏览器禁用 Worker 时 `new Worker` 抛异常，自动退回主线程同步计算（即原有行为）。运行期 `onerror` 也会弃用 Worker 并同步兜底。因此**双击 index.html 仍可正常运行**，只是 hard 难度不享受后台线程。
- **异步一致性**：回调返回时局面可能已因复位/悔棋改变，`_aiTurn` 回调校验 `over`/`current`，`_applyAIMove` 再校验目标点仍为空，避免落子错位。
- **危险区跨线程传递**：危险区是主线程状态，`_computeMove` 通过 `_dangerCells()` 随消息带给 Worker，Worker 内 `setDangerZone` 后再计算，使后台搜索与主线程行为一致（地形吞噬模式 AI 才会规避外圈）。

## 八、已完成的优化项（历史）

1. AI 大师级增强：Minimax + Alpha-Beta + 迭代加深 + quiescence + VCF 算杀。
2. AI 落子思路播报（战术标签 + 通俗说明）。
3. 影子分身 Boss 不平等玩法。
4. 落子记录面板 + 音效（Web Audio 合成） + 静音持久化。
5. 复盘逐手回放（控制条 + 记录高亮同步）。
6. 地形吞噬模式（外圈逐圈塌陷为熔岩、AI 危险区规避、回放确定性重建）。
7. 落子弹入动画（easeOutBack 缓动，回放不受影响）。★ 本次完成
8. **AI 移入 Web Worker**（hard 难度深搜移出主线程，带同步兜底）。★ 本次完成

## 九、后续可选优化方向

- 塌陷/获胜连线的过渡动画（落子动画已完成，可延伸到这两处）。
- 移动端触感反馈（震动 API）、棋盘尺寸自适应更多档位。
- Worker 端搜索进度回传（显示"思考深度"进度）。

---

## 十、地形吞噬模式验证清单（建议浏览器实测）

- [ ] 难度选择页可见「地形吞噬」卡片（橙/熔岩主题），进入后顶部显示「模式：地形吞噬」。
- [ ] 每下满 4 手，最外圈变为熔岩暗红格，圈上棋子被吞噬消失。
- [ ] 下一将塌陷的外圈有橙色危险底标示；观察 AI 是否避免往危险圈落子。
- [ ] 持续塌陷到 7×7 核心区后不再收缩。
- [ ] 胜/负文案：玩家胜「绝境求生 🎉」、电脑胜「惜败」、活动区填满「平局(战场被熔岩吞没)」。
- [ ] 该模式下悔棋按钮不显示。
- [ ] 结束后复盘：逐手回放能正确重建每一帧的塌陷范围与危险圈。
- [ ] 排行榜「地形」筛选标签能筛出该模式胜局，徽章为橙色。

## 十一、落子动画 & Web Worker 验证清单（建议浏览器实测）

**落子动画**
- [ ] 玩家与电脑落子都有轻微弹入（末尾微过冲），约 200ms。
- [ ] 悔棋、进入/退出复盘、拖动进度条时无残影或卡顿。
- [ ] 地形塌陷后紧接的 AI 落子动画正常。

**Web Worker（需通过 http 服务访问才生效，如 `python -m http.server`）**
- [ ] 困难难度下电脑思考时界面不卡顿（可继续滚动/交互），DevTools → Network 可见 `ai-worker.js` 加载。
- [ ] 思考中途点「重新开始」或退出，回来后无错位落子。
- [ ] 地形吞噬 + 困难：AI 仍规避危险圈（危险区已随消息传入 Worker）。
- [ ] **`file://` 直开**（双击 index.html）：困难难度仍能正常对弈（自动退回主线程同步计算，仅思考时短暂卡顿属预期）。
