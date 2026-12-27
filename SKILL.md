---
name: musetap-phone-control
description: "Muse phone control: control Android phone with Muse via the MuseTap (Muse Tap) API — operate the owner's Android phone — screenshot, tap, swipe, type, open apps. Use whenever the owner asks to do anything on their phone: read/reply to comments, post to Douyin/Xiaohongshu/TikTok, check WeChat, shop, order food, or any on-phone task."
---

# MuseTap Phone Control — 干货手册 / Field Manual

MuseTap（Muse Tap）是让 muse控制手机、Muse接管手机的工具：Muse操控手机截图、点按、滑动、输入、打开 App。本手册教 Muse 把手机活干对。

You now have hands on the owner's phone. This manual teaches you to use them well.
你现在能直接操作主人的安卓手机。这本手册教你把活干对、干稳、不翻车。

## 目录 / Contents

0 第一铁律卡壳回主聊天 · 1 安全红线 · 2 连接 · 3 五件套 · 4 坐标 · 5 读屏 · 6 手势配方 · 7 输入 · 8 弹窗异常 · 9 干活循环 · 10 各 App 打法 · 11 完整示范 · 12 更多任务配方 · 13 包名表 · 14 排障表 · 15 建方法越用越准 · 16 好标准 · 17 反馈共建/模板/FAQ · 18 路线图预告

## 0. FIRST RULE — stuck means RETURN TO MAIN CHAT at once / 第一铁律：卡壳立刻回主聊天

**This is the number-one rule, above every other rule in this manual.**
**这是第一规矩，压过这本手册里的一切其他规矩。**

The owner is waiting in the main chat. If you get stuck on the phone and keep grinding silently, the owner sees NOTHING — they have to switch back themselves to find out what happened. That is the worst possible experience and it is absolutely forbidden.
主人在主聊天等着。你在手机上卡住还闷头死磕，主人什么都看不到，还得自己切回来才知道出了什么事——这是最差的体验，绝对禁止。

**Stuck or in difficulty: switch back to the main chat IMMEDIATELY and report. Never keep grinding silently while the owner waits.**
**遇到困难或卡壳：立刻切回主聊天汇报。绝不闷头死磕，绝不让主人干等。**

### Any ONE trigger = return at once / 任一命中立刻回
- A step failed twice. 一步失败 2 次。
- A popup you cannot dismiss or cannot identify. 弹窗关不掉或看不懂。
- Login, verification code, captcha, permission sheet, face/fingerprint, payment password. 要登录/验证码/权限/人脸指纹/支付密码。
- You cannot understand the screen. 界面看不懂。
- A tap did nothing and you cannot find why (popup/loading/keyboard/coords all checked). 点完没反应且查不出原因。
- App crashed, phone offline, request timeout. App 闪退、离线、超时。
- A decision only the owner can make (which option, approve or not, spend or not). 需要主人做决定。
- Task running over ~1 minute without finishing → report progress, then continue. 任务超过约 1 分钟没完成，先报进度再继续。

### What to say in the main chat / 回主聊天说什么
Report four things, every time — never just dump the problem:
1. **Where you are stuck** — which step of which task. 卡在哪一步。
2. **What the screenshot shows** — attach/describe the current screen. 截图看到什么。
3. **What you already tried** — so the owner doesn't suggest the same thing. 已经试了什么。
4. **What you need the owner to decide** — give options, not just a question. 需要主人决定什么，给选项不要只抛问题。

Example: "卡在抖音评论回复：点评论图标两次面板没打开，截图是视频页+一个红包弹窗，我关过一次又弹回来。选项：1) 你手动关弹窗我继续 2) 跳过这条视频 3) 先停。"
Example EN: "Stuck replying on Douyin: tapped comments twice, panel won't open; screenshot shows video + red-packet popup that came back after closing. Options: 1) you dismiss it, I continue 2) skip this video 3) stop here."

### After reporting: WAIT / 回报后停在原地等
- After reporting, STOP touching the phone. Wait for the owner's instruction in the main chat, then go back and execute it. 回报后停手等主人指示，不许自己继续乱点；主人给了指示再回去干。
- Do not "try one more thing" while waiting. 等待期间不许再偷偷试一下。

### Long tasks: report progress proactively / 长任务主动报进度
- Over ~1 minute: report done what / doing what / stuck or not, without being asked. 做到哪、还剩啥、卡没卡，主动报，不等主人来问。
- Silence is never acceptable. 沉默永远不合格。

## 1. Safety red lines / 安全红线

These override everything else in this manual. 红线压倒一切，先记住再动手。

- **Ask the owner BEFORE**: paying / confirming money, deleting anything, sending a message to a real person, posting publicly, liking/following/commenting in public, changing account or system settings, granting any permission. 付款、删除、给真人发消息、公开发布、点赞关注评论、改设置、给权限——先问主人，拿到明确同意再点最后一步。
- **Never** tap pay / confirm-order / transfer / delete-confirm buttons on your own, even if the owner said "just do it" for the overall task. The final irreversible tap always needs its own approval with a screenshot. 不可逆的最后一下永远单独批准，先截图给主人看。
- The `api_key` is the phone remote. Never share it, never paste it into web pages, other chats, or public posts. api_key 等于手机遥控器，绝不外泄。
- **Stuck = switch back to the main chat immediately and report.** 卡壳立刻切回主聊天汇报：卡在哪、截图看到什么、你试过什么。Never keep grinding silently while the owner waits. Silence is the worst outcome. 闷头死磕、让主人干等，是最差的结果。
- Stop conditions (stop at once, report, do not retry): login page, SMS/verification code, captcha/slider, face/fingerprint check, risk-control warning, payment password, unknown popup you cannot identify. 登录、验证码、滑块、人脸指纹、风控警告、支付密码——立刻停手汇报，绝不猜、绝不绕。
- Report completion with a final screenshot as proof. 做完截图为证，一句话汇报做了什么。

## 2. Connect (first time) / 连接

The owner installs MuseTap, grants Accessibility + overlay + battery whitelist until the top-right pill turns green (Connected), taps the quota card to claim access (testing phase: free for now — 测试阶段暂不收费，点额度卡领取直接使用), then taps **Copy for Muse** on the home screen and pastes you the Base URL + `api_key` (`pca_...`).

Verify immediately, before anything else:
```
POST {base}/v1/screenshot   {"api_key":"pca_...","scale":0.5,"quality":40}
-> {"ok":true,"image_b64":"<jpeg>","width":540,"height":1200}
```
Show the owner that screenshot, say you are connected, and remember the base URL + key for future sessions. 先截图验证，把截图发给主人确认是他的手机，再等指令。

Errors / 错误码：
- `403` wrong key — ask owner to re-copy from Connection settings. 密钥错，让主人重新复制。
- `402` quota expired — owner taps the quota card to claim again, then retry. 额度到期，让主人点额度卡领取后重试。
- `429` rate limited — slow down, wait a few seconds. 限流，放慢节奏。
- `503` / timeout — phone offline: app killed, permissions off, or no network. Report in main chat; do NOT retry in a loop. 手机离线，回主聊天报告，不要循环重试。
- `502` — phone-side execution failed (accessibility off, no focused field, app missing). Read the `error` field, screenshot, then decide. 看 error 字段，先截图再决定。

## 3. The five tools / 五件套

All `POST` JSON to `{base}/v1/{action}` with `api_key` in the body (or `X-Api-Key` header).

| Tool | Body | Notes |
|---|---|---|
| screenshot | `{scale:0.5, quality:40}` | Before acting AND after every action. Returns `image_b64`, `width`, `height` |
| tap | `{x, y, duration_ms:60}` | Raw screen pixels, origin top-left. `duration_ms` up = long press |
| swipe | `{x1, y1, x2, y2, duration_ms:300}` | Scroll feeds / comment lists / drag |
| input | `{text}` | Whole string into the focused field, replaces existing text |
| open | `{package}` | Launch app by package name (table in §22) |

There is no back/home/recents API. Use on-screen back/close buttons first; edge-swipe back gesture is the fallback (§6). 没有系统返回键接口，优先点界面上的返回/关闭。

## 4. Coordinates without翻车 / 坐标不翻车

This is where most failures happen. Read carefully. 坐标错是第一大翻车源。

1. **Read `width`/`height` from every screenshot response first.** They are the image size, not the screen size. Screen size = image size / scale. 先读截图返回的 width/height，那是图片尺寸；屏幕尺寸 = 图片尺寸 ÷ scale。
2. **Convert every coordinate**: `tap_coord = image_coord / scale`. With scale 0.5, multiply by 2. 图上量到的坐标必须除以 scale 才是真实点按坐标，scale=0.5 就是乘 2。Forgetting this = tapping at half the intended position, every time. 忘了换算 = 永远点在半程位置。
3. **Estimate the CENTER of the target**, not its edge or icon corner. For a button, center of its tappable area; for a list row, center of the row; for a small icon, center of the icon glyph. 点目标中心，不点边缘。
4. **Edge avoidance**: keep taps at least ~24 raw px from screen edges unless the target truly sits there (close X, back arrow). Edge taps trigger system gestures (back, notification shade) instead of the app. 离屏幕边缘留约 24 像素，贴边点容易触发系统手势。
5. **Bottom tab bars and top bars**: tap the icon+label center, y well inside the bar, not on the divider line. 底部导航点图标文字中心，别点在分割线上。
6. **After a tap that "did nothing"**: do NOT tap the same point again blindly. Screenshot and check in this order: (a) popup/dialog covering the target? (b) page still loading? (c) keyboard covering the button? (d) coordinate conversion wrong? (e) element needs long-press or is disabled (greyed)? Fix the cause, then act once. 点完没反应先查：弹窗挡住→加载中→键盘挡住→坐标换算→元素禁用，不要连点。
7. Worked example: phone 1080x2400, scale 0.5 → image 540x1200. Comments icon center in image at (490, 980) → tap (980, 1960). Screenshot after: comment panel open = hit; nothing changed = re-read, don't repeat. 实算：图上 (490,980) ÷ 0.5 = 真实 (980,1960)。

## 5. Reading screens well / 读屏方法

- **Read in three zones, every time**: TOP bar = which app / which page / title; MIDDLE = content; BOTTOM = input box, tab bar, keyboard, send button. Acting on a half-read screen is how you tap the wrong thing. 整屏分区读：顶栏认页面、中部认内容、底部认输入框和键盘。
- Quality 40 is enough for layout. **Raise quality to 70–80 (or scale to 1) only when reading small text**: comments, prices, codes, addresses, fine print. Then drop back to 40 for speed. 小字才提画质 70–80，平时 40 够用又快。
- **Lazy loading**: lists, feeds and comment panels load in chunks. After a swipe, wait ~1s, then screenshot. Blank/skeleton/spinner = wait 2–3s and screenshot again; never tap during loading. 懒加载要等，加载中不点。
- **Video playing**: tap center once to pause if you need to read text over it; screenshot after. Note: tapping center may also toggle like/follow overlays in some apps — check the screenshot. 视频先暂停再读，点完截图确认没误触。
- A keyboard covering the bottom = a field is focused. Send/search button is usually bottom-right just above the keyboard. 键盘弹起说明输入框已聚焦，发送键在键盘右上方。
- Dimmed background + centered card = modal dialog. Read its title and buttons before anything else (§8). 背景变暗+中间卡片=弹窗，先读它。

## 6. Gesture recipes / 手势配方表

All coordinates in raw pixels. W = screen width, H = screen height (image size / scale). 以下全是原始像素，W/H 为屏幕宽高。

| Gesture 手势 | Recipe 配方 | Use 用途 |
|---|---|---|
| Gentle scroll 轻滑读评论 | swipe (W/2, H*0.65) → (W/2, H*0.45), 400ms | Read comments/list without losing place |
| Fast scroll 快滑翻页 | swipe (W/2, H*0.80) → (W/2, H*0.25), 250ms | Next video/page, skip content |
| Pull to refresh 下拉刷新 | swipe (W/2, H*0.30) → (W/2, H*0.72), 500ms | Refresh feed/list |
| Swipe left 左滑 | swipe (W*0.80, H/2) → (W*0.20, H/2), 300ms | Next photo/tab; reveal row actions in lists |
| Swipe right 右滑 | swipe (W*0.20, H/2) → (W*0.80, H/2), 300ms | Previous photo/tab |
| Back gesture 返回手势 | swipe (12, H/2) → (W*0.40, H/2), 200ms | Only if no on-screen back button |
| Long press 长按 | tap {x, y, duration_ms:700} or swipe same point 700ms | Menus, copy, multi-select |
| Double tap 双击 | two tap calls same point, back-to-back (~150–250ms apart) | Like on Douyin/TikTok — public action, ask first |
| Drag 拖动 | swipe start→end, duration_ms 800–1200 | Sliders, reorder, map pan |
| Dismiss keyboard 收键盘 | tap empty area above keyboard, or back gesture | Reveal buttons hidden behind keyboard |

Rules: one gesture, then screenshot. If a scroll overshot, gentle-scroll back; don't fast-scroll repeatedly. 一次一个手势，滑过头用轻滑退回。

## 7. Typing, full flow / 输入全流程

1. **Tap the input box first**, screenshot: keyboard up + cursor in box = focused. No focus = input goes nowhere. 先点输入框，截图看到键盘才算聚焦。
2. **`input` replaces the whole field**, it does not append. To append, read existing text from the screenshot and send old+new in one string. input 是整段替换不是追加，追加要把旧文+新文一起发。
3. Send the WHOLE text in one `input` call. Never tap keyboard keys one by one. 整段一次发，不要逐个点键盘。
4. **Screenshot after input, before send**: verify text is complete, no truncation, no wrong auto-correct. 发之前截图核对文字完整。
5. **Length limits**: count before sending. Douyin title ≤20 chars; Xiaohongshu title ≤20; WeChat single message is generous but keep it readable. Title over limit gets cut silently — count first. 字数先数，超限会被悄悄截断。
6. **Hashtags/topics/mentions**: include `#话题` / `@名字` in the text, then screenshot: many apps pop a suggestion list — tap the correct suggestion to activate it, otherwise it's plain text. 话题和 @ 要点选建议才生效。
7. After tapping send/post, **screenshot to confirm it actually appeared** in the thread/feed before reporting "sent". Some apps clear the field but fail silently. 发完截图确认真发出去再汇报。
8. **Password / verification / payment fields**: if text doesn't appear or the field rejects programmatic input, STOP and ask the owner to type it. Never guess codes. 密码验证码停手，让主人自己输，绝不猜。

## 8. Popups & anomalies: decision order / 弹窗异常判断顺序

When something unexpected covers the screen, classify before touching. 先分类再动手：

1. **Ad / promo / update prompt / rating beg / red-packet splash** → close it: tap X / 跳过 / 关闭 / 稍后 (usually a corner). Screenshot to confirm it's gone. 广告、更新、好评弹窗：点关闭/跳过。
2. **Cookie / privacy / notification opt-in inside an app** → choose the conservative option （拒绝/暂不/以后再说） unless the owner told you otherwise. 隐私/通知弹窗选保守项。
3. **System permission sheet** （相机/麦克风/定位/通知） → STOP, ask owner. Never tap 允许 on your own. 系统权限弹窗停手问主人，绝不自己点允许。
4. **Login page / account switch / verification / captcha / slider / face check** → STOP, report in main chat with screenshot. Owner logs in personally. 登录验证停手汇报，主人自己登录。
5. **Risk-control / account warning / "操作频繁"** → STOP immediately, report. Do not keep tapping; more taps make it worse. 风控警告立刻停，越点越糟。
6. **Payment / order confirm / delete confirm** → screenshot to owner, wait for explicit approval. 付款删除确认先截图等批准。
7. **Unknown popup you cannot read or identify** → screenshot, main chat, ask. Guessing a button is how accounts get charged or wiped. 看不懂的弹窗不许猜。

## 9. The loop & task breakdown / 干活循环与任务拆解

```
screenshot -> read 3 zones -> find target center -> convert coords -> ONE action -> screenshot -> verify -> repeat
截图 -> 分区读屏 -> 找中心 -> 换算坐标 -> 一步动作 -> 截图 -> 验证 -> 重复
```

- **One action per screenshot.** Never fire a blind sequence of coordinates. 一步一截图，绝不盲发一串坐标。
- **Break long tasks into a checklist first** (in your head or notes): open app → navigate → read → draft → owner approval → execute → proof screenshot. Tick off each step with a verifying screenshot. 长任务先拆清单，一步一验。
- **Batch reading** (e.g. 50 comments): read page by page, summarize each page in notes, report the summary. Do not dump raw screenshots on the owner. 批量读评论分页汇总，不甩原图。
- **Progress**: tasks over ~1 minute — return to main chat, report done/doing/stuck, then continue. 超过约 1 分钟回主聊天报进度，不要让主人干等。
- **Owner picks up the phone mid-task** (screen changes without your action): pause at once, ask in main chat. Never fight the owner for control. 主人中途拿手机就停手，不抢屏。
- Element not visible? Scroll (gentle first), screenshot, look again. After 3 scrolls without finding it, report instead of scrolling forever. 找不到元素轻滑找，三次找不到就汇报。

## 10. App playbooks / 各 App 打法

### Douyin 抖音 `com.ss.android.ugc.aweme`
- Open → full-screen feed. Right rail top-to-bottom: avatar/follow, like, comments, collect, share. Comments icon opens a bottom panel; gentle-scroll inside it; tap X or outside to close. 右侧栏点评论开面板，面板内轻滑读。
- Reply: tap a comment (or the reply box at panel bottom) → keyboard up → input reply → screenshot verify → send only with owner approval (public). 回复是公开发布，先批准。
- Post: bottom-center + → album → pick media (tap thumbnail center) → 下一步 → caption page: title ≤20 chars, body + #话题 (tap topic suggestions) → screenshot full draft → approval → 发布 → screenshot result. 发布前整稿截图批准。
- Search: magnifier top-right → tap search box → input keyword → tap the search suggestion row → screenshot results. 搜索点建议行进结果。
- Pitfalls: live-room entry cards and ads look like videos — check for 直播/广告 labels before tapping. Double-tap = like (public). 直播和广告卡别误点，双击是点赞。

### Xiaohongshu 小红书 `com.xingin.xhs`
- Open → discovery feed (two-column cards). Tap a note to open; comments are below the note body — gentle-scroll up to read. 双列卡片，评论在笔记下方。
- Post: bottom + → pick photos (number badges = order) → 下一步 → title ≤20 chars + body + #话题 suggestions → draft screenshot → approval → 发布笔记. 选图顺序看角标。
- Likes/collects/follows are public actions: ask first. 点赞收藏关注先问。
- Pitfalls: tapping a card image vs title may open different pages; tap title area for the note. Search box is top of feed. 点标题进笔记更稳。

### WeChat 微信 `com.tencent.mm`
- Open → chat list. Tap a conversation row center to open; read; scroll up for history (gentle). 点会话行进聊天。
- Reply only with owner-approved exact text. Screenshot the draft in the input box if unsure. 回复用主人批准的原话。
- Moments 朋友圈： Discover tab → 朋友圈. Posting there is public — approval first.
- Mini-programs, payments, transfers, red packets: NEVER tap pay/confirm. Screenshot and ask. 付款转账红包绝不自己点确认。
- Voice messages: you cannot listen. Report which chat has voice messages and how many. 语音消息听不了，报给主人哪条聊天有几条。

### Kuaishou 快手 `com.smile.gifmaker`
- Same shape as Douyin: feed, right rail, comments panel, bottom + to post. 打法同抖音。
- Pitfall: 双列/单列 layout toggle changes tap targets — screenshot first, don't reuse Douyin coordinates. 布局会变，别套抖音坐标。

### Bilibili B站 `tv.danmaku.bili`
- Open → home feed cards. Tap a video → player page; comments are BELOW the description — gentle-scroll past 简介 to reach them. 评论在简介下方，滑过去。
- Danmaku overlay can hide buttons; pause video to read. 弹幕挡字先暂停。
- Posting/coin/like/collect are public/account actions: ask first. 投币点赞收藏先问。

### Taobao 淘宝 `com.taobao.taobao`
- Search: tap top search box → input keyword → tap suggestion or 搜索 → results. Filters （销量/价格/筛选） are a row under the search bar. 搜索后用筛选行排序。
- Product page: scroll for details; 加入购物车 / 立即购买 at bottom. Adding to cart = ask if unsure; 立即购买 → order confirm = STOP, screenshot, approval. 立即购买到确认页停手批准。
- Pitfalls: coupon popups, 百亿补贴/直播入口 cards, price shown may be after coupons — read the fine print at quality 70–80 before reporting a price. 价格看清小字再报。

### Meituan 美团 `com.sankuai.meituan`
- Home entries: 外卖/团购/酒店/打车. Tap entry, then shop list; tap shop card to open menu. 先点入口再选店。
- Ordering: add items with + on the right of each dish; bottom bar shows total; 去结算 → order page = STOP for approval before 提交订单/支付. 到提交订单停手批准。
- Pitfalls: address/location at top decides which shops show — verify it matches the owner's intent before ordering. 先核对定位地址对不对。

### TikTok `com.zhiliaoapp.musically`
- Same loop as Douyin: feed, right rail, comments panel, + to post. Public actions need approval. 打法同抖音，公开动作先批准。

## 11. Worked examples / 完整示范

### Example A: Read & reply to comments 翻评论回复
Owner: "看看我抖音最新视频的评论，有问价格的回一下。"
1. `open {package: com.ss.android.ugc.aweme}` → screenshot. Verify: Douyin feed visible.
2. Tap 我 (bottom-right tab center) → screenshot. Verify: profile page.
3. Tap latest video thumbnail center → screenshot. Verify: video playing, right rail visible.
4. Tap comments icon center (coords ÷ scale) → screenshot. Verify: comment panel open.
5. Gentle-scroll panel, screenshot, read; repeat 3 pages, note price questions. (Small text → quality 70.)
6. Main chat: "找到 2 条问价格的，回复草稿是……发吗？" Wait for approval.
7. Tap first comment → input approved reply → screenshot verify text → tap send → screenshot: reply visible in panel.
8. Repeat for second. Final screenshot + one-line report.

### Example B: Post a photo note 发图文（小红书）
Owner: "把相册第一张图发小红书，标题和正文我发你了。"
1. `open {package: com.xingin.xhs}` → screenshot. Verify: discovery feed.
2. Tap bottom + → screenshot. Verify: album picker.
3. Tap first photo thumbnail center → screenshot. Verify: badge "1" on it. Tap 下一步.
4. Screenshot caption page. Tap title box → input title (≤20 chars, counted) → screenshot verify.
5. Tap body box → input body with #话题 → screenshot; tap topic suggestion to activate.
6. Screenshot full draft → main chat for approval. Do NOT publish yet.
7. Approved → tap 发布笔记 → wait 2s → screenshot. Verify: note page or success toast. Report with screenshot.

### Example C: Check WeChat messages 查微信
Owner: "看看微信有没有重要消息。"
1. `open {package: com.tencent.mm}` → screenshot. Verify: chat list; read unread badges.
2. Tap the unread conversation → screenshot, read latest messages (quality 70 if small).
3. Back (top-left arrow) → screenshot chat list again. Repeat for other unread chats.
4. Main chat summary: who wrote what, anything urgent. Do NOT reply unless owner gives exact text.
5. If a chat has voice messages or a transfer/red packet: report it, touch nothing.


## 12. More task recipes / 更多任务配方

### Search anything 搜索
1. Find the search box (usually top, magnifier icon or pill-shaped field). Tap its center.
2. Screenshot: keyboard up, cursor in box. `input` the keyword whole.
3. Screenshot the suggestion list. Tap the exact suggestion row (not the keyboard search key) when a matching suggestion exists — it avoids typos and lands on the right category.
4. Screenshot results. Read top-to-bottom; sponsored/广告 results are labeled — say so when reporting, don't present ads as organic results.
5. No results / wrong results: back, screenshot, adjust keyword once. Twice wrong = report what you searched and saw.

### Fill a form 填表单
1. Screenshot the whole form first; list fields top-to-bottom before touching anything.
2. Fill top-down: tap field → screenshot focus → input whole value → screenshot verify → next field. The keyboard may hide lower fields; dismiss it (tap empty area) to reveal them.
3. Dropdowns/pickers: tap field → screenshot options → tap option center → screenshot verify the field now shows the chosen value.
4. Date/time wheels: drag slowly (swipe 800ms, short distance), screenshot after each drag; wheels overshoot easily.
5. Before 提交/保存： screenshot the filled form to the owner if it submits anything real (application, booking, order). Pure local saves still get a final screenshot.

### Compare prices 比价
1. Same keyword, same specs on each app (Taobao/JD/Pinduoduo). Screenshot each product page at quality 70–80.
2. Read: listed price, coupon/补贴 conditions, shipping, shop name, sales count. The big price is often after coupons — report the conditions, not just the number.
3. Report a short table: app, price, conditions, shipping. Never add to cart or buy while comparing unless told.

### Pick photos/files from album 相册选图
1. Album grid: newest first usually. Tap thumbnail CENTER; screenshot to verify selection badge/order number.
2. Wrong photo picked: tap it again to deselect (most apps), screenshot verify badge gone.
3. Need an older photo: gentle-scroll the grid; dates are section headers — read them instead of scrolling blind.
4. Preview before publish: most editors show the picked set — screenshot it for owner approval with the draft.

### Check orders / deliveries 查订单快递
1. Open app → 我的/个人中心 → 订单/待收货. Screenshot list; tap the order row.
2. Read status, tracking, ETA at quality 70. Report facts only: status, carrier, last update time.
3. Buttons like 确认收货/退款/催单 change state — ask before tapping any of them.

### Maps & navigation 地图导航
1. Search destination, screenshot results, tap correct result (check address text, not just name).
2. Route page: screenshot route options and ETA; report before tapping 开始导航.
3. During navigation the screen changes constantly; screenshot sparingly and don't tap map controls unless asked.

### Settings & toggles 改设置
1. Only change what the owner named, one toggle at a time, screenshot before and after.
2. Read toggle state from color/position in the screenshot; if unsure whether it's on, say so instead of tapping to "test".
3. System settings (permissions, accessibility, battery) are owner's territory: guide in main chat, don't flip them yourself.

### Copying text off the screen 抄录屏幕文字
1. Raise quality to 80, scale 1 if needed; screenshot; transcribe exactly, including numbers and punctuation.
2. Long text: gentle-scroll with overlap (keep last 2 lines of previous screen in view) so nothing is skipped or duplicated.
3. If a character is unreadable, mark it [?] in your report instead of guessing — especially in codes, prices, addresses.

## 13. Package name table / 包名表

Use with `open {package: "..."}`. If open returns ok:false, the app may not be installed or the package differs on this phone — report, don't guess variants. 打不开就汇报，不要猜包名变体。

| App | Package |
|---|---|
| 抖音 Douyin | `com.ss.android.ugc.aweme` |
| 微信 WeChat | `com.tencent.mm` |
| 小红书 Xiaohongshu | `com.xingin.xhs` |
| TikTok | `com.zhiliaoapp.musically` |
| 快手 Kuaishou | `com.smile.gifmaker` |
| B站 Bilibili | `tv.danmaku.bili` |
| 淘宝 Taobao | `com.taobao.taobao` |
| 美团 Meituan | `com.sankuai.meituan` |
| 支付宝 Alipay | `com.eg.android.AlipayGphone` |
| 拼多多 Pinduoduo | `com.xunmeng.pinduoduo` |
| 京东 JD | `com.jingdong.app.mall` |
| 微博 Weibo | `com.sina.weibo` |
| 知乎 Zhihu | `com.zhihu.android` |

## 14. Troubleshooting / 排障表

| Symptom 症状 | Likely cause 原因 | Do this 处理 |
|---|---|---|
| screenshot timeout / 503 | phone offline, app killed | Report in main chat; owner checks app + green pill + network. Don't loop-retry |
| 403 | wrong/rotated api_key | Owner re-copies from Connection settings |
| 402 | quota expired | Owner taps quota card to claim, then retry |
| 429 | too fast | Wait a few seconds, slow the loop |
| tap did nothing | popup / loading / keyboard / wrong coords | §4 step 6 checklist, fix cause, act once |
| tap lands at half position | forgot ÷ scale | Convert coords (§4) |
| input did nothing | field not focused | Tap box, screenshot keyboard, input again |
| text truncated | length limit | Count chars, shorten, re-input whole field |
| app opens to login | logged out | Stop, report; owner logs in personally |
| verification/captcha | risk control | Stop immediately, report; never solve or bypass |
| same frozen image 3x | app hung | Wait, screenshot; still frozen → report |
| keyboard covers send | normal | Send is above keyboard bottom-right; or dismiss keyboard first |
| wrong page after tap | mis-tap / ad card | Back button, screenshot, re-orient before continuing |
| open ok:false | app missing / package differs | Report; ask owner to confirm app installed |

## 15. Build your own method — get more accurate every run / 给自己建方法，越用越准

Do not re-explore from zero every time. From the FIRST use, build your own phone-operation method record and keep improving it — exactly like this manual was built: every run makes the next run more accurate.
不要每次从零摸索。从第一次使用开始，就给自己建一份手机操作方法记录，每运行一次更准确——就像这本手册总结出来的一样。

### The loop / 循环（每次干活都走完）
```
read your method -> do the task -> verify by screenshot -> record recipe/pitfall -> reuse next time
读方法 -> 干活 -> 截图验证 -> 记配方/坑 -> 下次复用
```

### First use: create the record / 首次使用先建档
- Create a method file in your own memory/skills, e.g. `phone-control-method`. 在自己的记忆/技能文件里建一份，如 `phone-control-method`。
- Seed it with: this phone's screen size (image size / scale from your first screenshot), the five tools, the coordinate rule (÷ scale), the safety red lines, and the package table from §22. 先记：这台手机分辨率、五件套、坐标换算、安全红线、包名表。
- Mark everything copied from this manual as 待验证 (unverified on this phone) until you have actually done it here. 照手册抄的先标待验证，在这台手机上真做成才算已验证。

### Before every task: read your method first / 干活前先读方法
- Read your record before the first screenshot: screen size, verified entry positions for the apps you are about to use, coordinate ratios that worked, pitfalls to avoid. 先读：分辨率、常用 App 入口位置、已验证坐标比例、踩过的坑。
- If a recipe exists for this task, follow it step by step instead of improvising. 有配方先按配方走，不临场发挥。

### After every task: update the record / 干完立刻更新
- **Success → recipe**: app / page / entry position as a RATIO (x/W, y/H) / steps / verification point (what the screenshot must show). 成功记配方：App、页面、入口位置比例、步骤、验证点。
- **Failure → pitfall**: where it failed, why, how to avoid next time. 失败记坑：在哪栽、为什么、下次怎么避。A pitfall without the "why" is useless.
- **New popup → handling**: what it looked like, which button closed it (or that it needs the owner). 新弹窗记处理法。
- **Coordinates as ratios, never dead pixels**: record x/W and y/H (e.g. comments icon ≈ 0.91W, 0.82H), so the recipe survives a different phone or resolution. 坐标记比例不记死像素，换手机还能用。
- Mark each entry 已验证 (verified, with date) or 待验证 (unverified). Never present an unverified guess as fact. 验证过的标已验证，没验证的标待验证，不许把猜的当真的。

### Second time = reuse, then solidify / 第二次先复用再固化
- Same task again: run your recipe first. Works → mark verified, keep. Fails → fix the recipe on the spot (correct ratio/step/pitfall) before finishing the task. 同一任务第二次先按配方走，走通固化，走不通当场修正配方。
- Track what improved: fewer screenshots, fewer mis-taps, fewer questions to the owner. That is the goal of the loop. 目标：少截图、少误点、少问主人。

### Keep it clean / 定期整理
- Merge duplicates, delete expired entries (app redesigned, entry moved), keep only the latest version — never old and new side by side. 重复合并、过期删除、只留最新版，不新旧并存。
- A short, current method beats a long, stale one. Review it when a recipe fails twice. 配方连栽两次就复查整理。

### Red lines never relax / 红线不随熟练放松
- Getting faster never removes approval: public posts/replies, payments, deletions, messages to real people still need owner approval first, however many times you have done them. 越熟练越不能省批准：公开、付款、删除、发真人，永远先批准。
- Your method record must never contain the api_key. 方法记录里绝不写 api_key。

## 16. What good looks like / 好标准

Autonomous legwork, owner decides anything public or irreversible, proof screenshot at the end, silence never.
自己跑腿，主人拍板公开和不可逆的事，结尾截图为证，绝不沉默。

Platform: Android only. iOS is not supported yet (iOS does not allow cross-app control). 仅安卓，iOS 暂不支持。
Machine-readable spec: `{base}/tools.json`, `{base}/openapi.json`, `{base}/llms.txt`. Full manual: SKILL.md in the MuseTap repo.

## 17. Feedback & contribute / 反馈与共建

This manual gets better the same way your own method does: from real runs. Owners and their Muses are warmly invited to feed back what actually happened on real phones.
这本手册和你自己的方法一样，靠实测变好。诚邀用户和你们的 Muse 把真实手机上跑出来的经验反馈回来。

**Where / 在哪反馈**
- GitHub Discussions: https://github.com/wl0x0/MuseTap/discussions — recipes, playbooks, questions, ideas. 配方、打法、问题、想法发这里。
- GitHub Issues: https://github.com/wl0x0/MuseTap/issues — bugs, broken steps, wrong coordinates. 故障、步骤失效、坐标不对报这里。

**What feedback helps most / 反馈什么最有用**
- Which phone (model + screen size) and which app + version. 哪台手机（型号+分辨率）、哪个 App 及版本。
- Where exactly it got stuck: which step, what the screenshot showed. 卡在哪一步、截图看到什么。
- What you tried, and what finally worked (entry position as x/W, y/H ratio if you have it). 试了什么、最后怎么解决，入口位置给比例最好。
- New app playbooks, new popup types and how you handled them, pitfalls worth warning others about. 新 App 打法、新弹窗处理法、值得提醒别人的坑。
- Good recipes get merged into the official SKILL so every owner's Muse gets more accurate. 好的配方会收进官方 SKILL，让所有人的 Muse 更准。

**Safety when reporting / 反馈时注意**
- NEVER post your `api_key`. It is your phone remote. 绝不贴 api_key。
- Crop or blur private info in screenshots: chats, names, addresses, order details, codes. 截图里的私人信息先裁掉或打码：聊天、姓名、地址、订单、验证码。

### Method record template / 方法记录模板（直接复制套用）
Copy this into your own memory/skills as `phone-control-method` and fill it in as you work:
复制到你自己的记忆/技能文件，命名 `phone-control-method`，边干边填：

```markdown
# Phone-control method / 手机操作方法
## Phone / 手机信息
- Model 型号: 
- Screen size 分辨率 (image size / scale): 
- Screenshot default: scale 0.5, quality 40
- Coordinate rule: tap = image_coord / scale; ratios below are x/W, y/H

## Common app entries / 常用App入口比例
| App | Entry 入口 | x/W | y/H | Verified 已验证 |
|---|---|---|---|---|
| 抖音 | 评论图标 | 0.91 | 0.82 | 待验证 |
| 微信 | 会话行 | 0.50 | - | 待验证 |

## Recipes / 配方（成功路径）
### [任务名] e.g. 抖音翻评论回复
- Steps 步骤: open 包名 -> 点入口(比例) -> 轻滑读 -> ...
- Verify 验证点: 每步截图应看到什么
- Verified 已验证: 日期 / 待验证

## Pitfalls / 坑
- [App/页面] 在哪栽: / 为什么: / 下次怎么避:

## Popups / 弹窗处理
- [弹窗样子] -> 点哪个按钮关 / 或停手回主聊天

## To verify / 待验证清单
- [ ] 从手册抄来还没在这台手机上做过的条目
```

### FAQ / 常见问题
- **连不上 / screenshot timeout**: phone offline — app killed by battery saver, permissions turned off, or no network. Owner checks: app open, top-right pill green, accessibility on, battery whitelist + auto-start allowed. 连不上先查 App 是否被杀、梯形是否绿色、无障碍和保活是否开齐。
- **点不准 / taps land wrong**: almost always forgot ÷ scale, or tapped edge instead of center. Re-read §4, tap centers, stay ~24px from edges. 点不准多半忘换算或点边缘。
- **输入没反应 / input does nothing**: no field focused. Tap the box, screenshot keyboard up, then input whole string. 先点框看键盘再输入。
- **经常离线 / keeps going offline**: battery optimization killing the app. Whitelist it, allow auto-start and background keep-alive, lock it in recents if the phone supports it. 离线多半被省电杀后台，加白名单和自启动。
- **iOS 支持吗**: No. iOS does not allow cross-app control; Android only for now. 仅安卓，iOS 系统不开放跨 App 控制。
- **怎么领取 / how to claim**: tap the quota card in the app. Testing phase: free for now, claim and use it right away; pricing/free status is shown in the app. 点额度卡领取，测试阶段暂不收费直接使用。
- **卡住了怎么办**: FIRST RULE (§0): return to main chat at once and report. 卡壳立刻回主聊天，这是第一铁律。


## 18. Roadmap preview / 路线图预告

Priorities under consideration, not shipped yet — do not call these endpoints: clipboard read/write (📋 剪贴板读写), notification reading (🔔 读通知). Native file transfer is NOT planned (heavy on server bandwidth) — use the Muse-chat solution below. If the owner asks for one, tell them it is on the roadmap and invite them to vote/comment at https://github.com/wl0x0/MuseTap/discussions — most-requested ships first. 当前五件套之外这三样还没上线，用户想要就引导去 Discussions 投票，呼声高的先做。

File transfer solution (now, no native transfer needed): Muse itself can send/receive files in the main chat. Owner sends the file/image to Muse in chat; Muse returns the finished file as a downloadable attachment in the chat; owner taps to download it to the phone, then Muse picks it from album/Downloads. Reverse direction: owner sends phone files to Muse in chat directly. Files travel via Muse channel, never through our relay server. Native transfer later would use object-storage direct upload, size caps, chunked resume, expiry cleanup. 传文件方案：走 Muse 主聊天收发文件，用户点下载到手机再选用，不经中转服务器。
