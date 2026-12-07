# sm-agent

A desktop app that wraps an AI coding agent CLI (currently Claude Code) so a small dev team can handle daily system-maintenance work (customer requests, analysis, replies, work logs) from a single window.

I built it for my own team. It is used daily by our developers and ships updates through CI.

![screenshot](screenshot.png)

## What it does

- **Chat & code mode**: talk to the agent, or point it at a source folder and ask about the code. Supports pasted screenshots and file attachments (Excel, PDF, etc.)
- **Maintenance workflow**: a built-in skill takes a customer request (mail or text), analyzes the code and DB, drafts the reply, and records the work history. Several cases can run in parallel, each with its own progress panel
- **Bots**: create bots with a name, character and job. Tell one "run this every weekday at 9" and it runs on schedule; maintenance or coding work is handed off to the right tab
- **Mail reply drafts**: open a mail and get a reply draft in a side panel, refine it with notes or screenshots, then copy it out
- **Work logging**: builds a daily task draft from the day's work and registers it to the internal project-management system
- **Integrated web tools**: groupware mail, PM system and GitLab in one window, with GitLab to-dos and an in-app issue/feedback form
- **Auto update**: tag a release → CI builds the Windows installer → team apps update themselves

## How it works

- **Electron + Vue 3** desktop app. The main process drives the Claude Code CLI with streaming JSON I/O: sessions, a message queue, approval cards, interrupt-and-send-now, and auto-sleep/resume of idle sessions
- Long-running sub-agent tasks are tracked so analysis survives setting changes and shows a clear status when stopped
- Secrets (passwords, tokens) are stored encrypted with Windows DPAPI
- Releases: annotated git tag → GitLab CI (electron-builder) → update server → in-app update notice with a "what's new" card

## Status

Internal tool, actively developed (v0.6.x). Source is private because it is tied to company systems; this repo is a public overview.
