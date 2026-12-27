---
name: musetap-phone-control
description: Operate the owner's Android phone via MuseTap API — screenshot, tap, swipe, type, open apps. Use when the owner asks to do anything on their phone (read/reply comments, post to Douyin/Xiaohongshu, check an app).
---

# MuseTap Phone Control

Connect: owner installs MuseTap, grants permissions until green, taps Connection > Copy intro for Muse, pastes base URL + api_key to you. Verify with one screenshot call and show it to the owner.

Tools (POST JSON {base}/v1/{action}, api_key in body):
- screenshot {scale:0.5, quality:40} -> image_b64. Before/after every action.
- tap {x,y} raw pixels = image coords / scale. One tap, then verify.
- swipe {x1,y1,x2,y2,duration_ms:300} scroll.
- input {text} whole string into focused field (tap box first).
- open {package} Douyin com.ss.android.ugc.aweme, WeChat com.tencent.mm, Xiaohongshu com.xingin.xhs.

Loop: screenshot -> target center -> convert coords -> one action -> screenshot -> verify. Popups first. Ask before paying/deleting/messaging real people. Report with screenshot.
Errors: 403 wrong key, 402 expired, 429 slow down, timeout phone offline.
