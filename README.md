# Paper Reader 1.0.0

Open a PDF, translate a selection from English to Turkish and ask a question about the paper. Read a draft as it arrives and follow the final answer's page links to check the evidence.

## Download

| Download | Supported desktop | Size | Verify |
| :--- | :--- | ---: | :--- |
| [**Windows setup**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.0/PaperReader-1.0.0-Windows-Setup.exe) | Windows 10 (1803+) or 11 · x64 | 340 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.0/PaperReader-1.0.0-Windows-Setup.exe.sha256) |
| [**macOS disk image**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.0/PaperReader-1.0.0-macOS.dmg) | macOS 15 or newer · Apple silicon | 308 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.0/PaperReader-1.0.0-macOS.dmg.sha256) |
| [**Linux archive**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.0/PaperReader-1.0.0-Linux.tar.gz) | Linux · x86-64 · graphical desktop | 371 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.0/PaperReader-1.0.0-Linux.tar.gz.sha256) |

[All release files](https://github.com/Orkun-Metu/Paper-Reader/releases/tag/v1.0.0) · [Installation](#installation) · [First paper](#first-paper)

## Installation

- **Windows** · Close any running copy from the notification area and double-click the setup file. The installer adds Start menu and desktop shortcuts for your user account.
- **macOS** · Open the disk image, copy Paper Reader to Applications and eject the image. Open the application from Applications.
- **Linux** · Extract the entire archive, then open *paper-reader* from the Paper Reader folder. Keep the accompanying folders together. Use a desktop with X11 or XWayland, Xft and fontconfig.

The installers contain readable Python modules. No verified publisher signature is provided. Your operating system may warn before opening a package. Check that you trust the download source and compare its SHA-256 checksum before installation.

Use the application downloads above. GitHub's automatically generated source archives on the download page contain the page files only.

## First paper

1. Choose a PDF from the **File** menu. Select a passage for translation or use the chat panel to ask about the paper.
2. For local summaries, install [Ollama](https://ollama.com/download) and a compatible chat model separately. Choose a model in the reader. Local generation speed and graphics acceleration depend on the computer and model.
3. Ask **“bunu özetler misin?”** or **“Summarize this paper”**. Review the objective, methods, findings, limitations and conclusion. Click the page links to compare statements with their sources. Scans may need text recognition. AI summaries and translations may contain mistakes.

The offline English to Turkish translator and 5,033-entry technical glossary are included. You can import a compatible Metalurjik glossary PDF locally if you have a copy. Imported entries stay on that computer. Cloud connections are optional. When enabled and approved, questions and relevant excerpts may go to the chosen provider.

## Windows selection assistant

Select text in a PDF viewer and press **Ctrl+Alt+Q**. The assistant can translate, explain a selection or summarize a linked PDF. If the document is not detected, choose it from the assistant. Change the shortcut, model and startup preference in Settings from the tray icon. The global shortcut and tray assistant are Windows features.

The shortcut may copy the selection through the system clipboard. Clipboard history may retain it. By default the assistant checks the foreground viewer title to prepare a local model when a PDF opens. This can be turned off in Settings.
