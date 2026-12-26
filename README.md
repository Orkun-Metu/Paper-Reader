<img src="Reader.svg" width="84" alt="Paper Reader">

# Paper Reader 2.1.0

A PDF reader with chat, translation and text recognition for papers. Version 2 is rewritten in C++ and opens quickly with little memory. It has tabs, a thin toolbar, panels that fold away, highlights, notes, shapes and searchable scans. The menus are in Turkish. Choose English under **Yardım → Ayarlar → Program dili**.

**New in 2.1.0** · The program updates itself when you choose **Yardım → Güncelleme** and never checks on its own. The chat shows how long an answer is taking. The menus are available in English. There are packages for macOS and Linux.

## Download

| Download | Supported desktop | Size | Verify |
| :--- | :--- | ---: | :--- |
| [**Windows setup**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-Windows-Setup.exe) | Windows 10 (1809+) or 11 · x64 | 309 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-Windows-Setup.exe.sha256) |
| [**macOS disk image**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-macOS.dmg) | macOS 15 or newer · Apple silicon | 327 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-macOS.dmg.sha256) |
| [**Linux package**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-Linux.deb) | Ubuntu 22.04 or newer and similar · x86-64 | 356 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-Linux.deb.sha256) |
| [**Linux archive**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-Linux.tar.gz) | Other Linux desktops · x86-64 · glibc 2.35+ | 397 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.0/PaperReader-2.1.0-Linux.tar.gz.sha256) |

[All release files](https://github.com/Orkun-Metu/Paper-Reader/releases/tag/v2.1.0) · [Installation](#installation) · [First paper](#first-paper) · [Uninstall](#uninstall-paper-reader) · [Version 1.0.3](https://github.com/Orkun-Metu/Paper-Reader/releases/tag/v1.0.3)

## Installation

- **Windows** · Double-click the setup file. Version 2 is installed as *Paper Reader 2* next to version 1 and does not change it.
- **macOS** · Open the disk image and copy Paper Reader 2 to Applications.
- **Linux** · Open the .deb file with your software installer, or extract the archive and open *paper-reader*. Keep the accompanying folders together.

No verified publisher signature is provided. Your operating system may warn before opening a package. Check that you trust the download source and compare its SHA-256 checksum before installation.

Use the application downloads above. GitHub's automatically generated source archives on the download page contain the page files only.

## First paper

1. Open a PDF from **Dosya** (File) or drag it into the window. Select a passage to translate it or use the chat panel to ask about the paper.
2. For local summaries and answers, choose **Qwen kur…** (Install Qwen) in the settings. Paper Reader suggests a model for your hardware and checks for an existing installation. If needed it downloads Ollama and the selected model. Allow several GB of free space.
3. Ask **“bunu özetler misin?”** or **“Summarize this paper”**. Click the page links to compare statements with their sources. AI summaries and translations may contain mistakes.

The offline English to Turkish translator is included. Cloud connections are optional. When enabled and approved, questions and relevant excerpts may go to the chosen provider.

### Technical glossary

The 5,033 built-in English–Turkish terms work offline. On first launch the app automatically obtains the original [Demir Çelik Sözlüğü (English–Turkish Technical Dictionary) from Metalurjik](https://www.metalurjik.com/ingilizce-turkce-teknik-sozluk) and verifies its SHA-256 before processing the 71 pages locally. Your papers, selected text and questions are never sent to Metalurjik.

The combined glossary indexes 8,568 terms and aliases. All 3,957 Metalurjik entries are searchable with source page numbers. The reader normalizes spelling and keeps ambiguous entries available for lookup. Open **Glossary** to compare usage and original definitions. Paper Reader and Review Research Studio share the same local supplement.

The dictionary downloads only once per user account on this computer. After a successful import, both apps load the saved terms without contacting Metalurjik. If the first download fails or the saved file is missing or invalid, the apps use the built-in terms and retry on the next launch. **Retry download** and manual PDF import are also available in Glossary. Set PAPER_READER_OFFLINE=1 before launch to skip the glossary download. The Metalurjik PDF and its extracted entries are not redistributed in the installers.

## Use selected text in other apps

Select text in a web article, comment, note or document and press **Ctrl+Alt+Q**. The selection assistant opens with offline Turkish translation. Choose **Explain selection**, **Summarize text**, or ask a question. **Summarize PDF** applies to an attached PDF. Choose the PDF manually when it cannot be detected.

- **Windows** · Keep the tray helper running. Change the shortcut or sign-in preference in Settings. The shortcut supports keyboard or mouse combinations.
- **macOS** · Keep Paper Reader open or minimized. Use **Control+Option+Q** and allow Accessibility access when prompted. You can change the key combination in Settings.
- **Linux** · Keep Paper Reader open or minimized. X11 uses the primary selection. On Wayland, approve the shortcut assigned by the desktop portal. Automatic capture depends on the desktop and its primary selection support. The wl-clipboard utility can help when available.

Protected fields and apps that restrict copying can prevent capture. Open **Selection assistant** and paste text manually if needed. On Windows and macOS, the shortcut can use the system clipboard. Other clipboard tools may retain copies. Windows can check the foreground viewer title to prepare the local model for a PDF. Disable this in Settings if desired.

## Uninstall Paper Reader

Save your work and quit Paper Reader first. Your papers, settings, shared technical glossary and Ollama models stay on your computer.

- **Windows** · Right-click the open-book icon in the notification area and choose **Çıkış** (Exit). In **Settings → Apps → Installed apps**, find **Paper Reader 2** and choose **Uninstall**.
- **macOS** · Move Paper Reader 2 from Applications to the Trash in Finder.
- **Linux** · Remove the package *paper-reader-2* with your software installer, or delete the extracted folder.

**Memory use** · Text-only selections start with the offline translator. Qwen can check technical terms on demand. PDF preloading is skipped when little memory is available. The default idle timeout is 300 seconds. Set **Keep model loaded** to 0 to skip preloading and release the model after each use.
