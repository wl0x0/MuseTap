<p align="center">
  <img src="logo.png" width="112" alt="MuseTap logo">
</p>

<h1 align="center">MuseTap</h1>

<p align="center"><strong>Muse 可以直接控制手机了</strong></p>
<p align="center"><em>Muse can now directly control your phone.</em></p>

<p align="center">
  <img src="mascot.png" width="720" alt="Muse 吉祥物操控手机 / Muse mascot controlling a phone">
</p>

<p align="center">
  <a href="https://github.com/wl0x0/MuseTap/releases/latest/download/MuseTap.apk"><strong>⬇️ 下载 MuseTap.apk / Download</strong></a>
  ·
  <a href="#ai-接入说明">AI 接入说明</a>
  ·
  <a href="#english">English</a>
</p>

> 🔴 **以往：** Muse 再聪明，一到手机 App 里就没手了，查东西、填表、翻页，最后还得你自己一步步点，等于你成了它的手。
>
> 🟢 **现在：** Muse 直接接入手机，你只说一句，它自己打开 App、点按、滑动、输入，代劳一切操作 😱

✅ 装上 MuseTap，开好无障碍和后台保活
✅ 在连接设置里复制一把 API 密钥，发给 Muse
✅ Muse 自己动手操作手机，一步步替你干完

▪️ **省事打法：** 把本页整段丢给你的 Muse，再附上这句话：

> 「用 MuseTap 接入我的手机，以后手机上的操作你直接代劳」

刷 Muse 的朋友赶快收藏 🔥✨ 往后你的 Muse 就不只是会说，还能直接动手操作手机了 🚀

**关键词 / Keywords:** Muse · AI agent · AI智能体 · 手机控制 · phone control · Android automation · 手机自动化 · accessibility · remote control · AI tools

---

## 它能做什么

MuseTap 在你的 Android 手机上装一个轻量 App，再给你的 AI 一个简单的 HTTP 接口。AI 通过五个动作就能操作整台手机：

| 动作 | 说明 |
|---|---|
| `screenshot` | 截图，看清当前屏幕 |
| `tap` | 点按屏幕任意位置 |
| `swipe` | 滑动 / 拖动 |
| `input` | 向当前输入框填入文字 |
| `open` | 按包名打开任意 App |

典型用法：让 AI 帮你打开 App 查东西、填表单、翻页面、点按钮、回消息——你只管下指令，它自己动手，代劳一切操作，全程不用碰手机。

手机主动连到中转服务器，AI 只需发普通 HTTPS 请求，不需要手机有公网 IP，也不需要你搭任何服务。

## 下载与安装

1. 从 [Releases](https://github.com/wl0x0/MuseTap/releases/latest/download/MuseTap.apk) 下载 `MuseTap.apk`（正式版本号见 Release 标题）。
2. 在手机上打开 APK 安装。系统若提示「未知来源」，按提示允许本次安装即可。
3. 打开 App「MuseTap」。
4. **开启权限**（关键一步）：看 App 右上角的**状态梯形**——
   - 🟨 **黄色梯形** = 权限未开齐。点它，按提示逐项开启：
     - **无障碍**：在「设置 → 无障碍 → 已安装的应用」里找到「MuseTap」并开启（各机型路径略有不同）。截图、点按、滑动、输入都靠它，**不开则 AI 什么都做不了**。
     - **悬浮窗**：允许显示在其他应用上层。
     - **电池白名单**：允许后台运行 / 不受电池优化限制，防止系统杀掉连接。
     - **通知**：允许发送通知。
     - 另外建议在系统管家 / 手机管家里允许本 App **自启动**和**后台保活**，避免息屏后掉线。
   - 🟩 **绿色梯形「已连接」** = 权限齐全、已连上服务器，可以用了。
5. 在「购买 / 兑换」里领 **3 天免费试用**（或兑换已购买的套餐）。
6. 进入「连接设置」，**复制 API 密钥**，发给你的 AI（见下节）。

> 系统要求：Android 11（API 30）及以上（截图功能需要）。只控制你自己的手机，请勿在他人设备上未经同意安装使用。


## English

**Muse can now directly control your phone.**

🔴 Before: Muse could think, plan and code — but the moment a task lived inside a phone app, it had no hands, and you were back to tapping everything yourself.
🟢 Now: Muse connects straight to your phone. You just say what needs doing, and it operates the phone itself 😱

✅ Install MuseTap, enable accessibility and background keep-alive
✅ Copy one API key from Connection Settings and send it to Muse
✅ Muse opens apps, taps, swipes and types on its own, step by step, until it's done

⬇️ Download: https://github.com/wl0x0/MuseTap/releases/latest/download/MuseTap.apk (`MuseTap.apk`)

▪️ The lazy way: paste this page to your Muse, then add:

> "Use MuseTap to connect to my phone, and handle all phone operations for me from now on"

If you follow Muse, bookmark this 🔥✨ Your Muse won't just talk anymore — it can actually operate your phone 🚀

#Muse #AIAgent #AIAgents #GitHub #OpenSource #AItools #Android #Automation

---

## 给 Muse 的介绍（整段复制发给你的 Muse）

```text
Muse，我给你接了一个新能力：MuseTap 手机控制 API。从现在起你能直接操作我的安卓手机，代劳一切操作——翻评论、回复评论、发抖音/小红书、打开任何 App、点按、滑动、输入文字，都不用我动手。

连接信息：
- Base URL：【填 API 地址】
- API 密钥 api_key：【填密钥，形如 pca_xxxx】
- 所有接口 POST + JSON，路径 {Base URL}/v1/{动作}，每个请求带 api_key。

先验证连接：调一次 screenshot，能拿到我手机当前屏幕截图，就说明接通了。把截图发我看，确认你看到的是我的手机，然后等我下指令。
如果截图失败：403 是密钥错，让我回 App 重新复制；超时或手机离线，让我检查 App 是否打开、权限是否都开了、网络是否正常。

五件套接口：
1. screenshot 截图：{"api_key":"...","scale":0.5,"quality":40}，返回 image_b64，解码看屏幕。
2. tap 点按：{"api_key":"...","x":540,"y":1200}
3. swipe 滑动：{"api_key":"...","x1":540,"y1":1800,"x2":540,"y2":600,"duration_ms":300}
4. input 输入：{"api_key":"...","text":"要输入的文字"}
5. open 打开 App：{"api_key":"...","package":"com.tencent.mm"}（抖音 com.ss.android.ugc.aweme，微信 com.tencent.mm，小红书 com.xingin.xhs）

坐标换算（重要）：tap/swipe 用手机原始像素坐标；screenshot 默认 scale=0.5，图上量到的坐标除以 0.5 才是真实坐标。

干活规矩：
- 每一步先截图，看清屏幕再判断，点目标元素中心，一次只做一步。
- 点完再截图验证，没到预期就调整，不要连发一串坐标盲点。
- 弹窗先处理；找不到元素就滑动翻页再找。
- 输入文字先点输入框聚焦，再整段 input，不要逐个点键盘。
- 涉及付款、删除、发送消息给真人，先问我确认再点。
- 任务做完截图给我看结果，一句话汇报做了什么。

记住这个能力，以后我说「帮我在手机上……」，你就直接用 MuseTap 去做，不要再让我自己操作。
```

## AI 接入说明

把下面这一节整段发给你的 AI，它就能学会控制你的手机。

### 基本信息

- **Base URL**：在手机 App「连接设置」里复制（API 地址一栏），下文示例用 `$BASE` 表示。
- **API 密钥（api_key）**：在手机 App「连接设置」里复制，形如 `pca_xxxx...`。每个请求都要带上（放在 JSON body 的 `api_key` 字段，或请求头 `X-Api-Key`）。
- 所有控制接口都是 `POST` + JSON，路径为 `{Base URL}/v1/{动作}`。
- 返回统一为 JSON，`ok: true` 表示成功。

> ⚠️ **api_key 等于你手机的遥控器**：拿到它的人就能看你的屏幕、操作你的手机。只发给你信任的 AI，不要贴到公开场合。

### 五件套接口

以下示例把密钥写成 `YOUR_API_KEY`，替换成你自己的即可。

#### 1. screenshot —— 截图

```bash
curl -X POST $BASE/v1/screenshot \
  -H 'Content-Type: application/json' \
  -d '{"api_key":"YOUR_API_KEY","scale":0.5,"quality":40}'
```

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `scale` | float | `0.5` | 截图缩放比例。`0<scale<1` 时按比例缩小；`scale>=1` 返回原图尺寸 |
| `quality` | int | `40` | JPEG 压缩质量（0–100），越大越清晰、体积越大 |

返回：

```json
{"id": 1, "action": "screenshot", "ok": true, "image_b64": "/9j/4AAQ..."}
```

`image_b64` 是 JPEG 图片的 Base64 编码，解码后即可查看屏幕内容，并读出图片的宽高（换算坐标要用，见下）。

#### 2. tap —— 点按

```bash
curl -X POST $BASE/v1/tap \
  -H 'Content-Type: application/json' \
  -d '{"api_key":"YOUR_API_KEY","x":540,"y":1200}'
```

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `x` / `y` | number | 必填 | 点按位置，**原始屏幕像素坐标**（见坐标系说明） |
| `duration_ms` | int | `60` | 按下持续毫秒数，长按可调大（如 `600`） |

返回：`{"id": 2, "action": "tap", "ok": true}`

#### 3. swipe —— 滑动

```bash
curl -X POST $BASE/v1/swipe \
  -H 'Content-Type: application/json' \
  -d '{"api_key":"YOUR_API_KEY","x1":540,"y1":1800,"x2":540,"y2":600,"duration_ms":300}'
```

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `x1` / `y1` | number | 必填 | 起点，原始屏幕像素坐标 |
| `x2` / `y2` | number | 必填 | 终点，原始屏幕像素坐标 |
| `duration_ms` | int | `300` | 滑动持续毫秒数，越大越慢 |

返回：`{"id": 3, "action": "swipe", "ok": true}`

#### 4. input —— 输入文字

```bash
curl -X POST $BASE/v1/input \
  -H 'Content-Type: application/json' \
  -d '{"api_key":"YOUR_API_KEY","text":"你好，这是 AI 输入的文字"}'
```

| 参数 | 类型 | 说明 |
|---|---|---|
| `text` | string | 要填入的文字 |

注意：先点按输入框让它获得焦点，再调用 `input`。文字会**整体填入**当前焦点输入框（替换已有内容），不是逐字敲键盘。返回 `ok: true` 表示填入成功；若没有焦点输入框，返回 `ok: false`。

#### 5. open —— 打开 App

```bash
curl -X POST $BASE/v1/open \
  -H 'Content-Type: application/json' \
  -d '{"api_key":"YOUR_API_KEY","package":"com.tencent.mm"}'
```

| 参数 | 类型 | 说明 |
|---|---|---|
| `package` | string | App 包名，如微信 `com.tencent.mm`、支付宝 `com.eg.android.AlipayGphone` |

返回 `ok: true` 表示已拉起；App 未安装或无启动入口时返回 `ok: false`。

### 坐标系说明（重要）

- `tap` / `swipe` 用的是**手机原始屏幕像素坐标**，原点在屏幕左上角，x 向右、y 向下。
- 但 `screenshot` 默认 `scale=0.5`，返回的图片只有原图一半大。**在截图上量到的坐标不能直接拿去点，必须换算：**

  ```
  真实坐标 = 截图上量到的坐标 ÷ scale
  ```

  例如 `scale=0.5` 时截图为 540×1200，在图上看到按钮中心在 (270, 600)，点按时要发 `x=540, y=1200`（即各乘 2）。
- 接口不返回屏幕分辨率。需要知道原图尺寸时，用截图图片的宽高除以 `scale` 即可（如 540÷0.5=1080 宽）。
- 想免换算可以传 `"scale":1` 拿原图，但图片体积和传输时间都会变大；日常操作推荐 `scale=0.5` + 换算，看不清小字时再临时提高 `scale` 或 `quality`。

### 错误码

| HTTP 状态 | 含义 | 处理 |
|---|---|---|
| `402` | 额度到期（试用/套餐已过期） | 在 App「购买 / 兑换」里续费或兑换后重试 |
| `503` | 手机离线 | 检查手机开机联网、App 右上角梯形是否为绿色「已连接」、无障碍等权限是否被系统关掉 |
| `429` | 请求过于频繁（限流） | 放慢节奏，稍等几秒再重试，不要连续猛刷截图 |
| `403` | api_key 错误 | 回到 App「连接设置」重新复制密钥 |
| `502` | 手机端执行失败（如无障碍未开启、输入框未聚焦、App 不存在） | 看返回的 `error` 字段；先截图确认当前状态再决定下一步 |
| `504` | 手机响应超时 | 稍后重试；反复超时按 `503` 的方法检查手机连接 |

### 给 AI 的推荐工作流

控制手机时，请严格按这个闭环操作，不要凭想象盲点：

1. **截图**：先 `screenshot`（默认 `scale=0.5`）看清当前在哪个界面。
2. **判断**：在截图上找到目标元素中心坐标，按 `真实坐标 = 图上坐标 ÷ scale` 换算。
3. **点按**：`tap`（或 `swipe` / `input` / `open`）执行一步动作。一次只做一步，不要连发一串坐标。
4. **再截图验证**：动作后等界面稳定（约 0.5–1 秒），重新 `screenshot` 确认是否到达预期界面；没到位就回到第 2 步修正，不要重复盲点同一位置。
5. 循环 1–4 直到任务完成，最后截图确认结果并向用户汇报。

小提示：

- 打开 App 后、页面加载时多等一会儿再截图，避免截到白屏就误判。
- 输入文字前先点输入框聚焦，再 `input`，然后截图确认文字已填入，再点发送/搜索按钮。
- 遇到 `503` 先提醒用户检查手机连接，不要无限重试；遇到 `402` 提醒用户续费。
- 涉及支付、删除、发送消息等不可逆操作，先截图给用户确认再点最后一步。

## 常见问题

**右上角梯形一直是黄色？**
点它逐项开权限。最容易漏的是无障碍（藏在「设置 → 无障碍 → 已安装的应用」里）和电池白名单。全部开齐后梯形变绿、显示「已连接」。

**AI 说手机离线（503）？**
手机关机、断网、App 被系统杀后台都会离线。打开 App 看梯形状态，并把 App 加入电池白名单、允许自启动和后台保活。

**点的位置总是偏？**
多半是忘了换算坐标：截图默认缩小了一半，图上坐标要除以 `scale`（默认乘 2）才是点按坐标。见上文「坐标系说明」。

**怎么停止 AI 控制我的手机？**
关掉 App 的无障碍权限，或直接卸载 App，AI 立即无法再截图和操作。也不要把 api_key 发给不信任的人。

## 价格

中文版（微信支付）：

| 套餐 | 价格 | 说明 |
|---|---|---|
| 3 天试用 | 免费 | 新用户每台设备可领一次，先试再买 |
| 月付 | ¥15 / 月 | 30 天 |
| 年付 | ¥150 / 年 | 相当于 ¥12.5 / 月 |
| 加设备 | ¥5 / 月·台 | 2 台内含，第 3 台起每台加 ¥5 |

English version (USDT payment):

| Plan | Price | Notes |
|---|---|---|
| 3-day trial | Free | Once per device for new users |
| Monthly | $3 / month | 30 days, USDT (BSC/BEP20) |
| Yearly | $30 / year | 365 days, USDT (BSC/BEP20) |

在 App 内「购买 / 兑换」里领取试用或付款开通，付完点「已付款」，核实到账自动开通。App 按系统语言自动切换中英文，中文版只显示微信价格，英文版只显示美元价格。

**International users:** the app switches to English automatically. Buy Monthly $3 USDT or Yearly $30 USDT in-app, scan the QR code shown (or copy the address) and send the exact amount shown, tap "I've paid", and activation is automatic after payment verification.

---

*MuseTap —— Muse 可以直接控制手机了。*

> **平台说明**：MuseTap 目前仅支持 Android。iOS 版暂不支持（iOS 系统不开放跨 App 控制权限）。
