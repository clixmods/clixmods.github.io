+++
date = "2026-11-22T10:00:00+01:00"
draft = false
title = "Hoppy"
slug = "hoppy"
subtitle = "App that opens AI from a shortcut, right where you type, and types the answer into the field"
description = "Desktop app that opens a small AI window from a shortcut or a mouse button, right where you’re typing, and types the answer straight into your app. Open source. (Rust, Tauri.)"
tags = [
  "Rust",
  "Tauri",
  "JavaScript",
  "Claude",
  "AI",
  "Desktop app",
  "Open source"
]
category = "projects"
sector = "appsweb-personnel"
featured = false
featuredInCV = false
fmContentType = "project-content-type"
status = "In progress"
image = "/images/projects/hoppy/couverture.webp"
logo = "/images/projects/hoppy/logo.svg"
programming_languages = [ "lang_rust", "lang_javascript", "lang_html", "lang_css" ]
frameworks_engines = [ "fw_tauri" ]
specialties = [ ]
soft_skills = [ ]
tools = [ "tool_claude", "tool_github_actions", "tool_github", "tool_visual_studio_code" ]

[[actions]]
type = "download"
label = "Download"
url = "https://github.com/clixmods/hoppy/releases/latest"
primary = true
fieldGroup = "actions_group"

[[actions]]
type = "github"
label = "Source code"
url = "https://github.com/clixmods/hoppy"
primary = false
fieldGroup = "actions_group"

[[contributors]]
person = "clement-garcia"
roles = [ "Developer", "Designer" ]
fieldGroup = "contributors_group"
+++

# Hoppy

**Hoppy** brings AI to anywhere on your computer. Press a keyboard shortcut or a side mouse button, a tiny window pops up just above the line you’re typing on, you type your request, and the answer is written straight into the field you were in: a chat, an email, a web form, a code editor. No more switching to a browser tab and copy-pasting.

Example: a “Translate to English” profile on your side mouse button. Write your message in any language, press the button, then Enter, and the text lands in English in your field. If some text is selected, it is sent along with the request and replaced by the answer.

It is a personal, **open-source** project (MIT licence), started in November 2026 and still young (version 0.4). It runs on Windows, macOS and Linux, with a few gaps outside Windows.

## What the app does

- **One shortcut per profile.** Each profile bundles instructions, reference files and an AI model, and opens with its own key combo, a single key (F13, Pause…) or a mouse button.
- **Opens where you type**, just above the text cursor, and hands focus back to your app once the answer is in.
- **Types the answer for you**, by pasting it and restoring your clipboard, or by simulating keystrokes.
- **Sees your screen** if you turn it on: a screenshot is sent with your question, so you can ask “what does this error mean?”.
- **Voice dictation**: a mic button writes what you say right into the window (Windows).
- **Chat mode** with per-profile history, for when you’d rather read the answer in the window than insert it.
- **Updates itself** from GitHub, with signed updates that only install when you say so.
- **Respects your data**: no telemetry, your text only goes to the AI you chose, and the access key is kept in the system keychain.

## Technical challenges

**Knowing where you were typing.** To open in the right place and send the answer back, Hoppy remembers the active app and the text cursor position when the shortcut fires, then gives that app focus again before inserting the text. On Windows the cursor position comes from the Win32 API, or from accessibility (MSAA) for browsers and Electron apps that expose it no other way; on macOS and Linux the window opens near the mouse.

**Using a mouse button as a shortcut.** Operating systems only bind global shortcuts to the keyboard. On Windows, Hoppy installs a low-level mouse hook to catch the side buttons and reserve that click for the app.

**Two AI engines.** Hoppy can go through **Claude Code**, using an existing Claude subscription with no key, or the **Anthropic API**, which is faster and uses a key stored in the system keychain. The engine layer is kept separate so other providers can be added later.

**Light and cross-platform.** The app is written in **Rust** with **Tauri**: the interface (plain HTML, CSS and JavaScript, no framework) runs in the system’s own web view instead of bundling a full browser, which keeps size and memory use very low. Windows, macOS and Linux installers are built and published automatically by **GitHub Actions**.

**Built with AI.** Like MC Skin Creator, Hoppy is developed with Claude Code’s help, and is itself an everyday tool to write, translate and code faster.
