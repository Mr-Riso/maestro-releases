**English** | [العربية](README.ar.md)

# Maestro: all your AI models in one app

Maestro is a free desktop app for Mac and Windows. You write what you want, and Maestro works out what kind of task it is, picks the right model for it, and moves on to the next model by itself when one runs out of credit. Every model works on **the same project folder**, so you never copy your work from one app to another.

## Download

Get the latest version from **[Releases](https://github.com/Mr-Riso/maestro-releases/releases/latest)**.

| Device | File |
| --- | --- |
| Mac with Apple silicon (M1 or newer) | `Maestro_x.y.z_aarch64.dmg` |
| Windows 10 or 11 | `Maestro_x.y.z_x64-setup.exe` |

**Mac, first time:** open the `.dmg` and drag Maestro to Applications. The app isn't signed by Apple yet, so macOS may say it is "damaged". Open Terminal, paste this line and press Enter:

```bash
xattr -cr /Applications/Maestro.app && open /Applications/Maestro.app
```

**Windows, first time:** if a blue "Windows protected your PC" box appears, press **More info**, then **Run anyway**.

After that, Maestro checks for new versions every time it opens. When there is one, a bar appears at the top with **Update now**: one press downloads it, checks its signature, installs it and opens Maestro again.

## What you can do with it

- **Use the models you already have:** sign in once with Claude (Pro or Team), ChatGPT / Codex and Gemini, add free API keys (Gemini, Groq, OpenRouter, DeepSeek and more), or run models on your own computer with Ollama or LM Studio.
- **Let Maestro choose:** it sorts each request (coding, writing, analysis, research, chat, private data) and sends it to the best model for it. Free models go first for everyday chat, so your subscriptions are kept for the work that matters.
- **Never get stuck:** when a model runs out of credit or fails, Maestro carries on with the next one, on the same files, from the same point.
- **One shared project:** Claude Code, Codex and the other agents work directly in the folder you choose. A `MAESTRO.md` file in that folder is their shared memory.
- **Team mode** for big projects: when the plan splits into parts, several builders work at the same time, each in its own copy of the project, and Maestro puts the parts together.
- **Bring your old chats:** from Claude Code, Codex and Gemini CLI on your computer, or from the export file of Claude, ChatGPT and Gemini. All of it is read on your computer.
- **Search everything (⌘K or Ctrl+K):** all your chats, commands, models and settings from one box.
- **Ask from any program:** a shortcut (⌘⇧Space or Ctrl+Shift+Space) opens a small box over whatever you are doing.
- **Edit any message, or ask for another answer:** the old version is kept and you can switch between them.
- **Ready prompts:** type `/` for tools, prompts and skills, and `@` to pick who answers.
- **Compare models:** send one question to three models from different companies and read their answers side by side, then continue with the one you like.
- A **live preview** of pages the models build, **attachments and links**, **skills** and **connectors**.
- **Control it from your Mac, iPad or phone:** leave Maestro running on a strong PC and use the full app from another device, at home or from anywhere (through Tailscale).
- **Sign in with GitHub or Google:** open your repositories and back up your settings to your own Google Drive.
- **Arabic or English** interface, themes and animated backgrounds, including Maestro's studio: Maestro works at his laptop, and conducts the team while one person per model works next to him.

## Getting started

1. Install Maestro and open it. The first time, **Accounts and models** opens by itself.
2. **Your subscriptions:** press **Connect account** next to each subscription you have. Maestro installs the official tool in the background and opens the sign-in page in your browser.
3. **API keys:** paste a key and press **Save and load models**, then choose the models you want.
4. **Local models:** start Ollama or LM Studio, then press **Connect and load models**.

Everything is saved as you go. To switch the interface to English: **Settings → Appearance → Language**.

**A second Claude account (Team):** sign it in once in Terminal with `CLAUDE_CONFIG_DIR=~/.claude-team claude` (on Windows PowerShell: `$env:CLAUDE_CONFIG_DIR="$HOME\.claude-team"; claude`). Make sure your workplace allows using it for your projects.

## Control the PC from your Mac or iPad

1. On the PC: **Settings → Mobile and iPad**, and turn on remote control.
2. Choose **At home** (same Wi-Fi) or **From anywhere** (install Tailscale on both devices with the same account).
3. On the other device, scan the code or open the link. You get the same Maestro, running on the PC.

The **Computer** tab can start Maestro with Windows, keep it running next to the clock, and stop the PC from sleeping while remote control is on.

## Privacy and security

- API keys and sign-in tokens stay on your computer and are never uploaded, not even with Google Drive sync. On the Mac they are kept in an encrypted file that only works on that Mac; on Windows, in Windows Credential Manager.
- Every installer is signed. Maestro checks the signature before it installs an update, and refuses anything that doesn't match.
- Requests marked as private data only go to models on your own devices.
- Commands that agents want to run ask you first, unless you allowed them.

## Use your PC's graphics card from the Mac

1. On the PC, install [Ollama](https://ollama.com/download) and download a model, for example `ollama pull qwen3:14b`.
2. Add a Windows environment variable `OLLAMA_HOST` with the value `0.0.0.0`, then restart Ollama. If the firewall asks, allow **Private networks**.
3. Find the PC's address with `ipconfig` (the **IPv4 Address**, like `192.168.1.20`).
4. In Maestro on the Mac: **Accounts and models → Local models → The PC's graphics card (Ollama)**. Turn it on and enter `http://192.168.1.20:11434/v1` and the model name.

