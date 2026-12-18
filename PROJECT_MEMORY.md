# PROJECT_MEMORY.md · Prove It, Picasso!

完整项目记忆。入口和规则见 `AGENTS.md`。

- 本文依据：仓库 `main` 分支 commit `245b2a1`（2026-11-18 23:38），2026-11-18 至 2026-11-19 实际运行的命令结果，以及 2026-11-19 在线上游戏里实际跑通的流程。2026-12-04 按 commit `2c33440` 的代码补充第五天的新规则。2026-12-09 按本地未提交的改动补充 v3 剧本。
- 用户：GitHub 账号 `abbyabbyZzz`。仓库所有者：`xinruilu24-art`（显示名 PennyLLL），两人都向 `main` 提交。
- 标签只用以下几种。来源：用户确认（日期）、文件（路径）、命令结果、对话（日期）、AI 推断。状态：已确认、进行中、已完成待验收、已验收、待确认、已失效。

---

## a. 项目快照

### 当前阶段

原型迭代期（CCT405 课程项目）。游戏五天流程能玩通，开始页只开放 Iris 的 Case（D32），共 8 个结局。2026-12-09 起，Iris 的 Case 在本地改为「按条件解锁的对话」的 v3 剧本（D38–D41），还没有提交和推送。2026-12-04 起第五天不再有社区投票：安排了直播对赌就进入限时处理弹幕的直播（D33、D34），没安排就由 Iris 发最后一条公告帖（D35）。2026-11-17 至 2026-11-18 主要做的是「剧本管理器」：把游戏文案和数值从代码移到 `data/script.json`，让作者在网页里编辑、编译并直接发布到 GitHub。

### 最近在做什么、做到哪一步

- 2026-11-17：新建 `script-manager.html`，支持本地编辑、备份和 GitHub 同步（commit `cfe2cf1`）。
- 2026-11-18 上午到下午：按画师 Case 管理剧本；帖子 / 评论 / 聊天分别编译成 block；把两位画师五天的现有文案导入 `data/script.json`；游戏改为开局读取 `data/script.json`（commit `03541bd`、`1f05e4c`、`6ca0363`）。
- 2026-11-18 晚上：所有玩家行动按剧本中 `@action` 的位置结算（`9734bbb`）；评论和直播加入逐条证据相关性判定（`f0876a4`）；错误证据会触发评论者的楼中楼回复「这完全是 bs。」（`a392fe3`）；同步最新剧本备份（`245b2a1`）。
- 画师 1 的 Day 1 文案正在通过管理器逐条修改，部分已改成英文，画师名改为 Iris（`a7ad42a`、`ef284b1`、`293df17`、`b08dbc7`）。来源：文件（`data/script.json`）。
- 最终交付语言定为英文（只限玩家看到的内容）；画师 2 暂缓。来源：用户确认（2026-11-19）。
- 2026-11-19：按用户的 Google 文档《Prove It, Picasso! · 画师 1（Iris）英文剧本稿 · 第三版》把画师 1 的剧本全部换成英文并写入 `data/script.json`（D25）。同时完成文档里用户已同意的代码改动 C1–C3（D26–D28），角色显示名改成英文。来源：用户确认（2026-11-19）、命令结果。
- 2026-11-19：玩家界面已英文化；导览整合为 10 步。评论演练从当前帖子选择回复按钮，每步可用 Next，最后一步为 Finish。管理器继续使用原有剧本，旧中文文案在游戏显示时翻译。状态：仍有效。中间曾被误改成 27 步，已按用户要求改回。
- 2026-11-19：按《界面文案英文翻译稿 · 第一版》核对玩家界面。界面主体此前已是英文。新手导览被误改回更早的 27 步。状态：已失效，被下面同一天的纠正取代。
- 2026-11-19：用户纠正导览应保持仓库里已有的 10 步，每步有 Next，最后一步为 Finish。27 步是误改。手机外框不随左侧面板拉高，玩家可见的撇号为半角。状态：已完成待验收。来源：用户确认（2026-11-19）。
- 2026-11-29：游戏画面改为手机场景（D30）。用户手绘的手持手机图固定在窗口左下，游戏画面按图中屏幕的倾斜角度贴进去，带透视感。右侧是日期卡、余额标签、行动按钮、Evidence 下拉和合并后的两个指标。整体按窗口缩放，页面不出现滚动条。同时，新手导览期间禁止滚动（D31），开始页只保留 Iris 的 Case（D32）。状态：已完成待验收。来源：用户确认（2026-11-29）。
- 2026-12-03 至 2026-12-04：重做第五天，commit `2c33440`，2026-12-04 按用户要求推送到 `main`。
  - 直播改为 Iris 当场作画、玩家限时处理弹幕；按直播成败和数值直接进结局，不再投票（D33、D34）。
  - 没安排直播时，Iris 按进入第五天时的压力，发崩溃帖（结局 06）或转行做吃播的公告（新增结局 08）（D35）。
  - 手机整体顺时针转 5°（D36）。
  - 开始页、导览提示和 Iris 的对赌规则帖删去社区投票的说法（D37）。
  - 状态：已完成待验收。来源：用户确认（2026-12-03、2026-12-04）。
- 2026-12-09：按 Google 文档的「Full Script v3 (EN)」分页，把 Iris 的剧本换成 v3（D38–D59）。只在本地改，没有提交、没有推送（用户：「先不要推送」）。
  - 剧本写成 `data/script.json` 里的 block，可在剧本管理器里编辑；管理器新增 v3 语法。
  - 游戏 `index.html` 新增 v3 规则：按条件出现的话题、来信、早间事件、夜里送达、过期、转发后的对话、隐藏的信任值、咪画师和小粉书私信、证明帖、结局结语等（见「核心规格 · v3 剧本」）。
  - 旧的早间问候、Chloe 每日消息、客户消息、陪伴、旧对赌和公开回应等 28 个 block 移到「兼容旧稿」，不再进入游戏。
  - 用户试玩后觉得第三天节奏乱，第三天早上改回旧版「鉴方又发了一个新帖」（D42），其他第三天剧情分到下午和晚上。
  - 用户试玩时看到「旧文件」消息（I8）的回复按钮直接冒出来、不知道在回什么：回复按钮改为跟在对应消息下面、读完才出现；I8 开头补上 Iris 提到 @ilovePikachu 在录屏帖下的评论和录屏帖卡片（D43）。
  - 用户在 Google 文档里更新了剧本，同步进游戏（D44）：I0 删去开头三句、I6 删去烤肉自助那段、I7「交给她决定」改成不论信任高低都直播，其余是措辞修改。
  - 用户要求选项固定在屏幕最下方：回复按钮放回对话底部固定的按钮栏，仍然读完才出现（D45，取代 D43 里「按钮跟在消息下面」的做法）。
  - 用户试玩反馈（D46）：回复来信不再占行动点；咪画师和小粉书私信点进对话就显示已发来的消息；有要回的来信时按钮栏只放回复选项；右侧面板加大、往手机靠；证据清单向左展开。
  - 用户试玩反馈（D47）：花行动点的对话读完最后一句后，点一下手机才过时间；对赌在发公告时就付 $50 押金，第五天安排了对赌就一定直播；右侧面板收矮、右边对齐，证据清单放在屏幕中间，整页不能再被推着滚动；删掉 Goldfish 整条线和 @ilovePikachu 的私下交易。
  - 用户选择（D48）：证明帖被举报审核那条线也删掉。
  - 用户要求（D49）：新手导览里说明可以靠转发帖子触发剧情。
  - 用户选择（D50）：小粉书私信只剩一段、拿到的 e13 没有用处，删掉私信。
  - 用户反馈（D52）：「新手教程的飘窗太小了」；D53：「有点太大了，稍微小一点点」；D54：「再小20%」。
  - 用户要求（D55）：删掉 "(An excited tangent follows.)"；I4–I6 三个问题直接接在转发 P1 的剧情后面，问完一个就往下走；之后加一个类似 chat 的入口，点进去选还没问过的问题。
  - 用户要求（D56）：「我觉得每个时段都要加一个聊天的分隔」。
  - 用户要求（D57）：「道歉的这个部分也有点跟主题无关，删掉」。
  - 用户要求（D58）：「然后最后直播的时候弹幕能对应的evidence应该不止一个，因为玩家不一定会gather到所有evidence」。
  - 用户要求（D59）：「初始压力还是改到30吧」。
  - 用户要求（D51）：对话里每天都要有系统时间分隔；第 4 天 P5 被挖出来时让 Iris 提醒，直接接上剧情；帖子按被玩家触发的时间排序。
  - 状态：已完成待验收。来源：用户确认（2026-12-09）、命令结果。
- 2026-12-10：项目搬到用户选的文件夹，另做了中文版和临时预览链接。中文版和预览都在仓库外；没有提交、没有推送。
  - 会话文件夹换成用户选的 `CCT405` 文件夹。那里原有的 `cct405-prototype` 是 2026-11-19 的旧版（commit `f781a85`，是 `2c33440` 的祖先，没有未提交改动），改名成同级的 `cct405-prototype.backup-2026-11-19` 留作备份；再把最新仓库（含 `.git` 和 D38–D59 的未提交改动）原样复制进来，逐字节比对一致。用户确认：「搬过来」（2026-12-10）。
  - 搬家后：`node --test tests/*.test.cjs` 29 个测试，10 通过 19 失败，和搬家前一样；sim12 在新旧两份仓库上输出相同；本地打开游戏是 94 个事件、Iris 开局压力 30，控制台无报错。来源：命令结果（2026-12-10）。
  - 生成 v3 剧本的脚本（build.cjs、game-patch.cjs、engine-v3.js、sim*.cjs 等）原来在临时 scratchpad，复制到了仓库同级的 `../build-tools-v3/`（不在仓库里）。用环境变量 `REPO` 指向仓库运行，例如在 `build-tools-v3` 里 `REPO=../cct405-prototype node sim12.cjs`。本文其他地方说的「scratchpad 的 build.cjs / game-patch.cjs」现在都在这里。
  - 给朋友的英文预览：仓库同级的 `../friend-preview/` 是打包好的游戏副本，`../friend-preview-server.cjs` 起本地服务（`node friend-preview-server.cjs <文件夹> <端口>`）。公网链接试过 localhost.run、Pinggy 和 `npx vercel deploy --temporary`，都是临时的，已经过期。
  - 中文版（用户：「能不能给我做一个中文版的然后上传一个临时链接」）：`../zh-build/build-zh.cjs` 读本仓库的 `index.html` 和 `data/script.json`，生成 `../zh-preview/`，英文版不动。译文按英文原句对应，放在 `zh-script.cjs`、`zh-ui.cjs`、`zh-extra.cjs`；`zh-runtime.js` 在载入剧本和显示界面时换成中文。英文改了以后重新运行 `node ../zh-build/build-zh.cjs`；新增或改过的英文句子要在 `zh-extra.cjs` 里补译文（不要重跑 extract 脚本，会打乱编号）。
  - 中文命名：Pinknote 小粉书、YGen 咪画师、MiChat 咪信、MiMieat 咪咪外卖、mediator 代理人、wager 对赌、标题「自证吧，毕加索！」，$ 改成 ¥；Iris、Chloe 和 @账号保留英文。临时链接用 `npx vercel deploy --temporary -y`（在 `zh-preview` 里运行，60 分钟过期）；`zh-preview/.vercel` 里有临时凭证，不能提交。
  - 状态：已完成待验收。来源：用户确认（2026-12-10）、命令结果。
- 2026-12-10：按朋友试玩中文版的反馈改英文版（D60–D63）。改在 `../build-tools-v3/game-patch.cjs`（D60、D62、D63 三段）和 `engine-v3.js`（D60 行动清单、D61 导览），再重新生成 `index.html`；中文版没有跟着改（用户：「所有修改都改到之前的英文版里，别管中文版」）。没有提交、没有推送。
  - 用户要求（D60）：「对赌确定之后对赌公告自动收集到证据库里」。
  - 用户要求（D61）：「新手教程里加一个对证据怎么用的说明，说可以用于回评论还有如果有直播的话可以用」。
  - 用户要求（D62）：「现在回复了消息之后聊天框会默认弹到最开始转账的地方，你给我修改成要一直stick to最新的消息（就是底端一定是最新的消息）」。
  - 用户转来的试玩截图批注（D63，指青柠的订单记录）：「这个人称是不是怪怪的 直接wx聊天记录那种吧？青柠：xxxxx iris：xxxx 青柠：xxxx」。
  - 状态：已完成待验收。来源：用户要求（2026-12-10）、命令结果。
- 2026-12-17：新首页（D68）。用户在仓库外先做本地原型（`../title-build/` → `../title-preview/`），几轮调整后说「上传到github吧」。改在 `../build-tools-v3/game-patch.cjs`「D68」：读 `../title-build/` 的 `title.css`、`title.js` 和 `assets/desk.webp`、`assets/logo.webp`（base64 内嵌），换掉原来的 `start()`，再重新生成 `index.html`；中文版没有跟着改。
  - 用户的要求：背景用游戏原来的动画背景；四个按钮做成游戏风格的「待发送消息」，hover 变红并跳动，点下去有一点「发送」的感觉但不夸张；点 Start 后手机从画面底部转 90° 出来（掏手机的感觉）；桌子上方的评论弹窗不停出现，后来改成直播评论那样在桌子正上方往上冒、最上面一条往上飘走消失，不碰桌子、标题和按钮；Credits 改成 About Game。
  - 状态：已完成待验收。来源：用户要求（2026-12-17）、命令结果。
- 2026-12-15：把 D38–D67 一次提交并推送到 GitHub 的 `main`（GitHub Pages 从 main 发布）。用户：「帮我把这个版本更新到github」。推送前 `main` 和 origin/main 一致，改动的 7 个文件里没有 token、密码或私人邮箱；作者 abbyabbyZzz（noreply 邮箱），普通推送，没有 force。决策表里原来写「本地，未推送」的条目改成「2026-12-15 已推送」。中文版（`../zh-preview`）不在仓库里，没有推送，也还没同步 D65–D67。
  - 状态：已完成待验收。来源：用户要求（2026-12-15）、命令结果。
- 2026-12-11：直播弹幕都只留 Delete（D67）。用户：「把每个弹幕都加上delete键，然后agree键都去掉」。改在 `../build-tools-v3/d67-live-delete.txt`，再重新生成 `index.html`；中文版没有跟着改。没有提交、没有推送。
  - 状态：已完成待验收（D67）。来源：用户要求（2026-12-11）、命令结果。
- 2026-12-11：聊天页和帖子评论区不再乱跳（D66）。用户：「聊天记录还在弹」；「先修聊天跳动，然后评论也有这个问题也要修」。改在 `../build-tools-v3/d66-scroll.txt`（game-patch.cjs 的 applyBlocks 按块读取，D65 也改成同一个读取函数），再重新生成 `index.html`；中文版没有跟着改。没有提交、没有推送。
  - 状态：已完成待验收（D66）。来源：用户要求（2026-12-11）、命令结果。
- 2026-12-11：直播质疑弹幕改成 SC（D65）。用户：「需要证据的弹幕变为sc，会stick在弹幕窗顶部，没有时间限制，玩家需要找到对应的evidence。纯骂人的弹幕还是在底下一直pop up，速度不变，玩家在回应sc的时候也会一直出现」；接着补充：「sc一次只出现一个，然后如果玩家没办法get through的话也不用惩罚。打完一个可能过个几秒就再出现一个。然后颜色不要黄色，用粉色或者红粉（？）然后单纯辱骂的弹幕就不要evidence那个按钮了」。改在 `../build-tools-v3/d65-live-sc.txt`（game-patch.cjs 按块读取），再重新生成 `index.html`；中文版没有跟着改。没有提交、没有推送。
  - 状态：已完成待验收（D65）。来源：用户要求（2026-12-11）、命令结果。
  - 另：用户说「聊天记录还在弹」，已在 D66 处理（见下一条）。
- 2026-12-10：屏幕底下画了一个 Home 键（D64）。用户：「你能试着在现在的屏幕底下画一个home键吗，现在看不出来要切屏」。改在 `../build-tools-v3/game-patch.cjs`「D64」，再重新生成 `index.html`；中文版没有跟着改。没有提交、没有推送。
  - 状态：已完成待验收（D64）。来源：用户要求（2026-12-10）、命令结果。

### 已知的阻塞与问题

1. **测试失败，但游戏本身能玩通。** 来源：命令结果（2026-11-18、2026-11-19 运行 `node --test tests/*.test.cjs`）：29 个测试，11 通过，18 失败。逐个 commit 回测（把每个 commit 的 `index.html` 和 `tests/` 复制到临时目录运行）的结果：

   | commit | 通过 / 失败 |
   | --- | --- |
   | `03541bd` 及更早 | 29 / 0 |
   | `1f05e4c` | 28 / 1 |
   | `6ca0363` 至 `b08dbc7` | 25 / 6 |
   | `9734bbb` 至 `a392fe3` | 12 / 17 |
   | `245b2a1` | 11 / 18 |
   | `973237d` 至 `2c33440`（当前） | 10 / 19（2026-12-04 改动前后失败的是同样 19 个） |

   2026-11-19 的判定（来源：命令结果 + 在线上游戏里用真实计时器跑同样的流程）：失败的绝大多数是**测试过时**，玩家实际看到的结果符合 `README.md` 的规则。过时的原因：
   - 测试里写死了旧的中文文案，而剧本已改成英文或改了措辞（例如 `谢谢你来问`、`压力`、`谢谢你，我先缓一缓`）。
   - 测试在新手导览结束前就调用行动；现在 `act()` 要求 `S.tutorial.phase === 'done'`，所以什么都不发生。
   - 测试调用旧的内部函数和旧的数值规则，例如 `agree(SMALL)` 期望 +5（现在直播同意按弹幕立场结算）、出示公告固定 +10（现在按证据相关性结算，D14）、开场固定 3 条消息（现在是 4 条）、转发后立刻加压力（现在在剧本 `@action` 处结算，D13）。
   - 测试引用的帖子 `n3` 在画师 1 中已不存在（见第 3 条）。

   线上实测通过的流程（画师 1，2026-11-19，控制台无报错）：过程视频确认（舆论 +10，用 2 个时段，发布视频帖）和拒绝（不扣时段、不发帖）；直播对赌确认（画师 1 压力 +20、画师 2 +30，发布公告，用 1 个时段）；陪伴画师（压力 −5，获得 `e3`）；外卖奶茶（−¥20、压力 −5）；转发指控帖（压力 +5）；休息；第三天事件（舆论 −20、压力 +10，自动打开画师聊天并发来 `n5` 卡片）；咪画师小葵 `e2`、布丁 `e5`、青柠 `e6`；第 5 天直播三轮弹幕 → 投票 → 结局 03。
2. **测试里的 `ReferenceError: location is not defined`**：`location` 是浏览器自带的「当前网页地址」。游戏用它判断是在线打开（读取剧本管理器发布的 `data/script.json`）还是双击本地文件打开（用内嵌备用版本）。浏览器里永远有它，游戏需要它，不用改；只有测试用的模拟环境里没有，所以报错。2026-11-19 在临时副本的测试环境里补上 `location` 后，这些报错消失，失败数不变（仍是 18），说明它不影响结果。来源：命令结果。
3. **两处玩家能看到的、和文档不一致的地方**（来源：2026-11-19 线上实测），已按用户决定处理：
   - 画师 1 的小粉书里已经没有「约稿时间线」帖子（`n3`，证据 `e2`），它在 commit `245b2a1` 中从画师 1 的 `data/script.json` 里消失。用户确认不需要这条帖子（D22），不恢复。`e2` 仍可通过咪画师小葵的回复拿到。`README.md` 和 `EVIDENCE_COLLECTION.md` 里「可在小粉书收藏约稿时间线」的说法对画师 1 已过时，尚未修改。
   - 第三天的新鉴定帖 `n5` 原来排在信息流最后。2026-11-19 已改为排在最顶部（D23），改动在 `index.html` 的 `availableNotes()`，2026-11-19 已推送到 `main`。
4. **社区投票已从正常游玩中去掉，但还有旧说法和旧代码**（来源：命令结果，2026-12-04 搜索「投票」「vote」）：
   - 代码：`index.html` 的 `vote()` 和结局 03（舆论正好 50）还在。正常游玩走不到 `vote()`，所以结局 03 现在玩不到（Q14）。
   - 文档：`AGENTS.md`、`README.md`、`LIVESTREAM_RULES_SOURCE.md` 里社区投票和旧版直播的说法已于 2026-12-04 改掉，`README.md` 新增「第五天」几段。
   - 备用公告：`index.html` 的 `LIVESTREAM_RULES`（剧本里找不到对赌规则帖时用的中文备用公告，第 809 行附近有它的英文翻译）仍写直播后社区投票。正常游玩用的是 `data/script.json` 里的规则帖，看不到它。没有改。
   - 剧本：`data/script.json` 里画师 1 的 `system.vote` block（「The community has reached its verdict」）已不再出现。很多 block 的说明（`notes`）仍写「社区投票后，按原 vote() 分支进入」。画师 2 的对赌规则帖仍写直播后进入社区投票（D20，暂缓，没改）。
   - `index.html` 里内嵌的 `GAME_FALLBACK` 没有同步 Iris 规则帖的新文案（D24：不需要为交付同步）。
5. **v3 剧本只在本地；`GAME_FALLBACK` 没有更新**（2026-12-09，命令结果）：双击 `index.html` 打开时用内嵌的旧剧本，没有 v3 字段，游戏按旧玩法运行；要玩 v3 必须用本地 http 服务器（读 `data/script.json`）或推送后的网页版。测试也载入内嵌的旧剧本，所以 v3 代码全部用 `v3()` 隔开，测试结果不变（10 / 29，失败的是同样 19 个）。

### 下一个任务

**先等用户在本地试玩 v3 剧本（D38–D67），核对补写的台词和 AI 自定的规则（Q15），再决定是否提交、推送。** 来源：对话（2026-12-09）。

- 本地试玩：在仓库根目录运行 `python -m http.server 8000`，打开 http://localhost:8000/ 。不要双击 `index.html`（那是旧剧本）。
- 推送后，在剧本管理器里编辑前要先「载入已发布剧本」（见「踩过的坑」），否则浏览器里旧的本机草稿会盖掉新剧本。

**等用户在线上验收第五天的改动（D33–D37），再从下面的候选中选。** 来源：AI 推断（用户还没说下一步做什么）。

- 第五天的改动已于 2026-12-04 推送到 `main`（commit `2c33440`），等用户验收。可以用「核心规格 · 第五天」里的试玩网址直接进入三条路线。
- 英文剧本与代码改动（D25–D28）、第三天新帖置顶（D23）和三份文档已于 2026-11-19 推送到 `main`，等用户验收。用户在剧本管理器里要先「载入已发布剧本」再编辑（见「踩过的坑」）。
- 可选的任务（AI 推断，由用户选）：
  1. 在手机和桌面浏览器验收第五天的直播、崩溃线、吃播线，以及英文游戏和 10 步导览。
  2. 决定 `vote()` 和结局 03 的去留（Q14）。
  3. 更新过时的测试，让 `node --test tests/*.test.cjs` 重新全部通过（测试里补 `location`、先结束新手导览、改用当前的剧本文案和结算规则）。验收：29 个测试全部通过，没有 unhandledRejection；不为了让测试通过而改游戏行为。
  4. 更新 `README.md`、`EVIDENCE_COLLECTION.md` 中已过时的说法（画师 1 的约稿时间线帖子）。

---

## b. 术语表

| 术语 | 含义 | 来源 |
| --- | --- | --- |
| Case | 一局游戏所跟的画师案件。目前有 `case_artist_1`（画师 1，现名 Iris）和 `case_artist_2`（画师 2），开局数值、偏好、角色表各自独立。 | 文件（`data/script.json`） |
| 代理人 / 玩家 | 玩家扮演画师的案件代理人。剧本中说话者写作「玩家」。 | 文件（`README.md`、`data/script.json`） |
| Chloe | 玩家的朋友，负责开场介绍和新手导览，每天早上按舆论给出提示。原名阿紫，2026-11-17 改名。 | 文件（`data/script.json`）、制作历史 |
| Day | 游戏中的一天，共 5 天（Day 1–Day 5）。 | 文件（`index.html`） |
| 时段（slot） | 每天三个：`morning`（早上）、`afternoon`（下午）、`evening`（晚上）。每个时段做一件事。剧本中另有 `any`（任意）和 `live`（直播）。 | 文件（`data/script.json`） |
| 数值（stat） | 三个：舆论 `opinion`（0–100，网友对画师的信任）、画师压力 `stress`（0–100）、余额 `money`（元）。 | 文件（`data/script.json` 的 `stats`） |
| Action | 一种玩家行动或系统事件，定义时段消耗（`timeCost`）、可用天数、可用时段、条件和数值效果。共 33 个，在 `data/script.json` 的 `actions` 里，由两个 Case 共用。 | 文件（`data/script.json`） |
| 偏好（preferences） | 某个 Case 对 Action 效果的额外调整，叠加在共用 Action 之上。 | 文件（`README.md`） |
| block / event | 剧本的基本单位：一段带头部字段的文本（帖子、聊天或系统流程），编译后存进 Case 的 `events` 数组。block 类型有 `post`、`chat`、`system`。 | 文件（`data/script.json`、`script-manager.html`） |
| `@action` | 剧本里的指令，表示「执行到这里时结算这个 Action 的数值和时段」。移动它就能改变结算时机。 | 文件（`README.md`） |
| 小粉书 | 游戏里模拟小红书的社区 App，有信息流、帖子、评论、点赞。commit 信息中写作「小红书帖子」，指的是同一类内容。 | 文件（`index.html`、git log） |
| 帖子（note / post） | 小粉书上的帖子。代码里叫 `NOTES`（`n1`…），剧本里是 `post:*` block。`n5` 是第三天指控方的新鉴定帖。 | 文件（`index.html`、`README.md`） |
| 评论 / 楼中楼 | 帖子下的评论；`reply_to` 指向上一层评论即为楼中楼。 | 文件（`script-manager.html`） |
| 咪画师（MHS） | 模拟约稿平台的 App，客户（小葵、布丁、青柠）在这里发消息，可回复取证。 | 文件（`README.md`） |
| MiChat（wx） | 模拟微信的聊天 App，与画师和 Chloe 聊天、转账、提出视频或对赌请求。 | 文件（`index.html`） |
| 证据（evidence） | 可收集的材料：`e1` 约稿前的草稿、`e2` 约稿时间线截图、`e3` 分层源文件、`e4` 未剪辑的绘画录屏、`e5` 客户布丁的两次约稿过程记录、`e6` 客户青柠的订单核对记录，以及对赌公告 `livestream-announcement`。 | 文件（`index.html` 的 `EVIDENCE`） |
| 收藏 | 点帖子底部星星把材料放进证据清单，不消耗时段。 | 文件（`EVIDENCE_COLLECTION.md`） |
| 回应判定 | 给某条评论或直播弹幕设置「哪些证据与它相关」（`relevant_evidence`），决定出示证据时舆论加还是减。 | 文件（`README.md`） |
| 直播对赌 | 玩家在画师聊天中发起。第 5 天 Iris 当场作画直播，玩家在限时内处理弹幕，直播成败和数值决定结局，不再社区投票（D33、D34）。需要余额资格（画师 1 至少 ¥50，画师 2 至少 ¥80）。 | 文件（`index.html`、`LIVESTREAM_RULES_SOURCE.md`） |
| 弹幕 | 直播中的观众评论。2026-12-04 起分 `support`（支持）、`abuse`（辱骂）、`doubt`（质疑）三类，写在 `index.html` 的 `LIVE_DANMAKU`。剧本里旧的直播 block 和 `stance` 字段新版直播不再使用。 | 文件（`index.html`） |
| 未成功回应（miss） | 直播中辱骂弹幕没删掉、质疑弹幕没用对证据反驳（含超时）。超过 5 次直播失败。 | 文件（`index.html` 的 `LIVE_RULES`） |
| 公告帖（finale） | 没安排直播对赌时，Iris 在第 5 天发的最后一条小粉书帖子，帖子 ID `iris-final`。分崩溃线（meltdown）和吃播线（mukbang）（D35）。 | 文件（`index.html` 的 `FINALE`） |
| 结局 | 8 个，见「核心规格」。直播路线按直播成败和数值；公告帖路线按进入第 5 天时的压力。 | 文件（`index.html`、`data/script.json`） |
| 新手导览（tour） | 开局 Chloe 聊天后的浮窗引导，练习不改变任何数值。 | 文件（`README.md`） |
| 发布包（game） | `data/script.json` 里的 `game` 字段：管理器编译后给游戏读取的版本。 | 文件（`data/script.json`） |
| `GAME_FALLBACK` | `index.html` 里内嵌的一份发布包，在本地直接打开文件或读取失败时使用。 | 文件（`index.html` 第 426 行） |
| 剧本管理器 | `script-manager.html`，编辑并发布 `data/script.json` 的网页工具。 | 文件（`README.md`） |

---

## c. 核心规格

### 文件结构与游戏对接

- 游戏是 `index.html` 一个文件。`<style>` 在第 11–541 行，`<script>` 在第 548–2889 行（commit `2c33440`；2026-11-18 时是 11–277 和 283–1611）。顶部是可调常量（`SMALL`、`MEDIUM`、`LARGE`、`SUPPORT_REPLY`、`COMMISSION`、`RESULT_HOLD_MS` 等）和 `CHARACTERS`（两个 Case 的开局数值）。来源：文件（`index.html`）。
- 读取剧本（`bootGame()`）：
  - 通过 http(s) 打开时，`fetch('./data/script.json', {cache:'no-store'})`，12 秒超时；要求 `game.version === 1` 且有 `cases`、`stats`、`actions` 数组。失败时显示「剧本未能载入」，可重试或「使用随页面保存的版本」。
  - 通过 `file:` 打开时，直接用内嵌的 `GAME_FALLBACK`。
  - 正在进行的一局保持开局时的版本，新开一局才读最新 JSON。
  - 来源：文件（`index.html`、`README.md`）。
- 管理器提交 `data/script.json` 时不会同时更新 `index.html` 里的 `GAME_FALLBACK`（例如 `b08dbc7` 只改了 JSON）。所以本地直接打开的版本可能落后于线上。来源：命令结果（`git log --stat`）、AI 推断。
- 测试从 `index.html` 抽出第一个 `<script>`，放进 `node:vm` 上下文执行，用假的 `document` 和计时器。来源：文件（`tests/chat-flows.test.cjs`）。

### `data/script.json` 数据格式

- 顶层：`version`（当前 3）、`updatedAt`（UTC 时间）、`stats`（3 个数值定义）、`actions`（33 个共用 Action）、`cases`（2 个 Case 的可编辑源）、`game`（编译后的发布包）。
- 每个 Action 的字段：`id`、`key`、`name`、`description`、`category`、`dayStart`、`dayEnd`、`timeCost`、`timeSlots`、`kind`、`conditions`、`effects`（`[{statId, delta}]`）、`status`、`notes`、`requirement`、`updatedAt`。
- 每个 Case 的字段：`id`、`name`、`artist`、`description`、`initialValues`、`preferences`、`days`、`roles`、`events` 及若干 revision 字段。`events` 里每个 block 存原文 `source` 和编译结果 `compiled`。
- `game` 的字段：`version`、`timingVersion`、`responseRulesVersion`、`counterReplyVersion`（目前都是 1）、`updatedAt`、`stats`、`actions`、`cases`（每个含 `roles`、`initialValues`、`preferences`、`commentMetadata`、`posts`、`events`）。
- 来源：命令结果（2026-11-18 用 node 读取 `data/script.json`）。之前没有单独的格式文档。

### 剧本文本语法

完整说明在 `script-manager.html` 的内置帮助里，`README.md` 也有补充。要点如下（来源：文件（`script-manager.html`、`README.md`））：

- block 头部：
  ```
  === block ID
  case: case_artist_1
  type: post | chat | system
  title: "标题"
  day: 1
  through: 5        # 可用范围的最后一天；不写则只属于起始 Day
  slot: any | morning | afternoon | evening | live
  status: draft | review | final
  when: 条件
  trigger: "原游戏触发流程的说明（不会被执行）"
  ```
- 台词：`说话者:` 换行后缩进 2 格写正文。说话者用角色管理中的名称、英文 key 或别名。
- 选项：`* [选项文字]`，选项内的语句缩进 2 格，台词再缩进 2 格。
- 指令：`@action: key`、`@effect: stat_key +2`、`@unlock_evidence: ID`、`@show_post: ID`、`@show_comment: ID`、`-> 事件ID` 或 `-> END`。旧指令 `@line_id`、`@choice_id`、`@emotion`、`@notes`、`@result`、`@legacy_when` 仍可用。
- 条件：数值 key 与数字比较、`day`、`slot == "morning"`、`wager == 1`（已安排直播对赌；`0` 为未安排，只支持 `==` / `!=`，2026-11-19 新增，D27）、`true` / `false`、`evidence("ID")`、`!`、`&&`、`||`、括号。不执行 JavaScript。
- 帖子 block 的 `when:` 按当天开始时（即前一天结束时）记下的数值判断，当天数值变化不会让帖子出现或消失；第 1 天用开局数值（D28）。聊天和选项的条件仍按实时数值判断。
- 带 `publish: respond_supported, respond_doubted` 的帖子是公开声明模板：玩家第 n 次发公开声明就发布第 n 篇，顺序按管理器里帖子的排列，发完后重复最后一篇（D26）。
- 帖子 block：头部加 `author`、`likes`，`body:` 下写正文；评论写成 `[comment 评论ID]`，字段有 `author`、`reply_to`（空为顶层）、`day`、`likes`、`status`、`text`。可选 `relevant_evidence: e1, e3`（`none` 表示全部无关；删除整行表示不判定）。
- 直播 block：头部可写 `stance` 和 `relevant_evidence`。
- 结算时机：`@action` 前的消息先逐条显示，执行到该行时结算数值和时段，转场后再显示后面的内容。不要复制 `@action`，否则执行两次。
- 自建的新聊天 / 系统 block 不会自动出现在游戏里，需要另外接入游戏流程。自建的新帖子 block 会按 `day`、`through`、`when` 自动出现在小粉书信息流（没有 `publish:` 的）或进入公开声明轮换（D26）。（命令结果，2026-11-19 实测）

### 主要数值（当前 `data/script.json`）

- 时段消耗为 1：回复支持评论（舆论 +2）、陪伴画师（压力 −5）、附证据反驳（舆论 +10）、无证据反驳（−5）、无关证据反驳（−5）、公开回应（+5 / −5）、转发帖子（压力 −5 / +5 / 0）、外卖（奶茶 −¥20 压力 −5，汤面 −¥35 压力 −10，蛋糕 −¥60 压力 −15）、确认对赌（压力 +20；画师 2 的偏好「害怕镜头」再加 +10，共 +30）、休息。
- 时段消耗为 2：确认制作过程视频（舆论 +10）。
- 时段消耗为 0：收藏证据、回复咪画师、直播同意（+5）、同意质疑弹幕（−5）、直播附证据（+20）、直播无证据（−10）、直播无关证据（−10）、开播、点赞 / 点踩、第三天事件（舆论 −20、压力 +10）。其中直播的几项（`live_*`）2026-12-04 起新版直播不再使用，直播数值见下面「第五天」。
- 开局：画师 1 压力 35（v3 剧本里是 30，D59；之前 v3 设的是 45）、舆论 55；画师 2 压力 75、舆论 30；委托费 ¥100（来源：文件（`index.html` 的 `CHARACTERS`、`COMMISSION`））。
- 结局名称写在 `data/script.json`（`system.ending.1`–`7`）和 `index.html` 的 `ENDINGS`；结局 08 只在 `ENDINGS` 里。旧的投票分法（`index.html` 的 `vote()`）：01 舆论 > 50 且压力 ≥ 50；02 舆论 > 50 且压力 < 50；03 舆论 = 50；04 舆论 < 50 且压力 ≥ 50；05 舆论 < 50 且压力 < 50；06 压力 ≥ 100（画师退出）；07 舆论 ≤ 0 且压力 < 100（信任崩塌）。2026-12-04 起正常游玩不再投票，实际怎么进结局见下面「第五天」。
- 来源：命令结果（读取 `data/script.json`）。

### 第五天（2026-12-04 起，commit `2c33440`）

进入第五天时看有没有安排直播对赌（`S.scheduleLivestream`）。有就直播，没有就发公告帖。两条路都不再社区投票。来源：文件（`index.html`）。

**直播（D33、D34）**。数值都在 `index.html` 的 `LIVE_RULES`，弹幕在 `LIVE_DANMAKU`：

- 画面：左边是 Iris 作画，按草稿、勾线（Line art）、底色、塑造四个阶段，用用户提供的四张阶段图（`IMG.liveSketch` 等）从上往下揭开。右边是弹幕栏。
- 节奏：24 条弹幕，每 2 秒出一条，整场约 48 秒。每条辱骂和质疑弹幕有 12 秒可以操作（Agree / Evidence / Delete），时间到了只去掉按钮。弹幕会叠在一起。结算过的弹幕留在栏里被往上顶，只有删掉的会消失。
- 支持：只是气氛，没有按钮，不结算。
- 辱骂：删掉，压力 −2。没删（同意、出示证据或超时），压力 +6，记 1 次未成功回应。
- 质疑：用相关证据反驳，舆论 +4。证据不相关、同意、删除或超时，舆论 −6，记 1 次未成功回应。每个阶段有 1–2 条质疑。
- 选证据：点 Evidence 后，证据栏盖在直播画面上，时间放慢到 0.3 倍。质疑里的关键词高亮，证据卡上有对应标签（`LIVE_EV`）。可以按 1–9 选，第 10 条按 0（D58），按 Esc 取消。每条质疑能用 3–4 种证据反驳（D58）。
- 失败：未成功回应超过 5 次、舆论降到 0 或压力升到 100，直播立刻失败，弹幕盖满屏幕。
- 成功：四个阶段画完、所有弹幕结算完，直播就成功，不再投票。
- 结局（`liveEnding()`）：
  - 成功：压力 ≥ 50 是 01，否则是 02。
  - 失败：压力到 100 是 06，舆论到 0 是 07；未回应太多时，压力 ≥ 50 是 04，否则是 05。
- 结局页不显示舆论和压力。

**公告帖（D35）**。数值在 `index.html` 的 `FINALE_RULES`，文案在 `FINALE`：

- 分线：进入第五天时压力 ≥ 50（`threshold`）走崩溃线，否则走吃播线。当天的常规早间消息和 Chloe 提示不出现。帖子排在小粉书信息流最顶部。
- 期间手机只能翻看，不能做行动；右侧面板的行动按钮换成本线的按钮。
- 崩溃线（结局 06）：
  - Iris 半夜发帖「I'm done. You did this.」指责网友。第五天一开始，手机直接打开这条帖子。
  - 帖子打开 7 秒后评论开始刷：第一条间隔 1.2 秒，之后每条乘 0.85，最快 40 毫秒，共 45 条。每条让舆论下降、压力上升。
  - 最后一条后 0.9 秒，帖子和账号消失。面板出现「Message Iris」。玩家发的消息显示红色「!」未送达，并提示「Iris has deactivated her account.」。
  - 之后点「Continue」进结局 06。
- 吃播线（结局 08）：
  - 早上 Iris 发消息说要转行做吃播，并附上她的公告帖「An update: I'm putting down the brush」。玩家点帖子卡片或「Open her post」打开。
  - 打开帖子 4 秒后评论开始刷：第一条间隔 0.7 秒，之后每条乘 0.95，最快 40 毫秒。
  - 每条随机是支持还是质疑。舆论离 50 越远，越容易往回走：支持的概率 = 0.5 + (50 − 舆论) × 0.012，限制在 12%–88%。
  - 每条让舆论变 6–38（小幅多、大幅少），舆论保持在 4–96 之间。
  - 满 75 条，停 0.7 秒后自动进结局 08，大约在打开帖子后 18 秒。
- 结局 08：「Iris quits drawing and becomes a mukbang streamer」，表情 happy。结局页不显示舆论和压力。

**试玩网址**（本地 http 服务器或线上网址后面加）：

- `?live`：直接进入直播，带全部证据。`?live=none` 不带证据，`?live=some` 只带一部分。可以加 `&po=` 和 `&stress=`。
- `?finale=meltdown` 或 `?finale=mukbang`：从第 4 天最后一个时段跳到第五天，默认压力分别是 70 和 30。也可以加 `&po=` 和 `&stress=`；加了 `&stress=` 时，走哪条线由这个压力决定。
- 浏览器有缓存时，再加 `&v=数字`。

### v3 剧本：按条件解锁的对话（2026-12-09，本地，未推送）

来源：Google 文档「Full Script v3 (EN)」分页（用户 2026-12-09 提供）、文件（`index.html`、`script-manager.html`、`data/script.json`）。

**什么时候启用**：Case 的发布包里只要有一个 event 带 `thread`、`start` 或 `forward`，这一局就按 v3 规则运行（`index.html` 的 `v3()`）。目前只有 Iris 的 Case 是 v3；画师 2 和内嵌的 `GAME_FALLBACK` 仍按旧规则。

**新增语法**（管理器「语法说明 · 按条件解锁的对话（v3 剧本）」有完整说明）：
- 聊天 / 流程 block 头部：`thread: iris | chloe | ygen:名字 | dm:名字`（出现在 MiChat、咪画师或小粉书私信）；`start: topic | incoming | morning | slot | jump`；`label:`（话题按钮文字）；`cost:`（行动点，话题和转发默认 1；来信默认 0，回复不占行动点（D46）；其余 0）；`until:`（条件不成立后话题消失、来信不能再回）；`arrive: night`（换天时送达）；`expires: 0`（当天结束前要回）；`missed: blockID`（过期没回时执行）；`forward: 帖子ID`（转发这条帖子时播放）；`repeat: true`（话题可重复）。
- 指令：`@flag: 名称`、`@unflag: 名称`；选项下写 `@auto` 时不显示按钮，自动走第一个满足 `@when` 的分支。
- 条件：`flag("名称")`。游戏自动记 `read:帖子ID`（打开过）、`forwarded:帖子ID`、`defended`（回复过评论）。数值 `trust`（信任，0–100，开局 50，不在游戏里显示）。
- 帖子：`publish: script`（由聊天里的 `@show_post` 发布，每次一份）；正文里的 `{evidence}` 换成当时已收集的证据清单；正文行开头写 `[if 条件]` 时只在条件成立时显示；`review_when: 条件` 成立时显示 Under review（引擎仍支持，D48 起 Iris 的剧本没有帖子用它）。评论：`when:`、`day: +N`（帖子出现后第 N 天）、`pinned: true`、`locked: true`。
- 新证据 `e8`–`e10` 是文字记录（`e7` 随 Goldfish 线删除，D47；`e13` 随小粉书私信删除，D50），写在 `index.html` 的 `EVIDENCE` 和管理器的引用表里。

**运行规则**（`index.html` 里 `v3` 开头的函数）：
- 每个时段 1 个行动点，Day 1 早上是导览和开场聊天 I0。Iris 早上不在线（开场除外）：她的话题、转发和过程视频早上都不能用，但可以回她已经发来的消息；咪画师随时可用（小粉书私信已在 D50 删除）。
- 读来信和回复来信都免费（D46：剧情必须出现的对话不占行动点）；开话题、转发帖子、回复评论、外卖、过程视频和「Next time slot」照旧花行动点。`start: morning` 每天早上执行，`start: slot` 每过一个时段执行一次。
- 送达节奏（AI 补充，Q15）：同一个对话里，每个时段最多送达一条要回复的来信，其余等下一个时段；来信能回的最后一天不再往后推。
- 信任与情绪：P4 出现后，信任低于 35 时和 Iris 聊天，压力下降不生效，聊完压力 +6；她把你关在门外后，每次聊天压力 +8。文档里的「高信任」按 65 以上、「低信任」按低于 35 处理（AI 推断，Q15）。
- 第五天没有行动点，还没回的来信直接过期。安排了对赌就直播，不再检查余额；没安排就按压力走崩溃线（≥ 50）或吃播线（< 50）（沿用 D33–D35）。对赌押金 $50 在发公告时扣（`set_wager` 自带 money -50，钱包记一笔「Livestream wager stake」，D47），`stream_start` 不再有余额条件。
- I7「交给她决定」（D44）：不论信任高低都直播（压力 +20，发直播公告）。信任 50 以上她说 "I want to answer in my own way."，低于 50 说 "I'll get yelled at either way."。余额不足 $50（付不起押金）时她说 "I want to answer in my own way."，然后不直播；「Just do it」这时是灰的。这条路走得到：点外卖（奶茶 $20、汤面 $35、蛋糕 $60）会把余额花到 $50 以下（Goldfish 的 $50 已随 Goldfish 线删除，D47）。
- 来信与按钮栏（D46）：回复来信不花行动点、不推进时段（`v3Run` 里 incoming 的 cost 默认 0；I13 原来要花 1 点，也一起改成免费）。送达节奏改按「这个时段送达过要回复的来信」算（`S.v3.asked`），回完不会在同一时段立刻再来一条。P4 出现后信任低于 35 / 她不再交心时的压力 +6 / +8，现在对所有和 Iris 的对话生效（包括回复）。第 5 天送达的要回复来信一律直接过期。有要回的来信时，按钮栏只放回复选项；回完以后才出现话题、过程视频和「Iris is offline in the mornings.」。咪画师和小粉书私信从列表点进对话时，已经发来的消息直接显示（`v3RevealSent`，消息里的证据同时收入），对话进行中（回复后对方的台词）仍然点一下出一句；Iris 的对话不变。
- 右侧面板（D46、D47）：日期卡和面板往左挪、加宽，按钮、证据标题、数值栏的字放大（`game-patch.cjs` 里接在原面板样式后面的一段 CSS）。D47 起：两个行动按钮平分一行，日期卡往右挪（left 212），所以日期卡、提示、按钮、证据栏、数值栏的右边对齐在面板坐标 610；间距和数值栏收矮，面板在 776 高的场景里到 712 为止，底部留空。证据清单向左展开，竖直方向居中在窗口中线：`fitScene()` 按窗口算出中线在面板坐标里的位置（`--ev-mid`），清单以 `.side-mid` 为定位参照（`.evidence-list` 改成 static）、`translateY(-50%)` 居中，最高 560，不会超出屏幕；箭头收起时朝左、展开时朝右。
- 整页不能滚动（D47）：`body` 虽然是 `overflow:hidden`，点开证据等操作仍会让浏览器把整页往上推（手机和面板看起来“飞”上去，日期卡顶部被切掉）。现在页面一滚动就立刻滚回 (0, 0)。
- 过时间要等玩家点一下（D47）：花行动点的对话（话题、转发、外卖、过程视频等）读完最后一句后不立刻转场，右侧提示 "Tap the phone to continue. Time moves on after that."，按钮全部停用，点手机才过时间。v3 对话在 `v3Finish` 里设 `S.pendingAction={type:'v3Time',cost}`，`readPhone` 里由 `v3ReleaseTime()` 结算；旧流程里带时间消耗的 `@action`（例如外卖）在 `pauseForActionTime` 里设 `run.wait='tap'`，点了再继续。外卖的结果提示保留在「点手机」提示前面；点了以后提示换回原来的内容。没有台词的操作（回复评论等）照旧短暂显示结果后自动转场，「Next time slot」照旧立刻转场。
- 删掉的内容（D47）：Goldfish 整条线（小粉书私信 `chat.dm.goldfish*` 六个 block、冒充被发现 `chat.iris.impersonation-found`、威胁后的早间帖 `system.morning.goldfish-post` 和 `post_goldfish`、证据 e7、I10 的「背景参考」分支和选项 C「推给 Goldfish」及帖子 `post_disclosure_c`、角色 Goldfish）。转发 P1 不再要参考图链接，第一个选项只剩 "That's fine, everyone uses references."，仍然解锁 I4–I6。@ilovePikachu 的私下交易（`chat.dm.pikachu-deal.*`、`chat.iris.d3-tell*`）也删了。D48 再删掉证明帖被举报审核那条线（见下一条），剧本现在 93 个事件、20 个帖子。
- 直播弹幕只有 Delete（D67）：直播弹幕流里的每条弹幕（支持和辱骂）都只有一个 Delete 按钮，去掉了 Agree（D65 已去掉 Evidence）。出现后 12 秒内可以删。辱骂要删：删掉压力 −2，超时没删压力上升并计 1 次未成功回应。支持别删：删掉舆论 −3（不计未成功回应），不删就超时安静结算、没有效果。弹幕栏标题右边的提示改成「Delete abuse only」，状态栏提示改成「Delete abuse, not supporters. Answer Super Chats with evidence.」。SC 不在弹幕流里，按钮不变（Show evidence / Skip）。改在 build-tools-v3/d67-live-delete.txt。
- 页面不乱跳（D66）：手机界面每次刷新都整个重画，新画出来的页面滚动位置是 0。现在重画的还是同一页（App、页面、对象都没变）时，非聊天页回到原来的滚动位置：在评论上点 Reply、选完回复、时间推进，帖子都停在原处，回复后把那条评论放到页面中间（改成只滚手机里的页面，不再用会连带滚动外层画面的 scrollIntoView）。聊天页除了 D62 的重画后滚到底，内容在滚到底以后又变高时也继续贴底：ResizeObserver 盯内容大小，字体块下载完（document.fonts 的 loadingdone）和中文版翻译完各再贴一次，图片加载完也贴。原因之一是字体从 Google Fonts 加载，中文字体分成很多小块，新出现的字才下载，下载完文字变高，聊天页就离开了底部。玩家自己往上翻（滚轮、触摸、拖滚动条、键盘）离开底部后不拉回来，直到下一次重画。改在 build-tools-v3/d66-scroll.txt。
- 直播 SC（D65）：质疑弹幕变成 SC（Super Chat）：不进弹幕流，钉在弹幕栏顶部，粉色卡片、红粉色标题栏，标题栏右边显示金额（按出现顺序 $5、$10、$20、$10、$30、$20、$50，只是样子）。一次只钉一条：到点的质疑先排队，上一条回应完 3 秒后才出下一条。没有时间限制，按钮是 Show evidence 和 Skip（一条证据都没有时只有 Skip）。证据对上了舆论 +4；证据不对或 Skip，这条 SC 结束，不扣分、不计未成功回应。回应后结果在顶部停留约 1.7 秒。选证据时时间不再放慢，辱骂和支持弹幕照常每 2 秒一条，辱骂照常 12 秒计时，开着证据栏也能删辱骂。辱骂弹幕只剩 Agree 和 Delete，没有 Evidence 按钮。四个阶段画完后如果还有 SC 没出完或没回应，直播等玩家处理完才结束。未成功回应现在只来自辱骂弹幕。改在 build-tools-v3/d65-live-sc.txt。
- Home 键（D64）：屏幕底部原来是一条 22px 高的白条，中间一根 120×6 的横杠（导览时禁用、变成粉色），玩家看不出点它能回主屏幕、切换 App。现在这条加高到 60px，上边一条细分隔线，正中一个 42px 的圆形按键（深色描边、浅紫底、下方 2px 阴影），里面是新加的像素图标 `PX.home`（粉色屋顶、白墙、紫色门），和 App 图标同风格；悬停变粉，按下往下沉，禁用时（导览中）变淡。按键靠上放：场景贴着窗口底边，屏幕底边正中刚好落在窗口底边，居中放会被切掉一点。1280×800、1920×1080、1024×768、1366×650、900×900 下按键都完整可见，离窗口底边 5–11px。对话区因此比原来矮 38px。手机外框图和角度没动。改在 game-patch.cjs「D64」。
- 青柠的订单记录改成聊天记录（D63）：证据 e6 的正文从 "Client asked / Mediator replied / Client clarified" 的转述，改成青柠和 Iris 的聊天记录：标题行 "Lime's messages with Iris"，然后 Lime、Iris、Lime、Iris、Lime 五句。结尾那句 "This record separates a client's worry from a verified problem..." 保留；标题 "Lime's order records"、来源 "YGen · Lime" 不变。这五句台词为补写（AI 写的，待用户核对）。意思不变：青柠只是担心，没发现自己的订单有具体问题，说明不了作品是怎么画的，直播里仍不能用来反驳（D58）。改在 game-patch.cjs「D63」。
- 对话页一直停在最新消息（D62）：`desk()` 每次整个重画手机屏幕，`#view` 换成新元素，滚动位置回到最上面（Iris 聊天最上面是第 1 天的委托费转账）。原来只有一部分地方在重画后调 `scrollChatToEnd()`，花行动点的回复结算完、时间推进时（`consume`、`finishActionFlow`）的重画没有，所以回复完会跳回顶上。现在 `desk()` 里调 `stickChatToEnd()`：只要打开的是对话页（`S.view === "thread"`，包括 MiChat、咪画师客户、小粉书私信），重画后一律滚到底；图片晚加载完再滚一次；导览进行中不管，由导览自己定位。`queueTime` 原来会把重画前的滚动位置还原，对话页不再还原。代价：玩家往上翻聊天记录时，任何一次重画都会把画面拉回最底下。改在 game-patch.cjs「D62」。
- 导览加一步说明证据用法（D61）：v3 导览在 "Review your evidence" 后面加第 9 步 "Use your evidence"（指着右侧证据清单，仍显示示例证据），说明回复质疑的评论时选对得上的证据；安排了直播对赌的话，第 5 天直播里也用证据反驳弹幕。写在 engine-v3.js 的 `v3TutorialSteps`。旧版导览（双击 index.html 用的内嵌旧剧本）不变。
- 对赌公告自动进证据（D60）：v3 里对赌对话发出公告（`livestream-announcement`）时直接放进证据清单，不用再点星星；不走 `collect_evidence`，不消耗行动，也没有收藏提示。帖子底部的星星显示已收藏，再点不会重复。行动清单 "Livestream wager" 一条补了 "and the announcement is added to your Evidence."（engine-v3.js 的 `V3_GUIDE`）。旧版流程（内嵌旧剧本）仍要手动收藏。改在 game-patch.cjs「D60」。
- Iris 开局压力 30（D59）：v3 剧本里画师 1 的开局压力从 45 改成 30，写在 scratchpad 的 build.cjs「1. 数值」（`c.initialValues.stat_stress`），编译进 `data/script.json` 的 `case_artist_1.initialValues`。舆论 55、画师 2 的 75 不变。第 5 天按压力 ≥ 50 分崩溃线 / 吃播线、直播成功按压力 ≥ 50 分结局 01 / 02，开局低了，走到崩溃线和结局 01 会更难。
- 直播质疑弹幕可以用几种证据反驳（D58）：玩家不一定收集到所有证据，所以 `LIVE_DANMAKU` 里每条质疑的 `evidence` 放宽到 3–4 条：
  - pencil_detective（要看约稿前的草稿）：e1、e3、e5
  - skeptic_sam（事先练过这个姿势）：直播公告、e4、e5
  - linewatcher（线太干净，在描图）：e4、e3、e5
  - receipts_only（第二块屏幕开着 AI 图）：直播公告、e3、e4
  - colorcheck（配色来自 AI 图）：e3、e5、e4
  - kittyOWO（脸比身体细得多）：e5、e4、e3、e8（身体参考烤鸭再液化过头）
  - ilovePikachu（直播证明不了原稿怎么画的）：e2、e3、e4、e1
  不算的证据：e6（青柠的订单核对，只是客户担心）、e9（配色参考的乙女游戏截图，那款游戏的美术本身可能是 AI）、e10（@ilovePikachu 的旧帖，证据说明里写明它说明不了约稿怎么画的）。v3 剧本的 e8、e9、e10 加进了 `LIVE_EV`（Roast duck ref / Game screenshots / His old post），直播证据栏能正常显示。证据最多 10 条：第 10 条按 0 选，卡片角标显示 0，提示写 "Press 1–9 or 0"。改动在 scratchpad 的 game-patch.cjs「D58」两段，index.before.html 没改。
- 道歉线已删除（D57）：删掉话题 `chat.iris.s1`（"Talk about apologising to @ilovePikachu"，Iris 私信道歉、@ilovePikachu 不再发新的攻击帖）和 `s1_unlocked` / `apologised` 两个旗标。原来解锁它的两处保留台词、去掉解锁：I6 温和路线结尾（`chat.iris.i6-warm-end`）仍是 Iris 说自己也评判过别人、大概就是 @ilovePikachu，信任 +10、压力 -10，但不再出现 "New in MiChat: ... apologising" 提示；转发 P5 / 第 4 天早上的高信任分支只剩 "...This isn't right. What I said to him back then was wrong, and what everyone's saying to him now is wrong too."（删掉 "I want to apologise." 和解锁提示）。只在道歉后才有用的条件一起删掉：`system.morning.p3`、`system.morning.day3`、`chat.day3-accusation` 不再检查 `!flag("apologised")`，第 3 天一定会发 P4。上面各处提到 S1、道歉后不再发攻击帖的说明都已过时。剧本现在 94 个事件。
- 疑点话题组（D55）：转发 P1 的对话（`chat.forward.p1` → `p1-chat` → `p1-link`）结尾跳到新 block `chat.iris.doubts`（start: jump，label "Ask more about the accusation"），选项是 "Ask about the anatomy" / "Ask about the colours" / "Ask about @ilovePikachu"，分别 `-> chat.iris.i4 / i5 / i6`。玩家选一个，那段对话包含在这次转发的 1 个行动点里，读完点手机过时间。之后 MiChat 底部不再分别列出 I4–I6，只显示一个 "Ask more about the accusation" 按钮（只要组里有一个能问），点进去列出组里当前能问的问题和 Back，每个照旧 1 行动点；早上 Iris 不在线时这个按钮和其他话题一样变灰。引擎规则（`engine-v3.js` 的 `v3TopicLink` / `v3TopicGroups` / `v3ArtistActions`，`game-patch.cjs` 改了 `scriptChoiceButtons`、`chooseScriptChoice`）：对话选项如果第一步是「-> 某个 start: topic 的 block」，就是话题链接——这个话题当前不能问（条件、日期、已问过、正在等回复）时选项不显示（不是变灰），选了以后话题记为已问；start: jump、有 label、选项全是话题链接的 block 就是一个话题组。所以以后在管理器里加别的话题组，照这个格式写就行。I5 的原条件（信任 35 以上、没关上心门、还没有 e9）保持不变：信任低时转发 P1 后只出现 anatomy 和 @ilovePikachu。I5、I6 仍可以通过转发 P3、P4 打开，也都在这个按钮里。另外删掉了 I1 里的 "System: (An excited tangent follows.)"。
- 导览提示框（D52）：提示框（Chloe · Tutorial）原来固定宽 320px、正文 13px，不跟画面缩放，大屏上显得很小。现在跟画面一起缩放：`tutorialCoachScale()` = k×0.96，限制在 0.6–1.12 之间（`engine-v3.js`；D52 是 k×1.4、0.85–1.6；D53 缩小约 15% 成 k×1.2、0.75–1.4；D54 用户要求再小 20%）；宽 440px×比例，标题 31px、正文 21px、按钮 22px 都乘这个比例（CSS 变量 `--cs`，在 `game-patch.cjs` 的面板样式里）。1920×980 时宽 374、正文约 18px；1024×768 时宽 264、正文约 13px（D52 之前固定 320 宽、13px，所以小窗口下现在比最早的还窄一点）。位置：画面整体缩放（`.scene-fit`）后，窄窗口（≤980px）不再用旧的「贴底居中」，和宽窗口一样放在目标旁边；放在旁边仍会盖住目标时改放到目标上面，上面放不下就放下面。
- 时段分隔（D51，D56 改为按时段）：MiChat（Iris、Chloe）和咪画师的对话里，每个时段第一条消息前显示「Day N · Morning / Afternoon / Evening」系统行。消息在 `chatMsg` 里记下送达的那天和时段（`m.day`、`m.slot`），显示时由 `v3DayLines` 插入分隔；某个时段这个对话没有消息就不显示。开场的几条消息（$100 和 Iris 的开场白）是在导览时（第 1 天早上）放进对话的，没有记时段，按第 1 天早上算。剧本里自己写的「Day N」系统行当作那个时段的分隔（显示成带时段的写法），不重复；`chat.day3-accusation` 原来的「Day 3」行已在 `build.cjs` 里去掉（否则要多点一下）。
- 第 4 天早上 Iris 提起 P5（D51）：新 block `chat.iris.day4-p5`（thread iris，start morning，条件 `flag("p5") && !flag("p5_discussed")`）：Iris 发两句话和 P5 卡片，设 `p5_discussed`，然后跳到 `chat.forward.p5` 的分支（信任 35 以上觉得当年说错了（D57 起不再想道歉、不解锁 S1），否则「Serves him right.」压力 -5），MiChat 自动打开。`chat.forward.p5` 加了条件 `!flag("p5_discussed")`；之后再转发 P5 走新 block `chat.forward.p5-again`（免费、可重复，Iris 回 "yeah, I saw it. I already told you what I think."），避免落到通用转发回复 "yep, that's mine."。Iris 的台词为补写。
- 帖子排序（D51）：小粉书里所有帖子（剧本帖子、自己发的帖子、公告、结局帖）一起按出现的先后排，最新的在最上面；同一次出现的按原来的顺序。每次刷新界面（`desk`）都调用 `availableNotes()` 给刚出现的帖子记序号（`S.v3.seen`），所以没打开小粉书也按真实出现时间排。原来自己发的帖子总在最上面，且只在打开小粉书时才记序号，几天的帖子可能被记成同一批。
- 删掉小粉书私信（D50）：- 删掉小粉书私信（D50）：删掉 `chat.dm.pikachu-ask`（问 @ilovePikachu 到底怀疑什么，拿到 e13）和证据 e13（游戏和管理器的引用表都删了）。这是删掉 Goldfish、私下交易和审核申诉后剩下的唯一一段私信，而 e13 不是任何评论或直播弹幕的正确证据（正确证据只用到 e1–e6）。行动说明里「YGen clients and Pinknote DMs」改成「YGen clients」："Clients write to you on YGen. Reading and answering them is free."。角色 ilovePikachu 保留（他还是几篇帖子和评论的作者）。剧本现在 92 个事件、20 个帖子。
- 新手导览讲转发（D49）：- 新手导览讲转发（D49）：v3 的「Share a post」一步改为打开指控帖 P1（和第一步同一篇，id n1），高亮它的分享按钮，文字是 "Share posts with Iris to talk them over. Each share takes one action. Sharing posts about her case is how new topics open up, so try this accusation post first."；「Talk to the artist」一步最后一句改成 "Sharing posts with her opens new topics."；行动说明里「Share a post with Iris」加一句 "Sharing posts about her case opens new topics with her."（都在 `engine-v3.js` 的 `v3TutorialSteps` 和 `V3_GUIDE`）。导览里点分享按钮仍然只是练习，不会真的转发、不花时间。
- 证明帖审核线已删除（D48）：- 证明帖审核线已删除（D48）：原来 Iris 发过证明帖或录屏帖时，第 3 天早上 P4 一出现帖子就被举报审核（显示 Under review），第 3 天每个时段压力 +3，下午她的对话里来一条审核通知，可以私信 Pinknote Support 申诉（1 行动点，只回 "Under review. Please wait."），第 4 天早上恢复。删掉的 block：`system.day3-review`、`system.slot.proof-held`、`chat.iris.day3-review-notice`、`chat.dm.support-appeal`；`system.morning.day4` 只剩 P5；`post_recording`、`post_proof` 去掉 `review_when`；角色 Pinknote Support 也删了。`p4_has_proof` 仍然决定 P4 正文用哪一版。
- 回复按钮（D45，取代 D43 的位置规则）：- 回复按钮（D45，取代 D43 的位置规则）：要回复的来信，回复按钮放在对话底部固定的按钮栏里，排在话题按钮上面；这条对话里的消息全部读完后才出现。同时有好几条没回的来信，或者要回的那条已经不是最新一条消息时，每组按钮上方引用它回复的那句话（"Replying to: ..."，超过 60 个字符截断）。对话内容不满一屏时，聊天区只占按钮栏上方的空间，不再出现多余的滚动。待回复记录里多了 `last`（这条来信最后一行的消息 ID）。送达的来信里写 `@show_post` 会显示成帖子卡片；如果是玩家或 Iris 发过的帖子（`publish: script`），卡片指向已发出的那一份。
- 第三天（D42）：早上只发生鉴方发新帖一件事（`chat.day3-accusation` + `system.morning.day3`），MiChat 自动打开 Iris 的对话。规则：带 `thread` 的 `start: morning` 聊天 block 执行后自动打开那个对话；送达的对话里 `@show_post` 显示成帖子卡片；同一个对话里夜里排队的来信（I8、I13）改到当天晚上送达，晚上被跳过就改到第二天早上。（证明帖审核和下午的审核通知已在 D48 删除。）P3 如果正好该在第三天早上出现，改到第三天晚上（`system.slot.p3-day3`）。所以第三天最挤的情况是：早上新帖；下午 I7（她问要不要直播）；晚上 P3 和 I8，I9 顺延到第 4 天下午。
- 证明帖（D39）、I13（D41）、结局页（D40）见「已确认的决定」。结局 03 文档没给结语，结局页只有标题。
- 小粉书底部的「+」发帖按钮换成 Messages 私信列表（AI 决定，Q15）。D50 起剧本里没有 `dm:` 对话，Messages 不显示，底部只剩 Home 和 Exit；私信功能留在引擎里（`v3HasDms()`），以后剧本加了 `dm:` 对话会自动出现；信息流里新出现的帖子排在上面（D51 起自己发的帖子也一起按出现先后排，见下面「帖子排序」）。

**被替换的旧 block**：`chat.artist-greeting`、`chat.morning.*`、`chat.chloe.2–5.*`、`chat.client.m0`–`m4`、`chat.care.*`、`chat.wager`、`system.respond` 共 28 个，标为 `legacyOnly`：管理器「兼容旧稿」里能看到，不发布进游戏。原文也在 commit `2c33440` 里。旧的故事帖和公开声明帖保留。`chat.day3-accusation` 原先也在其中，2026-12-09 按 D42 恢复使用（去掉了原来的 `@action`，数值改在 `system.morning.day3` 结算）。

**补写、待用户确认的文字**（block 状态为 `review`，`@notes` 写了补了什么，Q15）：I3 的两句同意台词（`chat.iris.i3-persuade`）、I9 的回复和数值（`chat.iris.i9.*`）、I10 的退出选项（`chat.iris.i10-a-push`）、P3 的退出选项（`chat.forward.p3-push`）、证明帖台词和正文（`chat.iris.proof-post`、`post_proof`）、I8 开头的两句（`chat.iris.i8`，D43）、录屏帖和坦白帖的正文（`post_recording`、`post_disclosure_a/b`）、P3 / P5 的标题和发帖人。

**怎么改**：这次的 block 和游戏代码由会话临时目录里的脚本一次生成，临时目录会被清理。以后改剧本直接在管理器里改；改 v3 规则直接改 `index.html` 里 `v3` 开头的函数。

### 剧本管理器与发布

- 浏览器 `localStorage` 键：`picasso.scriptManager.data.v1`（剧本数据）、`picasso.scriptManager.github.v1`（GitHub 设置，含 token）、`picasso.scriptManager.sync.v1`、`picasso.scriptManager.activeCase.v2`、`picasso.scriptManager.backup.v1`、`picasso.scriptManager.backup.v2`、`picasso.scriptManager.beforeBlocks.v3`。来源：文件（`script-manager.html`）。
- 默认发布目标：owner `xinruilu24-art`、repo `cct405-prototype`、branch `main`、path `data/script.json`。
- 提交作者：管理器发布时不指定作者，GitHub 记为 token 所属的账号；谁用自己的 token 发布就算谁的（D29）。xinruilu24-art 是仓库所有者，用自己的 fine-grained token（只授权本仓库，Contents → Read and write）即可编辑和发布。
- 需要的密钥：只有一个 GitHub Personal Access Token，在管理器「GitHub 设置」里填写，只保存在当前浏览器的 `localStorage`，不进入备份或提交文件。优先用只授权本仓库、Contents → Read and write 的 fine-grained token；读取公开仓库的剧本不需要 token。不要把 token 写进任何仓库文件。来源：文件（`README.md`）。

### 视觉规范

- 颜色全部用 `index.html` `:root` 中的变量：`--desk`、`--win`、`--title`、`--ink`、`--line`、`--muted`、`--accent`、`--accent-ink`、`--po`、`--stress`、`--soft`、`--xhs-red`、`--mhs`、`--wx-green`、`--px-*` 像素色、`--tile-*` App 图标底色、`--fog` 等。
- 字体：`--font-ui`（Noto Sans SC 等）、`--font-head`（ZCOOL QingKe HuangYou）。

---

## d. 已确认的决定

| # | 内容 | 原因 | 日期 | 来源 | 状态 |
| --- | --- | --- | --- | --- | --- |
| D1 | git 作者用 `abbyabbyZzz` 和该账号的 GitHub noreply 邮箱；不把作者设成 Codex，提交信息里不加 `Co-Authored-By` 或任何 AI 署名。 | 贡献记录要归到用户本人账号。 | 2026-11-17 | 对话（2026-11-17） | 已确认 |
| D2 | 提交信息用一句中文写清改了什么。 | 便于协作者看懂。 | 2026-11-17 | 对话（2026-11-17） | 已确认 |
| D3 | 提交前运行 `git pull --rebase origin main`，有冲突停下报告；推送到 `main`，不用 `--force`。 | 两人同时向 `main` 提交；仓库在 2026-11-17 改写过一次历史，不能再覆盖远程。 | 2026-11-17 | 对话（2026-11-17） | 已确认 |
| D4 | 开始工作前 `git fetch origin` 和 `git status`；本地与 `origin/main` 历史对不上时停下报告，不自己合并、不强推。 | 同 D3。 | 2026-11-17 | 对话（2026-11-17） | 已确认 |
| D5 | 游戏只在根目录 `index.html` 一个文件里改（HTML、CSS、JS、base64 图片），不拆文件，不引入构建工具或框架。 | 保持单文件原型、可直接打开。 | 2026-11-17 | 对话（2026-11-17） | 对游戏本体 `index.html` 已确认；对 `script-manager.html`、`data/script.json` 的适用范围待确认，见 Q2。 |
| D6 | 粉紫色像素风；新界面沿用 `:root` 颜色变量和已有组件写法，不直接写新颜色值。 | 保持统一风格。 | 2026-11-17 | 对话（2026-11-17） | 已确认（同一条里「画面是中文的」部分见 X3，已失效） |
| D7 | 只改要求的内容，其他玩法、数值、文字保持原样；需求不清楚时先问，不自己发挥。 | 避免改动定稿内容。 | 2026-11-17 | 对话（2026-11-17） | 已确认 |
| D8 | 改完后用浏览器从开始页一路点到结局，确认没有报错、没有点不动的按钮，再提交。 | 原型没有完整的端到端测试。 | 2026-11-17 | 对话（2026-11-17） | 已确认 |
| D9 | 截图取证功能删除，改为点星星收藏；收藏不消耗时段。 | 简化取证。 | 2026-11-17 | 文件（`EVIDENCE_COLLECTION.md`）；截图删除于 commit `1c13f13`，收藏免费于 commit `bf7e3c2` | 已确认（文件记载；是谁确认的未写明） |
| D10 | 正式发布的《第 5 天直播对赌公告与规则》可以收藏为证据；发布前没有可单独收藏的公告。 | 用户指定。 | 2026-11-17 | 文件（`LIVESTREAM_RULES_SOURCE.md`：「用户已指定这条实际发布的帖子可以收藏」） | 已确认 |
| D11 | 对赌只检查余额资格（画师 1 ≥ ¥50，画师 2 ≥ ¥80），不收押金、不按胜负转账；原案 48 小时讨论期、投票门槛等不写进原型。 | 这些机制尚未实现。 | 2026-11-17 | 文件（`LIVESTREAM_RULES_SOURCE.md`） | 已确认；Iris 的 v3 剧本改为发公告时扣 $50 押金、第五天不查余额（D47），仍不按胜负转账 |
| D12 | 朋友角色阿紫改名为 Chloe；游戏改名 Prove It, Picasso!；客户阿青改名为青柠。 | — | 2026-11-17 | commit `91a08bd`、`90c9796`、`65eec1d` | 已确认 |
| D13 | 所有玩家行动按剧本里 `@action` 的位置结算数值和时段；免费操作保持 0 时段。 | 让作者在剧本里控制节奏。 | 2026-11-18 | 文件（`README.md`）、commit `9734bbb` | 已完成待验收 |
| D14 | 证据相关性逐条设置：普通评论相关 +10、无关 −5、无证据 −5；直播相关 +20、无关 −10、无证据 −10；同意支持弹幕 +5、同意质疑 −5；不在游戏里显示具体分值。 | 区分「出示了证据」和「出示了对的证据」。 | 2026-11-18 | 文件（`README.md`）、commit `f0876a4` | 普通评论部分已完成待验收；直播部分已失效，见 X4 |
| D15 | 出示错误证据时，原评论者在玩家回复下追加「这完全是 bs。」，不再额外扣时段或舆论。 | — | 2026-11-18 | 文件（`README.md`）、commit `a392fe3` | 已完成待验收 |
| D16 | 画师 1 的名字改为 Iris。 | — | 2026-11-18 | 文件（`data/script.json`）、commit `1f05e4c` | 已完成待验收 |
| D17 | 最终游戏交付是英文。只改交付给玩家看到的内容（台词、帖子、评论、按钮、提示、结局等）；内部内容（代码、注释、剧本管理器界面、说话者 key、内部文档）可以先保持中文。 | 最终交付对象需要英文版本。 | 2026-11-19 | 用户确认（2026-11-19） | 已确认；翻译本身进行中（只完成画师 1 的部分 Day 1） |
| D18 | 「已定稿剧本」以 `data/script.json` 中 `status: final` 的 block 为准，改动前要先问用户。 | 需要一个明确、可查的标准。 | 2026-11-19 | 用户确认（2026-11-19） | 已确认 |
| D19 | 剧本以用户在剧本管理器（`script-manager.html`）里更新并发布的版本为准，即 `data/script.json`。`index.html` 里内嵌的 `GAME_FALLBACK` 只是备用副本。 | 用户只在管理器里维护剧本。 | 2026-11-19 | 用户确认（2026-11-19） | 已确认 |
| D20 | 画师 2 先不管：不翻译、不改剧本、不定名字。 | 先集中做画师 1。 | 2026-11-19 | 用户确认（2026-11-19） | 已确认 |
| D21 | 用户原话：「剧本管理器上做的修改都直接覆盖到 index 上」。即剧本管理器发布的内容优先于 `index.html` 里已有的剧本内容，游戏显示的以管理器为准。 | 与 D19 一致。 | 2026-11-19 | 用户确认（2026-11-19）；「是否要求管理器同时改写 `index.html` 文件本身」是 AI 未能确定的部分，见 Q13 | 已确认 |
| D22 | 画师 1 不需要「约稿时间线」帖子（`n3`），不恢复。 | 用户决定。 | 2026-11-19 | 用户确认（2026-11-19） | 已确认 |
| D23 | 第三天的新鉴定帖 `n5` 在手机的小粉书信息流里排在最顶部（在玩家自己发的帖子之上）。 | 让玩家第一眼看到新指控。 | 2026-11-19 | 用户确认（2026-11-19） | 已完成待验收：`index.html` 的 `availableNotes()` 已改，线上页面替换该函数实测通过，2026-11-19 已推送到 `main` |
| D24 | 最终交付给玩家的是线上链接 https://xinruilu24-art.github.io/cct405-prototype/ ，不是 `index.html` 文件。内嵌的 `GAME_FALLBACK` 不需要为交付而同步。 | 链接会读取剧本管理器发布的最新剧本。 | 2026-11-19 | 用户确认（2026-11-19） | 已确认 |
| D25 | 画师 1 的剧本以 Google 文档《画师 1（Iris）英文剧本稿 · 第三版》为准写入 `data/script.json`：35 个 block 整段替换、5 个新增（`post:story_d2_timeline`、`post:story_d4_support`、`post:story_d4_doubt`、`post:story_statement_3`、`post:story_statement_4`）、17 个只改个别句子；19 个角色显示名改成英文（旧中文名保留为别名，key 不变）；删除没接入游戏的示例 `dialogue_2`。全部经管理器的解析和编译生成，在管理器里可继续编辑。`GAME_FALLBACK` 同步为同一版本。 | 用户要求「implement 到 GitHub 项目里，并且在剧本管理器里可以随时修改」。 | 2026-11-19 | 用户确认（2026-11-19） | 已完成待验收 |
| D26 | C1 公开声明轮换（`index.html` 的 `scriptPost()` / `statementPosts()`）。 | 文档 0.2，用户已同意。 | 2026-11-19 | 用户确认（2026-11-19，文档评论） | 已完成待验收 |
| D27 | C2 新增条件 `wager`（`index.html` 的 `conditionMet()`、`script-manager.html` 的 `parseEventCondition()`）。 | Day 4 / Day 5 早间问候按是否安排对赌区分。 | 2026-11-19 | 用户确认（2026-11-19，文档评论） | 已完成待验收 |
| D28 | C3 帖子按当天开始时记下的数值判断（`index.html` 的 `statSnapshot()`、`postConditionMet()`，记录存在 `S.postStats`）。 | 分支帖当天不随数值变化而切换。 | 2026-11-19 | 用户确认（2026-11-19，文档评论） | 已完成待验收 |
| D29 | 剧本管理器发布时不再把提交作者固定为 abbyabbyZzz，改由 GitHub 记为 token 所属账号（`script-manager.html` 的 `putFile()`）。 | xinruilu24-art 也要用管理器编辑文案，贡献要归到实际发布的人。 | 2026-11-29 | 用户确认（2026-11-29） | 已完成待验收 |
| D30 | 游戏画面采用手机场景：用户手绘的手持手机图（base64 内嵌在 `index.html`）缩放后固定在窗口左下；游戏画面用一个变换矩阵贴进图中倾斜的屏幕，保留透视感。右侧面板放日期卡、余额、行动按钮、Evidence 下拉和指标面板。不再改手机素材图的角度。 | 用户比较多个版本后，认为有透视的版本效果最好。 | 2026-11-29 | 用户确认（2026-11-29） | 已完成待验收；2026-12-04 起整个手机组件用 CSS 转 5°，素材图文件不改（D36） |
| D31 | 新手导览的 10 步期间，玩家不能滚动：滚轮、触摸滑动、翻页键和方向键都被拦住，手机屏幕不显示滚动条。导览自己仍会把屏幕滚到讲解的位置，导览卡片文字过长时卡片内可滚动。 | 防止高亮框和讲解目标错位。 | 2026-11-29 | 用户确认（2026-11-29） | 已完成待验收 |
| D32 | 开始页只提供 Iris（画师 1）的 Case，画师 2 的按钮隐藏。画师 2 的剧本数据、剧本管理器里的 Case 和代码里的设定都保留，以后可以把按钮加回来。 | 用户选择「只隐藏」，不删除数据。 | 2026-11-29 | 用户确认（2026-11-29） | 已完成待验收 |
| D33 | 第五天直播重做。左边是 Iris 当场作画（草稿、勾线、底色、塑造四张阶段图，用户提供）。右边是弹幕栏，弹幕分支持、辱骂、质疑。支持没有按钮、不结算。辱骂要删除，删掉压力下降。质疑要用相关证据反驳。每条弹幕有固定的反应时间，弹幕出现得比反应时间快，会叠在一起。超时只去掉按钮，弹幕留在栏里往上顶，只有删掉的会消失。未成功回应超过 5 次、舆论到 0 或压力到 100 时直播失败，弹幕盖满屏幕。画完就算成功，不再投票。配色只用原有的颜色变量。 | 用户按 wireframe 重新设计直播玩法，并逐轮试玩调整（反应时间加长、弹幕改为 2 秒一条、去掉弹幕外框和圆角等）。 | 2026-12-03 至 2026-12-04 | 用户确认（2026-12-03、2026-12-04）；具体数值（12 秒、±2/6/4/6 等）由 AI 提出，用户试玩后保留 | 已完成待验收 |
| D34 | 直播的结局先看直播成功还是失败，再按舆论和压力分到不同结局（分法见「核心规格 · 第五天」）。结局页不显示舆论和压力。 | 用户：直播结局按成败判定，数值高低区分不同结局。 | 2026-12-04 | 用户确认（2026-12-04）；具体分法（`liveEnding()`）由 AI 提出 | 已完成待验收 |
| D35 | 没安排直播对赌时，第五天由 Iris 发最后一条公告帖，取代社区投票。按进入第五天时的压力分两条线。高压力：崩溃线，她发帖指责网友，评论围攻后她删帖销号，玩家的消息发不出去，结局 06。低压力：吃播线，她早上告诉玩家要转行做吃播，然后发公告帖，评论越刷越快，舆论大起大落，满 75 条自动进新结局 08「Iris quits drawing and becomes a mukbang streamer」。崩溃线的评论也要刷，但很快收束到销号。 | 用户设计的新路线。 | 2026-12-04 | 用户确认（2026-12-04）；分界压力 50、评论间隔和条数由 AI 提出，用户看过演示后要求加快、把 100 条改为七八十条 | 已完成待验收 |
| D36 | 整个手机组件（手绘素材图和里面的游戏画面）用 CSS 绕左下角顺时针转 5°，素材图文件本身不改。为了让底部栏不出屏，屏幕高度从 640px 改为 620px。 | 用户先要 10°，看过后说转过了，改回 5°。 | 2026-12-04 | 用户确认（2026-12-04） | 已完成待验收 |
| D37 | 删去玩家能看到的社区投票说法：开始页改为「An artist has been accused of using AI. She has five days to respond, and how it ends depends on what you do. You are her mediator.」；导览提示改为「Public Opinion and Artist Stress shape how her story ends. If Artist Stress reaches its limit, she may quit.」；Iris 这个 Case 的对赌规则帖（玩家确认对赌后以「Mediator (You)」发布，`post:post_block_m13h9n`，status final）里三句改为不提投票，`data/script.json` 里 6 处副本一起改。画师 2 的规则帖没改（D20）。 | 社区投票已不存在。 | 2026-12-04 | 用户确认（2026-12-04） | 已完成待验收 |
| D38 | Iris 的剧本按 Google 文档「Full Script v3 (EN)」实现，写进剧本管理器（`data/script.json` 的 block），管理器新增对应语法，游戏支持这些语法（「核心规格 · v3 剧本」）。 | 用户要求在管理器里能随时修改。 | 2026-12-09 | 用户确认（2026-12-09） | 已完成待验收（2026-12-15 已推送） |
| D39 | 证明帖（玩家转发 P2 后，Iris 带着已收集的证据发帖）：每次舆论 +5、压力 +5。 | 文档没给数值，用户选了这一组。 | 2026-12-09 | 用户确认（2026-12-09） | 已完成待验收（2026-12-15 已推送） |
| D40 | 结局页只显示标题和一句结语，不做 Proof Receipt。结语写在 `system.ending.*`。 | 用户选择。 | 2026-12-09 | 用户确认（2026-12-09） | 已完成待验收（2026-12-15 已推送） |
| D44 | 按用户 2026-12-09 更新的 Google 文档同步剧本：I0 删去开头三句（Lime 被拒稿那段）；I3、I4、I5 改措辞；I6 温和路线删去烤肉自助的问答，改为 "Sounds good! But what if we lose?"，删去 "Unbelievable."，冷淡路线删去 "He's learning to draw."；practise 统一为 practice（P5 帖子里引用的那句评论一起改）；I7 冷淡选项改为 "Just do it."，「交给她决定」信任 50 以上也直播；I8 第三句去掉 "I've switched tablets twice."，冷淡回复改为 "Well, it does sound like an excuse. Let's leave it then."；I12 不直播的冷淡回复去掉 "Fine, keep reading."。 | 用户更新了文档。 | 2026-12-09 | 用户文档（2026-12-09）；AI 顺手修的写法：文档的 "does sounds" 写成 "does sound"，弯引号改直引号，"…" 改 "..."，I4 冷淡选项句首 "can" 保持大写 | 已完成待验收（2026-12-15 已推送） |
| D68 | 新首页：左边是用户画的桌子和一列直播式评论（在桌子上方往上冒，最上面一条往上飘走），右边是 logo 和四条「待发送消息」按钮（Start / Continue / About Game / Exit）；点 Start 后手机从画面底部转出来再进游戏。About Game 卡片有约 100 词的游戏简介和 Credits（Story & Narrative Design：Penny；Art Direction & Co-Development：Abigail）。按 16:9 设计，宽屏、偏方的屏幕和竖窄窗口都重新排版。 | 用户：「帮我按照 p3 的方式（只有排版方式）生成一个游戏首页图……」及之后几轮调整；「上传到github吧」。 | 2026-12-17 | 用户指定（2026-12-17）；评论文案、About 简介（依据 Drive 上的 proposal 和作品集文案）、Continue 显示「No saved case yet」、Exit 显示「可以关掉标签页」的卡片由 AI 决定（Q15） | 已完成待验收 |
| D67 | 直播弹幕流里每条弹幕都只有 Delete，去掉 Agree；支持弹幕删了扣舆论。 | 用户：「把每个弹幕都加上delete键，然后agree键都去掉」。 | 2026-12-11 | 用户指定（2026-12-11）；删支持弹幕的后果（舆论 −3、不计未成功回应）、SC 按钮不变由 AI 决定 | 已完成待验收（2026-12-15 已推送） |
| D66 | 重画同一页时保留滚动位置（评论区不再跳回顶部）；聊天页内容后来变高时继续贴底，玩家往上翻时不拉回。 | 用户：「聊天记录还在弹」；「先修聊天跳动，然后评论也有这个问题也要修」。 | 2026-12-11 | 用户指定（2026-12-11）；保留位置的范围（同一 App、页面、对象）、玩家往上翻后不拉回由 AI 决定 | 已完成待验收（2026-12-15 已推送） |
| D65 | 直播里的质疑弹幕变成一次一条、钉在顶部、没有时限、答不上来不扣分的 SC；辱骂弹幕去掉 Evidence 按钮；选证据时不再放慢。 | 用户：「需要证据的弹幕变为sc，会stick在弹幕窗顶部，没有时间限制，玩家需要找到对应的evidence。纯骂人的弹幕还是在底下一直pop up，速度不变，玩家在回应sc的时候也会一直出现」；「sc一次只出现一个，然后如果玩家没办法get through的话也不用惩罚。打完一个可能过个几秒就再出现一个。然后颜色不要黄色，用粉色或者红粉（？）然后单纯辱骂的弹幕就不要evidence那个按钮了」。 | 2026-12-11 | 用户指定（2026-12-11）；SC 金额、3 秒间隔、证据不对也直接结束这条 SC（一次机会）、Skip 按钮、画完后等 SC 处理完由 AI 决定 | 已完成待验收（2026-12-15 已推送） |
| D64 | 屏幕底部的细横杠换成带像素小房子的圆形 Home 键。 | 用户：「你能试着在现在的屏幕底下画一个home键吗，现在看不出来要切屏」。 | 2026-12-10 | 用户指定（2026-12-10）；样式（圆形按键、像素房子、靠上放）由 AI 决定 | 已完成待验收（2026-12-15 已推送） |
| D63 | 青柠的订单记录（e6）改成青柠和 Iris 的聊天记录格式。 | 用户转来的截图批注：「这个人称是不是怪怪的 直接wx聊天记录那种吧？青柠：xxxxx iris：xxxx 青柠：xxxx」。 | 2026-12-10 | 用户指定格式（2026-12-10）；五句台词由 AI 补写，待用户核对 | 已完成待验收（2026-12-15 已推送） |
| D62 | 对话页每次刷新后都停在最新一条消息。 | 用户：「现在回复了消息之后聊天框会默认弹到最开始转账的地方，你给我修改成要一直stick to最新的消息（就是底端一定是最新的消息）」。 | 2026-12-10 | 用户指定（2026-12-10） | 已完成待验收（2026-12-15 已推送） |
| D61 | v3 导览加第 9 步 "Use your evidence"，说明证据用于回复评论和直播。 | 用户：「新手教程里加一个对证据怎么用的说明，说可以用于回评论还有如果有直播的话可以用」。 | 2026-12-10 | 用户指定（2026-12-10）；做成单独一步、放在最后、措辞由 AI 决定 | 已完成待验收（2026-12-15 已推送） |
| D60 | v3 对赌公告发出时自动进证据清单。 | 用户：「对赌确定之后对赌公告自动收集到证据库里」。 | 2026-12-10 | 用户指定（2026-12-10） | 已完成待验收（2026-12-15 已推送） |
| D59 | Iris 开局压力从 45 改成 30。 | 用户：「初始压力还是改到30吧」。 | 2026-12-10 | 用户指定（2026-12-10） | 已完成待验收（2026-12-15 已推送） |
| D58 | 直播里每条质疑弹幕能用 3–4 种证据反驳；v3 的 e8、e9、e10 能在直播证据栏显示；第 10 条证据按 0 选。 | 用户：「然后最后直播的时候弹幕能对应的evidence应该不止一个，因为玩家不一定会gather到所有evidence」。 | 2026-12-10 | 用户指定（2026-12-10）；每条质疑具体算哪几种证据、e6/e9/e10 不算、0 键选第 10 条由 AI 决定（Q16） | 已完成待验收（2026-12-15 已推送） |
| D57 | 删掉道歉线：道歉话题 S1、解锁它的两处提示、只在道歉后才有用的条件。 | 用户：「道歉的这个部分也有点跟主题无关，删掉」。 | 2026-12-10 | 用户指定（2026-12-10）；保留 I6 温和结尾和第 4 天高信任分支里 Iris 的反省台词由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D56 | 对话里的分隔从每天一条改为每个时段一条：「Day N · Morning / Afternoon / Evening」。 | 用户：「我觉得每个时段都要加一个聊天的分隔」。 | 2026-12-10 | 用户指定（2026-12-10）；分隔文字的写法（和过时段的动画一致）、没消息的时段不显示由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D55 | ① 删掉 I1 的 "(An excited tangent follows.)"；② 转发 P1 后直接三选一问 I4 / I5 / I6（包含在转发的 1 行动点里）；③ 剩下的问题收进一个 "Ask more about the accusation" 按钮，点进去只列还没问过、当前能问的。 | 用户：「(An excited tangent follows.)删掉」「图片里这些直接接在转发剧情之后吧，这样连贯一点。然后触发了一段之后就可以跳到下一个节点，之后加一个选项是类似chat，然后点进去可以选择那些没被选择的event问」。 | 2026-12-10 | 用户指定（2026-12-10）；按钮文字、不能问的选项隐藏而不是变灰、话题组的通用写法由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D54 | 导览提示框再缩小 20%（k×1.2 → k×0.96，范围 0.6–1.12）。 | 用户：「再小20%」（对 D53）。 | 2026-12-10 | 用户指定（2026-12-10） | 已完成待验收（2026-12-15 已推送） |
| D53 | 导览提示框整体缩小约 15%（缩放比例 k×1.4 → k×1.2，范围 0.75–1.4）。 | 用户：「有点太大了，稍微小一点点」（对 D52）。 | 2026-12-10 | 用户指定（2026-12-10）；缩小幅度由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D52 | 新手导览提示框放大并跟画面一起缩放；窄窗口时提示框不再盖住要点的地方。 | 用户：「新手教程的飘窗太小了」。 | 2026-12-10 | 用户指定（2026-12-10）；缩放比例、字号和窄窗口的摆放由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D51 | ① 对话里每天第一条消息前显示「Day N」；② 第 4 天早上 P5 被挖出来时 Iris 主动发消息和帖子卡片，直接接上转发 P5 的分支，之后再转发只回一句、不花时间；③ 小粉书帖子（包括自己发的）按出现先后排序，最新在上。 | 用户试玩反馈：「信息里每天都要有那个系统时间分隔开」「day4那个帖子被dig out的时候也让iris提醒吧，然后可以直接接上剧情」「帖子要按照被玩家触发的时间去排序」。 | 2026-12-10 | 用户指定（2026-12-10）；某天没有消息就不显示那天的分隔、Iris 的两句台词、再转发 P5 的免费回复由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D50 | 删掉小粉书私信：删掉最后一段私信（问 @ilovePikachu 到底怀疑什么）和它给的证据 e13，小粉书底部不再显示 Messages。 | 用户问「小红书私信功能现在还有用吗」，听完说明（只剩一段、e13 没有用处）后选了「Remove DMs」。 | 2026-12-09 | 用户指定（2026-12-09）；保留引擎里的私信功能、按剧本有没有私信决定显示 Messages 由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D49 | 新手导览说明转发帖子会打开新话题：「Share a post」一步改为指向指控帖 P1 的分享按钮，并在「Talk to the artist」和行动说明里各加一句。 | 用户：「感觉可以在新手教程里说一下可以靠转发来触发剧情？」转发 P1 是解锁 I4–I6 的关键，原来游戏里没有任何提示。 | 2026-12-09 | 用户指定（2026-12-09）；具体文字和改指向 P1 由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D48 | 删掉证明帖被举报审核那条线：帖子不再显示 Under review，第 3 天不再每个时段压力 +3，没有下午的审核通知、Pinknote Support 申诉和第 4 天早上的「帖子恢复」。 | 用户问「审核通知是啥」，听完解释后选了「Cut it too」。 | 2026-12-09 | 用户指定（2026-12-09） | 已完成待验收（2026-12-15 已推送） |
| D47 | ① 花行动点的对话读完最后一句后，点一下手机才过时间；② 对赌在发公告时就付 $50 押金，第五天安排了对赌就直接直播，不再检查余额；③ 右侧面板不贴底、右边对齐，证据清单放在屏幕中间，整页不再被推着滚动；④ 删掉 Goldfish 整条线；⑤ 删掉 @ilovePikachu 的私下交易。 | 用户试玩反馈（2026-12-09）：「每次行动后先把行动后的对话剧情展示给玩家看再跳转时间轴」「直播要不改成一发布公告就扣钱」「把 goldfish 整个 part 删掉」「私下交易也可以砍掉」。 | 2026-12-09 | 用户指定（2026-12-09）；点手机继续的做法、押金进钱包账单、P1 选项删半句、面板具体尺寸由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D46 | ① 所有剧情必须出现的对话（来信）回复不占行动点，I13 也改为免费（取代 D41 的「花 1 行动点」）；② 咪画师（和小粉书私信）点进对话就显示已发来的消息；③ 有要回的来信时按钮栏只放回复选项（Day 3 的 I7 下面不再有对赌话题和过程视频，Day 4 早上不再有「Iris is offline」和话题）；④ 右侧面板加大、往手机靠；⑤ 证据清单向左展开。 | 用户试玩反馈（2026-12-09）。 | 2026-12-09 | 用户指定（2026-12-09）；送达节奏改按送达算、心情惩罚对回复也生效、私信一起改、证据清单往上长由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D45 | 回复按钮固定在对话底部的按钮栏里（排在话题按钮上面），读完来信才出现；要回的那条不是最新消息或有好几条没回时，按钮上方引用原话。对话内容不满一屏时，聊天区只占按钮栏上方的空间。 | 用户：「选项要固定在屏幕最下方」。D43 把按钮放进消息流里，用户不认可。 | 2026-12-09 | 用户指定（2026-12-09）；引用原话的做法由 AI 决定（Q15） | 已完成待验收（2026-12-15 已推送） |
| D43 | 回复按钮只在读完来信后出现，并且紧跟在它回复的那条来信下面（位置已被 D45 取代，改回底部按钮栏）；「旧文件」来信（I8）开头先说明是在回应 @ilovePikachu 在录屏帖下的评论，并附录屏帖卡片。 | 用户试玩时回复按钮直接冒出来，看不出 Iris 这条消息是针对 @ilovePikachu 的评论发的。 | 2026-12-09 | 用户确认（2026-12-09）；I8 补写的两句台词由 AI 写（Q15） | 已完成待验收（2026-12-15 已推送） |
| D42 | 第三天早上沿用旧版事件：鉴方又发了一个新帖。MiChat 自动打开 Iris 的对话，她发消息（`chat.day3-accusation` 的原文）和新帖卡片，舆论 -20、压力 +10，新帖排在信息流最上面。新剧本里第三天的其他内容（I7 问要不要直播、I9 问还能给什么、证明帖被举报审核）保留，但不在早上和新帖一起出现。 | 用户试玩后觉得第三天节奏乱，旧版只发新帖比较好；在「只换开场」和「整天换回旧版」中选了只换开场。 | 2026-12-09 | 用户确认（2026-12-09） | 已完成待验收（2026-12-15 已推送）；分到下午、晚上的具体安排由 AI 决定（Q15） |
| D41 | I13（Iris 压力 ≥ 90 时的夜里来信）：夜里送达，第二天任意时段花 1 行动点回复（D46 起回复免费）；当天结束前没回，压力 +10；第 4 天夜里送达时（第五天没有行动点）立即压力 +10。 | 文档没写怎么回，用户选了这一种。 | 2026-12-09 | 用户确认（2026-12-09） | 已完成待验收（2026-12-15 已推送） |

已失效的决定：

| # | 内容 | 日期 | 来源 | 状态 |
| --- | --- | --- | --- | --- |
| X1 | 用截图功能收集证据（「allowlisted screenshot evidence capture」）。 | 2026-11-17 | commit `8f65879` | 已失效，被 D9 取代 |
| X2 | 开局在「Azi（阿紫）」聊天中打开新游戏。 | 2026-11-17 | commit `2f43881` | 已失效，被 D12（改名 Chloe）取代 |
| X3 | 「画面是中文的」（原属 D6）。 | 2026-11-17 | 对话（2026-11-17） | 已失效，被 D17（交付给玩家的内容为英文）取代 |
| X4 | 第 5 天直播依次回应三条弹幕（同意 / 附证据 / 无证据），之后社区投票，按投票时的舆论和压力进 7 个结局之一；直播里相关证据 +20、无关 −10、无证据 −10、同意支持 +5、同意质疑 −5（原属 D14 的直播部分）。 | 2026-11-18 | 文件（`README.md`）、commit `f0876a4` | 已失效，被 D33–D35 取代（2026-12-04） |

---

## e. 功能和验收状态表

用户还没有对任何功能做过正式验收，所以没有「已验收」项。

「线上实测」指 2026-11-19 在 https://xinruilu24-art.github.io/cct405-prototype/ 用画师 1 实际跑过该流程，结果符合 `README.md`，控制台无报错。测试失败的原因见「项目快照 · 已知的阻塞与问题」。

| 功能 | 状态 | 相关文件 | 备注 |
| --- | --- | --- | --- |
| 开始页与选择 Case | 已完成待验收 | `index.html` | 2026-11-18 线上打开正常，无控制台报错；2026-11-29 起只显示 Iris 的 Case（D32） |
| 新首页与掏手机转场（D68） | 已完成待验收 | `index.html`（源文件在 `../title-build/`） | 2026-12-17 本地检查 16:9、16:10、3:2、4:3、5:4、21:9 和竖窄窗口：评论不盖桌子、不碰标题和按钮；Start → 手机转出 → 第 1 天正常；About Game 打开、关闭正常；从结局回首页（`start()`）再开始正常；控制台无报错 |
| 手机场景界面（D30） | 已完成待验收 | `index.html` | 2026-11-29 本地 http 服务器检查：2000×957、1366×768、1024×768 下手机和右侧面板不重叠，没有页面滚动条；从开始页玩到结局 05，控制台无报错。2026-12-04 整体右转 5°（D36），在 1600×910 下检查底部栏可见、导览高亮框对得上 |
| 五天三时段流程与转场 | 已完成待验收 | `index.html` | 线上实测 |
| 开场 Chloe 聊天与新手导览 | 已完成待验收 | `index.html`、`tests/tutorial.test.cjs` | 10 步，两个 Case 的资源、前后导航和评论目标测试通过；导览期间禁止滚动（D31） |
| 小粉书帖子、评论回复、点赞 | 已完成待验收 | `index.html`、`data/script.json` | 画师 1 不再有约稿时间线帖 `n3`（D22） |
| 证据收藏与证据清单 | 已完成待验收 | `index.html`、`EVIDENCE_COLLECTION.md` | |
| 咪画师客户消息与取证（e2、e5、e6） | 已完成待验收 | `index.html`、`data/script.json` | 线上实测 |
| 画师聊天：陪伴、转发、外卖 | 已完成待验收 | `index.html`、`data/script.json` | 线上实测 |
| 过程视频（2 时段） | 已完成待验收 | `index.html`、`data/script.json` | 线上实测（确认和拒绝） |
| 直播对赌与公告 | 已完成待验收 | `index.html`、`LIVESTREAM_RULES_SOURCE.md` | 线上实测（两个 Case 的压力变化） |
| 第三天新鉴定帖事件（n5） | 已完成待验收 | `index.html` | 线上实测；`n5` 置顶已改（D23），已推送 |
| 第 5 天直播：限时处理弹幕（D33、D34） | 已完成待验收 | `index.html` | 2026-12-03 至 2026-12-04 本地 http 服务器用 `?live` 入口试玩，用户逐轮试玩后调整；旧的三轮弹幕与投票已失效（X4） |
| 第 5 天公告帖：崩溃线 / 吃播线（D35） | 已完成待验收 | `index.html` | 2026-12-04 本地 http 服务器实测：两条线都能从正常游玩进入（点「Next time slot」或用聊天行动用掉最后一个时段），也能用 `?finale=` 入口进入；崩溃线约 16.9 秒删帖，吃播线打开帖子后约 18.7 秒进结局 08；期间手机行动按钮不可用；控制台无报错 |
| 8 个结局 | 已完成待验收 | `index.html`、`data/script.json` | 2026-11-19 线上实测到结局 03（经投票，现已玩不到，Q14）；2026-12-03 至 2026-12-04 本地实测到直播的 01、04、05、07 和公告帖的 06、08；02 和直播失败的 06 没有单独测 |
| 玩家可见文案删去社区投票（D37） | 已完成待验收 | `index.html`、`data/script.json` | 推送后线上页面确认开始页新文案已生效 |
| 证据相关性判定与楼中楼回复 | 已完成待验收 | `index.html`、`script-manager.html`、`data/script.json` | 2026-11-18 晚上新增 |
| 剧本管理器：编辑、编译、角色管理、GitHub 发布 | 已完成待验收 | `script-manager.html` | 没有自动化测试 |
| 游戏读取 `data/script.json` | 已完成待验收 | `index.html`、`data/script.json` | 线上 JSON 的 `updatedAt` 与 `main` 一致（命令结果） |
| 玩家可见内容英文化（D17） | 已完成待验收 | `index.html` | 两个 Case 的玩家界面使用英文，作者管理器保留原文 |
| 公开声明轮换、对赌条件、帖子按当天开始数值判断（D26–D28） | 已完成待验收 | `index.html`、`script-manager.html` | 2026-11-19 本地 http 服务器实测：4 篇声明按顺序发布后重复第 4 篇；Day 4 / Day 5 问候按对赌区分；分支帖按前一天结束时舆论出现，当天舆论变化不切换 |
| 画师 2 | 待确认 | `data/script.json` | 暂缓（D20）；开始页已隐藏，数据保留（D32） |
| v3 剧本（D38–D42） | 已完成待验收 | `index.html`、`script-manager.html`、`data/script.json` | 2026-12-09 本地。在 node 里载入游戏脚本跑通：暖线、冷线、Day 4、I13 和结局 06 等路线。本地 http 服务器里点过：I0 回复、话题、咪画师回复取证、转发 P1 后的对话、小粉书私信、早上 Iris 离线、结局结语；管理器载入 130 个 block，0 个错误。控制台无报错。没有从开始页一路手点到结局；内嵌版没有 v3。未提交、未推送 |
| 自动化测试全部通过 | 进行中 | `tests/` | 2026-11-29 为 10 / 29 通过（commit `973237d` 时已是 10 / 29），失败的主要是测试过时；2026-12-04 改动后仍是 10 / 29，失败的是同样 19 个 |

---

## f. 踩过的坑

| 现象 | 原因 | 解决方法 | 以后怎么避免 |
| --- | --- | --- | --- |
| Windows 上 `git clone` 报 `Filename too long`，克隆失败。 | 工作目录路径很深，加上 `.git/objects/pack/` 下的长文件名超过 Windows 路径限制。 | `git -c core.longpaths=true clone https://github.com/xinruilu24-art/cct405-prototype.git`，克隆后 `git config core.longpaths true`。 | 在较短的路径下克隆，或始终带 `core.longpaths`。（命令结果，2026-11-18） |
| GitHub 仓库页「Contributors」仍显示 Codex，但所有 commit 的作者、提交者和提交信息里都没有 Codex。 | 2026-11-17 改写历史后，GitHub 的贡献者统计是旧缓存（贡献者接口仍显示旧历史的提交数）。 | 无需改仓库；等 GitHub 重新计算，或联系 GitHub Support 刷新。 | 一开始就按 D1 设置作者，不让 AI 署名进入提交。（命令结果，2026-11-17） |
| 测试大量失败，且每个测试都报 `location is not defined`。 | `location` 报错只是测试环境缺少浏览器自带的网页地址对象，不影响结果；失败本身是因为剧本数据化后，测试里写死的文案、调用方式和数值规则过时了。 | 尚未修改，见「下一个任务」第 3 项。 | 改剧本或流程时同时跑测试；改文案时检查测试里是否写死了该文案；判断游戏是否真坏时，以线上实测为准。（命令结果，2026-11-18、2026-11-19） |
| 用剧本管理器「同步备份」后，帖子悄悄少了一条。 | commit `245b2a1` 同步后，画师 1 的约稿时间线帖 `n3` 不见了。 | 用户确认不需要这条帖子（D22），这次不算问题。 | 发布前对比发布列表里的帖子数量；发布后在线上看一眼小粉书。（命令结果，2026-11-19） |
| 剧本管理器里只看到旧稿、帖子为 0 或内容不完整。 | 浏览器里旧的本机剧本遮住了线上内容。 | commit `fd51d7e` 修复；手动处理：刷新管理器，点「载入已发布剧本」，再选「导出本机备份并载入」。 | 换设备或久未打开时，先载入已发布剧本。（文件（`README.md`）） |
| 本地双击 `index.html` 看不到最新剧本。 | `file:` 方式使用内嵌的 `GAME_FALLBACK`，管理器发布时只更新 `data/script.json`。 | 用网页版或本地 http 服务器打开。 | 验证剧本改动时用网页版。（文件（`README.md`）、AI 推断） |
| 移动 `@action` 时复制了一份，行动执行两次。 | 每条 `@action` 都会结算。 | 移动原有指令，不复制。 | 改完在预览里检查同一 block 内 `@action` 数量。（文件（`README.md`）） |
| 日期看错一天。 | `data/script.json` 的 `updatedAt` 是 UTC（例如 `2026-11-19T04:33:45Z`），对应本地 2026-11-18 晚上（commit 时间 23:38）。 | 以 commit 本地时间为准。 | 写历史时用 `git log --date=short`。（命令结果） |
| 在剧本管理器里改了角色显示名称后，游戏里该角色的头像变成字母头像；新帖子的头像显示 `undefined`。 | `index.html` 的 `avatarOf()` 按中文名称查 `PEOPLE` 头像表；新帖子没有 `av` 编号。 | 2026-11-19 改为同时按角色的 key 和别名查头像，没有编号时按名字生成。 | 改角色名后在游戏里看一眼头像。（命令结果，2026-11-19） |
| 剧本由 AI 直接写进 `data/script.json` 后，用户浏览器里的管理器仍保存着旧的本机草稿；如果直接在旧草稿上编辑并发布，会把新剧本覆盖掉。 | 管理器把剧本存在各自浏览器的 `localStorage`，不会自动换成仓库里的新版本。 | 打开管理器后先点「载入已发布剧本」（有未发布的本机修改时先导出备份）。 | 每次有人在管理器之外改了 `data/script.json`，都提醒用户先载入已发布剧本。（文件（`script-manager.html`）、AI 推断） |
| 本机全局 git 邮箱不是 GitHub noreply 地址。 | 全局配置与项目要求不同。 | 在仓库内设置 `git config user.email` 为 noreply 地址。 | 提交前运行 `git config user.email` 核对。（命令结果，2026-11-18） |
| 吃播线打开帖子后，新评论在屏幕外，看不到在刷。 | 帖子正文和封面占满了手机屏幕，评论区在下面。 | 封面缩短；新评论插在最上面；第一条评论出现时自动往下滚一次；评论区加最小高度 420px，否则滚不到。 | 做会不断冒出新内容的界面时，先确认新内容出现在可视范围内。（命令结果，2026-12-04） |
| 崩溃线一开始，Iris 的帖子被滚到底，正文看不到。 | `finale()` 无论哪条线都把聊天滚到最底。 | 只有吃播线才滚到聊天底部。 | 两条线共用的函数改动后，两条线都试一遍。（命令结果，2026-12-04） |
| 吃播线的中途提示从来不出现。 | 判断写成 `F.total === 75 / 2`，75 / 2 = 37.5，条数永远不等于它。 | 改成 `Math.round(75 / 2)`。 | 条数和整数比较，不要和可能是小数的算式比较。（命令结果，2026-12-04） |
| 吃播线的舆论随机涨跌，很快就长时间贴在 90 多；改成固定来回后，用户又觉得「太规律了」。 | 纯随机游走没有往回拉的力；固定来回没有随机感。 | 方向随机但向 50 偏，幅度小的多、大的少，并限制在 4–96。 | 调随机数值时多跑几轮看分布，不只看一轮。（命令结果、用户反馈，2026-12-04） |
| 手机整体旋转后，屏幕右下角被推出窗口，底部栏看不到。 | 绕左下角顺时针转，右下角会往下移。 | `.scene .phone` 高度改小（5° 时 620px，10° 时要 580px）。 | 改旋转角度时，在 1600×910 等窗口下检查底部栏。（命令结果，2026-12-04） |
| 把画师 2 的对赌规则（「After the stream, the community votes」）当成 Iris 的规则引用给用户。 | 两位画师各有一条对赌规则帖，`index.html` 里还有一份画师 2 规则的英文翻译。 | 已向用户更正；只改 Iris 的规则帖 `post:post_block_m13h9n`。 | 引用剧本文字前，先确认 block ID 和所属 Case。（对话，2026-12-04） |
| 在浏览器里用 javascript_tool 跑 95 秒的等待循环，工具超时。 | 单次执行有时间上限。 | 在页面里装一个定时采样器记录数据，分几次读取结果。 | 长时间的计时测试不要一次等完。（命令结果，2026-12-04） |
| 本机没有 `gh` 命令。 | 没有安装 GitHub CLI。 | 推送后用 `curl` 和浏览器检查线上页面。 | 检查线上部署时不依赖 `gh`。（命令结果，2026-12-04） |
| 在 Git Bash 里用 `grep -c $'\r'` 判断 `index.html` 的换行符，结果不可靠。 | 工作区文件是 LF，`core.autocrlf=true`，提交里也是 LF。 | 用 node 读文件检查有没有 `\r\n`。 | 不要用这个结果决定是否转换换行符；改完后看 `git diff --stat` 有没有整文件改动。（命令结果，2026-12-04） |
| 同一个对话里两条要回复的来信同时送达（I7 和 I9），玩家只能回其中一条。 | 来信按条件同时满足就送达。 | 每个时段每个对话最多送达一条要回复的来信，其余等下一个时段；来信能回的最后一天不推迟。 | 只限制「同一对话同一个时段」，不要限制成「每个对话只能有一条没回」，否则第 4 天晚上的 I12 会被挡住。（命令结果，2026-12-09） |
| 按 LF 写的替换脚本在 `script-manager.html` 里匹配不上。 | 该文件是 CRLF，`index.html` 是 LF。 | 读入时统一成 LF，写回时按原文件的换行符。 | 改文件前先用 node 检查换行符。（命令结果，2026-12-09） |
| 测试载入的是 `index.html` 里内嵌的旧剧本，新玩法直接改会让更多测试失败。 | 测试不读 `data/script.json`。 | 新规则只在 `v3()` 为真时生效。 | 改核心流程时先看测试走的是哪份剧本。（命令结果，2026-12-09） |

---

## g. 待确认问题

| # | 问题 | 背景 | 可选方案 | 需要谁来决定 |
| --- | --- | --- | --- | --- |
已解决（保留记录）：Q1 → D17；Q3 → 失败的主要是测试过时（见项目快照）；Q4 → 游戏需要 `location`，不用改，测试里补上即可（随「下一个任务」第 3 项处理）；Q6 → D18；Q7 → D19；Q9 → D20；Q5 → 等用户改完剧本再定（见「下一个任务」）；Q10 → D22；Q11 → D23；Q12 → D24。

| # | 问题 | 背景 | 可选方案 | 需要谁来决定 |
| --- | --- | --- | --- | --- |
| Q2 | 「只在 `index.html` 一个文件里改、不拆成多个文件、不引入构建工具或框架」这条规则，现在还适用吗？范围是什么？ | 2026-11-17 定下这条规则时，仓库只有 `index.html`。之后仓库新增了 `script-manager.html`（剧本管理器）和 `data/script.json`（剧本数据），游戏改为在线读取 `data/script.json`。 | A. 规则只管游戏本体：游戏代码仍只写在 `index.html` 里，管理器和剧本数据是允许的例外；B. 规则作废；C. 其他。 | 用户 |
| Q8 | 测试需要的最低 Node 版本，以及 GitHub Pages 的实际设置（分支、目录）。 | 本机用 Node v24.16.0；Pages 设置需要仓库权限才能查看。 | 由有权限的人查看后写入本文。 | xinruilu24-art（仓库所有者） |
| Q13 | 「剧本管理器上的修改直接覆盖到 index 上」是否要求管理器在发布时，同时把 `index.html` 里内嵌的备用剧本也改写成最新？ | 现在管理器只提交 `data/script.json`；线上链接已经显示管理器发布的内容，内嵌副本只在双击本地文件时使用。交付是链接（D24），所以不改也不影响玩家。 | A. 不需要，链接已满足；B. 需要，让管理器发布时同时更新 `index.html`。 | 用户 |
| Q14 | 社区投票的代码（`index.html` 的 `vote()`）、剧本里的 `system.vote` block 和结局 03（舆论正好 50）还要不要？ | 2026-12-04 起第五天要么直播、要么发公告帖，正常游玩走不到 `vote()`，结局 03 玩不到。代码和剧本都还在。 | A. 保留不动，以后可能用；B. 删掉投票代码和 block，结局 03 也删或改作别的结局；C. 其他。 | 用户 |
| Q15 | v3 剧本里补写的台词和 AI 自定的规则要不要保留、怎么改？ | 文档没写到的地方由 AI 补上，block 状态标为 `review`，清单见「核心规格 · v3 剧本」。AI 自定的规则：每个对话每个时段最多送达一条要回复的来信；「高信任」按 65 以上、「低信任」按低于 35；小粉书「+」发帖按钮换成 Messages；28 个旧 block 不再进入游戏；结局 03 没有结语；第三天（D42）P3 改到晚上、夜里排队的来信改到晚上、审核通知改到下午，侧栏提示改写自旧版（「@ilovePikachu posted a new analysis. Doubts are growing and Iris is more anxious. She's asked you to take a look.」）。 | 在管理器里改台词后把状态改为 `final`；规则逐条告诉 AI 保留或改。 | 用户 |
| Q16 | 要不要把内嵌的 `GAME_FALLBACK` 也换成 v3 剧本？ | 现在双击 `index.html` 是旧玩法（与 Q13 相关）。交付的是链接（D24），不改不影响玩家。 | A. 不需要；B. 推送前同步一份。 | 用户 |

---

## h. 下一步边界

- 近期要做：
  - 用户在线上验收第五天的改动（D33–D37）。
  - 用户验收第三天新帖置顶（D23）和三份文档。
  - 等用户在剧本管理器里改完剧本，再从「下一个任务」的候选中选（用户确认（2026-11-19））。
  - 回答 Q2、Q13、Q14，并把结论写进「已确认的决定」。
- 明确不做：
  - 不拆分 `index.html`，不引入框架、构建工具或包管理器（D5，范围见 Q2）。
  - 不实现原案的押金、按胜负转账、48 小时讨论期、投票资格和票数门槛（D11）。
  - 不恢复截图取证（D9）。
  - 不改手机素材图文件本身的角度；整体倾斜用 CSS 调（D30、D36）。
  - 不给新界面加新颜色，只用原有的颜色变量（D6；2026-12-04 用户再次强调）。
  - 不 force push，不改写远程历史（D3）。
  - 不翻译内部内容：代码、注释、剧本管理器界面、内部文档（D17）。
- 暂缓：
  - 画师 2 的全部工作（D20）。
  - 自建 block 自动生成游戏入口（`README.md`：目前需要另外接入游戏流程）。
  - 剧本管理器的自动化测试（目前没有）。

---

## i. 制作历史（按日期倒序）

- 2026-12-17：新首页（D68），提交并推送到 main。验证：重新生成的 `index.html` 与本地原型 `../title-preview/index.html` 逐字节相同；测试结果和改前逐条相同（10 / 29）；本地 http 服务器里首页 → About Game → Back → Start → 手机转出、第 1 天正常，回首页再开始正常，控制台无报错。没有从头玩到结局（游戏流程只改了 `start()`）。文件：`index.html`、`PROJECT_MEMORY.md`。
- 2026-12-10：中文版同步 D64（用户：「同步并上传」）。中文版从本仓库重新生成，没有新句子要翻译（按键的读屏标签原来就译成「返回主屏幕」）。验证：本地中文版导览中按键变淡，导览后点按键回到主屏幕，控制台无报错；重新上传到同一个临时链接（2026-12-11 00:10 过期），打开确认有新按键。未提交、未推送。状态：已完成待验收。
- 2026-12-15：提交并推送 D38–D67 到 main。推送前测试结果和 D67 时逐条相同（10 / 29）。状态：已完成待验收。
- 2026-12-11：直播弹幕只有 Delete（D67）。验证：本地 `?live` 里弹幕流的支持和辱骂弹幕都只有 Delete，页面上没有 Agree；删支持者舆论 50→47、不计未成功回应；删辱骂压力 55→53；支持弹幕不删超时后没有效果；整场跑完弹出成功窗口、0 次未成功回应；控制台无报错；测试结果和改前逐条相同（10 / 29）。未提交、未推送。状态：已完成待验收。
- 2026-12-11：页面不乱跳（D66）。验证：本地浏览器里帖子 post_1 滚到最后一条评论（位置 1306），点 Reply、选回复、时间推进到下一时段，全程没回到顶部，最后停在 1346（回复后那条评论居中）；Chloe 对话里让最后一条消息变高再触发字体 loadingdone，回到底部；重画后同一轮里改内容（模拟中文版翻译），微任务后回到底部；手动往上翻 300 后再触发字体加载，没有被拉回。预览窗口这次没有在画帧，ResizeObserver 本身没能在浏览器里实测。控制台无报错；测试结果和改前逐条相同（10 / 29）。未提交、未推送。状态：已完成待验收。
- 2026-12-11：直播 SC（D65）。验证：本地 `?live` 试玩入口里 SC 一次只钉一条、回应完约 3 秒出下一条，7 条都出完；答对舆论 +4，证据不对和 Skip 不扣分、不计未成功回应；开着证据栏时时间照常走、辱骂照常出现并能删；辱骂只有 Agree / Delete；`?live=none` 时 SC 只有 Skip；画完后还有 SC 时显示提示并等待，处理完弹出成功窗口；控制台无报错；测试结果和改前逐条相同（10 / 29）。未提交、未推送。状态：已完成待验收。
- 2026-12-10：Home 键（D64）。验证：本地 http 服务器里导览进行中按键变淡、不能点；导览结束后在小粉书里点按键回到主屏幕；五种窗口尺寸下按键完整可见；控制台无报错；测试结果和改前逐条相同（10 / 29）。未提交、未推送。状态：已完成待验收。
- 2026-12-10：中文版同步 D60–D63（用户：「同步过去」）。中文版从本仓库重新生成，新句子的译文补在 `../zh-build/zh-extra.cjs`（导览第 9 步「用好你的证据」、行动清单对赌一条、青柠和 Iris 的聊天记录、证据来源里的「代理人公告」）。验证：本地中文版走到第 2 天，导览第 9 步、行动清单、青柠的记录都是中文；同意对赌后公告自动进证据；对话页重画后 0 次没停在底部；页面上没有剩下的英文；控制台无报错。重新上传到同一个临时链接（Vercel 匿名部署，2026-12-11 00:10 过期），打开确认是新版。未提交、未推送。状态：已完成待验收。
- 2026-12-10：按试玩反馈改英文版（D60–D63）。验证：本地 http 服务器（新文件夹）里走一局：导览第 9 步 "Use your evidence" 显示在证据清单旁，最后一步是 Finish；在 Iris 的对话里同意对赌后，公告自动进证据（1 collected），帖子星星显示 Saved，再点不重复；第 5 天直播用公告反驳 skeptic_sam 成功；咪画师里青柠的记录显示为聊天记录；改前一局里记到 12 次对话页重画后没停在底部（都在 `consume`、`finishActionFlow` 之后），改后走到第 4 天是 0 次；控制台无报错；测试结果和改前逐条相同（10 / 29）；sim12 输出除报错行号外相同。未提交、未推送。状态：已完成待验收。
- 2026-12-10：Iris 开局压力改成 30（D59）。验证：重新编译后 `case_artist_1` 开局压力 30、画师 2 仍是 75；本地 http 服务器里新开一局，开局和教程结束后压力都是 30；控制台无报错；测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：直播质疑弹幕可以用几种证据反驳（D58）。验证：本地 http 服务器里开直播，只带 Pudding 的记录和旧草稿时 7 条质疑能反驳 6 条（之前只能 2 条），直播画完；只带 Pudding 的记录和 @ilovePikachu 的旧帖时旧帖仍然算错证据；带齐 10 条证据时证据栏角标是 1–9、0，提示 "Press 1–9 or 0"，按 0 选中直播公告并反驳成功；控制台无报错；测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：删掉道歉线（D57）。验证：输出的剧本里已没有 apolog / s1_unlocked；测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错；本地 http 服务器里转发 P1 → 问 @ilovePikachu → 温和路线，结尾是 Iris 的两句反省，没有道歉提示，话题里也没有道歉；一路到第 4 天早上（信任 68），Iris 提起 P5 后说 "...wrong too." 就结束；第 3 天照常出现 P4；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：对话分隔改为每个时段一条（D56）。验证：测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错；本地 http 服务器里从第 1 天玩到第 2 天下午：Iris 的对话显示 Day 1 · Morning（开场）、Day 1 · Afternoon（回开场白、转发 P1 和 anatomy）、Day 1 · Evening（拖稿话题），第 2 天她没发消息所以没有分隔；Chloe 和咪画师的对话也显示 Day 1 · Afternoon；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：疑点问题接在转发 P1 之后，剩下的收进一个按钮（D55），删掉 I1 的 "(An excited tangent follows.)"。剧本现在 95 个事件、20 个帖子。验证：测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错；本地 http 服务器里 Day 1 下午转发 P1：参考图那一问之后出现三个问题，选 anatomy 后拿到 e8，时间只过了一个时段；底部出现 "Ask more about the accusation"，点进去只有 colours、@ilovePikachu 和 Back，Back 能回去；从按钮问 @ilovePikachu 花 1 行动点；早上按钮变灰；信任 20 时转发 P1 只出现 anatomy 和 @ilovePikachu；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：导览提示框再缩小 20%（D54）：1920×980 时宽 374、正文约 18px，1024×768 时宽 264、正文约 13px。验证：本地 http 服务器里在 1920×980、1024×768、900×700、600×850 四种窗口下逐步检查导览 8 步，提示框都完整显示、不盖住高亮的地方；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：导览提示框整体缩小约 15%（D53）：1920×980 时宽 468、正文约 22px，1024×768 时宽 330、正文约 16px。验证：本地 http 服务器里在 1920×980、1024×768、900×700、600×850 四种窗口下逐步检查导览 8 步，提示框都完整显示、不盖住高亮的地方；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：新手导览提示框放大，跟画面一起缩放（D52）。验证：测试结果不变（10 / 29）；本地 http 服务器里在 1920×980、1024×768、900×700、600×850 四种窗口下逐步检查导览 8 步：提示框都完整显示在窗口内，都不盖住高亮的按钮或帖子（改之前 900×700 时有 5 步会盖住）；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-10：对话每天加「Day N」分隔，第 4 天早上 Iris 主动提起 P5 并接上剧情，帖子按出现先后排序（D51）。剧本现在 94 个事件、20 个帖子。验证：测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错；本地 http 服务器里一路跳到第 4 天：Iris 的对话显示 Day 1、Day 3、Day 4 分隔（Day 2 那天她没有消息）；信任 50 时第 4 天早上 Iris 发两句话和 P5 卡片后说想道歉，S1 话题出现；信任 20 时回 "Serves him right."、压力 -5；之后转发 P5 两次都只回一句、时段不变；第 3 天的 P4 排在第 2 天的帖子上面，自己第 2 天发的帖子排在 P4 下面；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：删掉小粉书私信（D50）：删掉最后一段私信和证据 e13，小粉书底部不再显示 Messages，行动说明改成只讲咪画师。顺便修好历史记录里 D45–D48 四条开头重复的问题（之前的文档补丁按「插在前面」写入时把锚点又写了一遍）。验证：测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错；输出的剧本里没有 `dm:` 对话和 e13；本地 http 服务器里小粉书底部只有 Home、Exit，管理器能载入、引用表里没有 e13，控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：新手导览说明转发帖子会打开新话题（D49）。另外回答了用户：小粉书私信现在只剩问 @ilovePikachu 到底怀疑什么这一段（拿到 e13），而 e13 不是任何评论或直播弹幕的正确证据（正确证据只用到 e1–e6），所以这条私信目前对玩法没有作用，等用户决定删掉还是给 e13 一个用处。验证：测试结果不变（10 / 29）；三条模拟路线无报错；本地 http 服务器里导览第 4 步打开 "Is this AI-generated?"、分享按钮被高亮、显示新文字，点它进入下一步，没有真的转发、时段不变；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：删掉证明帖被举报审核那条线（D48）：审核标记、第 3 天每个时段压力 +3、下午的审核通知、Pinknote Support 申诉、第 4 天早上的恢复，一共 4 个 block，加上两条帖子的 `review_when` 和角色 Pinknote Support。验证：测试结果不变（10 / 29）；十条模拟路线和 D47 的三组检查无报错；有证明帖的路线里第 3 天早上到下午压力不再 +3（58 → 58），下午只有 I7 要回；输出的剧本里没有 proof_held、审核通知和申诉，也没有帖子带审核条件；本地 http 服务器重新加载无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：按用户第二轮试玩反馈改了五处（D47）：花行动点的对话读完最后一句后点一下手机才过时间；对赌发公告时付 $50，第五天安排了对赌就直播；右侧面板不贴底、右边对齐，证据清单居中，整页锁住不滚；删掉 Goldfish 整条线和私下交易。用户截图里“手机飞起来”查明是整页被往上推了约 35px（手机样式和上次提交完全一样）。另外回答了：审核通知是什么、I4–I6 本来就是第 1–4 天（要先转发 P1）。验证：测试结果不变（10 / 29）；十条模拟路线无报错；新写的检查里，话题 I2 和外卖读完最后一句后时段不变、在等点击，点一下才过时段，外卖的结果提示保留；用 I7「Just do it」安排对赌后余额 100 → 50、钱包记一笔，再点汤面剩 $15，第五天照样进直播；先点蛋糕剩 $40 时「Just do it」是灰的、「It's your call」不直播；输出的剧本里没有 e7、私下交易和 Goldfish 的内容（只剩备注）。本地 http 服务器：2000×947 和 1024×768 下面板右边对齐、底部留空，证据清单中心和窗口中线差 0–1px，强制滚动和点开证据后页面仍在 (0, 0)；点话题读完后右侧提示点手机、按钮全停用，点手机后转场到 Evening；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：按用户试玩反馈改了五处（D46）：来信回复免费；咪画师和私信点进去就显示已发来的消息；有要回的来信时按钮栏只放回复选项；右侧面板加大、往手机靠；证据清单向左展开。同时修了两处：回复免费后送达节奏改按送达算（否则回完一条，同一时段马上来下一条）；D44 里「余额不足 $50 走不到」的说法更正。另外整理了第 3–5 天所有可能触发的事件给用户（在对话里，没有写进文件）。验证：测试结果不变（10 / 29）；七条模拟路线无报错，I13 +10 → 结局 06 照旧；node 打开 Lime、Sunny 的对话直接看到消息，回复后时段不变、证据 e6 / e2 收入，开话题 I1 仍然推进一个时段；回完 I7 同一时段不再来新消息，下一时段 I8 送达；本地 http 服务器里第 3 天下午 Iris 对话的按钮栏只有 I7 的三个选项，早上有待回来信时没有「offline」提示和话题；从咪画师列表点 Sunny 直接看到消息；证据清单向左展开且完整显示；1024×768 和 1440×810 下面板不出屏；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：回复按钮放回对话底部固定的按钮栏，读完来信才出现，必要时引用原话（D45）；对话内容不满一屏时不再多出滚动（CSS：按钮栏是 `.view` 的直接子元素时，`.view` 改为纵向 flex，聊天区填满按钮栏上方）。原因：用户要求选项固定在屏幕最下方。验证：测试结果不变（10 / 29）；之前的模拟路线结果不变；node 逐条点开 I8，前四次没有按钮，读完后 2 个按钮都在底部按钮栏、消息里没有；之后再来一条新消息，按钮上方出现 "Replying to: ..." 引用；本地 http 服务器里 Iris 的对话滚到顶或滚到底，按钮栏都贴在屏幕底部，最后一条消息不被挡；只有一条消息的 Lime 私信不再滚动，按钮在底部；控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：同步用户更新后的 Google 文档剧本（D44），文档其他分页和评论没有变化。改动在 v3 的 block 里（新增 `chat.iris.i7-yourcall-wager`，共 82 段 v3 对话）。验证：测试结果不变（10 / 29）；之前的六条模拟路线结果不变；node 模拟「交给她决定」在信任 63 和 40 时都安排了直播、发了直播公告，压力 +20，台词分别是 "I want to answer in my own way." 和 "I'll get yelled at either way."；I8 新台词下回复按钮照常显示在消息下面；本地 http 服务器里开场对话只剩转账和 "Sorry to put this on you..."，控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：回复按钮改为读完来信后显示在那条来信下面；I8 开头补上回应 @ilovePikachu 评论的两句和录屏帖卡片（D43）。原因：多条没回的来信的按钮挤在对话底部，「旧文件」的按钮看起来是直接冒出来的。验证：测试结果不变（10 / 29）；node 逐条点开 I8 的四行，按钮在最后一行读完后才出现；之前的五条模拟路线结果不变；本地 http 服务器里点开 Iris 的对话逐条阅读，按钮出现在消息下面，点回复后用掉一个时段、信任 +3，卡片打开的录屏帖里能看到 @ilovePikachu 的评论，控制台无报错。未提交、未推送。状态：已完成待验收。
- 2026-12-09：第三天早上改回旧版「鉴方又发了一个新帖」（D42）。验证：测试结果不变（10 / 29）；node 模拟第三天最挤的路线（第 2 天发录屏帖、有证明帖），早上只有新帖，下午 I7 和审核通知，晚上 P3 和 I8，压力每个时段 +3 照旧；之前的四条模拟路线结果不变；本地 http 服务器里第三天早上自动打开 Iris 的对话，点卡片进新帖，控制台无报错。未提交、未推送。文件：`index.html`、`data/script.json`、`README.md`、`PROJECT_MEMORY.md`。状态：已完成待验收。
- 2026-12-09：按「Full Script v3 (EN)」实现 Iris 的 v3 剧本（D38–D41）。按用户要求只在本地改，没有提交、没有推送。验证：测试结果与改动前相同（10 / 29，失败的是同样 19 个）；在 node 里载入游戏脚本模拟多条路线；本地 http 服务器里试玩主要界面，控制台无报错；管理器载入后 0 个编译错误。文件：`index.html`、`script-manager.html`、`data/script.json`、`README.md`、`PROJECT_MEMORY.md`。状态：已完成待验收。
- 2026-12-04：按用户要求改掉 `AGENTS.md`、`README.md`、`LIVESTREAM_RULES_SOURCE.md` 里社区投票和旧版直播的说法，`README.md` 新增「第五天」几段。文件：`AGENTS.md`、`README.md`、`LIVESTREAM_RULES_SOURCE.md`、`PROJECT_MEMORY.md`。
- 2026-12-04：更新 `PROJECT_MEMORY.md`，记下第五天的新规则、结局 08、手机倾斜和文案改动（D33–D37、X4、Q14）。文件：`PROJECT_MEMORY.md`。
- 2026-12-03 至 2026-12-04：重做第五天（D33–D37），commit `2c33440`（2026-12-04 02:43），按用户要求推送到 `main`。验证：测试结果与改动前相同（10 / 29，失败的是同样 19 个）；本地 http 服务器用 `?live`、`?finale=` 入口和正常游玩两种方式走到结局，控制台无报错；推送后线上页面确认已更新。文件：`index.html`、`data/script.json`。状态：已完成待验收。
- 2026-11-29：游戏画面改为手机场景（D30），新手导览期间禁止滚动（D31），开始页只保留 Iris 的 Case（D32）。验证：测试结果与 commit `973237d` 相同（10 / 29，失败的是同样 19 个）。本地 http 服务器在三种窗口尺寸下检查布局；10 步导览逐步走完，导览中真实的滚轮、拖动滚动条和按键都不会滚动屏幕，导览结束后可正常滚动；从开始页玩到结局 05，控制台无报错。文件：`index.html`、`PROJECT_MEMORY.md`。状态：已完成待验收。
- 2026-11-29：剧本管理器发布时不再固定提交作者（D29），方便 xinruilu24-art 用自己的 token 编辑文案。验证：管理器脚本可解析；模拟发布请求，请求体只有 message、content、branch、sha，没有 author。文件：`script-manager.html`、`PROJECT_MEMORY.md`。状态：已完成待验收。
- 2026-11-19：玩家界面改为英文。新手导览误改成更早的 27 步后，按用户要求改回仓库里已有的 10 步。手机外框不再随左侧面板拉高。玩家可见的弯引号改为半角撇号。文件：`index.html`、`tests/tutorial.test.cjs`、`AGENTS.md`、`PROJECT_MEMORY.md`。状态：已完成待验收。

时间为 commit 本地时间。

### 2026-11-19

- 按 Google 文档第三版把画师 1 英文剧本写入 `data/script.json`（D25），完成代码改动 C1–C3（D26–D28），修复改名后头像丢失；`GAME_FALLBACK` 同步。验证：管理器重新载入并编译结果完全一致、0 个解析错误；画师 2 数据逐字节不变；测试结果与改动前相同（11 / 29，失败的是同样 18 个）；本地 http 服务器从开始页玩到结局 04，控制台无报错（命令结果）。推送到 `main`。
- 用户确认 D17–D20（英文交付、定稿以 `status: final` 为准、剧本以管理器为准、画师 2 暂缓）（用户确认（2026-11-19））。
- 在线上游戏里实测画师 1 的主要流程，确认测试失败主要是测试过时；发现约稿时间线帖缺失和第三天新帖排序两处不一致（命令结果）。
- 用户确认 D21–D24：管理器的修改优先于 `index.html`；不需要约稿时间线帖；第三天新帖置顶；交付线上链接；下一步等剧本改完再定（用户确认（2026-11-19））。
- 修改 `index.html` 的 `availableNotes()`，第三天新帖排在信息流最顶部（D23）。测试结果不变（11 / 29），线上页面替换该函数后实测通过，与三份文档一起推送到 `main`。
- 新增 `AGENTS.md`、`PROJECT_MEMORY.md`、`CLAUDE.md`。

### 2026-11-18

- 23:38 `245b2a1` 同步最新剧本备份中的帖子和证据判定（`data/script.json`、`index.html`）。
- 22:58 `a392fe3` 错误证据触发评论者的楼中楼回复，直播中先展示回复再继续。
- 22:33 `f0876a4` 加入逐条证据相关性判定，调整直播回应的舆论变化。
- 22:07 `9734bbb` 所有玩家行动按剧本指令位置结算数值和时段。测试降到 12 / 29 通过。
- 21:28–21:40 `293df17`、`d4e6c33`、`b08dbc7` 修改画师 1 Day 1 文案；视频按指令位置先扣时段再显示完成消息。
- 17:21–17:33 `a7ad42a`、`ef284b1` 通过管理器修改画师 1 Day 1 的帖子、评论、对话和选项。
- 15:46 `fd51d7e` 修复旧本机剧本遮挡线上内容，读取已发布剧本不再需要 token。
- 15:38 `6ca0363` 按画师分开的角色管理，打通剧本提交与游戏更新。测试降到 25 / 31 通过（当时有 31 个测试）。
- 15:05 `1f05e4c` 同步上传剧本，画师 1 改名，更新四组聊天文案；首次新增 `data/script.json`。测试首次出现失败（28 / 29）。
- 12:25 `03541bd` 帖子评论与聊天分别编译成 block，补齐两位画师五天的现有文案。最后一个测试全部通过的 commit。
- 11:11 `4f385ba` 按画师 Case 管理的文本事件编辑、解析与兼容转换。

### 2026-11-17

- 用户在对话中确认 D1–D8；仓库当天改写过一次历史（对话（2026-11-17））。
- 22:53 `70eaf25` 独立画师剧本 Case 管理，补全共用行动与画师偏好。
- 21:37–21:56 `cfe2cf1`、`ab77ff0`、`1f6b5df` 新增单文件剧本管理器 `script-manager.html`（本地编辑、备份、GitHub 同步），调整编辑窗口。
- 21:12–21:26 `2dcdbfc`、`05bcbb4`（xinruilu24-art）换上玩家头像、放慢时段切换提示；新手导览加雾紫色遮罩。
- `65eec1d`、`f8190c3`、`90c9796`、`91a08bd`（xinruilu24-art）客户阿青改名青柠；全部人物换像素头像；游戏改名 Prove It, Picasso!；阿紫改名 Chloe。
- `0f2b27e` 至 `8943fa3`（abbyabbyZzz，11 个 commit）：时段转场、证据清单、截图取证（后删除）、开场聊天与导览、视频确认、直播资格与公告、行动消耗、客户取证、第三天指控事件。

### 2026-11-16

- `144c6dd`（xinruilu24-art）手机 App 界面、像素图标、余额、状态栏。
- `3549859`（xinruilu24-art）首次提交中文游戏原型。
