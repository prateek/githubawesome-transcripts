# GitHub Trending monthly \#14（2026.12）

[Watch the original video](https://www.youtube.com/watch?v=dhFLjv7ANbw)

Cleaned captions, grouped by video chapter. Caption recognition errors may remain.

## Introduction

[0:00](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=0)

Welcome back to GitHub Awesome. December 2026 has come and gone, so here are 35 of the month's popular projects with my take on each one. Let's get into it.

## freefall

[0:12](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=12)

- https://github.com/walidboulanouar/freefall

Open AAI launched Skydive on December 14th, and three open- source answers to it made this list. Freefall works with OpenAI, Claude, Gemini, or a local model, and it starts acting while you're still talking. That's exciting. And it also makes me nervous because half my sentences change direction in the middle. What worries me more is the fake freef fall sites its readme warns about. An app that can see your screen should only come from the official repo.

## sculta

[0:41](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=41)

- https://github.com/wrong-nebula/sculta

Scula lets an AI agent build 3D parts from a few lines of text, then checks the result for gaps and broken edges. The detail I like is that you pick an edge by name, like top rim, instead of by number. Language models are good with names and terrible at remembering that you meant edge 47. It won't replace a CAD engineer, but for brackets and enclosures, I'd much rather read this than a pile of generated Blender Python.

## rattle

[1:09](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=69)

- https://github.com/anthropics/rattle

Rattle is Anthropic's Rustlike language where the compiler wants proof that your code does what you claimed. Their demo is a verified zlib that they clock at about one and a half times the speed of lib deflate. I've always thought of formal verification as something you pay for in performance. So that result got my attention. The catch is printed at the top of the readme. It's an unmaintained research preview with no security audit.

## blood

[1:37](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=97)

- https://github.com/anomalyco/blood

Blood comes from Anomaly, the team behind Open Code, and it passed 20,000 stars within about a week of release. What sells me is the feedback loop. They say checking a oneline change in a 3.6 6 million line code base takes about 0.2 seconds and an agent that compiles all day feels every second of that. I still wouldn't build a company on it.

## smooth

[2:00](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=120)

- https://github.com/fursonek/smooth

Smooth replaces the Windows 11 taskbar, start menu, and alt tab with floating glass islands all in one native Rust program. I've seen plenty of Windows makeovers that look great in a screenshot and then eat your memory, so skipping the browser engine was the right call. My favorite part is the try command, which runs it beside your normal taskbar and changes nothing.

## NoModem

[2:24](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=144)

- https://github.com/jonathanmuller/NoModem

No modem gets a $5 ESP32S3 onto a 4G network with no modem chip using software alone. This is my favorite hack of the month because I'd have told you it couldn't be done. Please don't read it as a cheap way to put your garden sensor online, though. Transmitting on an operator's frequencies without permission is illegal almost everywhere. So, the project only supports a shielded lab over a cable.

## Game-Anything

[2:51](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=171)

- https://github.com/HKUDS/Game-Anything

Game anything turns a topic you want to learn into a browser game. In one of them, you're the central bank setting interest rates for 12 months. Most educational games are a quiz wearing a costume, and this project clearly knows it because the lesson sits inside the rules. What I can't judge from a demo is whether the generated games teach things correctly. If I were a teacher, I'd play one all the way through before handing it to a class. Open Sky is the second

## opensky

[3:20](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=200)

- https://github.com/saadkamal/opensky

Skydive alternative here and the one I'd hand to someone who doesn't code. The Mac and Windows installers are signed. Voice works right after setup. And on either one, you can keep everything local after a 1.9 GB download. I also like that you can try a couple of commands before giving an account or a key. An app that moves your mouse has a lot of trust to earn, and that's a good way to start.

## humanoit

[3:47](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=227)

- https://github.com/azakhary/humanoit

Humanoid puts face sculpting, hair grooming, and clothing design for 3D characters into one browser tab. Its readme compares that to Metahuman, Ornatrix, and Marvelous Designer, which is a bold list for a solo project. I don't expect it to match all three. What I care about is changing a character's height and checking the sweater still fits without exporting anything.

## WSM

[4:10](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=250)

- https://github.com/mxhm11cr/WSM

WSM stands for Windows Subsystem for Mac OS and it opens Mac apps in their own windows on a PC. Seeing Xcode above a Windows taskbar feels like something you shouldn't be doing and that's the part to think about. Underneath is a Mac OS virtual machine and Apple's terms only allow Mac OS on Apple hardware. So, I'm impressed by the engineering, especially how much setup it hides, but I'd treat it as a curiosity and keep it away from a paid developer account. Ace Music V1

## ACE-Music-V1-Flash

[4:40](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=280)

- https://github.com/ACE-Music/ACE-Music-V1-Flash

Flash writes whole songs on your own computer, up to 10 minutes long, and starts playing before it's finished. The feature that won me over is the editable score. It can write the melody and chords as notation first, so you fix the chorus instead of rolling the whole song. The code is Apache licensed but the model weights have their own community license.

## alma

[5:04](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=304)

- https://github.com/yetone/alma

Alma shows every claude codeex and PI agent you have running as a chat and tells you which one needs you. You can start five agents in a minute then lose half an hour because one of them stopped to ask a yes or no question. Alma lets you answer from your phone for better or worse. I also noticed the repo has a public postmortem folder which makes me trust the project more. Omega is a Typescript framework for agent teams that run for days, survive crashes, and wake up on a

## omega

[5:28](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=328)

- https://github.com/future-agi/omega

schedule. I like that shared budgets and approvals are built in because an agent that never sleeps can also spend money all night. I take the benchmark table slowly. The results are internal and the readme says plainly that no third party has verified them. I respect the disclosure, but I'd test it on one boring weekly job before handing it anything important.

## explainer-video

[5:57](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=357)

- https://github.com/doorlessai/explainer-video

Explainer video gives your coding agent 133 animation templates, many of them inspired by big YouTube channels and renders the video from code. I make videos, so I have mixed feelings. Text and charts come out exact, which AI video models still struggle with. But if everyone picks the same Vox style map, we all end up with the same channel.

## bloodshot

[6:20](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=380)

- https://github.com/anomalyco/bloodshot

Bloodshot is a film studio written in blood from the same team and each film compiles down to a native binary of about 5 megabytes. I love that idea. You get modeling, path tracing, editing, and sound in one code base, and the same code gives you the same pixels every time. It's also version 0.1 of a tool built on a pre-alpha language, so expect breakage from both directions.

## zword

[6:45](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=405)

- https://github.com/sai2fast/zword

Zard is a decompiler built for AI agents, and it claims 13,000 functions in under 8 seconds. Speed is nice, but the labels matter more to me. Every answer says what was read from the file and what was inferred, and that's where a confident model can fool you. Their own local benchmark run puts it ahead of IDPro and GIDRA, and I'd wait for outside results on that.

## DeskDive

[7:10](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=430)

- https://github.com/lymvista/DeskDive

Desk Dive is Skydive alternative number three, and this one is aimed at your coding agent. It's a single Rust binary under 25 megabytes that gives clawed code or codecs eyes and hands on the desktop. The safety design is what I'd copy. Touch your mouse and the automation pauses and risky actions open a confirm box that the agents tools can't click. That second rule sounds obvious, yet it's the first thing I'd check in every tool like this.

## open-ui

[7:39](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=459)

- https://github.com/21ar/open-ui

Open UI collects more than 2,400 interactions from real apps with recordings and design guides your agent can read. AI built interfaces often look fine in a screenshot and feel dead when you touch them. And this goes after that second problem. I'd use it like a sketchbook. Study why a drawer settles the way it does, then build your own. Copying Dolingo's exact animation into your product is different. And this repo's MIT license doesn't make that design yours.

## blood-browser

[8:09](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=489)

- https://github.com/context-dot-dev/blood-browser

Blood browser is a whole browser in a 26 megabyte file written from scratch in blood with no chromium inside. Their crawl of 933 pages used 29 megabytes of memory against a gigabyte for headless Chromium. I appreciate that the readme admits Chrome still wins on some heavy sites. The web is full of strange pages, so I'd keep Chromium around as the fallback, and I'd follow the rules of any site I crawl.

## bob

[8:37](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=517)

- https://github.com/Bndrwe/bob

Bob does the same job as Scalta, so now we have a rivalry. It's a 3D engine for agents in a binary of about 1.2 megabytes, and its benchmarks call out Skulta by name. Bob also goes further into pictures with fur, weather, and falling bricks. I'd pick Sculta for a part I plan to print, and Bob for something I want to look at. With both projects this new, I wouldn't choose either one on a speed chart. Mr. Note puts notes, a whiteboard, databases, and real office files on one canvas. An

## MRNote

[9:04](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=544)

- https://github.com/mrnote-ai/MRNote

all-in-one workspace usually means five average apps sharing a sidebar. So, I came in skeptical. What changed my mind is that a word document and a spreadsheet can sit side by side and both stay editable. The repo publishes the editors and the front end under AGPL, so check what else you'd need before planning to host it yourself. I'd test it with an ugly Word file first.

## spannercg

[9:33](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=573)

- https://github.com/cloudspannerecosystem/spannercg

Spanner CG indexes your company's repos once, stores the code graph in Google Cloud Spanner, and lets every engineer's agent read it. Today, 10 people on a team can pay for 10 agents to rediscover the same codebase, which is a silly way to burn tokens. I think shared context is where team tooling is heading. The cost is that somebody has to own that graph and keep it fresh.

## mcpfs

[9:58](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=598)

- https://github.com/openai/mcpfs

MCPFS is a developer demo from OpenAI that mounts MCP servers as a readonly file system. Tools become shell commands and resources become files you can open. I find this very funny because after all the work on agent protocols, we've arrived back at folders and text. It's also a good idea since models already know their way around a shell. Open AAI says it isn't production ready and should only touch servers you trust. So I'd read it as a sketch.

## quant-trading-math

[10:27](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=627)

- https://github.com/51bodila/quant-trading-math

Quant trading math packs 50 formulas into one repo, each with a plain explanation and a tested Python function. I'd show everyone the strategy check. The same back test gets called promising if you tried one idea and no evidence of edge if it was the best of 50. I'd put that lesson ahead of any formula in there. This is education and not financial advice. Its best use may be talking you out of a bad trading bot.

## tinydroid

[10:53](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=653)

- https://github.com/zhinea/tinydroid

Tiny Droid runs Android apps on your computer without emulating a phone. With one text editor open, they measured 6 megabytes of memory against nearly 3 GB in Android Studios emulator. That's a flattering test, but their average across 84 apps in use is 25 megabytes, which is still absurdly low. Google Play isn't there, so apps that depend on it won't work. Pixel Core teaches your coding agent to make animated pixel art with lighting calculated for every frame

## pixelcore

[11:18](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=678)

- https://github.com/xikhar/pixelcore

instead of painted in. The examples took an agent 1 to two hours each, and I find that reassuring. It looks at the frame, fixes it, and looks again like an artist would. It even lists where its own gallery pieces fall short. For a title card or a looping background, I'd happily let it run over lunch. Simox gives your coding agent a repeatable way

## simbox

[11:44](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=704)

- https://github.com/anshpay/simbox

to reproduce a bug, then prove the fix by checking what the app really stored. Their example is a duplicate charge and it's a perfect choice because the screen can look fine while the database builds someone twice. That's the part I'd use. It can also run Apple simulators on Linux and the readme is blunt that Apple's terms restrict this and your developer account could be at risk. I'd skip that half. Pocket NT runs Windows programs on an Android phone without a virtual machine or root. It loads

## PocketNT

[12:14](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=734)

- https://github.com/everettjf/PocketNT

Microsoft's own DLS and answers the system calls itself, which is a wild thing to attempt. I don't need the Windows version of Libra Office on a Pixel, but I like the idea for an old phone in a drawer. You'll need about 14 GB free and a Windows 11 license. Many programs won't start yet, so go in expecting a science project.

## tern

[12:42](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=762)

- https://github.com/stencil-hq/tern

Turn is a terminal from Stencil Labs with its own Rust interface engine and your session follows you from desktop to phone to browser. I need a reason to care about another new terminal. And here it's persistence. Close the window or reboot and your PES return with their history. I also like that their benchmarks admit Ghosty used less total CPU time in most tests.

## MFlashKV

[13:06](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=786)

- https://github.com/MiniMax-AI/MFlashKV

M Flash KV comes from Miniax and it lets a GPU read and write an SSD directly without the CPU issuing each request. It's the least flashy project here and it could matter a lot if you serve large models because GPU memory is expensive. If you run it, read the warnings twice. By default, it takes over the whole drive controller and writes skip the file system.

## skyfall

[13:29](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=809)

- https://github.com/PycKamil/skyfall

Skyfall is another agent that controls your Mac, but it refuses to use a cloud model at all. The planning, the screen reading, and the speech all run on your machine. Of the four desktop agents in this video, it's the one whose philosophy I like best because my screen shows things I wouldn't email to anyone. It's alpha software. It needs Mac OS 27 on Apple Silicon and the readme says to expect wrong actions.

## covex-neuron

[13:56](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=836)

- https://github.com/Covex-Code/covex-neuron

Kovac Neuron serves a 1.1 trillion parameter Amazon model on a single AWS tranium 2 machine with 16 users. They report the slow-end speed going from about one token per second each to 6.7 during December. I enjoy seeing that kind of progress in public pull request by pull request. The new numbers are preliminary and 6.7 tokens a second is still slow to sit and watch. Wet pixels is the second pixel art skill on this list and it opens with an apology to

## wet-pixels

[14:22](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=862)

- https://github.com/DeadInternetStudios/wet-pixels

pixel artists. Points for honesty. Where Pixel Core leans toward finished scenes, this one cares about game assets. So the same sprite can react to light, weather, and time of day in God. It goes after the small ugly stuff, too, like sliding feet, and flickering outlines.

## cpp-3d-styles

[14:45](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=885)

- https://github.com/petergpt/cpp-3d-styles

C++ 3D styles is a library of 630 looks for short 3D films, each with a six-second clip, a recipe, and the code behind it. C++ is a funny choice for film, but you can change the timing of one movement and leave the rest of the shot alone. Try asking a video model for that. This is the third video from code project on the list, and I think that's the trend to watch. We'll finish with Pixel Perch, which adds a dynamic island to Windows in a 3 megabyte file.

## PixelPerch

[15:10](https://www.youtube.com/watch?v=dhFLjv7ANbw&t=910)

- https://github.com/Rover1218/PixelPerch

Smooth from earlier wants to redo your whole desktop, while Pixel Perch starts with one small pill and leaves everything else off until you ask. I prefer that approach because I can live with it for a week before deciding. It's free on GitHub or $2 in the Microsoft Store if you want a signed install.
