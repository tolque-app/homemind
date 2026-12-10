# HomeMind

Chat with AI models **on your own computer**. Your chats and files never leave your device, and HomeMind works without an internet connection.

HomeMind includes [Ollama](https://ollama.com), which runs the AI models, so there is nothing else to install.

## Install (Windows 10 and 11, 64-bit)

1. Open **[Releases](../../releases/latest)** and download `HomeMind-<version>-Setup.exe`.
2. Double-click it.
   Windows may show **"Windows protected your PC"**, because the installer is not digitally signed yet.
   Click **More info**, then **Run anyway**.
3. Open **HomeMind** from the Start menu.

## First steps

- Open **Models** and download a model (this one step needs internet). On a computer with 8 GB of memory, models of about 4B parameters, like `qwen3.5:4b`, work best.
- Start chatting. After that, everything runs offline.
- To let the model read or change your project files, add a folder in the **Workspace** panel. It asks before every change, and replaced files are backed up first.

## Good to know

- Your chats and settings are kept in one file on your computer, `%APPDATA%\app.homemind.desktop\homemind.db`. Nothing is uploaded.
- **Settings → Storage & privacy** shows how much space HomeMind uses. You can delete old chats, file backups or models there, or erase everything.
- Models are stored in `%USERPROFILE%\.ollama\models`, so they are shared with any other Ollama on the computer and are kept if you reinstall HomeMind.
- If Ollama is already running, HomeMind uses it. Otherwise it starts its own copy and stops it when you close HomeMind.
- To uninstall, use **Settings → Apps → Installed apps → HomeMind**.

## Licenses

HomeMind bundles Ollama (MIT License, Copyright (c) Ollama). Its license text is installed with it, in the `ollama` folder of the HomeMind install folder.
