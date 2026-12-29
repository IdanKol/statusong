<div align="center">

<img src="docs/hero.webp" width="100%" alt="StatuSong: the lyrics of the song you are playing, full screen on a Windows PC, and the same line on a Discord profile with Pro" />

<br/><br/>

<a href="https://github.com/IdanKol/statusong/releases/latest/download/Statusong-Setup.exe"><img src="docs/btn2-download.png" height="52" alt="Download for Windows" /></a>&nbsp;&nbsp;<a href="https://discord.gg/statusong"><img src="docs/btn2-discord.png" height="52" alt="Join the Discord" /></a>&nbsp;&nbsp;<a href="https://statusong.com"><img src="docs/btn2-website.png" height="52" alt="statusong.com" /></a>

<br/>

<a href="https://github.com/IdanKol/statusong/releases/latest"><img src="https://img.shields.io/github/v/release/IdanKol/statusong?style=flat-square&label=latest&color=0071e3&labelColor=1d1d1f" alt="Latest release" /></a>&nbsp;<img src="https://img.shields.io/badge/Windows-10%20and%2011-0071e3?style=flat-square&labelColor=1d1d1f" alt="Windows 10 and 11" />&nbsp;<img src="https://img.shields.io/badge/the%20app-free-0071e3?style=flat-square&labelColor=1d1d1f" alt="The app is free" />

</div>

<br/>

**StatuSong** is a Windows app that shows the lyric you are hearing right now, line by line, in time with the music. In its own window, full screen, or on your desktop: that part is free. With **Pro**, the same line also shows live on your **Discord profile**, so your friends see it too.

It works with Spotify, Apple Music, YouTube and almost anything else that plays music on your PC. No admin rights needed.

<br/>

## Eight layouts. All free.

<img src="docs/layouts.webp" width="100%" alt="The eight StatuSong layouts playing the same song: Cinema, Side by Side, Chat, Kinetic, Immersive, Read Along, Scrolling and Classic" />

<br/>

## Free or Pro

The same song on both. The difference is what you see.

<img src="docs/free-pro.webp" width="100%" alt="Free, $0: the lyrics in the app, line by line. Pro, $7 once: every word lights up, a translation appears under the line, and the line shows on your Discord profile" />

<br/>

| | Free | Pro |
|---|:---:|:---:|
| Live synced lyrics in the app | ✅ | ✅ |
| Eight layouts, full-screen Cinema and one-tap looks | ✅ | ✅ |
| Lyrics on your desktop (Windows 11) | ✅ | ✅ |
| Artist search, your own music videos behind the lyrics, FPS Boost | ✅ | ✅ |
| **Live lyrics on your Discord profile** | | ✅ |
| Translation under every line, in 18 languages | | ✅ |
| Mood Colors, Lyric Scenes and animated backgrounds | | ✅ |
| Word-by-word glow, 19 word effects, text size, lyrics-only view | | ✅ |

Pro is **$7, once**. No subscription, 7-day refund. [Get Pro](https://statusong.com/#pricing)

<br/>

## New in 1.9: Chat

<div align="center">
<img src="docs/chat.webp" width="100%" alt="The Chat layout in the real StatuSong app: lyrics arrive as blue and grey message bubbles, whole lines in Free, word by word in Pro" />
<br/><sub>Your song texts you. Filmed in the app, with the old song Clementine.</sub>
</div>

<br/>

- **Chat:** every line pops in like a text message, with the song card on top and typing dots in the breaks. Free.
- **Word by word** (Pro): the words arrive inside the bubble as they are sung.
- **No lyrics for a song?** The app now tells you why.

<br/>

## Also new, in 1.8

<div align="center">
<img src="docs/looks.webp" width="100%" alt="The real StatuSong app: tapping Party, Vice City and Rainbow changes how the lyrics look" />
<br/><sub>Six looks, one tap. Filmed in the app.</sub>
</div>

<br/>

- **One-tap looks:** Night Drive, Party, Vice City, Minimal, Poster and Rainbow. Save up to eight of your own and send one to a friend as a short code.
- **Surprise me:** a new look for every song.
- **Motion mode:** every line gets its own animation, and the words land one by one.
- **FPS Boost:** start a full-screen game and StatuSong steps aside by itself.
- **Mood Colors** (Pro): sing *love*, *fire* or *night*, and the whole background turns its colour.
- **Try Pro:** 10 seconds of the full Pro look on the song you are playing, 3 times a day, free.

Every update is explained on [statusong.com/news](https://statusong.com/news).

<br/>

## See it in action

<table>
<tr>
<td width="50%"><img src="docs/desktop.webp" width="100%" alt="Lyrics on the Windows desktop, over the wallpaper and under the icons" /></td>
<td width="50%"><img src="docs/mood.webp" width="100%" alt="Mood Colors: the background turns starry blue, pink and orange as the words are sung" /></td>
</tr>
<tr>
<td><b>On your desktop.</b> Over your wallpaper, under your icons. Free, Windows 11.</td>
<td><b>Mood Colors.</b> The words change the background. Pro.</td>
</tr>
<tr>
<td><img src="docs/app-main.jpg" width="100%" alt="The StatuSong app: cover, live lyric and what your friends see" /></td>
<td><img src="docs/app-scenes.jpg" width="100%" alt="Lyric scenes in the app: a neon city, rain on a window, a record player and a fire-coloured screen" /></td>
</tr>
<tr>
<td><b>What your friends see.</b> The card on the left is your Discord profile. Word-by-word light and the Discord part are Pro.</td>
<td><b>Lyric Scenes.</b> A picture that fits the word being sung. Pro.</td>
</tr>
</table>

<br/>

## Download

1. Press **Download for Windows** above, or get `Statusong-Setup.exe` from [Releases](https://github.com/IdanKol/statusong/releases/latest).
2. Run it. It installs in a few seconds.
3. Play a song. The lyrics show up by themselves.
4. Want them on your Discord too? Unlock Pro in the app and press **Allow**.

> The installer is new and not signed yet. If Windows shows a warning, press **More info**, then **Run anyway**.

<details>
<summary><b>Install from the terminal, or check the file first</b></summary>

<br/>

Prefer a command? Both download the latest installer and start it.  
**PowerShell**

```powershell
$ProgressPreference = 'SilentlyContinue'; irm https://github.com/IdanKol/statusong/releases/latest/download/Statusong-Setup.exe -OutFile "$env:TEMP\Statusong-Setup.exe"; Start-Process "$env:TEMP\Statusong-Setup.exe"
```

**CMD**

```bat
curl -L -o "%TEMP%\Statusong-Setup.exe" https://github.com/IdanKol/statusong/releases/latest/download/Statusong-Setup.exe && start "" "%TEMP%\Statusong-Setup.exe"
```

Want to check the file first? Compare its SHA-256 with the one in the [release notes](https://github.com/IdanKol/statusong/releases/latest):

```powershell
(Get-FileHash "$env:TEMP\Statusong-Setup.exe").Hash
```

</details>

<br/>

## Questions

<details>
<summary><b>Which players does it work with?</b></summary>
<br/>

Spotify works best. Apple Music, and music in the browser (YouTube, SoundCloud and others), are in beta. If a song shows up in the Windows media controls, the little player in the volume pop-up, StatuSong sees it. Video titles like *"Artist - Song [Official Video]"* are cleaned up, so the lyrics are found for YouTube too.
</details>

<details>
<summary><b>What if nothing on my PC is playing?</b></summary>
<br/>

Press **Identify a Song** and play it near your mic, and StatuSong names it. Or search for any song and sing along.
</details>

<details>
<summary><b>How does it look on Discord?</b></summary>
<br/>

As a **Listening to StatuSong** card on your profile, or right in your status bubble. You pick, and you can switch any time. Discord always gets the whole line. This part is Pro.

The card needs no token. The status bubble needs your Discord token, and Discord doesn't officially allow using a token this way, so that one is at your own risk.
</details>

<details>
<summary><b>What about my privacy?</b></summary>
<br/>

Your information stays on your computer, and we have no access to it. If you choose the status bubble, your Discord token stays on your PC and goes only to Discord, never to us.
</details>

<br/>

<div align="center">

**Like StatuSong? A star helps other people find it.**

<a href="https://github.com/IdanKol/statusong/stargazers"><img src="https://img.shields.io/github/stars/IdanKol/statusong?style=for-the-badge&logo=github&label=stars&color=0071e3&labelColor=1d1d1f" alt="GitHub stars" /></a>

Made by **iDAN** ([@idan2133](https://discord.gg/statusong) on Discord). Questions, ideas or a refund: [come say hi](https://discord.gg/statusong).

<sub>© StatuSong. All rights reserved. Not affiliated with Spotify, Apple, YouTube or Discord. Lyrics via <a href="https://lrclib.net">LRCLIB</a>. The song shown here is made up for the demo.</sub>

</div>
