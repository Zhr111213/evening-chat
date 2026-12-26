# STATE.md — 进度、最优版本、待解决问题、下一轮计划

更新时间：2026-12-26

## 当前状态
- 阶段：**v151（加载等待动画重做：三个跳动加载点 → 一盏在风里慢慢呼吸的小灯。只改 `<template>` 与 `<style>`，脚本、玩法、剧情、随机、存档格式、预取与缓存逻辑全部未动）。**
- 当前最优版本：**v151**（versionCode 48）。
- 桌面安装包：`C:\Users\张耀\Desktop\灯火晚风-v1.8.6.rpk`，682,466 B，SHA256 `A0A552EE548834E274CF6E98E18F1FE6D3DFDEAF9C2AFAB42AAC67244E0AC0D6`；manifest `name` “灯火晚风”、versionCode 48、背景色 `#15111d`、`package` 仍 `com.orbitv.eveningchat`。v150 基线备份 `C:\ec_rounds\v151\baseline_v150\`（index.ux / manifest.json / 灯火晚风-v150.rpk，680,792 B）；本轮归档 `C:\ec_rounds\v151\`。
- v151 改动（`src/pages/Home/index.ux`，SHA256 `B590762374054E66B07BC331C72203D4C51271D00EE616B032DCB2350A5A0C27`；`src/manifest.json` SHA256 `2FC76409F124CB0D05348537286B2D70934FFA4C285D31BA03240ADA17B9CC19`）：
  1. **等待动画**：`.loading-dots/.loading-dot`（3 个跳动圆点 + `ecDotChase`）删除，改为 `.lamp`（灯芯 `.lamp-core` 4px 常亮；光晕 `.lamp-glow` 包 9 层同心淡色圆片 `.lamp-glow-a…i`，直径 40→8px、每层差 2px、透明度 0.005→0.096 逐层递增，整组做 `ecLampBreath` 0.45→1→0.45 呼吸；光圈 `.lamp-halo` 只有边框的圆环，后半周期 `ecLampRipple` 从 0.3 倍扩到 1.25 倍并淡出；灯下细线 `.lamp-breeze` 80×1px 线性渐变 + 微光 `.lamp-glint` `ecLampBreeze` 从左掠到右）。周期 3.2 秒；只动 opacity 与 transform；动画层 3 个（与旧的三个加载点相同）。
  2. **出错状态**：`loadError` 时卡片加 `loading-card-error`（高度 116→128px），光圈与微光 `animation-name: none`、光晕停在 0.4，不再有循环动画。
  3. **主题色**：11 个场景主题的 `.loading-dot` 规则改为 `.lamp-glow-a…i` / `.lamp-halo` / `.lamp-core`（灯芯为主题色与白色 7:3 混合）/ `.lamp-breeze` / `.lamp-glint`。
  4. **不用径向渐变**：BlueOS 样式编译器只认线性渐变，`radial-gradient` 会被整条丢掉（已用打包产物核对），所以柔边用同心圆片叠出；径向渐变写法已全部移除。
  5. `src/manifest.json`：`versionCode` 47→48（`versionName` 仍 1.8.6）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js`、`simulate_safe_mode_fastpath.js`、`simulate_tone_chunk.js`、`simulate_ending_epilogue.js`、`simulate_prefetch_scheduling.js` 全过（预取模拟数值与 v150 一致：队列 6、slash-only 读 16、连点 10 次读 30 / 599,364 B）；用真实模板与样式生成浏览器预览并逐帧截图核对（400/1200/1600/2200/2600/2900ms、出错态、书店主题）；打包产物内编译样式核对：9 层圆片、圆环、细线渐变、动画、出错态与 11 个主题规则都在，`radial-gradient` 0 处。
- 未做：没有在 BlueOS Studio 模拟器里实跑（避免接管桌面）；真机观感与流畅度待验证，见 `VERIFY_QUEUE.md` Q6–Q15。**所有数字均为桌面代理。**

## 历史版本（v150）
- 阶段：**v150（BlueOS Studio 模拟器“进入游戏→普通模式黑屏”修复：同步回调防栈溢出；语气分块缓存抖动修复（保留 2 个 band）；反应池保留最近两轮；每轮预取上限 PREFETCH_MAX_FILES_PER_ROUND = 6）。玩法、剧情、随机、存档格式、界面、动效均未改。**
- 桌面安装包：`C:\Users\张耀\Desktop\灯火晚风-v1.8.6.rpk`，680,792 B，SHA256 `C8FE008FE25731E44AC6DCEB7361579A02FFFB450D42DEC710671C7503D7685F`；manifest `name` “灯火晚风”、versionCode 47、背景色 `#15111d`、`package` 仍 `com.orbitv.eveningchat`。v149 基线备份 `C:\ec_rounds\v150\baseline_v149\灯火晚风-v149.rpk`（680,198 B）。GitHub main 已推送（commit `74ff78ceece8e122426f27ef40100c41124d984a`，远端 RPK 680,792 B / SHA256 `C8FE008F…D7685F` 与本地一致）。
- v150 改动（`src/pages/Home/index.ux` 的 `<script>`；`<template>`/`<style>` 未动）：
  1. **同步回调防栈溢出**：`readDataText` 的 `settleAttempt` 发现 `fileControl.readText` 在调用返回前就同步回调时（`callingRead` 标记），先记下结果并 `setTimeout(0)` 等本次调用返回后再继续解析/读下一文件；异步回调（真机）零开销。修复前 BlueOS Studio 模拟器连续读第 4 个文件（`story/endings.json`）即 0xC00000FD 栈溢出退出；修复后模拟器全流程可进入对话（一次运行读文件 162 次成功、0 失败）。
  2. **语气分块缓存抖动**：`evictToneBandsExcept` 保留当前 band + 最近用过的另一个 band（最多 2 个）；`clearTransientDataCaches` 清空 `TONE_BAND_MRU`。
  3. **反应池保留最近两轮**：`preparePrefetchCache` 保留本轮可选行动 + 上一轮留下的 `reactions/*.json`；夜间仍全清；`clearTransientDataCaches` 清空 `REACTION_KEEP_URIS`。
  4. **每轮预取上限**：新增 `PREFETCH_MAX_FILES_PER_ROUND = 6`，`scheduleStaticPreload` 把预取队列截到 6 个（队头仍是当前必用 pools/反应池），其余点击时高优先级按需读。`simulate_prefetch_scheduling`：队列 28→6、slash-only 读文件 33→16，点击等待 240/420ms 不变。
  5. `src/manifest.json`：`versionCode` 46→47（`versionName` 仍 1.8.6）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js`、`simulate_safe_mode_fastpath.js`、`simulate_tone_chunk.js`、`simulate_ending_epilogue.js`、`simulate_prefetch_scheduling.js` 全过。
- 真机待验证：见 `VERIFY_QUEUE.md` Q6–Q14。**所有数字均为桌面代理。**

## 历史版本（v149）
- 阶段：**v149（三个结局的“尾声”余韵实装：`ending_lin_stable` / `ending_su_trust` / `ending_distant` 在“剧情结局”那一拍后各追加 3 拍按编号顺序的尾声；其余 4 个结局不变。玩法、存档格式、界面、动效均未改）。**
- 当前最优版本：**v149**（versionCode 46）。
- 桌面安装包：`C:\Users\张耀\Desktop\灯火晚风-v1.8.6.rpk`，680,198 B，SHA256 `3CB2AA4FCFBFC9ED2FBA7B234EE2884648D8489BE71EC229DB61395FFA6C30B1`；manifest `name` “灯火晚风”、背景色 `#15111d`、`package` 仍 `com.orbitv.eveningchat`；GitHub main 已同步（commit `54e08cd1d25b74cb338e97380dd5df42eccb7bac`，远端 SHA256 校验一致）。v148 旧包备份 `C:\ec_rounds\v149\baseline_v148\灯火晚风-v148.rpk`（679,474 B）。
- v149 改动：
  1. 数据源 `content/story-generated/story-lines.jsonl`：追加 9 句（315 → 324，kind `ending_epilogue`，15–44 字，≤55）；`endings.json`：3 个结局新增 `epilogue_text`。经 `import_story.js` → `build_lightweight_payloads.js` → `build_runtime_files.js` 重新生成；生成的运行时数据只改 `story/lines-1.json`、`story/endings.json`、`index.json`。
  2. `src/pages/Home/index.ux`（SHA256 `C332861DE3562A41E162A6EF692CE1C22A3C3A3844C872C05D99A3E43EC1B288`；`src/manifest.json` SHA256 `CD79B53622DDE68961CB70A3F15A2EF82B45F14D6AC0A6DD79D2A460F979D511`）：新增 `storyLinesByOrderedPrefix(prefix)`（按 `_001…` 排序整段取，不随机）；`advanceStoryAfterDay()` 在结局拍后按 `ending.epilogue_text` 追加尾声气泡（第一拍小注“尾声”，后两拍无注）；`storyEndingShown` 仍只出一次。
  3. 工具：`tools/import_story.js` 增加 epilogue 校验；`build_lightweight_payloads.js`、`audit_runtime_loaders.js` 断言 315 → 324；新增 `tools/simulate_ending_epilogue.js`（`npm run simulate:epilogue`，6 项）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_ending_epilogue.js` 6 项全过；`simulate_runtime_files.js` 11 项、`simulate_tone_chunk.js` 5 项、`simulate_safe_mode_fastpath.js` 7 项、`simulate_prefetch_scheduling.js` 全过；`audit_story_logic.js` problems 为空、lines 324、over_length 0；`audit_runtime_loaders.js` 为 v141 多页架构遗留审计（要求 versionCode 38 / Loader* 页面），本轮之前即失败，与 v149 无关。VRU 字节扫描确认含余韵文本。
- 真机待验证：见 `VERIFY_QUEUE.md` Q6–Q13（文件化、三层缓冲、界面重写、语气分块按需读取、动效、应用改名、安全模式零卡顿通道、结局余韵）。**所有数字均为桌面代理。**

## 历史版本（v148）
- 阶段：**v148（安全模式“零卡顿通道”：启动只读设置与存档摘要 2 个键；打开设置页即停掉一切后台预取/预载/读取并在途结果作废；切换安全模式只做同步赋值 + 1 次 45 字节设置写入；遗留键清理延后到进入模式选择 1 秒后且可取消。玩法、剧情、随机结果、存档格式、界面与动效均未改）。**
- 桌面安装包（已由 v149 覆盖）：`C:\ec_rounds\v149\baseline_v148\灯火晚风-v148.rpk`，679,474 B；源码/数据备份同目录 `index.ux`、`manifest.json`、`generated/`、`data/`，SHA256 `F457E3E6E1E85C2971AA5B99C01586C0633D19FF085FF8B39EF07F8682570A5C`；manifest `name` “灯火晚风”、背景色 `#15111d`、`package` 仍 `com.orbitv.eveningchat`；GitHub main 已同步（commit `776fc36fb6f0f07b505375bdb7d3524f84f0cd5d`，远端 SHA256 校验一致）。v147 旧包备份 `C:\ec_rounds\v148\baseline_v147\灯火晚风-v147.rpk`（678,790 B）。
- v148 改动（`src/pages/Home/index.ux`，SHA256 `62AF9C343510ADC41C2B5D681064A1641BE78CF3F64F18FD15850A15D9A88443`；`src/manifest.json` SHA256 `744CB32B5005F513CF837DD0551FBA4CB92A27CE79D8C5E29C1CBD455E6D649A`）：
  1. `onInit` 只 `loadSettings()` + `applyScreenPreference()` + `refreshSaveState()`；`readVersionName()` 移到 `openSettings`；启动不再排清理定时器。
  2. `openSettings()` 先 `suspendBackgroundWork()`：`PREFETCH_SUSPENDED = true`、`cancelStaticPreload()`、`cancelBackgroundFileReads()`（`readDataText` 的 owner 新增 `cancel`，低优先级预取读取立即按空文本收尾、不解析）、`cancelStoryPrefetch()`、`cancelLegacyCleanup()`。
  3. `ensureStoryData(callback, isPrefetch)` 新增 `STORY_SESSION` / `STORY_PREFETCH_ONLY`；`prefetchStoryData()` 以 `isPrefetch=true` 调用；`ensureDataIndex` 新增 `DATA_INDEX_SESSION`。
  4. `toggleSafeMode()` 先 `suspendBackgroundWork()`，再翻转状态、清令牌、必要时 `clearTransientDataCaches()` 并递增 `DATA_INDEX_SESSION` / `STORY_SESSION`；不再做任何存储批量清理。
  5. 新增模块函数 `scheduleLegacyCleanup()` / `cancelLegacyCleanup()`（1000ms，仅 `openModes` 且未开安全模式时排）；`backIntro()` 也调 `suspendBackgroundWork()`；`scheduleStaticPreload` 增加 `state.view === 'settings'` 保险。
  6. 新增 `tools/simulate_safe_mode_fastpath.js`（`npm run simulate:safe`，7 项回归）。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js` 11 项全过；`simulate_tone_chunk.js` 5 项全过；`simulate_safe_mode_fastpath.js` 7 项全过；`simulate_prefetch_scheduling.js` 通过；编译产物 `index.js`（67,364 B）含新消息文案，解包 manifest versionCode 45 / name 灯火晚风。
- 真机待验证：见 `VERIFY_QUEUE.md` Q6–Q12（文件化、三层缓冲、界面重写、语气分块按需读取、动效、应用改名、安全模式零卡顿通道）。**所有数字均为桌面代理。**

## 历史版本（v147）
- 阶段：**v147（应用改名为《灯火晚风》；功能与 v146 完全相同：v145 读取优化 + v144“晚风 · 夜航”界面 + v146 动效。玩法、剧情、随机结果、存档格式、读取调度均未改）。**
- 桌面安装包（已由 v148 覆盖）：`C:\ec_rounds\v148\baseline_v147\灯火晚风-v147.rpk`，678,790 B，SHA256 `A4E5A5340268CE8C3DD1DC417C315F4969AB3BB0B6084D34A87AFDB58D84E019`；manifest `name` “灯火晚风”、背景色 `#15111d`、`package` 仍 `com.orbitv.eveningchat`；GitHub main 已同步（commit `36374a8a8e1ccadd3ac7cf4b7b9e0c0fdee97d1c`，远端 SHA256 校验一致；GitHub 上旧文件 `晚风对话-v1.8.6.rpk` 已删除）。v146 旧包备份 `C:\ec_rounds\v147\baseline_v146\晚风对话-v146.rpk`（678,781 B）；v147 源码备份 `C:\ec_rounds\v148\baseline_v147\index.ux` / `manifest.json`（哈希与 v147 当时记录一致）。
- v147 改动：
  1. `src/manifest.json`：`name` “晚风对话” → “灯火晚风”，`versionCode` 43 → 44（`versionName` 仍 1.8.6）；`package` 不变，存档路径不变，可直接覆盖安装。
  2. `src/pages/Home/index.ux`：启动页标题改为“灯火晚风”（SHA256 `F32299E15DE4AA3C8F10618EC85D1926F37ACE4008948C7EB8EDCED3E29EC176`）；模板其余部分、样式、脚本均未动。
  3. 桌面安装包改名为 `灯火晚风-v1.8.6.rpk`（旧名已删）；GitHub main 同步改名。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js` 11 项全过；`simulate_tone_chunk.js` 5 项全过；解包核对新 manifest；编译模板含“灯火晚风”、不含旧名；`screenshots/v147/01-启动页-灯火晚风.png` 标题一行显示正常。
- 真机待验证：见 `VERIFY_QUEUE.md` Q6–Q11（文件化、三层缓冲、界面重写、语气分块按需读取、动效、应用改名）。**所有数字均为桌面代理。**

## 历史版本（v146）
- 阶段：**v146（在 v145 之上做动效优化：视图切换滑入淡入、最新一轮气泡入场、行动卡刷新上浮、加载点循环、设置开关滑块、启动页错峰入场；玩法、剧情、随机结果、存档格式、读取调度、界面配色均未改）。**
- 桌面安装包（已由 v147 覆盖并改名为 `灯火晚风-v1.8.6.rpk`）：`C:\ec_rounds\v147\baseline_v146\晚风对话-v146.rpk`，678,781 B，SHA256 `9012F63B0711019CAA0D8339B2F447BFD97874816A1B8D6A365273E08A4EEA45`；manifest 背景色 `#15111d`；GitHub main 已同步（commit `e4063d58ee01ed23fd14b07e94f99b3a037a9acd`，远端 SHA256 校验一致）。v145 旧包备份 `C:\ec_rounds\v146\baseline_v145\晚风对话-v145.rpk`（677,891 B）。
- v146 改动（`src/pages/Home/index.ux`，SHA256 `C76BA64BBEDC387A9C0DD36749D45176885432AD2C9508E703813D41DD9ABD47`）：
  1. 视图切换：新增 `navClass`（`nav-in` / `nav-fwd` / `nav-back`）与 `goView(view, dir)`，10 处 `this.view = …` 改为 `goView`；视图未变时不改类名，场景切换不重播。
  2. 对话气泡：只有最新一轮带动画类（`i === chatRounds.length - 1`）；`addRound` 交替 A/B 两套同名关键帧类（`youAnimClass` / `herAnimClass`），末位节点被复用时也能重播。
  3. 行动卡：`buildActions` 交替 `action-list cards-a/cards-b`。
  4. 加载点循环、设置开关滑块、启动页错峰、加载卡片与白天结束卡片入场。
  5. 安全边界：只动 `opacity`/`transform`，180–440ms、只播 1 次（加载点除外），不设 `opacity: 0` 基础态、不靠 `animation-delay` 藏内容；存档字节数不变。
  6. 工具：`tools/build_ui_preview.js` 输出改到 `preview/v146/`（静态页关动画，另有冻结在 60/140/240ms 的动效分解页）；`tools/simulate_runtime_files.js` 的快照比对排除 4 个纯展示字段。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js` 11 项全过；`simulate_tone_chunk.js` 5 项全过；`simulate_prefetch_scheduling.js` 通过；编译产物核对 18 条动画规则、13 组关键帧无缺失；`screenshots/v146/动效分解.png` 为 8 帧对照。
- 真机待验证：见 `VERIFY_QUEUE.md` Q6–Q10（文件化、三层缓冲、界面重写、语气分块按需读取、动效）。**所有数字均为桌面代理。**

## 历史版本（v145）
- 阶段：**v145（在 v144 界面“晚风 · 夜航”之上做读取优化：语气池按“选中的全局索引”只读 1 个分块，不再一次读整段 band 的 8–12 个分块；玩法、剧情、随机结果、存档格式、UI 视觉均未改）。**
- 桌面安装包（已由 v146 覆盖）：`C:\ec_rounds\v146\baseline_v145\晚风对话-v145.rpk`，677,891 B，SHA256 `5353D1D212527D3435BAA7021B4A8FE419DCF989AC5F9B94133218E69F09023E`；manifest 背景色 `#15111d`；GitHub main 已同步（commit `ab77e49d92794ee5d6ea9fb75044dc75a6c94968`，远端 tree blob `0545305…` 与本地 Git blob 校验一致）。v144 旧包备份 `C:\ec_rounds\v145\baseline_v144\晚风对话-v144.rpk`（677,505 B）。
- v145 改动（只动 `src/pages/Home/index.ux` 的 `<script>` 读取路径，`<template>`/`<style>` 保持 v144 最终版，缺一不可的 4 处样式微调均在）：
  1. 点击选到无专属反应池的行动时，`pickTone` 仍按原顺序消耗两次 `Math.random` 并更新 `usedToneKeys`，但只按选中的全局索引用 `toneChunkUriAt` 定位到那 1 个语气分块并异步补读（高优先级）；若该轮被场景心情台词覆盖（`moodLine` 非空），这 1 个分块也不读。随机结果、`usedToneKeys`、台词与 v143/v141 逐字段一致。
  2. `collectActionUris` 不再把整段 band 的全部分块（high 11 / low 12 / cold 8）放进点击必需列表；`runChooseAction` 主流程收尾拆到 `finishMainChoice`，补读期间保持点击锁，旧回调由 `ACTION_PICK_TOKEN`（`openLoader` / `clearTransientDataCaches` 递增）作废。
  3. 新增 `tools/simulate_tone_chunk.js`（`npm run simulate:tone`）5 项回归：慢 I/O 下首击只读 3 个文件（场景 pool、角色块、1 个语气分块）且与 v141 逐字段一致；补读期间重复点击只生效一次；切新角色旧回调作废；语气分块读取失败留空、不堵锁；语气分块挂起 2.5s 看门狗释放队列、迟到失败回调无副作用。
- 验证（桌面代理，非真机）：ESLint 0 error / 7 warning；`simulate_runtime_files.js` 11 项全过（3 配置×3 天与 v141 全字段一致、酒店夜路、存档继续、安全模式、失败/超时重试）；`simulate_tone_chunk.js` 5 项全过；`simulate_prefetch_scheduling.js`：40ms 延时首击等待 640→240ms、100ms 延时 1420→420ms，点击读取 13→3 个文件，连点 10 次总读取 34→30、总字节 702,531→597,833，同幕缓存峰值 22→15 文件，最大并发仍为 1。
- 真机待验证：见 `VERIFY_QUEUE.md` Q6–Q9（文件化、三层缓冲、界面重写、语气分块按需读取）。**所有数字均为桌面代理。**

## 历史版本（v144）
- 桌面安装包：`C:\Users\张耀\Desktop\晚风对话-v1.8.6.rpk`，677,505 B，SHA256 `430FA5B81F3FE805D3E717C0F848D54672BA03D982D70F6FC45DD345355DA3A4`，versionCode 41；曾同步 GitHub main（commit `ff3a7cdbc6244a211ab175ccd15da05c5ee7b098`）。
- v144 改动（只改 `<template>` 与 `<style>`，script 与 v143 逐字节相同）：界面重写“晚风 · 夜航”——渐变背景与右上角月色光晕、启动页标题/月亮/星点、主按钮暖桃→玫瑰渐变、恋/追圆章卡片、拨动开关、头像描边、深色行动卡 + 字母键、计数胶囊与分隔线、白天结束/加载卡片重做；圆角元素均同时设 `border-width` 与 `border-color`，未用文档未列出的属性，不新增图片/data 字段/绑定语法。
- 预览：`npm run preview:ui` 生成 `preview/v144/*.html`；桌面无头 Edge 截图 `screenshots/v144/`（仅桌面核对，不能替代真机）。
- 验证（桌面代理）：ESLint 0 error / 7 warning；`simulate_runtime_files.js` 11 项全过；打包编译通过。

## 历史版本（v143）
- 桌面安装包：`C:\Users\张耀\Desktop\晚风对话-v1.8.6.rpk`，676,028 B，SHA256 `0F8126B3058140D4FD44F24EB413A99111A3F2DFCBFB77195553D85DC815DD70`；GitHub main 曾同步（commit `c5ae86f63b35cd2486f92a71a06599a581741830`）。v142 旧包备份 `C:\ec_rounds\v142\晚风对话-v142.rpk`。
- v143 改动（不改玩法/剧情/随机/存档/UI）：
  1. **优先级通道**：`readDataText` 增加 high/low，用户点击触发的读取插到所有预取之前（`enqueueFileRead` 按优先级插入）；同一文件若先被预取、后被点击需要，会提升优先级。
  2. **忙时让路**：`selectAction` 立即 `suspendPrefetchForInput()` 停掉预取；`runPrefetchStep` 检测到有用户级读取挂起或处于操作期时，延迟 90ms 重试而不是抢 I/O。
  3. **自适应节奏**：用最近读取耗时的滑动平均调整预取间隔（>90ms 变慢时间隔拉大到 1.5×均值、上限 240ms；顺畅时回到 35ms）。
  4. **读取路径记忆**：首次成功后固定 `common/data/...` 或 `/common/data/...` 首选路径，另一种仅作兜底；slash-only 模拟中 33 个文件只探测 1 次（v142 每个文件都可能失败一次再回退）。
  5. **同幕缓存保留**：`preparePrefetchCache` 保留当前场景全部 pools 分块（超过 64 个缓存文件时回退为只保留当前可选行动）；`collectPrefetchUris` 队尾追加同幕其余 pools 作为第三层缓冲。
- 验证（桌面代理，非真机）：`simulate_runtime_files.js` 11 项全过（含 3 配置×3 天与 v141 全字段一致、酒店夜路、存档继续、安全模式、失败/超时重试）；`simulate_prefetch_scheduling.js`：20ms 文件延时下连点 10 次，首次 380ms（含 120ms 固定按下反馈 + 首批必需文件），后续稳定 140–180ms，最终正常进入夜晚；同幕 6 次点击 pools 0 重复读取；最大并发仍为 1。
- 真机待验证：点击是否更顺滑、是否仍卡顿或约 20 秒死机重启；**所有数字均为桌面代理。**

## 历史版本（v140）
- 桌面安装包：`C:\Users\张耀\Desktop\晚风对话-v1.8.6.rpk`，1,689,903 B，SHA256 `CCAB707EFE6495B61561533873E7E3FBA38AED6062C811933C775EE8FF4856B7`。
- v140 改动：
  1. 夜间/酒店走精简加载：夜间 openLoader 取消白天 story/语气预热；applyLoadedNight / continue 夜晚不再启动静态预载；scheduleStaticPreload 夜间直接返回；夜间 chooseAction 用 readStoredContextData()，不再触发整份语气解析。桌面模拟：电话夜间 20.0→7.0ms、解压 540,417→168,261；酒店 17.6→4.8ms、494,450→122,294。
  2. context 分片解码加 CONTEXT_STAGED_TOKEN 代次取消，旧任务不再覆盖新加载数据（已用桌面竞态脚本复现旧版问题，修复后旧数据未写入）。
  3. TONE_DATA 完成解析后释放 TONE_STREAM/TONE_PARSE_STATE，减少常驻内存与 GC 压力。
- 主线 perf_metrics 保持：get 13 / set 27 / lz 0 / stream 715,923 / idle max 21,024。
- 真机待验证：夜间切换是否更轻；语义/台词/随机结果未改；所有桌面数字非真机耗时。

## 已交付的优化（累计，含前序轮次）
- tones 三段增量解码（onInit 1/3、选人 0.7、进入后补完）+ `readToneArray` indexOf 结构定位 + 数字池索引 + `sortedOptionIds` hash 缓存；
- 夜间 context 走 `raw-v1` envelope 直传；普通场景 Loader 只写不算；Home 唯一解码；
- story 运行时裁剪（22,578 B）；RESTORE_SPECS 存档恢复表、applyDayState、startCharacter 合并、readPayload 统一链；
- 静态预载拆 4 步错峰（120ms 起每步 60ms）；
- 场景回传：Loader 场景/context 并行写、去 onInit 错误键门控；Home 四键并行清理、先 apply 渲染后台清 3 键；
- 存储链：点击开始→开场渲染 12 批 → 5 批（虚拟时钟 1120→520 ms）。

## 待解决问题（按优先级）
| # | 问题 | 位置 | 估计收益 | 风险 |
|---|---|---|---|---|
| 1 | 首屏前同步存储：onInit 5 次同步写（legacy 清理）+ onShow 重复轮询 pending 2 次读 | Home `clearLegacyPayloadCaches` / `consumePendingScene` | 9 次 → 4 次同步存储调用 | 低 |
| 2 | 首屏前同步解析：onInit 里 tones 第 1 段解码 80,539 字符在首帧前执行 | Home `onInit` → `preloadToneData(1)` | 首帧前同步解析 → 0 | 低 |
| 3 | 角色 Loader 返回：隔离 global 下 `hasCharacterRaw` + `readCharacterRaw` 重复读 2 次角色载荷（62,926 字符 getSync） | Home `consumePendingCharacter` | 读 2→1 次 | 低 |
| 4 | 进场景返回后 4 步空闲预载（reaction/角色/tones 剩余）虽错峰但仍落在同一次 `timers.drain` 的同一宏任务链里，且 05 步骤桌面 10.2 ms 为最大单步 | Home `scheduleStaticPreload` | 待评估 | 中 |
| 5 | 每次点击同步 `saveGame`（stringify + storage.set，1.5–1.7 KB） | Home `saveGame` / `writeSavedGame` | 待评估 | 中 |
| 6 | 选人点击同步做 tones 第二段（110,080 字符流式解压 + cold/low 解析，桌面 2.46 ms） | Home `startCharacter` / `preloadToneStage(2)` | 可再拆分 | 中 |
| 7 | 没有应用内自检页与崩溃黑匣子展示（新任务书必做项）| — | — | 与"不改 template/16 页"红线冲突，**待用户裁决** |

## 未解决/候选优化池（第 10 轮后）
| # | 候选 | 位置 | 预估 | 风险 |
|---|---|---|---|---|
| 1 | `readReactionData` 32,755 字符一次解码 → 2 片（同 v05/v09 手法） | Home 05 步预载 | 中片 ~16k | 低 |
| 2 | 场景 3 片不均（48,016 / 39,799 / 52,645）→ 比例调平（如 [0.36, 0.68, 1]） | Home `SCENE_DECODE_SLICES` | 最大片 52.6k→~47k | 低 |
| 3 | 夜间流程（电话/酒店）context 27,801 / 66,513 解码未分片、未被 perf flow 覆盖 | Home 夜间链路 | 大 | 中（先补 flow） |
| 4 | 抽公共 `warmDecode(raw, slices, gapMs, done)` 合并 4 处重复分片代码 | Home 多处 | 包体 −1~2 KB，可维护性↑ | 低 |
| 5 | 自检页/黑匣子展示：与"不改 template/16 页"红线冲突，待用户裁决（VERIFY_QUEUE D1） | — | — | — |
| 6 | 点击 `chooseAction`（buildActions/actionIdsForRound）桌面微剖 0.5–0.6ms/步，疑似含 JIT 冷噪声，待更稳测法 | Home | 未知 | 中 |

## 第 10 轮复盘（每 5 轮换视角）
**崩溃排查工程师**
1. 分片链（boot tones → story；场景 → 5 步静态预载）全部用裸 `setTimeout` 无 try/catch 包裹：任一片内 `JSON.parse` 抛错会把异常抛到未捕获区，手表端是否直接重启？需要给每片回调加 try/catch 并把失败降级为"走同步兜底函数"。
2. `scheduleSavedGameWrite` 的 0ms 定时器如果在上一次写尚未落盘时又触发（理论不会，单线程），但 persistentStorage 状态未知；另外"连续写只落最后一次"意味着若进程在 0ms 前被杀，会丢最后 1 次点击的存档（原逻辑已写盘）——需评估是否可接受。
3. `SKIP_FIRST_PENDING_POLL` 依赖"onInit 的 consumePendingScene 一定先于 onShow 完成"；若 invoke 异步返回（真机 nextTick），首次 onShow 就会漏掉一次 pending 轮询，必须确认 invoke 是同步 Promise.resolve 链还是跨 tick。

**性能工程师**
1. 首屏后 60ms 起 9 片 ×120ms 的 idle 链占 1.08s 主线程，如果用户恰在此刻点"开始"，点击处理会和某片撞在同一帧；应记录碰撞并让点击优先（或加 40ms 防抖让位）。
2. 场景返回后 5 步预载仍写在 `scheduleStaticPreload` 的 60ms 步距里，单步最大 52.6k 字符解码在低端 vivo Watch GT2 上可能仍 >20ms → 需要把"片内比例"继续切到 ≤25k。
3. 每帧/每段都没有预算统计（任务书第七节"算力预算器"未实现），目前只是静态分片，无法自适应降级。

**代码评审者**
1. 4 处几乎相同的"增量解压器 + 片比例数组 + setTimeout 递归"代码复制粘贴，后续改一处易漏其它，且包体 +1.9KB。
2. `STATIC_CHAR_TIMER`、`SAVE_FLUSH_TIMER`、`BOOT_TONE_SLICE_*` 等顶层可变状态越加越多，生命周期（换场景/进 Loader/退出）没有统一清理函数，存在悬挂定时器风险。
3. 很多兜底路径（`scheduleXxx` 里 `if (timer !== null) return`）没有回归用例覆盖；simulate 的 mock `drain` 把定时器全部同拍执行，掩盖了真实时序。

## 第 10 轮结构级重构评估
- 模块边界：Home/index.ux 仍是"单文件 + 页面级状态"，目前 4,5xx 行。拆模块会改打包产物结构与 16 页基线风险高，**暂不拆文件**。
- 启动链路：已按"首屏白名单"实质落地（onInit 只剩同步读 settings/读少量字符 + 建首屏；tones/story/场景预载全部后置），符合任务书第七节方向。
- 低价值代码：未发现可整块删除的块；但 4 处重复分片代码应抽公共 helper（候选 #4），同时可消除约 100 行重复。
- 悬挂定时器：应加 `clearAllWarmTimers()` 统一清理（结合复盘 评审者-2）。

## 第 20 轮复盘（每 5 轮换视角）
**崩溃排查工程师**
1. 分片链已加 try/catch（v14），但 `readSceneDataStaged` 的 0ms 递归定时器无法被 `cancelStaticPreload` 取消：如果玩家在场景解码中途切走/再进 Loader，旧链仍会走完并调用旧 `proceed`（有 `transferSession` 保护但依赖现有变量，需回归覆盖）。
2. `scheduleSavedGameWrite` 合并写入：0ms 定时器在前一次写之前被覆盖时丢中间快照（仅影响同 tick 连续操作，真机人手点击不会同 tick，风险低）；若应用在 0ms 内被杀会丢最后一次点击的存档（原逻辑已同步写盘）。记录为已知取舍。
3. 分片链越长（boot 18 片、静态预载 7 步+内部分片），任一环卡死或被系统回收时的悬挂风险越大；需要"最大存活时间/代次 token"保护。

**性能工程师**
1. 场景 5 片（≤31,110 字符）仍是 05 步最大块；再拆到 6 片收益已小于事件循环切换开销，建议停止继续切分场景，转而处理夜间/酒店 context（27,801 / 66,513 一次解码）。
2. 静态预载 7 步 + 内部分片（char 3 片 60ms、reaction 2 片 60ms）使进入场景后的预热尾长、且与玩家首次点击竞争；60ms 步距可评估降到 50ms，但需权衡低端机压力。
3. 仍无算力预算器/自检页（任务书第七节），无法用运行期信号做自适应降级；需要用户放开 UI 约束或允许无 UI 的内存统计。

**代码评审者**
1. 4 处"增量解压 + 分片数组 + 递归 setTimeout"高度重复，代码体积 +2.6 KB（编译后）是净增长；抽公共 helper 可回收部分体积并统一异常/取消语义。
2. 定时器全局变量已增至 5 个（STATIC_PRELOAD_TIMER、STATIC_CHAR_TIMER、REACTION_WARM_TIMER、SAVE_FLUSH_TIMER、以及 boot/story 无句柄的裸 setTimeout），没有统一清理函数，退出/切换场景时可能残留。
3. 新加行为（分片、延迟存档、预热链）缺少专门回归用例；现有 simulate 的 mock drain 会把定时器一次跑完，掩盖真实时序。

## 第 20 轮结构级重构评估
- 模块拆分：仍维持单文件 Home/index.ux（拆文件风险高于收益）。
- 启动链路：已全部后置到首屏之后，首屏前只有 3 次 get、0 次 set、0 次解析。
- 可回收体积：4 处重复分片代码可抽 `warmDecode`（预计省 60–100 行、编译后 ~1 KB）；5 个定时器句柄可收拢为一个 `WARM_TIMERS` 对象+统一 `cancelWarmTimers()`。
- 未发现可整块删除的低价值代码；夜间 context 分片是下一个最大性能缺口。

## 下一轮计划（Round 39）
- 变量：`pickLine` 的 usedKeys 去重查询——新增模块级辅助索引（按 `sourceId:actionId:candidate` 的 Map/对象）与 usedKeys 数组同步维护，避免每次点击对 usedKeys 做 `indexOf` 线性扫描；存档仍写 `usedKeys` 数组格式，读档/清空时同步重建索引（若无法在现有代码路径全部覆盖，改为惰性重建：首次查询前用 usedKeys 构建）。
- 校验：三套 simulate + lint 必须过；若涉及状态序列化路径有歧义，立即回滚 v38 转做 Round 40（`actionIdsForRound` allowed 池缓存）。
- Round 40 计划：`actionIdsForRound` allowed 池缓存 / 夜间 staged 最小回归。
- 每 100 轮（Round 100）暂停汇报；GLM 并行分支第 100 轮合并。

## 下一轮计划（Round 37）
- 变量：**05 步 `readReactionData` 的 32,755 字符同步解码** → 2 片增量解压（0.5 / 1.0，片间 60ms），完成后写入 `REACTION_DATA` 缓存并 resolve 原调用链；同步 `readReactionData()` 保留作兜底。
- 先跑 perf_metrics 对齐 v10，另：建议给每个分片回调包 try/catch（属稳定性，不与性能变量同轮，留到 Round 12 单列）。
- Round 12 计划：`SCENE_DECODE_SLICES` 比例调平（[0.36,0.68,1]）。
- Round 13 计划：抽公共 `warmDecode` helper（轻量化）。
- Round 14 计划：分片链 try/catch 降级 + `clearAllWarmTimers` 统一清理。
- Round 15 计划：夜间流程 context 解码分片（先给 perf flow 补夜间步骤）。
- 每 5 轮（Round 15）再做复盘；每 10 轮（Round 20）更新 VERIFY 包。

## 环境与工具
- 指标工具：`node tools/perf_metrics.js --runs 5 --out <file>`（新增，不在基线 tools 清单中，不改 package.json）。
- 回归：`npm run lint`、`audit`、`audit:story`、`audit:loaders`、`audit:transfer`、`audit:payload`、`simulate`、`simulate:story`、`simulate:handoff`。
- 基线对比：`node C:\ec_baseline_186\compare_baseline.js <工程根>`（需要时运行，会写 baseline 目录的 acceptance_result.json）。
- 构建：同步 `src/pages/Home/index.ux`、`src/pages/Loader*/index.ux`、`tools/*` 到 `C:\ec_build_186_refactor`，再跑打包器。
- 回滚：`C:\ec_rounds\vNN\` 整目录快照（git CLI 不可用）。

## 轮次日志索引
见 `CHANGELOG.md`。