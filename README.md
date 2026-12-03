<p align="center">
  <img src="docs/img/banner.jpg" alt="Konpira Fune Fune: a geisha across a dark lacquer table, a red bowl between your hands" width="100%">
</p>

<h1 align="center">Konpira Fune Fune · 金毘羅船々</h1>

<p align="center">
  <b>The geisha hand game</b> · a photoreal rhythm game in your browser<br>
  Sit across the table from her. Keep the beat. Tap, grab or knock, depending on where the bowl is.
</p>

<p align="center">
  <a href="https://konpira.4xs.dev"><img src="https://img.shields.io/badge/遊_Play_now-konpira.4xs.dev-c8372d?style=for-the-badge&labelColor=2a1d17" alt="Play now"></a>
  <a href="https://konpiragame.4xs.dev"><img src="https://img.shields.io/badge/Website-konpiragame.4xs.dev-2a1d17?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  Website in <a href="https://konpiragame.4xs.dev">English</a> · <a href="https://konpiragame.4xs.dev/cs/">Čeština</a> · <a href="https://konpiragame.4xs.dev/ja/">日本語</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/price-free-2ea44f" alt="Free">
  <img src="https://img.shields.io/badge/install-none-2ea44f" alt="No install">
  <img src="https://img.shields.io/badge/platform-phone_·_tablet_·_desktop-blue" alt="Phone, tablet, desktop">
  <img src="https://img.shields.io/badge/website-EN_·_CS_·_JA-blue" alt="English, Czech and Japanese website">
  <img src="https://img.shields.io/badge/vanilla_JS-no_framework-f7df1e?logo=javascript&logoColor=black" alt="Vanilla JS">
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers">
</p>

---

## The party game

*Konpira fune fune, oi ni hokakete shura shu shu shu…*

In the tea houses of Kyoto, geiko and maiko still play **Konpira Fune Fune** with their guests. Two players face each
other across a small table with a bowl on a cushion between them. A shamisen plays the old song from the Kotohira
shrine, and on every beat one of you moves. Tap the bowl, take it, put it back, knock on the cushion — and the song gets
faster and faster until somebody slips.

This game puts you at that table, in first person. She is a pro. You are not, yet.

<p align="center">
  <img src="docs/img/demo.gif" alt="The game playing itself in attract mode" width="280">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/img/night.jpg" alt="In game, night theme" width="280">
</p>

## One rule

Look at the bowl, then move. That's all.

| Where is the bowl? | Your move |
|---|---|
| **On the table** | **Palm** taps it — or **both** to grab it |
| **In her hand** | **Fist** knocks on the cushion |
| **In your hand** | **Palm** puts it back — or **both** to keep it (two beats at most) |

Get it wrong, or late, and a **sakura petal** falls. Three petals — 三, 二, 一 — and the party is over.
She has only one life, but she rarely makes a mistake. When she does, the round is yours.

### Controls

| | Phone & tablet | Keyboard |
|---|---|---|
| Palm | 平 pad, bottom left | `←` |
| Fist | 拳 pad, bottom right | `→` |
| Both | press both pads at once | `↑` or `Space` |

## Every move

Each move is a real video clip, cut so the hit lands exactly on the beat.

<table>
  <tr>
    <td width="20%"><img src="docs/img/move-tap.jpg" alt="Tap"><br><b>Tap</b><br>bowl on the table → palm</td>
    <td width="20%"><img src="docs/img/move-grab.jpg" alt="Grab"><br><b>Grab</b><br>bowl on the table → both</td>
    <td width="20%"><img src="docs/img/move-keep.jpg" alt="Keep"><br><b>Keep</b><br>bowl in your hand → both</td>
    <td width="20%"><img src="docs/img/move-return.jpg" alt="Return"><br><b>Return</b><br>bowl in your hand → palm</td>
    <td width="20%"><img src="docs/img/move-fist.jpg" alt="Knock"><br><b>Knock</b><br>bowl in her hand → fist</td>
  </tr>
</table>

## Faster, and faster

The song starts at **80 BPM**. Every few exchanges a short drum cue warns you, then the tempo jumps by **+8 BPM**,
up to **200 BPM**. Each round you win starts a little quicker than the last. Your petals carry across the whole run,
so every mistake counts.

Not sure what to do? Just open the game and watch: before you press **遊 Tap to play**, she plays a demo against
herself so you can see every move once.

## World leaderboard

When the run ends, sign with **three letters**. No account, no e-mail. You're ranked by rounds won, then by correct
moves, and the earlier score wins a tie. The Worker refuses results the game cannot produce.

## Play full screen

On a phone, add the game to your **Home Screen** (Share → *Add to Home Screen* on iPhone, ⋮ → *Install app* on Android).
It then opens like an app, without the browser bars. The website has a step-by-step walkthrough.

<p align="center">
  <img src="docs/img/rules.jpg" alt="Rules card shown before your first game" width="280">
</p>

## How it's made

**Video sprites**
- Every move is a short AI-generated clip with a locked camera and fixed start and end frames.
- A Python script cuts each clip into a frame sheet where frame 10 is the hit: 20 frames for her, 30 for you.
- Your hand is filmed on a green table, keyed to transparent and drawn over her video. It leans in with the beat,
  curls toward a fist when the bowl is hers, and shrinks as it reaches across the table.

**Runtime**
- One plain `index.html`, no framework, no build step.
- Web Audio clock for the beat, so input timing never drifts. Background music with a mute button.
- Light theme by default, with a Day / Night switch.
- Hosted on **Cloudflare**: static assets, a small **Worker** and a **D1** database for the global score.

## About this repository

This repo holds the public website for Konpira Fune Fune (the `docs/` folder, served at
[konpiragame.4xs.dev](https://konpiragame.4xs.dev) in English, [Czech](https://konpiragame.4xs.dev/cs/) and
[Japanese](https://konpiragame.4xs.dev/ja/)). The game's source code is not published here.
Found a bug or have an idea? [Open an issue](../../issues).

Title lettering: *Gang of Three* by Vic Fieger (freeware).

## Support

If she made you smile (or swear), you can buy her a cup of tea:

<a href="https://ko-fi.com/pavelk"><img src="https://img.shields.io/badge/Ko--fi-Buy_her_a_tea-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>

---

<p align="center">
  © 2026 Pavel Kotyza &lt;kotyza@gmail.com&gt; · <a href="https://4xs.dev">4xs.dev</a> · All rights reserved
</p>
