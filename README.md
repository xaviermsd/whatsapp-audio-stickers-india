<div align="center">

<a href="https://github.com/xaviermsd/whatsapp-audio-stickers-india">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/banner-dark.png">
    <img src="docs/brand/banner-light.png" alt="WA Audio Stickers India: proudly Indian, by Worklancio" width="760">
  </picture>
</a>

### A free Chrome extension that makes WhatsApp stickers play sound, from any video, GIF, photo or your own voice.
### Free. Private. Runs in your browser. Proudly made in India.

[![Latest release](https://img.shields.io/github/v/release/xaviermsd/whatsapp-audio-stickers-india?style=for-the-badge&color=d6ff36&labelColor=080808&label=Download)](https://github.com/xaviermsd/whatsapp-audio-stickers-india/releases/latest)
[![MIT licence](https://img.shields.io/badge/licence-MIT-d6ff36?style=for-the-badge&labelColor=080808)](LICENSE)
[![Stars](https://img.shields.io/github/stars/xaviermsd/whatsapp-audio-stickers-india?style=for-the-badge&color=d6ff36&labelColor=080808)](https://github.com/xaviermsd/whatsapp-audio-stickers-india/stargazers)

![Chrome](https://img.shields.io/badge/Chrome-supported-080808?style=flat-square&logo=googlechrome&logoColor=d6ff36)
![Edge](https://img.shields.io/badge/Edge-supported-080808?style=flat-square&logo=microsoftedge&logoColor=d6ff36)
![Brave](https://img.shields.io/badge/Brave-supported-080808?style=flat-square&logo=brave&logoColor=d6ff36)
![No tracking](https://img.shields.io/badge/tracking-none-080808?style=flat-square)
![Made in India](https://img.shields.io/badge/made%20in-India-FF9933?style=flat-square&labelColor=138808)

**English** · [हिंदी](docs/readme/README.hi.md) · [Português](docs/readme/README.pt-BR.md) · [Español](docs/readme/README.es.md) · [Bahasa Indonesia](docs/readme/README.id.md)

**[Download](#install)** · **[How to use](#how-to-use)** · **[What's new](#whats-new)** · **[Changelog](#changelog)** · **[FAQ](#faq)** · **[हिंदी](#hindi)** · **[Worklancio](#worklancio)**

<br>

<img src="docs/media/demo-v14.gif" alt="Demo: a clip is dropped into the panel, cut, captioned and sent as a sticker with sound" width="860">

<br><br>

<a href="https://youtube.com/shorts/cxH-RmL564A"><img src="docs/brand/github-video-preview-57s.jpg" alt="Watch the 57 second WA Audio Stickers India Short on YouTube" width="720"></a>

**[▶ Watch the 57 second Short on YouTube](https://youtube.com/shorts/cxH-RmL564A)**

</div>

---

## ✨ What it does

WA Audio Stickers India adds a small lime tab to **WhatsApp Web**. Click it, drop in a clip, cut the funny part,
add a caption and press **Send**. Your friend gets a sticker that plays its sound when they tap it, on Android,
iPhone and WhatsApp Web.

- 🎬 **Any clip:** MP4, WebM, MOV, GIF, PNG, JPG, MP3, M4A, WAV, OGG.
- 🎙️ **Record right inside WhatsApp:** your voice, or a selfie video.
- ✂️ **Cut on a waveform,** play just that part, speed up, slow down, boomerang, make it louder, fade in and out.
- 🔤 **Captions in Hindi, English or Hinglish,** drawn in a proper Devanagari font.
- 📦 **My stickers library:** save favourites and send them again in one click.
- 🔒 **100% on your computer.** No server, no sign-up, no tracking.

> [!IMPORTANT]
> This is an **unofficial** tool. It is not made by, linked to or approved by WhatsApp or Meta. Read
> [Safe use](#safe-use) before you start.

---

<a id="whats-new"></a>

## 🆕 What's new in our version

We studied the open-source audio sticker tools that exist today (November 2026) and built ours from scratch,
with features none of them have:

| | Feature | Why it matters |
|:-:|---|---|
| 🆕 | **Visual 1:1 crop and zoom** | Drag the lime square over vertical videos or Reels and zoom 1x to 2.5x to remove black bars. |
| 🆕 | **Inline cut player** | Play, Pause and Stop directly under the preview, locked to your trimmed cut. |
| 🆕 | **Smooth and light** | Keeps every frame for smooth playback. Simple clips stay around 480 KB for fast mobile sends, and every sticker fits WhatsApp's 1 MB limit. |
| 🆕 | **Record voice** in the panel | Make a voice sticker in 5 seconds. No file needed. |
| 🆕 | **Record video** with your webcam | Your own reaction sticker, with sound, straight away. |
| 🆕 | **Voice sticker animation** | Plain audio becomes a moving sound wave on a lime card, or over your own photo. |
| 🆕 | **Hindi, English and Hinglish captions** | Bold outlined text in Baloo 2, which has real Devanagari letters. |
| 🆕 | **App in Hindi and English** | Switch with one tap: EN or हिं. |
| 🆕 | **Waveform trim bar** | See the sound, drag two handles, play just that part, or type exact times. |
| 🆕 | **Speed control** 0.5x to 2x | Slow-mo drama or chipmunk comedy. |
| 🆕 | **Boomerang loop** | Plays forward, then backward. |
| 🆕 | **My stickers library** | Up to 60 saved stickers, favourites on top, one-click resend. |
| 🆕 | **Export and import packs** | Share a whole sticker pack with friends as one file. |
| 🆕 | **Live size meter** | See exactly how close you are to WhatsApp's 1 MB limits. |
| 🆕 | **Safety limits built in** | One send at a time, only to the open chat, with a short gap. |
| ✅ | Auto fit to WhatsApp's limits | Quality, frame rate and size are tuned for you so it always sends. |
| ✅ | Sticker pack name and author | Shown under the sticker on your friend's phone (`whatsapp-audio-stickers-india` by default). |

---

<a id="changelog"></a>

## 📋 Changelog

### v1.4.1 - Smooth Stickers Again (30 Nov 2026)

- **Fixed choppy stickers:** v1.4.0 dropped every second frame to hit the 480 KB target, so longer clips played at about 6 fps. Stickers now always keep every frame and only use the smaller size when the clip fits it at full frame rate; otherwise they use up to WhatsApp's 1 MB limit.
- **Smoother short clips:** Restored 20 fps for clips up to 4 seconds and 15 fps up to 8 seconds.

### v1.4.0 - Inline Video Studio, Visual Crop & Budget Optimizer (27 Nov 2026)

- **Visual 1:1 square crop and pan:** Drag the Electric Lime crop box horizontally and vertically over your video or photo, resize with the corner handle or Zoom slider (`1.0x` to `2.5x`) to remove black bars on Shorts and Reels, or click **Center** and **Fit**.
- **Inline trimmed player:** Added Play, Pause, and Stop controls directly below the preview, locked to your trimmed cut (`From` to `To`) with live timestamps.
- **10-second maximum cut:** Caps sticker output at 10 seconds and pre-selects the first 10 seconds on upload so you can slide to the exact moment you want.
- **Smooth auto-focus:** Automatically scrolls Step 3's progress animation and finished sticker into the center of your screen.
- **Budget-friendly compression:** Targets a crisp 480 KB sweet spot for faster sends on mobile data and smaller storage, while falling back up to 1 MB when needed.
- **Default pack identity:** Pre-fills `whatsapp-audio-stickers-india` as the default Pack name and Author.

<details>
<summary><b>Earlier releases (v1.0.0 to v1.3.0)</b></summary>

- **v1.3.0 (27 Nov 2026):** Drop a file anywhere over the panel, one-tap Change/Remove clip, Make another sticker, and branded making progress screen.
- **v1.2.0 (26 Nov 2026):** Waveform trim bar with draggable handles, 30-second sliding view window, Play this part, and exact From/To boxes.
- **v1.1.0 - v1.1.1 (26 Nov 2026):** Smooth GPU-animated panel open/close and draggable lime handle with saved position.
- **v1.0.0 - v1.0.1 (26 Nov 2026):** Clean-room Manifest V3 release with animated WebP + Ogg Opus, voice/webcam recording, Hindi/English UI, Baloo 2 captions, and My stickers library.

</details>

---

<a id="install"></a>

## 📥 Install in 2 minutes

It works on **Chrome, Edge and Brave** on Windows, Mac and Linux (version 116 or newer).

1. **Download** the latest `whatsapp-audio-stickers-india-vX.Y.Z.zip` from
   **[Releases](https://github.com/xaviermsd/whatsapp-audio-stickers-india/releases/latest)**.
2. **Unzip** it (on Windows: right-click, **Extract All**). You get a folder with `manifest.json` inside.
3. Open your browser's extensions page:
   - Chrome: `chrome://extensions`
   - Edge: `edge://extensions`
   - Brave: `brave://extensions`
4. Turn on **Developer mode** (top right in Chrome and Brave, left side in Edge).
5. Click **Load unpacked** and choose that folder (the one that has `manifest.json` directly inside it).
6. A welcome page opens. Done! Pin the extension: click the puzzle icon 🧩, then the pin 📌.

<details>
<summary><b>Show me the welcome page</b></summary>
<br>
<img src="docs/screenshots/welcome.png" alt="Welcome page after install" width="700">
</details>

<details>
<summary><b>Install from the source code (for developers)</b></summary>

```bash
git clone https://github.com/xaviermsd/whatsapp-audio-stickers-india.git
```

Then do steps 3 to 5 above and pick the `extension` folder inside the repo.
</details>

> [!TIP]
> Already had WhatsApp Web open? Reload the tab once after installing, or just click the extension button and we
> reload it for you.

---

<a id="how-to-use"></a>

## 🚀 Make your first sticker

### 1. Open WhatsApp Web and click the lime tab

Open **[web.whatsapp.com](https://web.whatsapp.com)**, open any chat, then click the **lime tab** on the right
edge. You can also click the extension button or press **Alt + Shift + S**.
The same tab closes the panel again, and you can **drag it up or down** to wherever suits you. It remembers the spot.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/00-launcher-dark.png">
  <img src="docs/screenshots/00-launcher-light.png" alt="The lime tab on the right edge of WhatsApp Web" width="860">
</picture>

<table>
<tr>
<td width="50%" valign="top">

### 2. Pick your clip

Drop a video, GIF, photo or audio file on the box, click to choose one, or paste with **Ctrl + V**.

No clip? Press **Record voice** or **Record video** and make one right now (up to 10 seconds).

</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/01-pick-dark.png">
  <img src="docs/screenshots/01-pick-light.png" alt="Pick your clip" width="380">
</picture>
</td>
</tr>
<tr>
<td width="50%" valign="top">

### 3. Cut and style

- Drag the two lime handles on the **waveform** to keep the best part (up to 10 seconds). You can see where the loud bit is.
- Press **Play this part** to hear just that bit, or type exact times in **From** and **To**.
- Pick a **speed**, turn on **Boomerang**, set the **volume**.
- **Make it louder** levels quiet clips. **Soft fade** removes clicks.
- **Frame:** crop to fill the square, or show the whole picture.
- Type a **caption**: `Kya baat hai!` or `क्या बात है!`
- Choose the **emoji tag** WhatsApp shows in sticker search.

</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/02-edit-dark-v14.png">
  <img src="docs/screenshots/02-edit-light-v14.png" alt="Cut and style" width="380">
</picture>
</td>
</tr>
<tr>
<td width="50%" valign="top">

### 4. Make the sticker

Press **Make sticker**. It takes a few seconds, all on your computer. Changed your mind? **Cancel** any time.

The **size meter** shows the picture and sound against WhatsApp's 1,000 KB limits. We lower quality, frame rate
or size by ourselves if needed, so it always fits.

</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/04-ready-dark-v14.png">
  <img src="docs/screenshots/04-ready-light-v14.png" alt="Sticker ready with size meter" width="380">
</picture>
</td>
</tr>
<tr>
<td width="50%" valign="top">

### 5. Send it

- **Send to this chat** sends it to the chat you have open.
- **Send to myself** puts it in your own "You" chat, so you can forward it anywhere from your phone.
- **Save to My stickers** keeps it for next time.
- **Download** saves the `.webp` picture and `.ogg` sound.

Your friend taps the sticker and hears the sound. 🔊

</td>
<td width="50%">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/05-sent-dark-v14.png">
  <img src="docs/screenshots/05-sent-light-v14.png" alt="Sticker sent" width="380">
</picture>
</td>
</tr>
</table>

### In the chat

Stickers arrive like any WhatsApp sound sticker, with the speaker badge on top. Tap to hear it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/00-chat-dark-v14.png">
  <img src="docs/screenshots/00-chat-light-v14.png" alt="Sound stickers made with the extension, sent in a chat" width="860">
</picture>

<sub>Screenshots and demo are from our test chat page (made-up names, sending simulated), using short moments
from the clips credited in <a href="#clip-ideas">Clip ideas</a>.</sub>

---

## 🧭 Feature tour

<details>
<summary><b>📦 My stickers: your saved library</b></summary>
<br>

Save up to 60 stickers. Tap one to hear it, ⭐ to keep it on top, send it again in one click, download it or
delete it. **Export pack** saves them all as one file, and **Import pack** loads a pack a friend sent you.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/06-library-dark-v14.png">
  <img src="docs/screenshots/06-library-light-v14.png" alt="My stickers library" width="380">
</picture>
</details>

<details>
<summary><b>🇮🇳 Hindi app and Hindi captions</b></summary>
<br>

Tap **हिं** in the top corner and every button, tip and error message switches to Hindi. Captions work in
Devanagari, English or a mix of both.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/08-hindi-dark-v14.png">
  <img src="docs/screenshots/08-hindi-light-v14.png" alt="The panel in Hindi" width="380">
</picture>
</details>

<details>
<summary><b>🎙️ Voice stickers (audio only)</b></summary>
<br>

Record your voice or pick an audio file. With no picture, we make a moving sound wave on a lime card for you. Add a
photo (a friend's face works great) and the wave plays on top of it.
</details>

<details>
<summary><b>❓ Help tab and diagnostics</b></summary>
<br>

The Help tab has the steps, the safety notes and a **Diagnostics** button. If sending ever breaks after a WhatsApp
update, copy what it shows into a GitHub issue. It lists which WhatsApp parts we can see and your browser's
abilities. It never includes chats, names or numbers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/07-help-dark.png">
  <img src="docs/screenshots/07-help-light.png" alt="Help tab" width="380">
</picture>
</details>

<details>
<summary><b>🌗 Light and dark mode</b></summary>
<br>

The panel follows WhatsApp Web's theme by itself.
</details>

---

<a id="clip-ideas"></a>

## 🎞️ Clip ideas to try

Looking for funny clips? These YouTube meme compilations are a good place to start. Cut a 2 to 5 second moment,
add a caption and send. Credit and thanks to the channels below.

| Video | Channel |
|---|---|
| [Funny Memes Clip, Top 10+](https://www.youtube.com/watch?v=G3KoTo4ozEw) | [MIX LEARN](https://www.youtube.com/@MIX-LEARN) |
| [Top 20 Memes 2026](https://www.youtube.com/watch?v=YRgBuqH7Ydo) | [MIX LEARN](https://www.youtube.com/@MIX-LEARN) |
| [Top 25+ Indian Memes](https://www.youtube.com/watch?v=ZKjWZAQy_wI) | [MIX LEARN](https://www.youtube.com/@MIX-LEARN) |
| [Funny memes, comedy clip](https://www.youtube.com/watch?v=qgneC9e4EbI) | [MIX LEARN](https://www.youtube.com/@MIX-LEARN) |
| [Top 15+ Meme Clips for Editing](https://www.youtube.com/watch?v=UpvNwUUi1wY) | [MOGAR TiLE](https://www.youtube.com/@MOGARTiLE) |
| [Johnny Lever meme](https://www.youtube.com/shorts/FlZOpS5mJTk) | [STAR MEMER](https://www.youtube.com/@_STAR_MEMER) |
| [Kon hai ye, funny meme](https://www.youtube.com/shorts/YKRQoJDNULU) | [wondercomedy786](https://www.youtube.com/@wondercomedy786) |
| [Top 10 Popular Memes for Editing](https://www.youtube.com/shorts/QSBbGBYe4G8) | [Vivek Fact](https://www.youtube.com/@vivekfact187) |
| [El Risitas laugh, 5 seconds](https://www.youtube.com/watch?v=Jw9H_OdcKC8) | [Cyber Trend](https://www.youtube.com/@cybertrend4774) |

> [!NOTE]
> The extension does not download anything from YouTube. Use clips you are allowed to use, and respect the
> people in them. **Own a clip shown in our demo and want it removed?** Email
> [hello@worklancio.in](mailto:hello@worklancio.in) and we will remove it within 24 hours.

---

<a id="safe-use"></a>

## 🛡️ Safe use and privacy

| ✅ We do | ❌ We never |
|---|---|
| Work only on `web.whatsapp.com` | Read other websites |
| Make stickers on your own computer | Upload your files to any server (we have none) |
| Send only when you click Send | Send in bulk, schedule or automate |
| Send to the open chat or to yourself | Read your chats, contacts or numbers |
| Keep saved stickers in your browser | Track you, show ads or sell data |

**Please use it kindly.** Any add-on for WhatsApp Web carries some risk to your account. Send stickers to people
who know you, one at a time, and never use it for spam. Friends need an up-to-date WhatsApp to hear the sound.

Full details, and how we enforce them with tests: **[SECURITY.md](SECURITY.md)**.

---

<a id="faq"></a>

## 💬 FAQ: WhatsApp audio stickers

Quick answers to what people ask most. More questions below.

<!-- SEO:README-FAQ -->
### What are WhatsApp audio stickers?

WhatsApp audio stickers (also called sound stickers) are animated stickers that play a short sound when you tap them. WA Audio Stickers India lets you make them from any video, GIF, photo or your own voice and send them from WhatsApp Web.

### How do I send a sticker with sound on WhatsApp?

Install the free WA Audio Stickers India extension in Chrome, Edge or Brave, open web.whatsapp.com, click the lime tab, pick or record a clip, press Make sticker, then Send to this chat. Your friend taps the sticker and hears the sound.

### How do I make a WhatsApp sticker with sound from a video?

Open the WA Audio Stickers India panel in WhatsApp Web, drop your video (MP4, WebM or MOV), drag the two handles on the waveform to pick up to 10 seconds, crop or zoom with the lime square, press Make sticker and send it. The video keeps its own sound.

### How do I crop or zoom a vertical video or Reel?

When Crop mode is selected, drag the lime 1:1 square directly over your video to frame it horizontally and vertically, and drag the corner handle or Zoom slider (1x to 2.5x) to remove black bars. Click Center to reset or Fit to show the whole frame.

### Does the preview play only the trimmed part?

Yes. Pressing Play on the preview or clicking the video plays only your selected cut between From and To, with Play, Pause and Stop controls.

### Are stickers optimized for mobile data?

Yes. Short or simple clips come out around 480 KB for fast sends on mobile data. Busier clips keep every frame so they play smoothly, and use up to WhatsApp's 1 MB limit.

### How do I make a voice sticker for WhatsApp?

Press Record voice in the panel, speak, then stop. We turn your voice into a sticker with a moving sound wave, or put it over a photo you choose, ready to send.

### How do I pick the funny part of a clip?

Drag the two lime handles on the waveform, or drag the middle to slide the whole part. Press Play this part to hear it first, or type exact times in From and To.

### Which files can I turn into a sound sticker?

Videos (MP4, WebM, MOV), GIFs, photos (PNG, JPG, WebP) and audio (MP3, M4A, WAV, OGG). You can also record your voice or a selfie video right in the panel.

### Is WA Audio Stickers India free?

Yes. It is completely free and open source under the MIT licence, with no sign-up, no ads and no paid version.

### Is it safe and private?

Yes. Everything is made on your own computer. The extension only asks for storage and web.whatsapp.com, has no server and no tracking, and sends only when you click, one sticker at a time.

### Can I make audio stickers in Hindi?

Yes. You can add captions in Hindi, English or Hinglish, and the whole app can switch to Hindi with one tap.

### Will my friend hear the sound?

Yes, if their WhatsApp is up to date. The sound plays on Android, iPhone and WhatsApp Web when they tap the sticker.

### Does it work on my phone?

It runs on a computer, in WhatsApp Web. Use Send to myself, then forward or star the sticker from your phone to keep it in your sticker tray.

### Why does my sticker have no sound for my friend?

Their WhatsApp needs to be up to date to play sound stickers. If WhatsApp Web itself says it sent the picture without sound, reload WhatsApp Web and send again after a few seconds.

### How do I update to the newest version?

Download the latest zip from GitHub Releases and Extract All, then copy the new files over your existing extension folder (replace all). On chrome://extensions, click the reload button on WA Audio Stickers India and refresh WhatsApp Web. Keep the same folder: Chrome ties your saved stickers to it. Export a pack first as a backup.

### Is this an official WhatsApp tool?

No. It is an unofficial, open-source tool made by Worklancio in India. It is not made by, linked to or approved by WhatsApp or Meta.
<!-- /SEO:README-FAQ -->

#### More questions

<details>
<summary><b>Is it free?</b></summary>
<br>Yes, completely, and open source under the MIT licence. No sign-up, no ads, no paid tier.
</details>

<details>
<summary><b>Will my friend hear the sound?</b></summary>
<br>Yes, if their WhatsApp is up to date. On Android and iPhone the sound plays when they tap the sticker. Older
WhatsApp versions show "this message is not supported" instead.
</details>

<details>
<summary><b>Can I use it on my phone?</b></summary>
<br>Not directly: it is a desktop browser extension for WhatsApp Web. But use <b>Send to myself</b>, then forward
or star the sticker from your phone, and it stays in your phone's sticker tray.
</details>

<details>
<summary><b>Does it work on Firefox or Safari?</b></summary>
<br>Not yet. We need browser features (WebCodecs Opus encoding and page-level content scripts) that today only
Chrome, Edge and Brave have.
</details>

<details>
<summary><b>How long can a sticker be?</b></summary>
<br>Up to 10 seconds. Short clips (2 to 6 seconds) look the sharpest, because WhatsApp limits each sticker to about
1 MB for the picture and 1 MB for the sound.
</details>

<details>
<summary><b>Why does it need WhatsApp Web's internal code?</b></summary>
<br>WhatsApp has no public way to send sound stickers from a computer yet. We use WhatsApp Web's own upload and
send functions, so stickers are end-to-end encrypted like any message. The downside: a WhatsApp update can break
sending until we update. Star the repo to hear about fixes.
</details>

<details>
<summary><b>Can my account get banned?</b></summary>
<br>We built it to behave like a normal person sending a sticker: one at a time, only when you click, only to the
open chat. We have no reports of bans from this kind of use, but WhatsApp does not approve any add-ons, so we
cannot promise anything. Never use it for bulk messages or spam.
</details>

<details>
<summary><b>Where are my saved stickers kept?</b></summary>
<br>In your browser's extension storage, on your computer only. Removing the extension deletes them, so use
<b>Export pack</b> to keep a backup.
</details>

---

<a id="troubleshooting"></a>

## 🛠️ Troubleshooting

<details>
<summary><b>"Manifest file is missing or unreadable"</b></summary>
<br>You picked the outer folder. Open it and pick the folder that has <code>manifest.json</code> directly inside it.
If you downloaded the zip before 27 Nov 2026, download it again: the new zip has no extra folder.
</details>

<details>
<summary><b>I don't see the lime tab</b></summary>
<br>Reload WhatsApp Web (F5). Check the extension is turned on in your extensions page. Wait until your chats have
loaded.
</details>

<details>
<summary><b>"WhatsApp is still loading"</b></summary>
<br>Wait a few seconds after your chats appear, then press Send again.
</details>

<details>
<summary><b>"WhatsApp sent the picture without sound"</b></summary>
<br>Your account may not have sound stickers switched on yet. Reload WhatsApp Web and try again after 10 seconds.
If it keeps happening, open the Help tab, press Diagnostics and send us the result in an issue.
</details>

<details>
<summary><b>"We could not read the sound in this file"</b></summary>
<br>Convert the clip to MP4 or MP3 and try again. Some MKV and AVI files use sound formats browsers cannot read.
</details>

<details>
<summary><b>"Too busy to fit the 1 MB limit"</b></summary>
<br>Cut a shorter part, or choose <b>Show whole picture</b>. Clips with lots of fast movement are bigger.
</details>

<details>
<summary><b>Microphone or camera blocked</b></summary>
<br>Click the camera or lock icon in the address bar on WhatsApp Web, allow the microphone or camera, and try
again.
</details>

<details>
<summary><b>Sending stopped working after a WhatsApp update</b></summary>
<br>Open an <a href="https://github.com/xaviermsd/whatsapp-audio-stickers-india/issues">issue</a> with the
Diagnostics output. Making stickers and downloading them still works while we fix sending.
</details>

---

<a id="how-it-works"></a>

## ⚙️ How it works

```
Your clip
  -> WebAudio cuts it, changes speed and volume, mixes to mono 48 kHz      (extension/lib/audio.js)
  -> WebCodecs encodes Opus, we write the Ogg file by hand (RFC 7845)       (extension/lib/ogg.js)
  -> Canvas draws each frame square, with your caption                     (extension/lib/frames.js)
  -> the browser's WebP encoder makes each frame, we build an animated WebP (extension/lib/webp.js)
     with WhatsApp's sticker info and the sound's SHA-256 inside
  -> quality, frame rate and size are tuned to fit 1 MB                     (extension/lib/builder.js)
  -> WhatsApp Web's own code uploads the sound, then sends the sticker      (extension/wa/sender.js)
     with the sound attached, end-to-end encrypted
```

No libraries, no WebAssembly, no server: only built-in browser features. The whole screen is driven by two small
state machines, see [docs/STATE-MACHINES.md](docs/STATE-MACHINES.md).

<details>
<summary><b>Project map</b></summary>

```text
extension/
  manifest.json        Permissions: storage only, site: web.whatsapp.com only
  background.js        Toolbar button and Alt+Shift+S open the panel
  bridge.js            The only part with extension access: saved stickers, settings, font, logo
  main.js              Starts everything inside WhatsApp Web
  state/               stickerJob.js and recorder.js state machines
  lib/                 ogg, webp, audio, frames, builder, i18n (English and Hindi)
  wa/sender.js         Talks to WhatsApp Web: turns on sound stickers, uploads, sends, cooldown
  ui/                  panel.js (the panel), styles.js, icons.js, store.js
  fonts/               Baloo 2 (SIL Open Font License)
  welcome.html         Shown after install
tests/                 Node tests: state machines, file formats, security guards
dev/                   Test page, screenshots, demo recorder, brand assets, real-WhatsApp check
docs/                  Screenshots, brand files, state machines, logo brief
brand/final/           Designer's original logo files (never edited)
```
</details>

<details>
<summary><b>Develop and test</b></summary>

Needs Node 20 or newer.

```bash
npm install          # only dev tools (Playwright core for screenshots)
npm test             # state machines, Ogg and WebP writers, security guards
npm run dev          # test page at http://localhost:4417/dev/harness.html (sending is simulated)
npm run shots        # README screenshots, light and dark
node dev/demo.mjs    # demo GIF
node dev/extension-check.mjs   # loads the real extension on real web.whatsapp.com (login page)
npm run zip          # release zip
```

Rules we keep: no network calls, no new permissions, no `innerHTML`, no long dashes in any text. The security
tests fail if any of these slip in.
</details>

---

<a id="hindi"></a>

## 🇮🇳 हिंदी में

**WA ऑडियो स्टिकर इंडिया** से आप किसी भी वीडियो, GIF, फ़ोटो या अपनी आवाज़ से **आवाज़ वाले WhatsApp स्टिकर**
बना सकते हैं और सीधे WhatsApp Web से भेज सकते हैं।

1. ऊपर दिए **Releases** से ZIP डाउनलोड करें और अनज़िप करें।
2. Chrome में `chrome://extensions` खोलें, **Developer mode** चालू करें, **Load unpacked** से फ़ोल्डर चुनें।
3. **web.whatsapp.com** खोलें, कोई चैट खोलें, दाईं तरफ़ **लाइम रंग का टैब** दबाएँ।
4. क्लिप चुनें या अपनी आवाज़ रिकॉर्ड करें, हिस्सा काटें, कैप्शन लिखें (हिंदी या Hinglish)।
5. **स्टिकर बनाएँ** दबाएँ, फिर **इस चैट में भेजें**।

ऐप को हिंदी में चलाने के लिए ऊपर **हिं** दबाएँ। सब कुछ आपके कंप्यूटर पर ही बनता है, हम कुछ नहीं देखते।
एक बार में एक स्टिकर, जान पहचान वालों को ही भेजें।

---

## 🤝 Contributing

Ideas, bug reports and pull requests are welcome.

- **Found a bug?** Open an [issue](https://github.com/xaviermsd/whatsapp-audio-stickers-india/issues) with the
  Diagnostics output from the Help tab.
- **Want a feature?** Tell us in an issue first, so we can plan it together.
- **Translating?** Copy the `en` block in `extension/lib/i18n.js`. We would love Gujarati, Marathi, Tamil,
  Telugu, Bengali, Portuguese and Indonesian next.

Please keep the rules from [SECURITY.md](SECURITY.md): no network calls, no new permissions.

---

## 🙏 Credits

- Built from scratch by the **[Worklancio](https://www.worklancio.in)** team. Built by Harsh Prajapati.
- Font: [Baloo 2](https://github.com/EkType/Baloo2) by Ek Type, SIL Open Font License.
- Inspired by the open-source WhatsApp audio sticker community. No code was copied from other projects.

WhatsApp is a trademark of WhatsApp LLC. This project is not affiliated with, made by or endorsed by WhatsApp
or Meta.

---

## ⭐ Star History & Support

If this made your group chat laugh, please **⭐ star the repo** and share it with a friend. Every star helps more people discover the project, and contributions, translations, and bug reports are always welcome.

<div align="center">
  <a href="https://www.star-history.com/?repos=xaviermsd%2Fwhatsapp-audio-stickers-india&type=date&legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=xaviermsd/whatsapp-audio-stickers-india&type=date&legend=top-left&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=xaviermsd/whatsapp-audio-stickers-india&type=date&legend=top-left" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=xaviermsd/whatsapp-audio-stickers-india&type=date&legend=top-left" />
    </picture>
  </a>
</div>

---

<a id="worklancio"></a>

## 💚 Made by Worklancio

<div align="center">

<a href="https://www.worklancio.in/?utm_source=github&utm_medium=readme&utm_campaign=wa-audio-stickers">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/worklancio-on-dark.png">
    <img src="docs/brand/worklancio-on-light.png" alt="Worklancio" width="260">
  </picture>
</a>

### Liked this? We build websites, apps and tools like it for businesses.

WordPress, WooCommerce and Shopify stores, custom web apps and dashboards, Chrome extensions, AI features, SEO
and website care. From India, for clients worldwide.

<a href="https://www.worklancio.in/services?utm_source=github&utm_medium=readme&utm_campaign=wa-audio-stickers"><img src="https://img.shields.io/badge/See%20our%20services-d6ff36?style=for-the-badge&logo=googlechrome&logoColor=080808&labelColor=d6ff36&color=d6ff36" alt="See our services"></a>
<a href="https://wa.me/919898528376?text=Hi%20Worklancio%2C%20I%20saw%20WA%20Audio%20Stickers%20on%20GitHub"><img src="https://img.shields.io/badge/WhatsApp%20us-080808?style=for-the-badge&logo=whatsapp&logoColor=d6ff36" alt="WhatsApp us"></a>
<a href="mailto:hello@worklancio.in?subject=Project%20enquiry%20from%20GitHub"><img src="https://img.shields.io/badge/hello%40worklancio.in-080808?style=for-the-badge&logo=gmail&logoColor=d6ff36" alt="Email hello@worklancio.in"></a>

**If this made you smile, please ⭐ star the repo and share it with a friend.** It helps more people find it.

<sub>Proudly Indian. Made with love by Worklancio. Built by Harsh Prajapati.</sub>

</div>
