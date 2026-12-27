<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/listeningxl-logo-dark.svg">
    <img src="assets/listeningxl-logo.svg" alt="ListeningXL" width="420">
  </picture>
</p>

<p align="center"><b>Turn a YouTube song or video into a listening game for your English class.</b></p>

<p align="center">
  <a href="https://jeronimovis.github.io/listeningxl/"><b>Open ListeningXL</b></a> &nbsp;|&nbsp;
  <a href="https://jeronimovis.github.io/listeningxl/reference.html"><b>Help, with a game to try</b></a>
</p>

---

The song plays with some words missing and three options on the screen. If your students choose the right one in time, the song never stops. If they need longer, it stops and waits. If they get it wrong, they listen again.

You make the activity in your browser and send it as a link. Students open it on their phones and play. They don't need an account or an app.

## How to make one

1. Paste a YouTube link, or type something and search.
2. Paste the script of the video, with its times. There are links to free sites that give it to you.
3. Click an AI (Claude, Gemini, ChatGPT or DeepSeek). The prompt is copied for you, so paste it and send it.
4. Bring the answer back and press **Make the activity**.
5. Play it once, change anything you want, and send the link.

The [help page](https://jeronimovis.github.io/listeningxl/reference.html) shows each step, and what to do when something goes wrong.

## What it does

- **Songs** play from beginning to end, with a question every 30 seconds or so.
- **Lyrics that correct themselves:** YouTube's automatic lyrics are often wrong. The page looks the song up in [LRCLIB](https://lrclib.net), a free lyrics library, and fixes the words. If the song isn't there, you can paste the lyrics yourself.
- **Spoken videos** (interviews, news, talks, vlogs) become clips. Students hear the whole clip first, then hear it again and answer.
- **Before listening:** the video can also stop before the words, so students guess what comes next.
- **Your own vocabulary:** write the words you want to practise and it looks for them in the video.
- **Slower:** students can hear a difficult part again at 75% speed, or slow down the whole video. The double points are only for normal speed.
- **On the fly:** the options are there while the video plays. If students choose the right one in time, the video doesn't stop, the points count double and the multiplier goes up every time.
- **Points:** if they wait for the video to stop, the multiplier goes up every two right answers. One mistake and it goes back to ×1. A perfect game is a *Flawless victory!* If the video never stopped, it's *Unstoppable!* With a mistake, but more points than a perfect game played by waiting, it's *Spectacular!*
- **Sharing:** students can send a picture of their score, and the exercise, to their friends.
- Works on phones and computers, in dark and light mode.

## Levels

The level changes how long the clips are, how many words are missing and how similar the options sound. Students never see it.

| Level | Clip | Questions in each clip |
|---|---|---|
| A1 | 30 seconds | 3 |
| A2 | 45 seconds | 3 |
| B1 | 1 minute | 4 |
| B2 | 1½ minutes | 4 |
| C1 | 2 minutes | 5 |
| C2 | 2½ minutes | 5 |

## Put it on your own site

Copy these files to any web host. Links you make there use your address.

| File | What it is |
|---|---|
| `index.html` | The whole tool: it makes the activities and plays them |
| `reference.html` | The help page |
| `listeningxl-card.png` | The picture that WhatsApp shows with a link |
| `assets/` | The logo and the icon |

It has to be online, because YouTube often refuses to play in a file opened from your computer.

## Privacy

There's no server and no sign-up. The activity travels inside the link itself, and nobody's answers or scores are collected. The videos come from YouTube, which has its own rules. When you make an activity with a song, your browser sends the title of the video to LRCLIB to find the lyrics. Students' browsers never do.

## Credits

Made by [Jerónimo Visñovezky](https://jeronimov.org), English teacher, with help from Claude. MIT license, so use it, change it and share it.
