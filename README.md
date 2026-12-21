# Zen Chick Rescuer · 熊猫馋鸡

A small browser game about rescuing chicks from hanging cages, with help from a panda in a Santa hat.

**Play it:** https://makemaigame.com

Works on phones, tablets and computers. Nothing to install.

## How to play

- **Swipe or tap** a hanging cage to set the chick free. On a computer, click or drag with the mouse.
- Each round lasts **60 seconds**. Your rescued total carries over from round to round.
- Each chick is worth **1 point**. Free several in quick succession for a **combo** with bonus points.
- The panda wanders along the bottom and sometimes rescues a chick for you.
- You can also chop the Christmas trees in the background. They grow back.

## Power-ups

Glowing orbs float by during a round. Tap one to use it.

| Orb | What it does |
| --- | --- |
| 🌈 **Rainbow** | Frees every chick on screen at once, plus a +3 bonus. |
| 🐾 **Crazy Panda** | For 10 seconds the panda grows lots of paws and opens every cage it can reach, which is the bottom 45% of the screen. |
| ☁️ **Happy Cloud** | For 7 seconds a cloud floats in and pulls the chicks up to it. The panda rides the cloud and takes a break from rescuing. |

## Buttons (top right)

| Button | What it does |
| --- | --- |
| **Load Panda** | Use your own panda picture. |
| **Load Birds** | Use your own pictures of a bird in a cage (up to 3). |
| **Load Flying** | Use your own 4 pictures of a bird flapping, shown when a chick flies away. |
| 🌐 **中文 / EN** | Switch between Chinese and English. |
| 🔊 | Turn sound on or off. |
| ↻ | Start again from Round 1. |

### Using your own drawings

- Draw on a **plain white background**. The game removes the white around your drawing automatically.
- Any picture size works; the game resizes it.
- Your pictures stay on your own device. They are not uploaded anywhere, and they reset when you reload the page.

## Language

The game is in **Simplified Chinese and English**. It opens in Chinese; tap the 🌐 button to switch. Your choice is remembered on that device.

## For developers

- The whole game is one file, `index.html`. The default pictures are in `assets/`.
- To run it on your computer, serve this folder with any static web server (for example `python3 -m http.server`) and open the address it prints. Opening `index.html` directly may not load the pictures.
- The site is hosted on Cloudflare. Merging to `main` publishes it; each pull request gets its own preview address. `wrangler.jsonc` holds the Cloudflare settings and `.assetsignore` lists files kept off the public site.

---

## 中文说明

一款小小的网页游戏：和戴着圣诞帽的熊猫一起，把笼子里的小鸟救出来。

**开始游戏：** https://makemaigame.com

手机、平板和电脑都能玩，无需安装。

### 玩法

- **滑动或点击**悬挂的鸟笼，放飞小鸟。电脑上用鼠标点击或拖动。
- 每回合 **60 秒**，解救总数会累计到下一回合。
- 每只小鸟 **1 分**。连续快速解救可以触发**连击**，获得额外加分。
- 熊猫在下方散步，偶尔会帮你救一只。
- 背景里的圣诞树也可以砍，之后会重新长出来。

### 道具

回合中会飘来发光的球，点击即可使用。

| 道具 | 效果 |
| --- | --- |
| 🌈 **彩虹闪光** | 一次解救屏幕上所有小鸟，并额外加 3 分。 |
| 🐾 **疯狂熊猫** | 10 秒内熊猫长出许多小爪子，打开它够得着的所有鸟笼（屏幕下方 45% 的范围）。 |
| ☁️ **快乐云朵** | 7 秒内云朵飘来，把小鸟吸上去。熊猫坐在云上休息，这段时间不帮忙。 |

### 按钮（右上角）

| 按钮 | 作用 |
| --- | --- |
| **上传熊猫** | 换成你自己的熊猫图片。 |
| **上传小鸟** | 换成你自己的笼中小鸟图片（最多 3 张）。 |
| **上传飞翔帧** | 换成你自己的 4 张小鸟拍翅膀的图片，小鸟飞走时播放。 |
| 🌐 **中文 / EN** | 切换中文和英文。 |
| 🔊 | 开关音效。 |
| ↻ | 从第 1 回合重新开始。 |

### 使用自己的画

- 请画在**纯白色背景**上，游戏会自动去掉周围的白色。
- 图片大小不限，游戏会自动缩放。
- 图片只保存在你自己的设备上，不会上传；刷新页面后恢复为默认图片。

### 语言

游戏支持**简体中文和英文**，默认中文；点击 🌐 按钮即可切换，设备会记住你的选择。
