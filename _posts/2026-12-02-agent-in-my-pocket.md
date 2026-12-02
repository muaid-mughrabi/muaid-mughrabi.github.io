---
layout: post
title: Is That an Agent in Your Pocket?
date: 2026-12-02 09:00:00 +0100
description: I turned my phone into a Linux PC that runs a full desktop and Claude Code, without root, and built it with an AI agent.
tags: android linux agents side-project
categories: projects
permalink: /blog/2026/agent-in-my-pocket/
# No thumbnail: the blog list lays it out with Bootstrap classes the v1 theme no longer styles,
# so it renders full width. og_image below still sets the link-preview picture.
og_image: /assets/img/blog/agent-in-my-pocket/banner.jpg
related_posts: false
---

*I turned my phone into a Linux PC that runs a full desktop and Claude Code. It needs no root, and I built it together with an AI agent. The computer I always carry can now do real work.*

<video controls playsinline preload="metadata" poster="{{ '/assets/img/blog/agent-in-my-pocket/video-poster.jpg' | relative_url }}" style="display:block;margin:1.5rem auto;max-width:340px;width:100%;border-radius:12px">
  <source src="{{ '/assets/video/dockstation-demo.mp4' | relative_url }}" type="video/mp4">
</video>
<div class="caption">The 40-second version.</div>

{% include figure.liquid loading="eager" path="assets/img/blog/agent-in-my-pocket/desktop-dark.jpg" alt="The phone's Linux desktop in dark theme at 2560×1440: Brave on the Dockstation GitHub page, a terminal with fastfetch showing the Adreno 740 GPU, and the file manager" class="img-fluid rounded z-depth-1" zoomable=true %}
<div class="caption">The phone's Linux desktop on a 2560×1440 monitor: Brave, a terminal showing the phone's hardware, and the file manager.</div>

## Should I take the laptop?

Every time I leave home I ask myself the same question: should I take the laptop? Most days I don't need it. But sometimes a run fails, a server needs a look, or someone asks me to check something, and then I need a real machine with a terminal, a browser and my tools.

But I already carry a real machine. My phone has a flagship chip, 16 GB of RAM and more storage than my first laptop. Most of the day it sits idle, showing messages and maps. And I'm not unusual: most of us carry far more computing power than we ever put to work. So I wanted to find out how far I could get by treating the phone as the computer and the monitor as just a screen.

This isn't a new idea. Samsung DeX does it, and I saw it working on a friend's phone. But I don't own a Samsung, and Google's own desktop mode has been coming for years. Even where these exist, you get Android apps in windows: a tablet stretched onto a monitor, not the apps I use on my laptop. I wanted a real Linux desktop, and I wanted my coding agent on it.

## Building it with an agent

I asked for features, pinned down bugs and sometimes helped debug them. Claude Code wrote most of the code, driving the phone from my laptop over wireless debugging.

### A real desktop, without root or a VM

Plugging in the monitor gave me Android's hidden desktop mode: a blurry, stretched wallpaper and one app-drawer button, with no taskbar and no way to switch apps. So instead of polishing it, we put a full Debian 13 Linux on the phone. On the monitor it works like a laptop: overlapping windows, snapping, Alt+Tab, and the same desktop apps I use every day.

{% include figure.liquid path="assets/img/blog/agent-in-my-pocket/coding-vscode.jpg" alt="VS Code and htop side by side on the phone's Linux desktop" class="img-fluid rounded z-depth-1" zoomable=true %}
<div class="caption">VS Code editing the Dockstation repo on the phone's ARM CPU, snapped next to htop.</div>

None of this needs root or a virtual machine. Debian runs inside Termux, a Linux terminal app for Android, and shares the phone's own kernel, so it runs close to native speed. Here is how the pieces fit together:

<style>
.dock-diagram{width:100%;height:auto;max-width:760px;display:block;margin:1.5rem auto}
.dock-diagram .d-ink{fill:var(--global-text-color)}
.dock-diagram .d-quiet{fill:var(--global-text-color-light)}
.dock-diagram .d-edge{stroke:var(--global-divider-color)}
.dock-diagram .d-edge-fill{fill:var(--global-divider-color)}
.dock-diagram .d-tint{fill:var(--global-code-bg-color);stroke:var(--global-divider-color)}
.dock-diagram .d-accent-fill{fill:color-mix(in srgb,var(--global-theme-color) 12%,transparent);stroke:var(--global-theme-color)}
</style>
<svg class="dock-diagram" xmlns="http://www.w3.org/2000/svg" font-family="inherit" viewBox="0 0 760 556" role="img" aria-label="One USB-C cable: the phone runs Linux beside Android" font-size="13"><defs><marker id="dock-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" class="d-edge-fill"/></marker></defs><text x="24" y="34" font-size="15" font-weight="600" class="d-ink">One USB-C cable: the phone runs Linux beside Android</text><text x="24" y="56" font-size="11.5" class="d-quiet">Dockstation’s parts, with no root and no virtual machine</text><g><rect x="24" y="80" width="340" height="56" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="36" y="104" font-weight="600" class="d-ink">Monitor, keyboard and mouse</text><text x="36" y="120" font-size="11.5" class="d-quiet">One USB-C cable: picture out, power in</text></g><g><rect x="396" y="80" width="340" height="56" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="408" y="104" font-weight="600" class="d-ink">Phone screen</text><text x="408" y="120" font-size="11.5" class="d-quiet">Stays a normal phone, or becomes the touchpad</text></g><g><rect x="24" y="168" width="712" height="364" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="40" y="192" font-weight="600" class="d-ink">Phone: RedMagic 8 Pro, Android 15, no root</text></g><g><rect x="40" y="208" width="212" height="88" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="52" y="232" font-weight="600" class="d-ink">Dockstation app</text><text x="52" y="248" font-size="11.5" class="d-quiet">Puts Linux or Android</text><text x="52" y="264" font-size="11.5" class="d-quiet">on the monitor; sends</text><text x="52" y="280" font-size="11.5" class="d-quiet">keyboard and touch to Linux</text></g><g><rect x="274" y="208" width="212" height="88" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="286" y="232" font-weight="600" class="d-ink">Termux:X11 app</text><text x="286" y="248" font-size="11.5" class="d-quiet">Shows the Linux desktop</text><text x="286" y="264" font-size="11.5" class="d-quiet">full screen on the monitor</text></g><g><rect x="508" y="208" width="212" height="88" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="520" y="232" font-weight="600" class="d-ink">Android desktop</text><text x="520" y="248" font-size="11.5" class="d-quiet">Android apps on the monitor,</text><text x="520" y="264" font-size="11.5" class="d-quiet">one switch away (Ctrl+Alt+A)</text></g><g><rect x="40" y="320" width="680" height="140" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="56" y="344" font-weight="600" class="d-ink">Termux</text></g><g><rect x="56" y="356" width="200" height="88" rx="8" fill="none" class="d-edge" stroke-width="1.25"/><text x="68" y="380" font-weight="600" class="d-ink">dockstationd</text><text x="68" y="396" font-size="11.5" class="d-quiet">Notices the monitor and</text><text x="68" y="412" font-size="11.5" class="d-quiet">starts the desktop; keeps</text><text x="68" y="428" font-size="11.5" class="d-quiet">services up when busy</text></g><g><rect x="272" y="356" width="432" height="88" rx="8" class="d-accent-fill" stroke-width="2"/><text x="284" y="380" font-weight="600" class="d-ink">Debian 13 under proot</text><text x="284" y="396" font-size="11.5" class="d-ink">XFCE desktop: Brave, VS Code, a terminal, Blender</text><text x="284" y="412" font-size="11.5" class="d-ink">Claude Code and other always-on services</text><text x="284" y="428" font-size="11.5" class="d-ink">GPU through Turnip + Zink on the Adreno 740</text></g><g><rect x="40" y="476" width="680" height="40" rx="8" class="d-tint" stroke-width="1.25"/><text x="380" y="500" text-anchor="middle" class="d-ink">Android’s own Linux kernel and GPU, shared by both sides: no virtual machine</text></g><g fill="none" class="d-edge" stroke-width="1.25"><path d="M380 208V152H194V136" marker-end="url(#dock-arrow)"/><path d="M380 356V296" marker-end="url(#dock-arrow)"/><path d="M146 356V296" marker-end="url(#dock-arrow)"/></g><text x="388" y="184" font-size="11.5" class="d-quiet">picture over USB-C</text><text x="388" y="313" font-size="11.5" class="d-quiet">draws on the X server</text><text x="154" y="313" font-size="11.5" class="d-quiet">monitor plugged in</text></svg>
<div class="caption">How Dockstation's parts connect.</div>

### The agent built a GPU driver

Out of the box, every Linux app on the phone drew everything on the CPU, and nobody ships a GPU driver for this setup. So the agent built one. It compiled Mesa's open-source Turnip driver against Android's own GPU interface, without root, and wired it into Brave and Blender. Now Brave plays a 1080p YouTube video full screen on the 2560×1440 monitor at about 45 frames per second. Blender's EEVEE renders a 1920×1080 test scene on the phone's Adreno 740 in 16.5 seconds.

{% include figure.liquid path="assets/img/blog/agent-in-my-pocket/blender-eevee.jpg" alt="Blender rendering 48 monkey heads in gold, glass, red plastic and steel with EEVEE on the phone's GPU, render time 16.63 seconds" class="img-fluid rounded z-depth-1" zoomable=true %}
<div class="caption">Blender on the phone: EEVEE renders the 1920×1080 test scene on the Adreno 740 in 16.6 seconds (top left).</div>

## Claude Code, always with me

The part that excites me most isn't the monitor. It's that the phone is the one computer I always have on me, so it's the natural home for a coding agent. I've always wanted Claude Code living in my pocket. In the video game Watch Dogs, the main character is a hacker whose phone can take over almost anything nearby: traffic lights, security cameras, other people's phones. That's the feeling I was after: an agent that goes everywhere I go and can reach the devices around me.

Claude Code now runs in the phone's Debian, the same way it would on a laptop. The model is hosted in the cloud, but everything the agent does happens on the phone: the commands it runs, the files it edits, the builds and tests it starts. Debian keeps running with the screen off and nothing plugged in, so I can hand the agent a task and put the phone back in my pocket.

This barely touches the battery, because the phone keeps itself awake only while the agent is busy. Over three hours, Linux and everything running in it used 29 mAh. The screen used 480 mAh in the same period.

It has already earned its place. I've used it to debug many different devices: as long as a device can connect to the phone, the agent can reach it.

## Should you try it?

If your phone runs Android 14 or newer and can output video over USB-C, probably yes. Coding, terminals, SSH, git and documents all run comfortably. The one catch for now: setup needs a computer with adb, Android's debugging tool.

The installation is agent-friendly. [The repo](https://github.com/muaid-mughrabi/dockstation) ships an [`AGENTS.md`](https://github.com/muaid-mughrabi/dockstation/blob/main/AGENTS.md) with step-by-step instructions written for agents, so you can set up Dockstation on your own phone by asking your agent to do it.

The code is on [GitHub](https://github.com/muaid-mughrabi/dockstation) under a non-commercial license. I still take the laptop sometimes. But the compute was in my pocket all along, and more and more, the laptop stays home.

**P.S. No cable needed.** Dockstation can now cast the Linux desktop to a TV over Wi-Fi. Long-press the Dockstation icon, tap **Cast to TV**, and the desktop plays on a Chromecast at 1920×1080 and 30 frames per second, with sound, only about 90 milliseconds behind the phone. That's close enough to real time to work in, and the phone becomes the touchpad and keyboard. Nothing is installed on the TV. The agent took Google's open-source Open Screen sender, patched it to stream a live desktop, and runs it inside Linux on the phone, where it talks to the mirroring receiver every Chromecast already has. Casting doesn't use the phone's USB-C video output at all.

---

### Cite this post

Mughrabi, M. (2026). *Is That an Agent in Your Pocket?* [https://doi.org/10.5281/zenodo.24761583](https://doi.org/10.5281/zenodo.24761583)

```bibtex
@misc{mughrabi2026agent,
  author       = {Mughrabi, Muaid},
  title        = {Is That an Agent in Your Pocket?},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24761583},
  url          = {https://muaid-mughrabi.github.io/blog/2026/agent-in-my-pocket/},
  note         = {Blog post}
}
```
