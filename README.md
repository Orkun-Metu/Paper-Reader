# Paper Reader 1.0.1

Select a passage in a browser, a document or a PDF. Translate it into Turkish, ask a question or summarize the selection. Open a local PDF for a full paper summary. Read a draft as it arrives and follow the final answer's page links to check the evidence.

## Download

| Download | Supported desktop | Size | Verify |
| :--- | :--- | ---: | :--- |
| [**Windows setup**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.1/PaperReader-1.0.1-Windows-Setup.exe) | Windows 10 (1803+) or 11 · x64 | 340 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.1/PaperReader-1.0.1-Windows-Setup.exe.sha256) |
| [**macOS disk image**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.1/PaperReader-1.0.1-macOS.dmg) | macOS 15 or newer · Apple silicon | 309 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.1/PaperReader-1.0.1-macOS.dmg.sha256) |
| [**Linux archive**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.1/PaperReader-1.0.1-Linux.tar.gz) | Linux · x86-64 · graphical desktop | 372 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v1.0.1/PaperReader-1.0.1-Linux.tar.gz.sha256) |

[All release files](https://github.com/Orkun-Metu/Paper-Reader/releases/tag/v1.0.1) · [Installation](#installation) · [First paper](#first-paper)

## Installation

- **Windows** · Close any running copy from the notification area and double-click the setup file. The installer adds Start menu and desktop shortcuts for your user account.
- **macOS** · Open the disk image, copy Paper Reader to Applications and eject the image. Open the application from Applications.
- **Linux** · Extract the entire archive, then open *paper-reader* from the Paper Reader folder. Keep the accompanying folders together. Use a desktop with X11 or XWayland, Xft and fontconfig.

The installers contain readable Python modules. No verified publisher signature is provided. Your operating system may warn before opening a package. Check that you trust the download source and compare its SHA-256 checksum before installation.

Use the application downloads above. GitHub's automatically generated source archives on the download page contain the page files only.

## First paper

1. Choose a PDF from the **File** menu. Select a passage for translation or use the chat panel to ask about the paper.
2. For local summaries and answers, select **Install or use Qwen** during Windows setup or on first launch on macOS and Linux. To add it later, use **Settings → Install Qwen**. Paper Reader suggests a model for your hardware and checks for an existing installation. If needed it downloads Ollama and the selected model. Allow several GB of free space and an internet connection for initial setup. Local generation speed and graphics acceleration depend on the computer and model.
3. Ask **“bunu özetler misin?”** or **“Summarize this paper”**. Review the objective, methods, findings, limitations and conclusion. Click the page links to compare statements with their sources. Scans may need text recognition. AI summaries and translations may contain mistakes.

The offline English to Turkish translator and 5,033-entry technical glossary are included. You can import a compatible Metalurjik glossary PDF locally if you have a copy. Imported entries stay on that computer. Cloud connections are optional. When enabled and approved, questions and relevant excerpts may go to the chosen provider.

## Use selected text in other apps

Select text in a web article, comment, note or document and press **Ctrl+Alt+Q**. The selection assistant opens with offline Turkish translation. Choose **Explain selection**, **Summarize text**, or ask a question. **Summarize PDF** applies to an attached PDF. Choose the PDF manually when it cannot be detected.

- **Windows** · Keep the tray helper running. Change the shortcut or sign-in preference in Settings. The shortcut supports keyboard or mouse combinations.
- **macOS** · Keep Paper Reader open or minimized. Use **Control+Option+Q** and allow Accessibility access when prompted. You can change the key combination in Settings.
- **Linux** · Keep Paper Reader open or minimized. X11 uses the primary selection. On Wayland, approve the shortcut assigned by the desktop portal. Automatic capture depends on the desktop and its primary selection support. The wl-clipboard utility can help when available.

Protected fields and apps that restrict copying can prevent capture. Open **Selection assistant** and paste text manually if needed. On Windows and macOS, the shortcut can use the system clipboard. Other clipboard tools may retain copies. Windows can check the foreground viewer title to prepare the local model for a PDF. Disable this in Settings if desired.

**Memory use** · Text-only selections start with the offline translator. Qwen can check technical terms on demand. PDF preloading is skipped when little memory is available. The default idle timeout is 300 seconds. Set **Keep model loaded** to 0 to skip preloading and release the model after each use.
