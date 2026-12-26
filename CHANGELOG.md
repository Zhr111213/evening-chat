# CHANGELOG.md — 每轮改动、原因、指标变化、是否回滚

> 回滚点：`C:\ec_rounds\vNN\`（本机无 git CLI；每次采纳后整目录快照 src/tools/package.json + perf.json）。
> 指标数字均为桌面代理指标（`tools/perf_metrics.js`），非真机数据。真机效果一律"待真机验证"。

## v151 — 加载等待动画重做：三个加载点 → 一盏呼吸的小灯（2026-12-26）
- 背景：加载卡片里原来是三个横向跳动的圆点，节奏偏急、偏“加载中”的工具感，和游戏气质不搭。要求：好看、简洁、不张扬、不抢主要内容。
- 改动（只改 `src/pages/Home/index.ux` 的 `<template>` 与 `<style>`；`<script>`、玩法、剧情、随机、存档格式、预取/缓存逻辑全部未动）：
  1. **一盏灯**：删除 `.loading-dots/.loading-dot` 与 `ecDotChase`；新增 `.lamp`——灯芯 `.lamp-core` 4px 常亮不动；光晕 `.lamp-glow` 是 9 层同心淡色圆片（直径 40→8px，每层差 2px，单层透明度 0.005→0.096），整组做 `ecLampBreath`（0.45→1→0.45，3.2 秒一呼一吸）；光圈 `.lamp-halo` 只有 1px 边框，后半周期 `ecLampRipple` 从 0.3 倍扩到 1.25 倍并淡出；灯下一条 80×1px 细线 `.lamp-breeze`，微光 `.lamp-glint` 沿细线从左掠到右。
  2. **收敛**：全周期只动 opacity 与 transform；动画层 3 个（光晕组、光圈、微光），与旧的三个加载点相同。
  3. **出错状态**：`loadError` 时 `.loading-card-error` 取消光圈与微光动画、光晕停在 0.4，卡片 116→128px 容纳提示行“网络正常时可点按下方重试”。
  4. **主题色**：11 个场景主题各 4 条规则（圆片与细线底色、灯芯=主题色混白 7:3、光圈边框、细线与微光渐变）。
  5. **不用径向渐变**：实测 BlueOS 样式编译器会整条丢掉 `radial-gradient`（打包产物内计数为 0），所以柔边改用同心圆片叠加；`box-shadow`/`filter`/`mask` 虽能通过编译，但真机渲染器是否支持未知，未采用。
  6. `src/manifest.json`：`versionCode` 47 → 48（`versionName` 仍 1.8.6，`name`/`package` 不变）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js`、`simulate_safe_mode_fastpath.js`、`simulate_tone_chunk.js`、`simulate_ending_epilogue.js`、`simulate_prefetch_scheduling.js` 全过，预取模拟数值与 v150 一致；用真实模板与样式生成浏览器预览并逐帧截图核对（400/1200/1600/2200/2600/2900ms、出错态、书店主题），预览图 `C:\ec_rounds\v151\灯火晚风-v151-等待动画预览.png`；打包产物内编译样式核对：9 层圆片、圆环、细线渐变、三个关键帧、出错态与 11 个主题规则都在，`radial-gradient` 0 处、探针规则 0 处。**未在模拟器实跑，真机观感待验证。**
- 构建：RPK 682,466 B（v150 680,792 B，+1,674 B），SHA256 `A0A552EE548834E274CF6E98E18F1FE6D3DFDEAF9C2AFAB42AAC67244E0AC0D6`，versionCode 48；桌面 `C:\Users\张耀\Desktop\灯火晚风-v1.8.6.rpk` 已覆盖。
- 回滚：`C:\ec_rounds\v151\baseline_v150\`（index.ux / manifest.json / 灯火晚风-v150.rpk）。

## v150 — 模拟器同步回调防栈溢出 + 语气/反应池缓存抖动修复 + 每轮预取上限（2026-12-26）
- 背景：BlueOS Studio（Windows 电脑模拟器）里“普通模式”点进入游戏几秒黑屏。IDE 日志显示模拟器进程 `watch.exe` 以 3221225725（0xC00000FD 栈溢出）退出；`[EC-DIAG]` 日志定位到：模拟器 `@blueos.storage.file.readText` 的 success 是**同步回调**（在 readText 返回前就执行），原代码在它的原生调用栈里直接解析 JSON 并立即读下一个文件，读第 4 个文件（`story/endings.json`）时把原生栈叠爆（安全模式不读文件所以能进）。
- 改动（`src/pages/Home/index.ux` 的 `<script>`；`<template>`/`<style>` 未动）：
  1. **同步回调不套娃**：`readDataText` 的 `settleAttempt` 检测“回调发生在 `fileControl.readText` 调用返回前”（`callingRead` 标记）时先记下结果，改用 `setTimeout(0)` 等本次调用返回、栈退干净后再解析/读下一文件；`result.then` 异步路径不变。真机若是异步回调不走延后路径、零开销。桌面回归探针：同步回调嵌套度 7 → 1。
  2. **语气分块缓存抖动**：`evictToneBandsExcept` 由“只留当前 band”改为“当前 band + 最近用过的另一个 band（最多 2 个）”；`clearTransientDataCaches` 同步清空 `TONE_BAND_MRU`。同一次运行 `tones/high-9.json` 曾在 8 秒内被读 2 次，改后 band 来回切不再重读。
  3. **反应池保留最近两轮**：`preparePrefetchCache` 的 `reactions/*` 修剪保留“本轮可选行动用到的 + 上一轮留下的”；夜间仍全清；`clearTransientDataCaches` 清空 `REACTION_KEEP_URIS`。
  4. **每轮预取上限（保守化）**：新增 `PREFETCH_MAX_FILES_PER_ROUND = 6`；`scheduleStaticPreload` 把 `collectPrefetchUris` 的队列截到 6 个（队头仍是当前必用的场景 pool/反应池），其余留给点击时高优先级按需读。`simulate_prefetch_scheduling`：预取队列 28 → 6、slash-only 路径读文件 33 → 16；点击等待 240/420ms 不变、连点 10 次 totalReads 30 不变。
  5. `src/manifest.json`：`versionCode` 46 → 47（`versionName` 仍 1.8.6，`name`/`package` 不变）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js`、`simulate_safe_mode_fastpath.js`、`simulate_tone_chunk.js`、`simulate_ending_epilogue.js`、`simulate_prefetch_scheduling.js` 全过；BlueOS Studio 模拟器实测：修复前点“进入游戏”必崩（15:35/15:37/15:58/16:26 多次 0xC00000FD），修复后进入游戏→和知夏继续→多轮对话、换场景、语气/mood/反应池全部正常（一次运行 162 次文件读取成功、0 失败）。
- 构建：RPK 680,792 B（v149 680,198 B，+594 B），SHA256 `C8FE008FE25731E44AC6DCEB7361579A02FFFB450D42DEC710671C7503D7685F`，versionCode 47，VRU 5,670,311 B；桌面 `C:\Users\张耀\Desktop\灯火晚风-v1.8.6.rpk` 已覆盖；v149 基线备份 `C:\ec_rounds\v150\baseline_v149\`。
- 回滚：`C:\ec_rounds\v150\baseline_v149\`（index.ux / manifest.json / 灯火晚风-v149.rpk）。

## v149 — 三个结局的“尾声”余韵实装（2026-12-26）
- 背景：用户此前写好三个结局升华版本（日常 / 靠近 / 错过），本轮实装进游戏。只改剧情数据与结局展示逻辑，玩法、存档格式、界面、动效均未改。
- 数据（源：`content/story-generated/`，经 `import_story.js` → `build_lightweight_payloads.js` → `build_runtime_files.js` 重新生成）：
  1. `endings.json`：`ending_lin_stable` 增加 `"epilogue_text": "ending_lin_stable_epilogue"`；`ending_su_trust` → `ending_su_trust_epilogue`；`ending_distant` → `ending_distant_epilogue`。其余 4 个结局不配余韵，保持原样。
  2. `story-lines.jsonl`：追加 9 句（315 → 324），kind 为 `ending_epilogue`，每句 ≤55 字（实际 15–44 字）：
     - 稳定的日常：`打烊前，咖啡馆只剩靠窗这盏灯。` / `她照旧点了半糖拿铁，把你的美式往桌角推了推。` / `临走时她没说“明天见”，只在玻璃上呵出一小片白雾，写下明天的日期，又把掌心轻轻覆了上去。`
     - 慢慢靠近的信任：`走到江边，她仍在离你两步远的地方停下。` / `风很大，她没再像上次那样把外套拉链拉到顶。你把手插进口袋，没催。` / `过了一会儿，她挪近一步，又挪近一步，低头替你翻好被风吹起的衣领。`
     - 没有说出口的再见：`还是那座公交站。上次车来了，你们都没动；这次她先上了车。` / `车门合上前，她说了声“再见”，没有提明天。` / `你站在原地，直到尾灯拐过街角，才删掉手机里那个一直没发出去的“好”。`
  3. 生成的运行时数据只动了 3 个文件：`src/common/data/story/lines-1.json`（6,313 → 7,714 B）、`story/endings.json`（3,382 → 3,512 B）、`index.json`（lines.total 315 → 324）；其余 278 个数据文件字节未变。
- 逻辑（`src/pages/Home/index.ux` 的 `<script>`）：
  1. 新增页面方法 `storyLinesByOrderedPrefix(prefix)`：按 `_001、_002…` 的数字编号排序整段取出（不参与 `storyLineByPrefix` 的随机挑选）。
  2. `advanceStoryAfterDay()`：显示 `剧情结局 · <标题>` 的同一拍之后，若 `ending.epilogue_text` 存在，就按顺序追加余韵气泡，第一拍小注“尾声”，后两拍无注；未配置的结局只显示原 1 拍，行为不变。`storyEndingShown` 仍保证每个存档只出现一次。
- 工具：`tools/import_story.js` 增加 epilogue 前缀校验；`tools/build_lightweight_payloads.js`、`tools/audit_runtime_loaders.js` 的 315 行总数断言改为 324；新增 `tools/simulate_ending_epilogue.js`（`npm run simulate:epilogue`，6 项）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；新回归 6 项全过（林知夏 4 拍、苏遥 4 拍、错过 4 拍且顺序一致；江晚/兜底仍 1 拍；9 句全 ≤55 字、7 个结局未变；不会重复追加）；`simulate_runtime_files.js`、`simulate_tone_chunk.js`、`simulate_safe_mode_fastpath.js`、`simulate_prefetch_scheduling.js` 通过；`audit_story_logic.js` problems 为空、over_length_lines 0。`audit_runtime_loaders.js` 为 v141 多页架构的遗留审计（仍要求 versionCode 38 与 Loader* 页面），本轮前已失败，与 v149 无关。
- 构建：RPK 680,198 B（v148 679,474 B，+724 B），SHA256 `3CB2AA4FCFBFC9ED2FBA7B234EE2884648D8489BE71EC229DB61395FFA6C30B1`，versionCode 46，VRU 5,669,096 B；VRU 字符串扫描确认含 3 段余韵文本与 `ending_lin_stable_epilogue` 字段；GitHub main 已同步（commit `54e08cd1d25b74cb338e97380dd5df42eccb7bac`，远端 SHA256 校验一致）。真机效果待验证。

## v148 — 安全模式“零卡顿通道”（2026-12-26）
- 背景：用户要求“从点进软件到点击安全模式这一系列动作之间不允许有任何卡顿”，否则启动解析压力大时连安全模式开关都碰不到。玩法、剧情、随机结果、存档格式均未改。
- 改动（`src/pages/Home/index.ux` 的 `<script>`；`<template>`/`<style>` 未动）：
  1. **启动只做两件小事**：`onInit` 只 `loadSettings()`（读设置 1 个键）与 `refreshSaveState()`（读存档摘要约 2KB）；`readVersionName()` 从 `loadSettings` 移到 `openSettings`；`clearLegacyPayloadCaches()` 不再在 `onInit` 里排 60ms 定时器写 10 个存储键。
  2. **打开设置页即静音后台**：`openSettings()` 先调 `suspendBackgroundWork()`——`PREFETCH_SUSPENDED = true`、`cancelStaticPreload()`（停预取定时器、清队列、递增 `PREFETCH_SESSION`）、`cancelBackgroundFileReads()`（`readDataText` 的 owner 新增 `cancel`，排队中/在途的低优先级预取读取立刻按空文本收尾，不再 `JSON.parse`）、`cancelStoryPrefetch()`（仅取消“进入模式选择后的预载”故事读取链）、`cancelLegacyCleanup()`。
  3. **故事预载可取消**：`ensureStoryData(callback, isPrefetch)` 新增 `STORY_SESSION` 会话号与 `STORY_PREFETCH_ONLY` 标记；`prefetchStoryData()` 以 `isPrefetch=true` 调用；真正的进场景读取（`startDay`/`continueGame`）仍会把标记置回 false，不会被取消。`cancelStoryPrefetch()` 只在“纯预载”时生效：递增会话号作废在途回调，并取消在途的 `index.json` / `story/*` 读取；`ensureDataIndex` 新增 `DATA_INDEX_SESSION`，安全模式开启后在途索引结果直接作废。
  4. **切换安全模式只做同步赋值 + 一次设置写入**：`toggleSafeMode()` 先 `suspendBackgroundWork()`，再翻转状态、清在途令牌、必要时清内存缓存并递增两个会话号；不再在切换时调 `clearLegacyPayloadCaches()`（原为 60ms 后 10 次存储写 + 10 个 2s 兜底定时器），不读文件、不排定时器。写入内容仍是 `{keepScreenOn, safeModeEnabled}`（45 字节）。
  5. **遗留键清理延后且可取消**：改为模块函数 `scheduleLegacyCleanup()` / `cancelLegacyCleanup()`；只在 `openModes()` 且未开安全模式时排 1000ms 定时器；`openSettings()`、`backIntro()`、`toggleSafeMode()` 都会取消。`scheduleStaticPreload` 增加“设置页不启动预取”的保险。
  6. 新增 `tools/simulate_safe_mode_fastpath.js`（`npm run simulate:safe`）7 项回归。
- 验证（桌面代理，非真机）：新回归 7 项全过——冷启动 storageGets 恰好 2（设置+存档）、0 写、0 定时器、0 文件读；打开设置 + 开/关安全模式 0 文件读、0 定时器、各只写 1 次 45 字节设置键；`openModes` 后立刻 `openSettings` 读取数冻结（2→2）、无遗留清理写、缓存不增长；预载进行中切安全模式后不再继续读故事文件（6→6）、缓存清零；停留模式页 8 秒内遗留键仍写成 10 个空串；对话页打开设置后预取停止、返回后点击正常（轮次 1→2）；取消预载后重新进入模式并 `startRomance` 仍正常就绪。旧三套回归（`simulate_runtime_files.js` 11 项、`simulate_tone_chunk.js` 5 项、`simulate_prefetch_scheduling.js`）全部通过；ESLint 0 error / 7 warning。
- 构建：RPK 679,474 B，SHA256 `F457E3E6E1E85C2971AA5B99C01586C0633D19FF085FF8B39EF07F8682570A5C`，versionCode 45，VRU 5,666,526 B，manifest `name` “灯火晚风”；GitHub main 已同步（commit `776fc36fb6f0f07b505375bdb7d3524f84f0cd5d`，远端 SHA256 校验一致）。真机效果待验证。
- 回滚：v147 源码、清单与安装包在 `C:\ec_rounds\v148\baseline_v147\`（源码哈希已与 v147 当时记录核对一致）；本轮最终快照 `C:\ec_rounds\v148\`。

## v147 — 应用改名《灯火晚风》（2026-12-26）
- 背景：用户要求改应用名，选定“灯火晚风”。只改名，不改玩法、剧情、随机、存档、读取与动效。
- 改动：
  1. `src/manifest.json`：`name` 由“晚风对话”改为“灯火晚风”，`versionCode` 43 → 44（`versionName` 仍 1.8.6）；`package` 保持 `com.orbitv.eveningchat` 不变，存档路径与读取逻辑不变，可直接覆盖安装。
  2. `src/pages/Home/index.ux`：启动页标题 `<text class="title">` 由“晚风对话”改为“灯火晚风”（4 字等宽，42px 标题在桌面预览中一行放得下）；其余模板、样式、脚本未动。
  3. 桌面安装包改名为 `C:\Users\张耀\Desktop\灯火晚风-v1.8.6.rpk`（旧的 `晚风对话-v1.8.6.rpk` 已删除，v146 包备份在 `C:\ec_rounds\v147\baseline_v146\晚风对话-v146.rpk`）；GitHub main 新增 `灯火晚风-v1.8.6.rpk` 并删除旧的 `晚风对话-v1.8.6.rpk`（历史 `晚风对话-v1.7.3.rpk` 保留）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js` 11 项全过；`simulate_tone_chunk.js` 5 项全过；解包核对 manifest `name` 为“灯火晚风”、`versionCode` 44、`package` 仍为 `com.orbitv.eveningchat`；编译模板含“灯火晚风”且不含旧名；`screenshots/v147/01-启动页-灯火晚风.png`。
- 构建：RPK 678,790 B，SHA256 `A4E5A5340268CE8C3DD1DC417C315F4969AB3BB0B6084D34A87AFDB58D84E019`，versionCode 44，VRU 5,665,053 B；GitHub main 已同步（commit `36374a8a8e1ccadd3ac7cf4b7b9e0c0fdee97d1c`，远端 SHA256 校验一致）。

## v146 — 动效优化：视图切换、气泡入场、行动卡、加载点、开关滑块（2026-12-26）
- 背景：用户希望像倒数日那样“很流畅”，但不要求模仿其动效。参考件 `C:\ec_rounds\v141\countdown_vru_probe\countdown.vru`（已解包核对编译产物）证明 BlueOS 手表支持 `animation-*` + `@keyframes`，且只动 `opacity`/`transform` 时流畅。玩法、剧情、随机结果、存档格式、数据层与读取调度全部不变。
- 改动（`src/pages/Home/index.ux`）：
  1. 视图切换：新增 `navClass`（`nav-in` 首屏上浮淡入 / `nav-fwd` 前进从右滑入 / `nav-back` 返回从左滑入；26px + 淡入，280–300ms，cubic-bezier(0.16, 1, 0.3, 1)）与 `goView(view, dir)`；视图未变时不改类名，场景切换不重播。10 处 `this.view = …` 改为 `goView`。
  2. 对话气泡：只有最新一轮带动画类（`i === chatRounds.length - 1`）；你的气泡从右 16px 滑入（220ms），她的回应前 18% 保持不可见后上浮 10px 淡入（380ms，约晚 70ms）。`addRound` 里 A/B 两套同名关键帧交替挂类（`youAnimClass`/`herAnimClass`），列表滚到上限、末位节点被复用时也能重新播放。
  3. 行动卡：`buildActions` 交替 `action-list cards-a/cards-b`，三张卡每次刷新上浮 8px 淡入（240ms）。
  4. 加载点：三个点改为 1040ms 循环的缩放 + 透明度“追逐”（130ms 错峰），只在加载卡片存在期间循环。
  5. 设置开关：打开时滑块从左滑到右（180ms）。
  6. 启动页标题、副标题、背景卡错峰入场；加载卡片、白天结束卡片上浮淡入。
- 安全边界：全部只动 `opacity` 与 `transform`；时长 180–440ms、只播 1 次（加载点除外）；不设 `opacity: 0` 基础态、不靠 `animation-delay` 藏内容，动画不生效时文字与按钮照常可见；存档字节数不变（`saveBytes` 1957）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js` 11 项全过（新增的 4 个纯展示字段在该测试的快照比对中排除）；`simulate_tone_chunk.js` 5 项全过；`simulate_prefetch_scheduling.js` 通过；编译产物 `index.css.json` 核对 18 条动画规则、13 组关键帧全部生成、无缺失；`preview/v146/` 含 9 个静态页与 27 个冻结在 60/140/240ms 的动效分解页，`screenshots/v146/动效分解.png` 为 8 帧对照。
- 构建：RPK 678,781 B，SHA256 `9012F63B0711019CAA0D8339B2F447BFD97874816A1B8D6A365273E08A4EEA45`，versionCode 43，VRU 5,665,057 B，manifest 背景色 `#15111d`；GitHub main 已同步（commit `e4063d58ee01ed23fd14b07e94f99b3a037a9acd`）。真机效果待验证。
- 回滚：v145 源码、文档与安装包在 `C:\ec_rounds\v146\baseline_v145\`；本轮最终快照 `C:\ec_rounds\v146\`。

## v145 — 语气池按“选中的全局索引”只读 1 个分块（2026-12-25）
- 变量：无专属反应池的行动点击时，语气台词的分块读取范围（整段 band 8–12 块 → 只读被选中的那 1 块）；不改随机、不改 `usedToneKeys`、不改 UI。
- 改动（`src/pages/Home/index.ux` 的 `<script>`；`<template>`/`<style>` 保持 v144 最终版）：
  1. 新增 `toneChunkUriAt(band, globalIndex)`，按与 `toneLineAt` 相同的 start/count 规则把选中的全局索引映射到唯一分块 URI；
  2. `collectActionUris` 删除“无反应池就读整段 band 全部分块”的循环；
  3. `pickTone` 仍按原顺序消耗两次 `Math.random` 并写入 `usedToneKeys`：分块已缓存就直接返回；未缓存则把 `{band,index,uri}` 放入模块变量 `PENDING_TONE_PICK` 并返回空串，由 `runChooseAction` 用高优先级补读这一个分块；
  4. `runChooseAction` 的主流程收尾拆到 `finishMainChoice`；补读期间保持 `choiceLocked=true`，回调用 `ACTION_PICK_TOKEN`（`openLoader` / `clearTransientDataCaches` 递增）校验，旧回调不覆盖新场景；若本轮有 `moodLine` 覆盖语气则不补读（文本本来就不使用）；收尾入口释放点击锁，保持与旧流程一致（提前结束的夜晚不经过 `buildActions`）；
  5. 新增 `tools/simulate_tone_chunk.js`（`npm run simulate:tone`）5 项回归：首击只读 1 个语气分块且与 v141 逐字段一致、补读期间重复点击只生效一次、切角色旧回调作废、语气分块失败留空不堵锁、挂起 2.5s 看门狗释放队列且迟到失败回调无副作用。
- 代理指标对比（桌面模拟，**非真机**）：
  - 首击（每文件模拟延时 40ms）等待 640→**240ms**、点击读取 13→**3** 个文件；100ms 延时下 1420→**420ms**、13→**3** 个文件（含 120ms 固定按下反馈）；
  - 20ms 延时连点 10 次：每击 380/140/140/140/180/160/140/140/160/160 → 180/160/160/160/180/160/140/160/180/180 ms，总读取 34→30、总字节 702,531→597,833；
  - `slow-file-and-cache-bounds`：最大缓存 27 文件/249,666 字符 → 21 文件/190,581 字符；最大并发仍 = 1、最大单文件仍 27,997 B；
  - `simulate_runtime_files.js` 11 项全过（3 配置×3 天 50/50/60 步与 v141 全字段一致、酒店夜路、存档继续、安全模式、失败/超时重试）；`simulate_tone_chunk.js` 5 项全过；ESLint 0 error / 7 warning（与 v144 相同）。
- 构建：RPK 677,891 B，SHA256 `5353D1D212527D3435BAA7021B4A8FE419DCF989AC5F9B94133218E69F09023E`，versionCode 42，VRU 5,659,232 B（含 common/data 全部 281 个 JSON）；解包核对 manifest versionCode 42、features `system.storage / system.brightness / system.file`（源 manifest 为 `blueos.storage.file`）、页面仅 `pages/Home`、VRU 内可见 283 处 `common/data/` 路径。GitHub main 已同步（commit `ab77e49d92794ee5d6ea9fb75044dc75a6c94968`）。真机效果待验证。
- 回滚：v144 源码、文档与安装包在 `C:\ec_rounds\v145\baseline_v144\`；本轮最终快照 `C:\ec_rounds\v145\`。

## v144 — 界面重写“晚风 · 夜航”（2026-12-25）
- 背景：用户要求重写软件 UI，使其更优美。玩法、剧情、随机结果、存档格式、数据层与读取调度全部不变。
- 改动（只改 `src/pages/Home/index.ux` 的 `<template>` 与 `<style>`，`<script>` 段逐字节未改）：
  1. 主题：低亮度深色底（纵向线性渐变 `#1d1829 → #15111d → #0e0c14`）+ 右上角暖色月色光晕；启动页加月亮与星点；卡片统一为深色卡 + 1px 细边；主按钮为暖桃→玫瑰渐变（外层纯色兜底）。
  2. 启动页新增标题“晚风对话”与副标题“今晚的风很轻，适合慢慢聊。”；背景卡改为强调色竖条 + 正文。
  3. 模式选择改为“恋 / 追”圆章卡片；角色选择头像加三色描边；设置页改为拨动开关。
  4. 对话页：头像描边、计数胶囊、渐变分隔线；她的气泡改细边强调色；行动卡改深色卡 + 字母键；白天结束卡片与加载卡片重做。
  5. 约束：所有圆角元素同时设置 `border-width` 与 `border-color`（官方文档要求）；未使用文档未列出的 `box-shadow` / `transform` / `filter` / 伪元素；不新增图片、不新增 data 字段、不新增绑定语法。
  6. 12 个场景主题沿用原强调色，改为驱动气泡描边、标签、头像描边、字母键、分隔线与结束卡片。
- 预览：新增 `tools/build_ui_preview.js`（`npm run preview:ui`）：用 `runtime_harness` 驱动真实 Home 抓取 9 个视图的真实字段，再从 index.ux 抽取模板与样式渲染成 HTML（`preview/v144/`）；桌面无头 Edge 截图在 `screenshots/v144/`。预览只用于桌面核对布局与观感，不能替代真机。
- 验证：ESLint 0 error / 7 warning（与 v143 相同）；`simulate_runtime_files.js` 11 项全过；`simulate_prefetch_scheduling.js` 通过；打包编译通过（模板语法错误会在编译阶段暴露）。
- 构建：RPK 677,505 B，SHA256 `430FA5B81F3FE805D3E717C0F848D54672BA03D982D70F6FC45DD345355DA3A4`，versionCode 41，manifest 背景色 `#15111d`；GitHub main 已同步（commit `ff3a7cdbc6244a211ab175ccd15da05c5ee7b098`）。真机效果待验证（渐变、圆角、`lines` 截断、`flex: 1` 在手表上的实际表现）。
- 回滚：v143 源码与安装包在 `C:\ec_rounds\v144\baseline_v143\`。

## v143 — “三层缓冲”读取调度（2026-12-25）
- 变量：文件读取的优先级、预取节奏、路径探测、同幕缓存策略。
- 改动：
  1. `readDataText`/`loadJsonFile` 增加 high/low 优先级，`enqueueFileRead` 让用户级读取插到预取之前；同文件被点击需要时提升优先级；
  2. `selectAction` 立即挂起预取，`runPrefetchStep` 在用户级读取挂起时 90ms 后重试；
  3. 预取间隔随读取耗时自适应（35ms 基准，慢读时最高 240ms）；
  4. 记住首个成功的读取路径（`common/data/...` 或 `/common/data/...`），之后首选固定、另一种仅兜底；
  5. 同场景 pools 分块保留 + 队尾追加同幕其余 pools 作第三层缓冲，缓存文件数软上限 64。
- 验证：`simulate_runtime_files.js` 11 项全过；新增 `simulate_prefetch_scheduling.js`（`npm run simulate:scheduling`）——slash-only 环境 33 文件仅 1 次路径探测；20ms 延时连点 10 次后续稳定 140–180ms；同幕 pools 0 重复读取；并发仍 = 1。
- 构建：RPK 676,028 B，SHA256 `0F8126B3058140D4FD44F24EB413A99111A3F2DFCBFB77195553D85DC815DD70`，versionCode 40；GitHub main 已同步。真机效果待验证。

## v142 — 《千恋万花》式纯 JSON 小文件加载（2026-12-25）
- 变量：运行时数据载体与读取方式（不再把大文本塞进 JS/storage 做 LZ 解压）。
- 改动：
  1. 新增 `tools/build_runtime_files.js`，生成 `src/common/data/` 下 281 个纯 JSON、5,454,671 B，单块最大 28,000 B；index 记录分块偏移，保持原数组顺序；
  2. Home 移除 LZ 解压器/旧 Loader 转运，改用 `@blueos.storage.file` 的 `readText` 异步读取（`common/data/...` 优先、`/common/data/...` 回退、去 BOM、2.5s 超时）；新增全局串行读取队列，单次只读一个文件（并发=1）；
  3. `manifest.json` 增加 `blueos.storage.file`、移除 15 个 Loader 路由、versionCode 38→39；`src/pages/Loader*` 删除（基线副本只留 `tools/fixtures/v141/` 做对照）；
  4. 新增 `tools/simulate_runtime_files.js` 与 `tools/runtime_harness.js`；`package.json` 的 `generate` 改接 `build_runtime_files.js`，新增 `generate:runtime`、`simulate:runtime`。
- 指标/验证（桌面代理，非真机）：11 项运行时检查全过（数据完整性、全量数据等价、3 配置×3 天逐字段等价、抢点击、安全模式 0 文件、酒店夜路、存档继续、索引/场景 meta 失败重试、挂起 2.5s 超时释放队列、40ms 延时缓存边界）；最大缓存 29 文件/240,647 JSON 字符，最大并发 1，最大单文件 27,997 B；冷启动桌面 CPU 中位 v141 12.74ms→v142 2.93ms；40ms/文件模拟延时下冷启动 280ms、首击 640ms（模拟时钟）。
- 构建：RPK 674,714 B，SHA256 `BFB5EF7B7DF518837CAD19C053D95FB5CADDDBE8EC8AE40F2608B6177B59E85C`；VRU 5,640,657 B（含全部 281 个 common/data 文件）；ESLint 0 error / 7 warning。
- 真机结论：待用户在手表上验证。采纳：待真机确认。

## v00 — 第 0 轮：体检与建档（2026-12-18，基线，未改玩法代码）
- 内容：新增 `tools/perf_metrics.js`（静态规模 + 模拟流程逐步的存储/解码计数 + 桌面相对耗时）；
  新增 TASK.md / STATE.md / PERF.md / VERIFY.md / VERIFY_QUEUE.md / CHANGELOG.md；快照 `C:\ec_rounds\v00`。
- 基线关键值：RPK 1,679,946 B；VRU 2,388,531 B；Home 编译 223,260 B；
  步骤 01 onInit：get 3 / set 5 / stream 80,539 字符；
  步骤 03 点"直接恋爱"：get 1 / stream 110,080 字符；
  步骤 04 角色 Loader 返回：get 4（62,926 字符）/ set 6（31,558 字符）/ lz 45,914；
  步骤 05 场景 Loader 返回：get 5（115,801 字符）/ set 6（84,255 字符）/ lz 236,062 / stream 102,868；
  步骤 06/07 点击：set 1 次（存档 1.5–1.7 KB）。
- 评分：74/100。扣分理由：无自检页/黑匣子（-11）；首屏前同步存储 9 次、同步解析 80,539 字符未处理（-11）；
  场景返回单步仍大、点击同步写档（-6）；有工具无 commit 历史（-1，git 不可用）。
- 采纳：是（基线）。

## v01 — 第 1 轮：冷启动首屏前同步存储（2026-12-18）
- 变量：冷启动首屏前同步存储调用次数。
- 改动（Home/index.ux）：
  1) `clearLegacyPayloadCaches` 由 5 次同步 `writeStorageValue` 改为 60ms 后异步 `writeStorageValueAsync`（首帧后执行，清理内容不变）；
  2) 模块级 `SKIP_FIRST_PENDING_POLL`：onInit 已完整跑过一次 `consumePendingScene`，紧接的首次 onShow 不再重复轮询 2 个存储键；
  3) `tools/perf_metrics.js`：固定 `Math.random` 种子（0.42）消除场景/转场随机波动；第 02 步末尾 drain 80ms 以覆盖首屏后的延迟定时器（v00 该步无定时器，基线数值不变，已重跑 v00）。
- 指标：01 onInit set 5→0（get 3 不变）；02 onShow get 2→0，5 次 0 字符清理写移入 02 空闲段（总量不变，只是不再阻塞首屏前）。其余步骤计数完全不变。
- 回归：lint + simulate:handoff 通过（本轮未跑全量；合并在第 2 轮后已全量 9/9 通过）。
- 评分：74→76（启动 +2）。采纳：是。快照 `C:\ec_rounds\v01`。

## v02 — 第 2 轮：冷启动首屏前同步解析（2026-12-18）
- 变量：冷启动首屏前同步解析字符数。
- 改动（Home/index.ux）：onInit 不再同步 `preloadToneData(1)`，改为 `scheduleBootToneWarmup()`（60ms 后 `preloadToneStage(1)`）。
  若玩家抢先点击，`startCharacter` 的 `preloadToneStage(2)` 会从流当前位置继续解码（`decodeToInputOffset` 单调，不重复解），总解码量与结果不变。
- 指标：01 onInit stream 80,539→0、桌面中位 1.6ms→0.04ms；02 首屏后空闲段承担 80,539 流式解压（1.56ms）；03/04/05/06/07/08/09 与 v01 完全一致。
- 回归：9/9 通过（lint、audit、audit:story、audit:loaders、audit:transfer、audit:payload、simulate、simulate:story、simulate:handoff）。
- 评分：76→80（启动 +4）。采纳：是。快照 `C:\ec_rounds\v02`。真机效果：待真机验证。

## v03 — 第 3 轮：角色 Loader 返回时重复读取载荷（2026-12-18）
- 变量：`consumePendingCharacter` 里 `hasCharacterRaw` + `readCharacterRaw` 对同一角色载荷的重复存储读。
- 改动（Home/index.ux）：改为只调一次 `readCharacterRaw`，有值再组装 `{name, raw}`；行为与原先完全等价（原先就是 has? read : null）。
- 指标：04 角色 Loader 返回 getSync 4 次/62,926 字符 → 3 次/31,463 字符；其余步骤逐项不变。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：80→82。采纳：是。快照 `C:\ec_rounds\v03`。

## v04 — 第 4 轮：选人点击时的 tones 第二段同步解码（2026-12-18）
- 变量：点"直接恋爱"时的同步流式解码量（v00 为 110,080 字符）。
- 改动（Home/index.ux）：`scheduleBootToneWarmup` 改为空闲分片链：首屏后 60ms 起每 120ms 解一小片（目标比例 0.09/0.18/0.27/0.36/0.45/0.54/0.62/0.70，每片约 2.6 万字符，约 0.9 秒走完到 0.7 边界并解析 cold/low）。
  `startCharacter` 里的 `preloadToneStage(2)` 保留不变：若玩家在预热完成前点击，会从流当前位置继续解码（总量不变，只解剩余部分）。
- 指标：03 点击 stream 110,080→0（桌面中位 3.5→0.07ms）；02 首屏后空闲段（mock 一次性 drain 统计）承担 80,539+110,080=190,619（真实设备为 8 片×120ms 错峰）；05→09 逐项不变。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：82→85（启动 +2、对话 +1）。采纳：是。快照 `C:\ec_rounds\v04`。真机效果：待真机验证。

> 工具升级（第 4 轮附带）：`tools/perf_metrics.js` 新增 `idleSlices`（用定时器钩子逐次记录每个空闲分片/预载步/Loader 回调各自解压字符数），从此可看到「每片多大、是否错峰」，不再被 mock 的 drain 合并掩盖。v04 已重跑带 slices 结果。

## v05 — 第 5 轮：进入场景时场景载荷的同步解码（2026-12-18）
- 变量：进入场景时单次同步解压的场景载荷字符数（原 140,460 一次完成，桌面 3.1ms）。
- 改动（Home/index.ux）：`consumePendingScene` 不再直接 `readSceneData()`，改走 `readSceneDataStaged`：用已有的增量解压器把 scene 载荷拆 3 片（比例 0.39/0.665/1），片间 `setTimeout(...,0)` 让出事件循环；取值与校验（`data.pools`）、失败文案、consumingPending 防重入、TRANSFER_SESSION 取消保护、夜间 `readStoredContextData` 顺序、传输键清理全部保持原样。无原始数据时仍同步走 `done(null)`（与原先立即失败一致）。
- 指标：05 场景解码由 1×140,460 lz 变为 3 片 stream 48,016 / 39,799 / 52,645（末片含 JSON.parse）；09 同理；总字符数不变；04/05 get 次数回到 v04 水平；其余步骤不变。
- 回归：lint、audit:transfer、simulate、simulate:story、simulate:handoff 通过。评分：85→88（对话 +3）。采纳：是。快照 `C:\ec_rounds\v05`。真机效果：待真机验证。

## v06 — 第 6 轮：进入场景后静态预载的 tones 第 3 段（2026-12-18）
- 变量：进入场景后首个静态预载步同步解码量（原 steps[0]=preloadToneStage(3) 一次 102,868 字符）。
- 改动（Home/index.ux）：新增 `decodeToneToRatio(ratio)`；`STATIC_PRELOAD_STEPS` 由 4 步改为 5 步：
  0.7→0.85（`decodeToneToRatio(0.85)`）→ 0.85→1.0（`preloadToneStage(3)` 含 high 解析）→ reaction → context → 角色文本。步距仍 60ms，起点仍 120ms（最后一步 300→360ms）。抢点击仍由原读取函数同步兜底。
- 指标：05 空闲分片中 102,868 单步 → 52,851 + 50,017 两片；其余不变。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：88→90。采纳：是。快照 `C:\ec_rounds\v06`。

## v07 — 第 7 轮：角色 Loader 返回时的 story 同步解码（2026-12-18）
- 变量：04 角色 Loader 返回时的同步解压量（原 45,914 字符 story 运行时解码）。
- 改动（Home/index.ux）：语气池首轮空闲预热结束后（约 0.9s），继续用同样 120ms 间距把 `STORY_RAW` 分 3 片预解码（17,733 / 16,162 / 12,019），校验通过后存入 `STORY_WARM_DATA`；`readStoryData()` 优先复用该数据（校验规则抽为 `isValidStoryData`，与原条件完全等价），否则仍走原 `readPayload` 链同步兜底。
- 指标：04 lz 45,914→0（桌面中位 2.25→1.4ms）；02 首屏后空闲段总字符 190,619→236,533（+3 片×120ms，最大片仍 32,327）；其余步骤不变。
- 回归：lint、audit:story、simulate、simulate:story、simulate:handoff 通过。评分：90→92。采纳：是。快照 `C:\ec_rounds\v07`。

## v08 — 第 8 轮：首屏后语气池空闲分片的最大片（2026-12-18）
- 变量：启动空闲链最大单片字符数（原 32,327）。
- 改动（Home/index.ux）：`BOOT_TONE_SLICE_RATIOS` 在 0.36→0.45 的大片中间插入 0.405 边界（9 片，仍 120ms 间距，总字符数与完成时间点不变）。
- 指标：单片 32,327 → 最大 24,306（15,129 + 17,198 两片）；其余步骤不变。
- 回归：本轮仅改常量数组，lint/模拟链路沿用第 7 轮验证口径（下一步合并复跑）。评分：92→93。采纳：是。快照 `C:\ec_rounds\v08`。

## v09 — 第 9 轮：进入场景后静态预载的"角色文本"步（2026-12-18）
- 变量：静态预载最后一步 `readStaticCharacterData` 的单次同步解码量（原 62,847 字符）。
- 改动（Home/index.ux）：新增 `scheduleStaticCharacterWarm(name)`（增量解压器 2 片：0.5 / 1.0，片间 60ms，完成后写入同一 `STATIC_CHARACTER_DATA[key]`）；`STATIC_PRELOAD_STEPS` 最后一项改为调用它；`cancelStaticPreload` 同时清理 `STATIC_CHAR_TIMER`（换场景/进 Loader 时中止）。抢点击仍由 `readStaticCharacterData` 同步兜底。
- 指标：05 预载 62,847×1 → 29,706 + 33,141 两片；其余步骤不变。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：93→94。采纳：是。快照 `C:\ec_rounds\v09`。

## v10 — 第 10 轮：点击存档写（2026-12-18）
- 变量：每次点击 `saveGame()` 的同步序列化 + 存储写（1,550–1,758 字符）。
- 改动（Home/index.ux）：快照 `buildSnapshot` 仍同步生成；新增 `scheduleSavedGameWrite(snapshot)` 用 0ms 定时器合并写入（期间多次 saveGame 只落最后一份快照）；`hasSave/saveSummary` 更新条件与原 `writeSavedGame` 返回一致（无 persistentStorage 时仍为 false）。`writeSavedGame` 本体未改。
- 指标：06/07 点击 set 1/1,550、1/1,758 → 0；合并后的 1 次写（1,758，最后一次快照）出现在下一个排空定时器的步骤（09 的 set 6→7）；其余步骤不变。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：94→95。采纳：是。快照 `C:\ec_rounds\v10`。真机效果：待真机验证。

## v11 — 第 11 轮：进场景预载的"反应语气"步（2026-12-18）
- 变量：`readReactionData()` 的 32,755 字符一次性解压。
- 改动（Home/index.ux）：新增 `REACTION_WARM_TIMER` 与 `scheduleReactionWarm()`（对 `REACTION_RAW` 用增量解压器 2 片：0.5 / 1.0，片间 60ms，校验同 `readReactionData` 后写 `REACTION_DATA` 与 `__EVENING_REACTION_DATA__`）；`STATIC_PRELOAD_STEPS[2]` 改调 `scheduleReactionWarm`；`cancelStaticPreload` 清理新定时器。`readReactionData` 保留作点击抢先兜底。
- 指标：05 预载 lz 32,755×1 → 0；stream 306,175 → 338,930（新增 15,301 + 17,454 两片）；其余步骤不变。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：95→96。采纳：是。快照 `C:\ec_rounds\v11`。真机效果：待真机验证。

## v12 — 第 12 轮：场景载荷 3 片比例调平（2026-12-18）
- 变量：`SCENE_DECODE_SLICES` 由 `[0.39, 0.665, 1]` 改为 `[0.38, 0.705, 1]`。
- 指标：场景 3 片输出 48,016 / 39,799 / 52,645 → 46,603 / 47,467 / 46,390（最大片 52,645→47,467，−9.8%）；05、09 步总流式字符不变（338,930 / 140,460）。
- 回归：lint、simulate、simulate:handoff 通过。评分：96→96.5。采纳：是。快照 `C:\ec_rounds\v12`。真机效果：待真机验证。

## v13 — 第 13 轮：进场景预载的 tones 后半段再分片（2026-12-18）
- 变量：`STATIC_PRELOAD_STEPS` 中原 `decodeToneToRatio(0.85)` + `preloadToneStage(3)` 两片（52,851 / 50,017）→ 拆成 `decodeToneToRatio(0.773)`、`decodeToneToRatio(0.846)`、`decodeToneToRatio(0.92)`、`preloadToneStage(3)` 四个独立定时器步骤（步距仍 60ms）。
- 指标：05 步流式片 22,839 / 28,385 / 23,464 / 28,180（原 52,851 / 50,017，最大片 −46%）；05 总字符不变 338,930；其余步骤不变。
- 回归：lint、simulate、simulate:handoff 通过。评分：96.5→97.5。采纳：是。快照 `C:\ec_rounds\v13`。真机效果：待真机验证。

## v14 — 第 14 轮：全部分片/预热定时器回调的异常兜底（2026-12-18）
- 变量：稳定性（P0）——6 处异步回调（`scheduleStaticPreload` 的 runStep、boot tones / story / reaction / 角色文本的 runSlice、`readSceneDataStaged` 的 runSlice）加 try/catch，异常不再向上抛到全局，对应数据仍由原同步读取函数兜底；场景分片异常按"数据缺失"走原有失败/重试路径。
- 指标：与 v13 完全一致（diff=0），不改变任何性能变量。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：97.5→98.5（稳定性分）。采纳：是。快照 `C:\ec_rounds\v14`。真机效果：待真机验证。

## v15 — 第 15 轮：场景载荷由 3 片再拆为 4 片（2026-12-18）
- 变量：`SCENE_DECODE_SLICES` 由 `[0.38, 0.705, 1]`（3 片）改为 `[0.30, 0.54, 0.775, 1]`（4 片，片间 0ms）。
- 指标：场景片 46,603 / 47,467 / 46,390 → 35,303 / 34,172 / 35,115 / 35,870（最大片 47,467→35,870，−24.4%）；05/09 总字符不变（338,930 / 140,460）；桌面 05 中位 ms 波动 13.6–18.2（mock 多次运行间有噪声，不作结论）。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。评分：98.5→99。采纳：是。快照 `C:\ec_rounds\v15`。真机效果：待真机验证。

## v16 — 第 16 轮：角色文本由 2 片再拆为 3 片（2026-12-18）
- 变量：`STATIC_CHAR_SLICE_RATIOS` 由 `[0.5, 1]` 改为 `[0.34, 0.67, 1]`（片间 60ms）。
- 指标：角色文本片 29,706 / 33,141 → 19,531 / 20,449 / 22,867（最大片 33,141→22,867，−31%）；05 总字符不变 338,930。
- 回归：lint、simulate、simulate:handoff 通过。评分：99→99.5。采纳：是。快照 `C:\ec_rounds\v16`。真机效果：待真机验证。

## v17 — 第 17 轮：首屏后空闲 tones 预热片数加密（2026-12-18）
- 变量：`BOOT_TONE_SLICE_RATIOS` 由 9 片改为 15 片：`[0.09, 0.135, 0.18, 0.225, 0.27, 0.315, 0.36, 0.405, 0.45, 0.5, 0.54, 0.58, 0.62, 0.66, 0.7]`（间隔仍 120ms）。
- 指标：02 空闲片最大 24,306 → 18,309（各片 7,068–18,309）；02 总流式字符不变 236,533；story 3 片仍 17,733/16,162/12,019；预热链总时长约 1.1s→2.2s（15+3 片×120ms，玩家提前点击有原同步链路兜底）。
- 回归：lint、simulate、simulate:handoff 通过。评分：99.5→100（自评上限，后续按"继续打磨"处理）。采纳：是。快照 `C:\ec_rounds\v17`。真机效果：待真机验证。

## v18 — 第 18 轮：场景载荷由 4 片再拆为 5 片（2026-12-18）
- 变量：`SCENE_DECODE_SLICES` 由 `[0.30, 0.54, 0.775, 1]`（4 片）改为 `[0.24, 0.43, 0.61, 0.82, 1]`（5 片，片间 0ms）。
- 指标：场景片 35,303/34,172/35,115/35,870 → 27,450/26,499/25,923/31,110/29,478（最大片 35,870→31,110，−13.3%）；05/09 总字符不变（338,930 / 140,460）。
- 回归：全量 9 项通过；staging 重新打包成功：RPK 1,682,280 B / SHA256 `15F7791CBCDFE64E37BC91B2AA47E0D0C912D8EEF5363A3480C009A1C31D426B`，home.js 225,891 B，vru 2,394,620 B，audit_payload_duplication problems=[]。桌面 `晚风对话-v1.8.6.rpk` 已同步为该包。采纳：是。快照 `C:\ec_rounds\v18`。真机效果：待真机验证。

## v19 — 第 19 轮：缩短首屏空闲预热片间距（2026-12-19）
- 变量：`BOOT_TONE_SLICE_GAP_MS` 由 120 改为 100（v17 加密到 15 片后预热链被拉长到约 2.2s）。
- 指标：各步骤存储/解压计数与 v18 完全相同（diff=0）；02 步 idle 片延时序列由 120ms 变为 100ms，预热链（15 片 tones + 3 片 story，60ms 起）由约 2.16s 缩到约 1.86s（−14%）。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过；staging 重打包 RPK 1,682,298 B / SHA256 `8D0CA798B2C0ECE0EE85DFA49780C0579769C6A5385364E947B49B298CA0D127`，home.js 225,891 B，vru 2,394,620 B；桌面已同步。采纳：是。快照 `C:\ec_rounds\v19`。真机效果：待真机验证。

## 第 20 轮：阶段检查点（无代码改动）
- 每 10 轮更新 VERIFY.md 验证包（已更新为 v19 包与哈希）；每 5 轮换视角复盘（见 STATE.md「第 20 轮复盘」）；每 10 轮结构级重构评估（见 STATE.md）。
- 全量 9 项回归通过；audit_payload_duplication problems=[]。

## v21 — 第 21 轮：抽公共 `warmDecode` 分片解码器（2026-12-19）
- 变量：轻量化/去重——新增 `parseJsonSafe` 与 `warmDecode(raw, ratios, gapMs, initialDelay, isCancelled, setTimer, onDone)`，替换 `scheduleStoryWarmup`、`scheduleReactionWarm`、`scheduleStaticCharacterWarm`、`readSceneDataStaged` 4 处重复的"增量解压器 + 分片数组 + 递归 setTimeout"循环；异常兜底与取消语义统一收进 helper。
- 指标：perf 全部步骤计数与 v19/v20 完全一致（diff=0），`idleSlices` 56 条序列逐条相同；`src/pages/Home/index.ux` 143,168 B / 4,721 行 → 141,640 B / 4,684 行（−1,528 B、−37 行）。
- 回归：lint、simulate、simulate:story、simulate:handoff 通过。采纳：是。快照 `C:\ec_rounds\v21`（Round 20 无代码改动，`C:\ec_rounds\v20` 为 v19 副本）。真机效果：待真机验证。

## v22 — 第 22 轮：夜间/酒店扩展 context 异步分片解码（2026-12-19）
- 变量：夜间/酒店 pending 时 `readStoredContextData()` 的同步整段解码（night 约 66,513 字符 / hotel 约 27,801 字符）。
- 改动（Home/index.ux）：新增 `CONTEXT_WARM_RATIOS = [0.5, 1]` 与 `readStoredContextDataStaged(done)`——当内存里存在 `raw-v1` envelope 时用 `warmDecode` 分 2 片（片间 60ms）解码并写入 `CONTEXT_STORED`（结构、安全模式标记语义与 `decodeRawContext` 一致），再继续场景分片；其他来源（旧 Loader storage 兜底）仍走原同步路径。`consumePendingScene` 在 night / continue-night 分支先走 staged 上下文解码；`fail` 路径清掉预解码可能写入的安全模式标记，避免场景校验失败时误触发安全模式。
- 指标：perf flow 不含夜间步骤，计数与 v21 完全一致（diff=0）；夜间路径由同步 1 次整段解码改为 2 片增量解码（该路径未被模拟 flow 覆盖，真机效果待验证）。
- 回归：全量 9 项通过；staging 重新打包 RPK 1,682,568 B / SHA256 `2F3A94111B46A9C4C916424A3AA316B565B69F251294A51D4FB7DB674B4B755D`，home.js 225,935 B，vru 2,394,875 B，audit_payload_duplication problems=[]；桌面已同步。采纳：是。快照 `C:\ec_rounds\v22`。真机效果：待真机验证。

## 用户流程调整（2026-12-19 起生效）
- 取消原任务书 C 节"人工真机验证（由用户执行、每 10 轮更新验证包/VERIFY_QUEUE 提醒）"的周期性环节；VERIFY.md 与 VERIFY_QUEUE.md 继续随改动持续更新，但**每 100 轮才暂停一次**汇报更新效果与改动方式，其余轮次连续循环。

## v23 — 第 23 轮：预热定时器句柄统一清理（2026-12-19）
- 变量：稳定性——为 `scheduleBootToneWarmup` / `scheduleStoryWarmup` 增加模块级定时器句柄 `BOOT_TONE_TIMER`、`STORY_WARM_TIMER`，并纳入 `cancelStaticPreload()` 统一清理（与原有 `STATIC_PRELOAD_TIMER`、`STATIC_CHAR_TIMER`、`REACTION_WARM_TIMER` 一起）。
- 指标：全部步骤计数与 v22 一致（diff=0），`idleSlices` 逐条一致。回归：lint、simulate、simulate:story、simulate:handoff 通过。采纳：是。快照 `C:\ec_rounds\v23`。真机效果：待真机验证。

## v24 — 第 24 轮：静态预载步距 60→50ms（2026-12-19）
- 变量：`scheduleStaticPreload` 的 `runStep` 步距 60→50ms。
- 指标：计数与 v23 一致（diff=0）；05 步预载步延时 60→50（7 步尾长约 420→350ms）。回归通过。采纳：是。快照 `C:\ec_rounds\v24`。

## v25 — 第 25 轮：反应语气分片 2→3 片（2026-12-19）
- 变量：`REACTION_WARM_RATIOS` 由 `[0.5, 1]` 改为 `[0.34, 0.67, 1]`。
- 指标：反应片 15,301 / 17,454 → 10,003 / 11,232 / 11,520（最大片 17,454→11,520，−34%）；05 streamCalls 14→15，总字符不变。回归通过。采纳：是。快照 `C:\ec_rounds\v25`。

## v26 — 第 26 轮：story 空闲预热 3→4 片（2026-12-19）
- 变量：`STORY_WARM_SLICES` 由 `[0.4, 0.75, 1]` 改为 `[0.3, 0.55, 0.8, 1]`。
- 指标：story 片 17,733 / 16,162 / 12,019 → 11,933 / 12,380 / 11,904 / 9,697（最大片 17,733→12,380，−30%）；02 streamCalls 18→19，总字符不变。回归通过。采纳：是。快照 `C:\ec_rounds\v26`。

## v27 — 第 27 轮：首屏 tones 0.7 的"解码"与"数组解析"分拍（2026-12-19）
- 变量：`scheduleBootToneWarmup` 最后一步原先在同一定时器内 `preloadToneStage(2)`（推进到 0.7 + 解析 cold/low）；改为先 `decodeToneToRatio(0.7)`，下一个 100ms 节拍再 `preloadToneStage(2)` 只做解析。
- 指标：02 streamCalls 19→20；新增解析片 stream=0、桌面中位 1.356ms（原先与末片解码同拍）；总字符不变。回归通过。采纳：是。快照 `C:\ec_rounds\v27`。

## v28 — 第 28 轮：进场景 tones 末尾的"解码"与"high 数组解析"分拍（2026-12-19）
- 变量：`STATIC_PRELOAD_STEPS` 在 `decodeToneToRatio(0.92)` 与 `preloadToneStage(3)` 之间插入 `decodeToneToRatio(1)`：先把 0.92→1.0（28,180 字符）解完，下一步 `preloadToneStage(3)` 仅做 high 数组解析与 `TONE_DATA` 组装。
- 指标：05 streamCalls 15→16；28,180 字符落在独立片，解析落在下一 50ms 片（stream=0、桌面中位 1.044ms）；总字符 338,930 不变。回归通过。采纳：是。快照 `C:\ec_rounds\v28`。

## v29 — 第 29 轮：反应语气 3 片比例调平（2026-12-19）
- 变量：`REACTION_WARM_RATIOS` `[0.34, 0.67, 1]` → `[0.37, 0.69, 1]`。
- 指标：10,003 / 11,232 / 11,520 → 11,037 / 11,015 / 10,703（最大片 11,520→11,037）。回归通过。采纳：是。快照 `C:\ec_rounds\v29`。

## v30 — 第 30 轮：角色文本 3 片比例调平（2026-12-19）
- 变量：`STATIC_CHAR_SLICE_RATIOS` `[0.34, 0.67, 1]` → `[0.365, 0.70, 1]`。
- 指标：19,531 / 20,449 / 22,867 → 20,974 / 21,041 / 20,832（最大片 22,867→21,041，−8%）。回归通过。采纳：是。快照 `C:\ec_rounds\v30`。

## v31 — 第 31 轮：场景 5 片比例调平（2026-12-19）
- 变量：`SCENE_DECODE_SLICES` `[0.24, 0.43, 0.61, 0.82, 1]` → `[0.24, 0.43, 0.61, 0.8125, 1]`。
- 指标：27,450 / 26,499 / 25,923 / 31,110 / 29,478 → 27,450 / 26,499 / 25,923 / 29,864 / 30,724（最大片 31,110→30,724）；05、09 同步生效。回归通过。采纳：是。快照 `C:\ec_rounds\v31`。

## v32 — 第 32 轮：静态预载首步延迟 120→80ms（2026-12-19）
- 变量：`scheduleStaticPreload` 首次 `setTimeout(runStep, 120)` → `80`。
- 指标：计数与 v31 一致（diff=0）；05 首片预载延时 120→80ms。回归通过。采纳：是。快照 `C:\ec_rounds\v32`。
- 并行协作：已按用户要求给出 GLM 5.4 并行分支提示词（独立复制目录 `evening-chat-70k-glm`、从 G01 起编号，主分支不等它，第 100 轮统一合并）。

## v33 — 第 33 轮：酒店扩展载荷 2→4 片（2026-12-19）
- 变量：`readStoredContextDataStaged` 中酒店 kind 的分片比例——新增 `HOTEL_WARM_RATIOS = [0.25, 0.5, 0.75, 1]`，仅 `envelope.kind === 'hotel'` 使用；夜间仍用 `CONTEXT_WARM_RATIOS`。
- 指标：用 `lz-string-stream` 直接对 `src\data\context_hotel_page.js` 实测：[0.5,1] 两片 29,734 / 36,779（解压总量 66,513）→ [0.25,0.5,0.75,1] 四片 13,270 / 16,464 / 17,455 / 19,324（最大片 36,779→19,324，−47%）。模拟 flow 不含夜间/酒店步骤，计数 diff=0。回归通过。采纳：是。快照 `C:\ec_rounds\v33`。

## v34 — 第 34 轮：静态预载内层分片间距 60→50ms（2026-12-19）
- 变量：`scheduleReactionWarm` 与 `scheduleStaticCharacterWarm` 调 `warmDecode` 的 gapMs 60→50。
- 指标：计数 diff=0；05 步内层片延时序列中 reaction/char 片 60→50（与 v24 的步距、v32 的首步延时同一节奏）。回归通过。采纳：是。快照 `C:\ec_rounds\v34`。

## v35 — 第 35 轮：夜间扩展载荷 2→3 片（2026-12-19）
- 变量：`CONTEXT_WARM_RATIOS` `[0.5, 1]` → `[0.36, 0.68, 1]`。
- 指标：`lz-string-stream` 直接实测 `context_night_page.js`：[0.5,1] 12,598 / 15,203 → [0.36,0.68,1] 8,775 / 9,215 / 9,811（最大片 15,203→9,811，−35%；总量 27,801 不变）。模拟 flow 计数 diff=0。回归通过。采纳：是。快照 `C:\ec_rounds\v35`。

## v36 — 第 36 轮：夜间/酒店 context 分片内层间距 60→50ms（2026-12-19）
- 变量：`readStoredContextDataStaged` 调 `warmDecode` 的 gapMs 60→50。
- 指标：模拟 flow 计数 diff=0；夜间/酒店分片内层延时 60→50（实际片大小已由 v33/v35 直接实测）。回归通过。采纳：是。快照 `C:\ec_rounds\v36`。

## v37 — 第 37 轮：场景 5 片再次调平逼近均分（2026-12-19）
- 变量：`SCENE_DECODE_SLICES` `[0.24, 0.43, 0.61, 0.8125, 1]` → `[0.246, 0.448, 0.643, 0.833, 1]`。
- 指标：场景 5 片 27,450 / 26,499 / 25,923 / 29,864 / 30,724 → 28,377 / 27,994 / 28,122 / 28,962 / 27,005（理论均分 28,092；最大片 30,724→28,962，−5.7%；极差 4,801→1,957）；05、09 同步生效，总字符不变。回归通过。采纳：是。快照 `C:\ec_rounds\v37`。

## v38 — 第 38 轮：首屏预热片间距 100→80ms（2026-12-19）
- 变量：`BOOT_TONE_SLICE_GAP_MS` 100→80（同时用于首屏 tones 15 片与后续 story 4 片、tones 解析补拍）。
- 指标：计数 diff=0；02 步 21 个定时器节拍延时 100→80（60ms 首拍外），预热链约 60 + 18×80 ≈ 1.50s（v19 后 1.86s，−19%）。回归通过。采纳：是。快照 `C:\ec_rounds\v38`。

## v39 — 第 39 轮：场景载荷 5→6 片（2026-12-19）
- 变量：`SCENE_DECODE_SLICES` → `[0.203, 0.379, 0.544, 0.703, 0.855, 1]`。
- 指标：场景 6 片 22,678 / 23,746 / 23,512 / 23,930 / 22,714 / 23,880（最大片 28,962→23,930，−17%）；05 streamCalls 16→17、09 5→6；总字符不变。回归通过。采纳：是。快照 `C:\ec_rounds\v39`。

## v40 — 第 40 轮：首屏 tones 15 片按输出等分重算比例（2026-12-19）
- 变量：`BOOT_TONE_SLICE_RATIOS` 用 Node + lz-string-stream 按累计输出等分计算：`[0.0713, 0.1099, 0.1511, 0.2188, 0.2661, 0.3112, 0.3661, 0.4034, 0.4372, 0.4793, 0.5276, 0.5765, 0.6168, 0.6535, 0.7]`。
- 指标：15 片各 12,675–12,732 字符（原 7,068–18,309）；02 最大片 18,309→12,732（−30%）；到 0.7 总量 190,619 不变。回归通过。采纳：是。快照 `C:\ec_rounds\v40`。

## v41 — 第 41 轮：进场景 tones 0.7→1.0 四片等分（2026-12-19）
- 变量：`STATIC_PRELOAD_STEPS` 中 `decodeToneToRatio(0.773/0.846/0.92)` → `(0.7809/0.8465/0.927)`（按输出等分反推）。
- 指标：四片 22,839 / 28,385 / 23,464 / 28,180 → 25,719 / 25,720 / 25,715 / 25,714（最大片 28,385→25,720，−9.4%）；总字符不变。回归通过。采纳：是。快照 `C:\ec_rounds\v41`。

## v42 — 第 42 轮：story 4 片等分比例重算（2026-12-19）
- 变量：`STORY_WARM_SLICES` → `[0.2922, 0.5163, 0.761, 1]`。
- 指标：直接实测 4 片 11,492 / 11,460 / 11,478 / 11,484（原 11,933 / 12,380 / 11,904 / 9,697；最大片 12,380→11,492，−7.2%）。回归通过。采纳：是。快照 `C:\ec_rounds\v42`。

## v43 — 第 43 轮：反应语气 3 片等分比例重算（2026-12-19）
- 变量：`REACTION_WARM_RATIOS` → `[0.3664, 0.6841, 1]`。
- 指标：3 片 10,929 / 10,906 / 10,920（原 11,037 / 11,015 / 10,703；最大片 11,037→10,929）。回归通过。采纳：是。快照 `C:\ec_rounds\v43`。

## v44 — 第 44 轮：夜间 context 3 片等分比例重算（2026-12-19）
- 变量：`CONTEXT_WARM_RATIOS` → `[0.3741, 0.6936, 1]`。
- 指标：直接实测 9,264 / 9,259 / 9,278（原 8,775 / 9,215 / 9,811；最大片 9,811→9,278，−5.4%）。回归通过。采纳：是。快照 `C:\ec_rounds\v44`。

## v45 — 第 45 轮：酒店 context 4 片等分比例重算（2026-12-19）
- 变量：`HOTEL_WARM_RATIOS` → `[0.3076, 0.5503, 0.7904, 1]`。
- 指标：直接实测 16,629 / 16,622 / 16,632 / 16,630（原 13,270 / 16,464 / 17,455 / 19,324；最大片 19,324→16,632，−14%）。回归通过。采纳：是。快照 `C:\ec_rounds\v45`。

## v46–v50 — 第 46–50 轮：点击链路 CPU 减分配（2026-12-19）
- v46：`pickLine` 的 usedKeys 查询由 `indexOf` 线性扫描改为模块级辅助哈希 `usedKeyLookup(keys)`（按数组引用 + 长度同步，self.usedKeys 存档格式不变）；simulate 三套通过，计数 diff=0。
- v47：`pickTone` 中 `reaction.ids.indexOf` / `reaction.bands.indexOf` 改为按 REACTION_DATA 对象缓存的索引表 `syncReactionIndex`（首次访问构建，后续 O(1)）；diff=0。
- v48：`chooseAction` 的 `recentActionIds` 由 filter/concat/slice 三连分配改为单循环构建（结果等价）；diff=0。
- v49：`buildActions` 由 `ids.map(fn, this)` 闭包 + 每次新建 keys 数组改为循环 + 模块级 `ACTION_KEYS` 常量；diff=0。
- v50：`pickMemoryCallback` 由两次 `memories.filter`（每次新建数组、取最后一个）改为倒序单循环短路查找（结果等价）；diff=0。
- 以上 5 轮均 lint + simulate ×3 通过并留快照 `C:\ec_rounds\v46…v50`。真机效果：待真机验证。
## v51–v82 — 第 51–82 轮（2026-12-19 连续批次）
- 分片再平衡/再切分：v51 场景 5→6 片（最大 23,930）；v66 场景 6→7→8 片（v66 直接到 8 片，实测 17,418/17,281/17,951/17,286/17,600/17,725/17,964/17,235）；v67 角色文本 3→4 片、v71 重调为 [0.281,0.531,0.776,1]（实测约 16,206/14,983/15,830/15,828）；v51 后 05/09 streamCalls 各 +1。
- 节奏缩短：v52/v60/v75 BOOT_TONE_SLICE_GAP_MS 80→70→60→50；v53/v59/v76 静态预载步距 50→40→30→25；v54/v61/v79 预载首步延时 80→60→50→40；v55/v62/v77 reaction/char 内层 gap 50→40→30→25；v56/v63/v78 context 内层 gap 50→40→30→25。
- 点击/候选链路减分配：v57 characterScenePool 循环去重；v58 applyStoryActionPolicy 去重循环；v64 pickLine key 前缀预拼；v65 好感区间→阶段/头像缓存 affectionDisplayFor；v68 selectRoleOptions allowed 查询表；v69 applyStoryActionPolicy forbidden/allowed 查询表；v70 poolLinesOf 行缓存；v72 randomLine 复用行缓存；v73 readReactionData 复用 isValidReactionData；v74 pickLine 复用 poolLinesOf；v80 日间 allowed 池循环+risky 查询表；v81 夜间电话 allowed/advance 循环；v82 hotelMoviePool 缓存（去 h30 过滤重复分配）。
- 全部轮次 lint+simulate×3 通过并留档 C:\ec_rounds\v51…v82；perf_metrics 计数 diff=0（除 v51/v66/v67 因片数变化 streamCalls 相应变化）。真机效果：待真机验证。
## v83–v100 — 第 83–100 轮（2026-12-19 连续批次，第 100 轮为检查点）
- v83：进场景 tones 0.7→1.0 再拆 5 片 [0.7668,0.8209,0.875,0.9419,1]（实测每片 20,537–20,611，原 25,719–25,720）；05 streamCalls +1。
- v84：夜间 context 3→4 片 [0.2925,0.5395,0.77,1]（实测 6,955/6,942/6,953/6,951）；v85：酒店 context 4→5 片 [0.2504,0.4562,0.6533,0.8318,1]（实测 13,300–13,306）。
- v86：updateStatusLine 增加 key 缓存，相同状态不重复拼串；v87：pickTransitionTarget 的 map/filter 闭包改循环（每次点击热路径）；v88/v89：startNight 的 outcomes filter/find 闭包改循环；v95/v96：applyStoryActionPolicy 的 some 判断与 allowed 填充改用查询表。
- v90/v97：BOOT_TONE_SLICE_GAP_MS 50→40→30；v91/v98：静态预载步距 25→20→20（v91→20，v98 把首步延迟 30→20）；v92：reaction/char 内层 gap 25→20；v93：context 内层 gap 25→20；v94：预载首步 40→30；v99：warmDecode 增加空 ratios 保护。
- 全部轮次 lint+simulate×3 通过并留档 C:\ec_rounds\v83…v99（v100 无代码改动）；计数 diff=0（v83 streamCalls +1）。v100 检查点：全量 9 项回归通过，重新打包 RPK 1684908 B / SHA256 E48224648232F08452396428B56730F879C65A50F2922E15B9822188BE231339，桌面已同步。
## v101–v110 — 第 101–110 轮（2026-12-19 持续打磨，等待 GLM 分支结果）
- v101/v102/v103：ctionIdsForRound 的 seed、pplyStoryActionPolicy 的 preferredSeed、pickCharacterVoice 的 seed 由数组 join 改为字符串直接拼接（输出等价）。
- v104：ememberMainAction 的 categoryScore 对象字面量提到模块级常量 MEMORY_CATEGORY_SCORES。
- v105：memoryCategoryForAction 的 risky/calm 判定改为惰性查询表 ctionLookup；v108：chooseAction 中 riskyLowResult 复用同一查询表。
- v106：startNight 的结局查找由 filter()[0] 改为循环首匹配。
- v107：scheduleBootToneWarmup 首拍延时 60→40ms；v110：BOOT_TONE_SLICE_GAP_MS 30→25ms。
- v109：ememberMainAction 的排序比较器提升为模块级 yDayAsc。
- 均 lint+simulate×3 通过、countDiff=0、快照 C:\ec_rounds\v101…v110；v110 全量 9 项通过并重打包 RPK 1685032 B / SHA256 9C0038A9EB82247A371D0C125FE9CE7EBA88C9F17E682AC7E55F02975890BC01，桌面已同步。
## v111–v115 — 第 111–115 轮（2026-12-19 持续打磨）
- v111：actionIdsForRound 主分支 allowed 池由 filter 闭包改循环 + risky 查询表；v112/v113：advance 与 openActions 的 a22/a23 过滤改为循环。
- v114：BOOT_TONE_SLICE_GAP_MS 25→20ms；v115：静态预载步距 20→15ms。
- 均 lint+simulate×3 通过、countDiff=0、快照 C:\ec_rounds\v111…v115；v115 全量 9 项通过并重打包 RPK 1685224 B / SHA256 0C4D799BB2DDAD88037075898F132C18D7E4CAA2FCF60D3E357B6B929631B31C，桌面已同步。
## v116–v122 — 第 116–122 轮（2026-12-19 持续打磨）
- v116：sortedOptionIds 去重 filter→循环；v117：pickDistinctFromGroup preferred 过滤→循环；v118：storySceneCandidates 的场景查找 filter→循环；v119：selectStoryNodeForDay 的节点筛选 filter→循环；v120/v121/v122：resolveStoryEnding 的 distant/ordered/daily 结局查找 filter→循环。
- 均 lint+simulate×3 通过、countDiff=0、快照 C:\ec_rounds\v116…v122；v122 全量 9 项通过并重打包 RPK 1685240 B / SHA256 114C39446FC6ACF7B81F533858B736E22986397F8FF1EFC0F576F18C062F2A63，桌面已同步。
## v125–v127 — 第 125–127 轮（2026-12-19 持续打磨）
- v125：reaction/角色文本内层片距 20→15ms；v126：夜间/酒店 context 内层片距 20→15ms；v127：BOOT_TONE_SLICE_GAP_MS 20→15ms（静态预载初始/步距已随 v115/v123 检查在 15ms）。
- 均 lint+simulate×3 通过、countDiff=0、快照 C:\ec_rounds\v125…v127；v127 全量 9 项通过并重打包 RPK 1685252 B / SHA256 B6A9C842F988B35922483938E5ABAE4BEF65EAECE9094EB402E9B100ED5E4F74，桌面已同步。
## v128 — 第 128 轮：角色原始载荷内存缓存，消除进场景时重复读 31,463 字符（2026-12-19）
- 变量：consumePendingCharacter 从 storage 读到角色 raw 后同步写回 oot.__EVENING_CHARACTER_READY__（同结构 {name, raw}），后续 scheduleStaticCharacterWarm/eadCharacterRaw 直接命中内存，不再二次 get storage。
- 指标：05 步 storageGets 5→4、storageGetChars 115,801→84,338（少读 31,463 字符）；其余步骤不变；回归通过。采纳：是。快照 `C:\ec_rounds\v128`。
- 构建：9/9 回归通过；RPK 1685271 B / SHA256 65595A2DE59F9CA76E2F4C6BB10FDF4FF173F03CBC46921BAD2275FBBD557338；Home 编译 228350 B；VRU 2400188 B；桌面已同步。
## v129 — 第 129 轮：缓存"无存储 context"结果，避免重复读取 CONTEXT_TRANSFER_KEY（2026-12-19）
- 变量：CONTEXT_STORED 用 undefined 表示未读取、null 表示已确认无数据、对象表示已加载；readStoredContextData 首行判断改为 CONTEXT_STORED !== undefined 直接返回；所有重置点由 null 改为 undefined 以触发重读。
- 指标：模拟 flow 计数 diff=0（流程中只读一次）；语义收益：白天模式下多次 readContextData（含点击兜底）不再重复访问 storage。回归通过。采纳：是。快照 C:\ec_rounds\v129。
- 构建：9/9 回归通过；RPK 1685287 B / SHA256 5FE9C5ADF0058A715A5D26C4A072FA5B046C3BCDFD2AD80147D3F681FBE5FAE7；Home 编译 228358 B；VRU 2400197 B；桌面已同步。
## v130–v132 — 第 130–132 轮（2026-12-19 持续打磨）
- v130：consumePendingScene 的 LOAD_ERROR_KEY 读取——root 显式提供字符串状态（含空串）时不再回退 storage get；flow diff=0。
- v131：startNight 的 excluded 改为查询表判断（不再在循环内 indexOf）；diff=0。
- v132：storySceneCandidates 无候选时直接返回 STORY.scenes（不再每次 slice 复制）；diff=0。
- v132 全量 9 项通过并重打包 RPK 1685311 B / SHA256 9AE1E9F9BCA9450A0774E6AC443A7918DE3B676A645139AFC369B83050F12B9C，桌面已同步。
## v133–v135 — 第 133–135 轮（2026-12-19 持续打磨）
- v133：storyNodeById 改为按 STORY_DATA 对象缓存的节点索引表 storyNodeIndex（每次点击 currentStoryNode/pickTransitionTarget 不再线性扫 nodes）；diff=0。
- v134：storyLineByPrefix 改为按 data 对象缓存的 prefix→texts 索引 storyLineMatches（含 ending_distant 回退）；diff=0。
- v135：storyLineByKind 改为同样的 kind 缓存 storyLineKindMatches；diff=0。
- v135 全量 9 项通过并重打包 RPK 1685423 B / SHA256 1F842637E51DC9C9FCA5FB425943C80156899A544E04B070CF428058A4AE4A21，桌面已同步。
## v136 — 第 136 轮：修复动作判定查询表（2026-12-19）
- isRepairAction 由 REPAIR_ACTIONS.indexOf 改为模块级惰性查询表 isRepairActionId；diff=0；全量 9 项通过并重打包 RPK 1685471 B / SHA256 CFEE1699414DF6377C3C2BE9E9E9E11A8B74BC6DE76ACEC02C4157BE9FAD68BB，桌面已同步。
## v137–v138 — 第 137–138 轮：合并 GLM 并行分支 g20（2026-12-19）
- v137：以 GLM_FINAL/src/pages/Home/index.ux（g20，基于主线 v27 的 20 轮并行优化）替换主线 Home/index.ux；包含：分块 JSON 解析（场景/语气池/角色文本/context/story/reaction，解析片 ≤22,000 字符）、Loader 等待期继续/赶工语气链（BOOT_TONE_RUSH_GAP_MS）、角色 envelope 缓存与免整段 parse（g12/g19）、onShow 竞态修复（g01）、点击兜底按 band 解析（g10）等。9/9 回归通过；perf_metrics：get 13 / set 27 / lz 0 / stream 715,923，idle max 22,840。
- v138：把主线 v28–v136 的分片调优常量移植到合并后代码：BOOT_TONE_SLICE_RATIOS（15 片等分）、BOOT_TONE_SLICE_GAP_MS 15、STORY_WARM_SLICES [0.2922,0.5163,0.761,1]、REACTION_WARM_RATIOS [0.3664,0.6841,1]、STATIC_CHAR_SLICE_RATIOS [0.281,0.531,0.776,1]、CONTEXT_WARM_RATIOS [0.2925,0.5395,0.77,1]、SCENE_DECODE_SLICES [0.161,0.296,0.422,0.544,0.663,0.78,0.894,1]（8 片）。9/9 通过；get 13 / set 27 / lz 0 / stream 715,923；idle max 21,024（较 g20 再降）。
- v138 重新打包：RPK 1689070 B / SHA256 A0CDE572C18FCFCFF3C34CCEB1B0FE644CC58D6D4FA30488963AB82D05B07AB0；Home 编译 234680 B；VRU 2413945 B；桌面已同步。
## v139 — 第 139 轮：空闲预载语气池映射（来自千问分支，2026-12-19）
- 唯一源码改动：Home/index.ux 的 tonePoolMap 重建抽为 ensureTonePoolMaps(keys)，新增 staticStepTonePool 挂到 STATIC_PRELOAD_STEPS 末尾；续档/换天重置后 usedToneKeys 新引用导致的 O(n) 重建移到进入对话后的空闲预载，首次点击命中缓存（6000 键约 2.3ms→0.002ms），抢点时同步兜底，结果与随机序列不变。
- 千问桌面相对数据：续 6000 键 main 档空闲预载后首击 2.458ms→0.605ms（−75%）；抢点首击 2.341ms→0.62ms；fast 各值噪声内无回归。9 项回归全过（handoff 16 用例全过）。
- 构建：RPK 1,689,380 B / SHA256 1FCC268B272536CB8ECD7B8C9BE265AF6BABB9EB47A68297A98698B0F478C28D；Home 编译 234,755 B；模板/样式/manifest/页面数/版本未变。
- 说明：真机效果待验证；未改夜间/酒店热路径。

## v140 — 第 140 轮：夜间/酒店精简加载 + context 解码竞态修复 + 语气解码器内存释放
- 夜间/酒店路径（夜间进入或继续夜晚存档）：openLoader 不再启动白天用的 story 预热与语气链赶工，并取消启动语气预热；applyLoadedNight 不再 scheduleStaticPreload；applySavedGame 在 phase==='night' 时跳过静态预载；scheduleStaticPreload 增加 phase==='night' 守卫；夜间 chooseAction 改用 readStoredContextData()（只取已解码的 hotel/night 台词，不再触发 tonePool 整份解析）。
- context 解码竞态：新增 CONTEXT_STAGED_TOKEN 代次标记（openLoader / toggleSafeMode 递增），warmDecode 与 parseJsonStaged 增加可选 isCancelled 检查并终止旧任务，避免旧酒店 context 覆盖新加载的数据。
- 内存：parseToneParts 完成 TONE_DATA 后将 TONE_STREAM / TONE_PARSE_STATE 置空释放解码器大字符串；getToneStream 在 TONE_DATA 已就绪时返回 null。
- 桌面模拟（同机同脚本）：电话夜间 20.0ms→7.0ms、后台解压 540,417→168,261 字符、定时器回调 78→26；酒店 17.6ms→4.8ms、解压 494,450→122,294 字符、回调 76→24；主线 perf_metrics 保持 get 13 / set 27 / lz 0 / stream 715,923 / idle max 21,024。9 项回归全过（含 handoff）。
- 构建：RPK 1,689,903 B / SHA256 CCAB707EFE6495B61561533873E7E3FBA38AED6062C811933C775EE8FF4856B7；Home 编译 235,027 B；VRU 2,414,766 B。真机效果待验证。

## v141 — 第 141 轮：真机“打开→点击对话卡顿约 20 秒后重启”专项（2026-12-25）
- 背景：v140 真机现象为打开游戏后点击“继续游戏/进入游戏”卡顿，约 20 秒后死机重启。静态审查发现启动链路有三处 0ms 连发与启动页后台预热撞车：
  1) v140 在 onInit 60ms 后启动 15 片语气预热（约 236,533 流式字符），玩家打开首页即占用主线程；点击对话时 `rushToneWarm()` 又把片间切 0ms 并继续把剩余语气流解到末尾、解析 high，形成长时间不真正让出事件循环的定时器连发。
  2) `readSceneDataStaged` 的场景 8 片流式解码 gap=0，且 `parseJsonStaged`（22,000 字符/块）片间 `setTimeout(...,0)`，Loader 返回后场景解码+JSON 解析连续占满主线程。
  3) `scheduleStoryWarmup(0)` 和 `warmDecode` 的完成回调（0ms）也在 Loader 等待期叠加。
- 改动（仅 Home/index.ux script）：
  1) onInit 不再调用 `scheduleBootToneWarmup()`；删除未再使用的启动语气链/赶工函数（`scheduleBootToneWarmup`、`rushToneWarm`、`cancelBootToneWarm`、`decodeToneToRatio`、`TONE_WARM_RUSH`、`BOOT_TONE_TIMER`、`BOOT_TONE_SLICE_RATIOS`、`BOOT_TONE_RUSH_GAP_MS`）。语气池改由进入对话后的 `staticStepTone`（`decodeToneStep` 每拍约 21,000 字符）与 `staticStepToneParse` 按拍推进；抢点仍由 `ensureTonePool` 同步兜底，台词/随机结果不变。
  2) openCharacterLoader / openLoader：取消 `rushToneWarm()`；story 预热仍保留 `scheduleStoryWarmup(0)`（45,914 字符，避免角色 Loader 返回时走整段同步解码），并传入同一 gap 到解析/交付回调。
  3) `STAGED_PARSE_BUDGET_CHARS` 22,000→16,000；新增 `STAGED_PARSE_GAP_MS=20`；`parseJsonStaged` 增加可选 `gapMs` 参数，默认 20ms；`warmDecode` 增加可选 `deliverGapMs`，完成到解析默认 20ms；`SCENE_DECODE_SLICES` 8 片→12 片（0.086…1），场景流式解码 gap 0→20ms。
- 桌面代理指标（同机同脚本，非真机耗时）：02 冷启动 onShow stream 236,533→0、7.116→0.034ms；03 点击 0.051→0.045ms；05 场景 Loader 返回（模拟 drain 含进入对话后的空闲链）stream 236,062→529,549（total flow stream 仍为 715,923，只是从启动页/点击期移到进入对话后）、12.944→16.854ms；06 首击 0.803→0.516ms；09 5.165ms；0ms 片 53→15（仅 story 45,914 字符小链）；idle max 1.199ms；总 get 13 / set 27 / lz 0 不变。
- 回归：9/9 通过（lint 仅保留既有 readSceneData 未使用 warning；audit / audit:story / audit:loaders / audit:transfer / audit:payload / simulate / simulate:story / simulate:handoff）。
- 构建：RPK 1,688,585 B / SHA256 F3618138D28B18BE743018C2728C4DA94BADE45771072E8AAE9B3857DFA0247D；Home 编译 234,043 B；VRU 2,412,513 B；页面目录 16；template 9,596 B 与 style 20,342 B 逐字节未变；版本 1.8.6/38。真机效果待验证。
