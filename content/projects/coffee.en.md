+++
date = "2026-11-28T10:00:00+01:00"
draft = false
title = "Coffee"
slug = "coffee"
subtitle = "Windows app that starts your whole work setup in one click, while your coffee brews"
description = "Windows dashboard where each work routine starts its servers, scripts and tools in one click, with live widgets and an AI that can rearrange the board. (Electron.)"
tags = [
  "JavaScript",
  "Electron",
  "Node.js",
  "Claude",
  "AI",
  "Desktop app",
  "Windows"
]
category = "projects"
sector = "appsweb-personnel"
featured = false
featuredInCV = false
fmContentType = "project-content-type"
status = "In progress"
image = "/images/projects/coffee/tableau-de-bord.webp"
logo = "/images/projects/coffee/icone.webp"
programming_languages = [ "lang_javascript", "lang_html", "lang_css" ]
frameworks_engines = [ "fw_electron", "fw_nodejs" ]
specialties = [ ]
soft_skills = [ ]
tools = [ "tool_claude", "tool_github_actions", "tool_github", "tool_visual_studio_code" ]

[[actions]]
type = "github"
label = "Releases page"
url = "https://github.com/clixmods/coffee-releases"
primary = true
fieldGroup = "actions_group"

[[contributors]]
person = "clement-garcia"
roles = [ "Developer", "Designer" ]
fieldGroup = "contributors_group"
+++

# Coffee

**Coffee** starts from a simple idea: by the time your coffee is ready, your whole work setup is running. It is a Windows dashboard where each **routine** (a project, a client, an activity) has its own tab and board of buttons: start your servers and bots, run your scripts, open your tools, watch live numbers, and chat with an AI that works inside the project folder. Turn on your PC, click **Run the routine**, go make a coffee.

The layout borrows from browsers like Arc or Zen Browser: routines are vertical tabs on the left, and whatever they are running (terminals, AI conversations) shows up as nested tabs.

It is a personal project started in late November 2026, still at version 0.1. The app is **free but not open source**, and its interface is in French for now.

{{< figure src="/images/projects/coffee/tableau-de-bord.webp" alt="The Coffee dashboard" caption="A routine: its sections of buttons in the middle, routines as tabs on the left and the AI chat on the right." >}}

## What the app does

- **One routine, one tab.** Each routine has its own color, icon, project folder, notes and AI settings.
- **A board you shape yourself.** Sections and cards move and resize by drag and drop on a grid; right-click anything for its options.
- **Run the routine in one click**: starts the services, runs the scripts one after the other, then sends the AI prompts.
- **Many kinds of actions**: a server or bot to keep running (with an on/off switch, live terminal and a check that it responds), a script that ends, a shortcut to an app, website or folder, an AI prompt, the project’s GitHub pull requests and builds, a note, or a widget.
- **Live widgets.** Any script that prints numbers becomes a card that refreshes itself and shows how they moved since yesterday. Coffee ships one that tracks a mod’s downloads on Modrinth, CurseForge, Nexus Mods and GitHub.
- **An AI that edits the board.** Each routine has a Claude Code chat in the project folder; it knows Coffee’s configuration, so “add a button that starts the dev server” just works.
- **Split view**: drag a terminal or a conversation beside the board, on the left, right or bottom.
- **Light and dark themes**, a window tint per routine, start with Windows and automatic updates.

## Technical challenges

**Keeping programs running and knowing they work.** A dev server can crash, or be started from somewhere else. Coffee manages each service as a tracked process with its own terminal, and can check a port or URL to know whether it responds, even when Coffee didn’t start it.

**A configuration the AI can edit.** The whole board (routines, actions, layout) lives in a readable `coffee.json` file that Coffee reloads on the fly. That is what lets Claude Code change the board on request; the AI’s tool permissions are asked in the chat (once or always).

**Widgets with no dependencies.** A widget is just a command that prints JSON. Coffee runs it on a schedule, keeps one snapshot per day and works out the change. A JavaScript widget runs with the Node.js built into the app, with nothing to install.

**A tested desktop app.** Coffee is built with **Electron** (Node.js for the system side, plain HTML, CSS and JavaScript for the interface, terminals with xterm.js). Unit tests cover the configuration, processes, AI and widgets, a smoke test starts the real app to check it renders without errors, and the Windows installer is built by **GitHub Actions**.

**Built with AI.** Like Hoppy and MC Skin Creator, Coffee is developed with Claude Code’s help.
