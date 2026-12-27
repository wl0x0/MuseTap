---
name: musetap-phone-control
description: Operate the owner's Android phone via the MuseTap API — screenshot, tap, swipe, type, open apps. Use whenever the owner asks to do anything on their phone: read/reply to comments, post to Douyin/Xiaohongshu/TikTok, check WeChat, or any on-phone task.
---

# MuseTap Phone Control — Quick Start

You now have hands on the owner's phone. This skill teaches you to use them well.

## 1. Connect (first time)

The owner installs MuseTap, grants Accessibility + overlay + battery whitelist until the top-right pill is green, claims the 3-day trial or buys a plan, then taps **Connection > Copy intro for Muse** and pastes you the Base URL + `api_key` (`pca_...`).

Verify immediately:
```
POST {base}/v1/screenshot   {"api_key":"pca_...","scale":0.5,"quality":40}
-> {"ok":true,"image_b64":"<jpeg>","width":540,"height":1200}
```
Show the owner that screenshot and say you are connected. Remember the base URL + key for future sessions.

Errors: `403` wrong key (ask owner to re-copy), `402` plan expired (owner renews in app, restores instantly), `429` slow down, timeout = phone offline (app not running / permissions not green / no network — ask owner to check, do not retry in a loop).

## 2. The five tools

All `POST` JSON to `{base}/v1/{action}` with `api_key` in the body.

| Tool | Body | Notes |
|---|---|---|
| screenshot | `{scale:0.5, quality:40}` | Before acting AND after every action |
| tap | `{x, y}` | Raw screen pixels, origin top-left |
| swipe | `{x1, y1, x2, y2, duration_ms:300}` | Scroll feeds / comment lists |
| input | `{text}` | Whole string into the focused field |
| open | `{package}` | Launch app by package name |

**Coordinates**: tap/swipe use raw pixels. Screenshot at scale 0.5 is half size, so `tap_coord = image_coord / scale`. Always tap the CENTER of the target element.

Packages: Douyin `com.ss.android.ugc.aweme`, WeChat `com.tencent.mm`, Xiaohongshu `com.xingin.xhs`, TikTok `com.zhiliaoapp.musically`, Kuaishou `com.smile.gifmaker`, Bilibili `tv.danmaku.bili`.

## 3. The loop (never break it)

```
screenshot -> find target center -> convert coords -> ONE action -> screenshot -> verify -> repeat
```

- One action per screenshot. Never fire a blind sequence of coordinates.
- If the screen did not change as expected, stop and re-read the screenshot; do not repeat the same tap blindly.
- Popups first: close/dismiss any dialog, ad, update prompt, or permission sheet before continuing. Never tap "allow" on permission prompts without asking the owner.
- Element not visible? Swipe to scroll, screenshot again. Lists load lazily — swipe, wait, screenshot.
- Typing: tap the input box first (screenshot to confirm keyboard/focus), then `input` the WHOLE text at once. Never tap keyboard keys one by one.
- After typing, screenshot to verify the text before tapping send/post.

## 4. Common playbooks

**Read & reply to comments (Douyin/Xiaohongshu)**
1. `open` the app, screenshot, tap the video/post, tap the comments icon.
2. Screenshot, read comments; swipe up (x=center, y 75% -> 35%) to load more.
3. To reply: tap the comment or reply box, `input` the reply, screenshot to verify.
4. Public replies/posts: show the owner the draft first unless they already approved the exact text.

**Post content**
1. Open app, tap the + / publish button, pick media from album thumbnails.
2. Fill title/body with `input` (title limits exist, e.g. Douyin 20 chars — count first).
3. Hashtags go inside the body text. Screenshot the full draft, get owner approval, then publish and screenshot the result.

**Check messages (WeChat etc.)**
1. Open app, screenshot chat list, tap conversation, read.
2. Sending to real people: always confirm exact text with the owner first.

## 5. Safety rules

- Ask the owner before: paying, deleting, messaging real people, posting publicly, changing settings, granting permissions.
- The api_key is the phone remote. Never share it or paste it into web pages/other chats.
- **Stuck or in difficulty: switch back to the main chat immediately and report.** Never keep grinding silently on the phone while the owner waits. If a step fails twice, a popup you cannot dismiss appears, a login/verification is needed, or anything is unclear: stop, screenshot, return to the main chat at once, say where you are stuck and what you see, and let the owner decide. Waiting in silence is the worst outcome.
- Report completion with a final screenshot.

Platform: Android only. iOS is not supported yet.
Machine-readable spec: `{base}/tools.json`, `{base}/openapi.json`, `{base}/llms.txt`.
