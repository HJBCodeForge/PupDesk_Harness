# PupDesk Harness

**Your Windows desktop workspace for AI chat, assisted coding and a personal assistant.**

PupDesk Harness by **HJBCodeForge** works with the model you choose, local or
cloud. It gives that model a full set of tools: files, commands, a built-in
browser, connectors, skills, subagents, memory and routines. You approve what
it does. PupDesk also learns from the obvious mistakes your model repeats, and
stops them coming back.

Official compiled releases are **free to use**, including for internal business
use. AI provider charges, if any, are separate.

This repository hosts documentation, release downloads, and issue tracking. The
application source code is proprietary and is not published here.

## Download and install

Visit [Releases](https://github.com/HJBCodeForge/PupDesk_Harness/releases) and
download `PupDesk-Setup-<version>.exe` from the latest release. GitHub source
archives are not installers.

- Platform: Windows, x64.
- Run the installer and choose the installation folder and shortcut options.
- Launch **PupDesk** from the Start menu or desktop shortcut.
- **Updates:** PupDesk 1.29.1 and later offer each new version themselves. Look
  for **New version available: Update** in the top bar, or use
  **Help → Check for updates**. On an older version, close PupDesk and run the
  newer installer. Your chats and settings are kept.
- Uninstall through Windows Settings → Apps. Back up any data you want to keep.

The installer isn't code-signed, so Windows SmartScreen may warn. Each release
includes `SHA256SUMS.txt`; compare the installer hash before running it:

```powershell
Get-FileHash .\PupDesk-Setup-<version>.exe -Algorithm SHA256
```

## First conversation

1. Open Settings and add a provider.
2. For a local model, start your model server (such as Ollama or LM Studio) and
   load a model. For a cloud provider, add your own API key.
3. Pick a model in the message box. PupDesk reads each model's limits and
   prices from the provider.
4. Start a conversation. For coding, choose the project folder and check the
   access setting before allowing changes.

Model downloads and API credits are not included. Local model speed and memory
needs depend on your hardware and model.

## Features

| Capability | What you get |
| --- | --- |
| Local and cloud models | Any OpenAI-compatible API, Anthropic, Ollama, LM Studio and other local servers. An effort picker for models that have one. A backup model can finish the reply when your provider has no credit or can't be reached |
| Chat | One search for chats and commands (Ctrl+K), `/` commands, `@` to add a file, temporary chats, popout windows, photo/PDF/Word attachments, and on-device dictation in 7 languages. Keep typing while PupDesk works, or ask a side question. Unsent text stays in the box, even after a restart |
| Activity and notices | The sidebar shows which chats are working, have a new reply or need you. Windows notices tell you when PupDesk is in the background |
| Learns from mistakes | PupDesk spots the obvious mistakes your model repeats and writes it short lessons. In testing, learned mistakes came back about a quarter less often. See and edit them in Settings → Personalization → Lessons from mistakes |
| Agent tools | Files, commands, web search, the built-in browser, computer use, memory, subagents and code review, with plan mode and an access setting (full, ask first, read-only). The AI can ask you a question when the work depends on your choice |
| Changes | See what a chat changed in your files, line by line, and undo one file or a whole turn |
| Create images, video and music | **Create** in the + menu, with presets and settings that match the chosen model. Any chat model can also make pictures while an image model is set |
| Connectors, skills and plugins | Browse and install from public catalogs, or add your own MCP servers. Comes with browser, docs, GitHub, Word, Excel and PowerPoint tools ready to use |
| Projects | A page per project with its chats, instructions, files, memory and defaults. New project chats start with only the connectors that project uses |
| Routines | Run a prompt on a schedule, once or on demand. Each run opens as its own chat |
| Kibble, your assistant | Direct it from the app or from Slack (messages, files, images and voice messages). Connect Google Calendar and Gmail (read only). Reminders and daily briefings. Step-by-step setup guides for Slack and Calendar |
| Built-in browser and passwords | Chats and Kibble browse in PupDesk's own browser while you watch and take over. A password manager signs in for them; the model never sees the password |
| Cost and usage | What the last call cost, this chat so far, what the next message will cost, and your OpenRouter or DeepSeek balance. Usage shows today, this month, and each provider and model, and warns you near a monthly target |
| Artifacts and documents | Preview generated pages, diagrams and code |

Behavior depends on your provider, model, tools, and settings. AI output can be
incorrect; review generated code and proposed actions.

## Data and privacy

PupDesk stores application data on your PC. API keys and saved passwords are
encrypted with your Windows account. Lessons from mistakes and thumbs ratings
stay on your PC.

Cloud requests send the conversation and included context to your selected
service. Local models run through your own server. Connected tools, MCP
servers, Slack, Google Calendar and Gmail may still communicate externally. Review
each service's policies. Keep API keys private and back up project files before
allowing AI edits.

## Help and feedback

[Open an issue](https://github.com/HJBCodeForge/PupDesk_Harness/issues) for bugs
or feature requests. Include the app version, Windows version, provider/model,
reproduction steps, and expected versus actual behavior. Remove secrets and
personal content from screenshots and logs. For sensitive reports, use the
contact options on [HJBCodeForge](https://hjbcodeforge.com/).

## Support development

If PupDesk Harness helps you, optional contributions support continued
development. [Buy me a coffee](https://buymeacoffee.com/hjbcodeforge). Using
PupDesk does not require a donation.

## License

Copyright © 2026 **HJBCodeForge**. All rights reserved.

PupDesk Harness is proprietary software, not an open-source project. The
[license](LICENSE.txt) permits free use of official compiled releases for
personal and internal business use. It does not grant rights to modify,
redistribute, sell, or publish the application source. Third-party components
retain their own licenses. Share the official releases link with others.
