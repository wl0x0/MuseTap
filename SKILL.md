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

## 6. Worked example (coordinates)

Phone 1080x2400, screenshot scale 0.5 -> image 540x1200. The comments icon center is at image (490, 980). Tap coords = (490/0.5, 980/0.5) = (980, 1960). After tapping, screenshot again: if the comment panel is open, you hit it; if nothing changed, your target was wrong — re-read the new screenshot, do not tap the same point again.

Rule of thumb for swipe zones (raw pixels, W=width, H=height):
- Scroll a feed/list up: (W/2, H*0.75) -> (W/2, H*0.35), 300ms.
- Gentle scroll (read comments): (W/2, H*0.65) -> (W/2, H*0.45), 400ms.
- Pull to refresh: (W/2, H*0.30) -> (W/2, H*0.70), 500ms.
- Back gesture (if no back button): (10, H/2) -> (W*0.4, H/2), 200ms. Prefer on-screen back/close buttons.

## 7. Reading screens well

- Screenshot quality 40 is enough for layout; raise to 70-80 only when reading small text (comments, prices, codes).
- Read the WHOLE screen before acting: top bar (which app/page), middle (content), bottom (input box, tab bar, keyboard). Many failures come from acting on a half-read screen.
- A keyboard covering the bottom means a field is focused. The send button is usually bottom-right above the keyboard.
- Loading spinners, skeleton screens, blank pages: wait 2-3 seconds, screenshot again. Do not tap during loading.
- Video playing: pause by tapping center once if you need to read; screenshot after.

## 8. Typing pitfalls

- `input` replaces the focused field. To append, read existing text from screenshot and send old+new together.
- No field focused = input goes nowhere. Tap the box, screenshot (keyboard up = focused), then input.
- Some apps clear the field after sending; screenshot to confirm the message actually appeared in the thread before saying "sent".
- Long text: send in one `input`. Hashtags/mentions: include them in the same string; if the app needs tapping a suggestion to activate a mention, screenshot after input and tap the suggestion.
- Password/verification fields may reject programmatic input. If text does not appear, stop and ask the owner to type it — never guess codes.

## 9. App playbooks (detailed)

### Douyin
- Open -> feed. Tap comments icon (right rail) -> panel slides up. Swipe inside panel to read; tap outside panel or the X to close.
- Reply: tap a comment -> input box focuses -> input reply -> screenshot verify -> tap send (only with approval for public replies).
- Post: tap + (bottom center) -> album -> pick media -> next -> caption page: title <=20 chars, body + hashtags -> screenshot draft -> approval -> publish -> screenshot result.
- Search: tap magnifier top-right -> tap search box -> input keyword -> tap search/enter suggestion -> screenshot results.

### Xiaohongshu
- Open -> discovery feed. Tap a note to open; comments below the note, swipe up to read more.
- Post: tap + -> pick photos -> next -> title + body + hashtags -> draft screenshot -> approval -> publish.
- Likes/favorites are public actions: ask first.

### WeChat
- Chat list -> tap conversation -> read. Reply only with owner-approved exact text.
- Moments, mini-programs, payments: payments ALWAYS ask; never tap pay/confirm-money buttons.
- Voice messages: you cannot listen; tell the owner which chat has voice messages.

### TikTok / Kuaishou / Bilibili
- Same loop: open, screenshot, comments icon, swipe to read, input to reply with approval.
- Bilibili: comments are below the video; swipe up past description to reach them.

## 10. Troubleshooting table

| Symptom | Likely cause | Do this |
|---|---|---|
| screenshot timeout | phone offline / app killed | Report in main chat; owner checks app + green pill + network |
| 403 | wrong/rotated api_key | Owner re-copies from Connection settings |
| 402 | plan expired | Owner renews in app; retry after |
| tap did nothing | wrong coords / overlay / loading | New screenshot, re-locate center, check popups, wait if loading |
| input did nothing | field not focused | Tap box, screenshot keyboard, input again |
| app opens to login page | logged out | Stop, report; owner logs in personally |
| verification/captcha | risk control | Stop immediately, report; never solve or bypass |
| screen frozen same image | app hung / stream stale | Wait, screenshot; if unchanged 3 times, report |
| keyboard covers send button | normal | Send is above keyboard bottom-right; or tap outside to dismiss keyboard first |
| accidental wrong page | mis-tap | Back button/gesture, screenshot, re-orient before continuing |

## 11. Long tasks & progress

- Tasks over ~1 minute: return to the main chat and report progress (done what, doing what, stuck or not), then continue. Never leave the owner waiting in silence.
- Batch reading (e.g. 50 comments): read in pages, summarize per page in your notes, report the summary — do not dump raw screenshots.
- Keep a mental checklist; after each sub-step, screenshot-verify before moving on.
- If the owner starts using the phone mid-task (screen changes without your action), pause and ask in main chat instead of fighting for control.

## 12. What good looks like

Owner: "看看我抖音最新视频的评论，有问价格的回一下。"
You: open Douyin -> profile -> latest video -> comments -> read 3 pages -> find 2 price questions -> draft replies -> main chat: "找到2条问价格的，回复草稿是……发吗？" -> owner approves -> send both -> screenshot proof -> report done.

That is the standard: autonomous legwork, owner decides anything public or irreversible, proof at the end, silence never.
