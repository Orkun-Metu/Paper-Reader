<img src="Reader.svg" width="84" alt="Paper Reader">

# Paper Reader

A PDF reader with chat, translation and text recognition for papers. Version 2 is rewritten in C++ and opens quickly with little memory. It has tabs, a thin toolbar, panels that fold away, highlights, notes, shapes and searchable scans. Choose English or Turkish during setup. You can change the interface language under **Help → Settings** or **Yardım → Ayarlar → Program dili**.

**Windows · 2.1.4**  |  **macOS and Linux · 2.1.3**

Select a provider once, then choose the connection and model. For ChatGPT, the reasoning list shows only levels supported by that model. The chat button displays your selection.

The setup wizard is available on Windows, macOS and Linux. Choose a recommended Qwen model, change OCR preferences and add optional API keys. You can reopen the wizard from **Yardım → Kurulum sihirbazı** (Help → Setup wizard).

## Download

| Download | Supported desktop | Size | Verify |
| :--- | :--- | ---: | :--- |
| [**Windows setup · 2.1.4**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Windows-Setup.exe) | Windows 10 (1809+) or 11 · x64 | 309 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.4/PaperReader-2.1.4-Windows-Setup.exe.sha256) |
| [**macOS disk image · 2.1.3**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.3/PaperReader-2.1.3-macOS.dmg) | macOS 15 or newer · Apple silicon | 328 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.3/PaperReader-2.1.3-macOS.dmg.sha256) |
| [**Linux package · 2.1.3**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.3/PaperReader-2.1.3-Linux.deb) | Ubuntu 22.04 or newer and similar · x86-64 | 355 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.3/PaperReader-2.1.3-Linux.deb.sha256) |
| [**Linux archive · 2.1.3**](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.3/PaperReader-2.1.3-Linux.tar.gz) | Other Linux desktops · x86-64 · glibc 2.35+ | 396 MB | [SHA-256](https://github.com/Orkun-Metu/Paper-Reader/releases/download/v2.1.3/PaperReader-2.1.3-Linux.tar.gz.sha256) |

[Windows release](https://github.com/Orkun-Metu/Paper-Reader/releases/tag/v2.1.4) · [macOS and Linux release](https://github.com/Orkun-Metu/Paper-Reader/releases/tag/v2.1.3) · [Installation](#installation) · [First paper](#first-paper) · [Uninstall](#uninstall-paper-reader)

## Installation

- **Windows** · Run the setup file and choose **English** or **Türkçe**. Choose an empty folder or keep the existing installation location. The installer copies the application and opens the setup wizard. Close Paper Reader before installing. Updates keep your existing folder.
- **macOS** · Open the disk image and drag Paper Reader into Applications. Open the app to choose components. If you used a numbered app bundle, quit that copy first and update the Dock shortcut after installation.
- **Linux** · The .deb installs to /opt/paper-reader-2. For a custom location, extract the .tar.gz into a folder of your choice and open *paper-reader*. Keep the accompanying folders together. The archive requires your system’s OpenGL runtime (libOpenGL.so.0). The Debian package requests libopengl0 automatically.

### Guided setup

1. Open Paper Reader from the app icon. On a fresh Mac or Linux installation, choose **English** or **Türkçe** on first launch. On Windows, the wizard uses the language you selected at the start of installation. If you opened a PDF directly, select **Help → Setup wizard**. Choose **Full** for Qwen and automatic OCR, or **Custom** to choose them separately. Reading, annotation, OCR tools and offline English-to-Turkish translation come with every package.
2. The wizard detects memory and recommends one Qwen model. Pick another size if needed. The wizard downloads only the selected model, plus Ollama if required. Skip Qwen to keep using your existing models.
3. OpenAlex and cloud API keys are optional. The reader keeps them in memory for the current session. Google Translate is a separate option. When enabled, selected translation text and local answers requiring translation may be sent to Google.
4. Review the choices before starting the model download. For setup later, select **Yardım → Kurulum sihirbazı**. Change the interface language in **Yardım → Ayarlar → Program dili**.
5. On **Windows 2.1.4**, select **Start the guided tour** below **Open Paper Reader** and click **Finish**. Replay it from **Help → Guided tour**.

**Türkçe** · Windows kurulumunda önce dili, ardından klasörü seçin. Mac ve Linux’ta ilk kurulum için uygulamayı simgesinden açarak dil seçin. macOS’ta uygulamayı Applications klasörüne kopyalayın. Linux’ta özel konum için arşivi istediğiniz klasöre çıkarın. **Yardım → Kurulum sihirbazı** bölümünden bileşenleri seçin. Qwen ve API anahtarları isteğe bağlıdır. Sohbetin sağ altındaki model menüsünden **ChatGPT → ChatGPT hesabı → Hesabı bağla** yolunu izleyin. Modeli ve akıl yürütme düzeyini seçip **Kullan** düğmesine basın. ChatGPT hesabıyla giriş için API anahtarı gerekmez. Metin gönderilmeden önce onayınız istenir.

No verified publisher signature is provided. Your operating system may warn before opening a package. Check that you trust the download source and compare its SHA-256 checksum before installation.

Use the application downloads above. GitHub's automatically generated source archives on the download page contain the page files only.

### Guided tour · Windows 2.1.4

The tour includes a practice PDF and a local web page. You can skip steps and come back later.

1. Open the sample PDF and insert a question. Select a model and press **Send**. Open a numbered citation to check the answer.
2. Open the example in Chrome or your default browser. Select the highlighted paragraph and press **Ctrl + right-click**. The assistant translates it into Turkish. If you previously chose a shortcut, use the one displayed in the tour.
3. In the assistant, choose **Summarize page** or **Summarize document**. Review the full text and fill in any missing passages before confirming. Use an AI model for a summary or **Source excerpts only** for original passages.

**Uygulamalı tur** · Windows 2.1.4 kurulumunun sonunda **Paper Reader’ı aç** seçeneğinin altındaki **Uygulamalı turu başlat** kutusunu işaretleyip **Bitir**’e basın. Güncellemeden sonra **Yardım → Uygulamalı tur** menüsünü kullanabilirsiniz. Örnek PDF’de soru sorun ve kaynağı açın. Tarayıcıda renkli paragrafı seçip **Ctrl + sağ tık** ile çevirin. **Sayfayı özetle** veya **Belgeyi özetle** ile önizlemeyi kontrol edip **Özetle**’ye basın. Sadece alıntıları görmek isterseniz **Yalnızca kaynak alıntıları** modunu seçin.

## Updating

The Windows release is 2.1.4. On macOS and Linux, use the 2.1.3 links above. The in-app updater may report that the newer Windows release has no package for your platform.

Updates keep your language preference. In Paper Reader, choose **Yardım → Güncelleme** (Help → Update). The app checks for a release when you ask. If you use the in-app updater, open **Yardım → Kurulum sihirbazı** after the update to review your settings.

## First paper

1. Open a PDF from **Dosya** (File) or drag it into the window. Select a passage to translate it or use the chat panel to ask about the paper.
2. For local summaries and answers, choose **Qwen kur…** (Install Qwen) in the settings. Paper Reader suggests a model for your hardware and checks for an existing installation. If needed it downloads Ollama and the selected model. Allow several GB of free space.
3. Ask **“bunu özetler misin?”** or **“Summarize this paper”**. Click the page links to compare statements with their sources. AI summaries and translations may contain mistakes.

The offline English to Turkish translator is included. For **ChatGPT**, open the model menu at the bottom right of chat, choose **ChatGPT → ChatGPT account → Connect account**. Select a model and reasoning level, then click **Use**. No API key is required. Account limits apply. For Gemini with a Google account, install Antigravity. The OpenRouter option for Claude, Gemini or DeepSeek uses OpenRouter credits. A personal chat subscription does not cover those requests. Cloud connections are optional. When enabled and approved, questions and relevant excerpts may go to the chosen provider.

### Technical glossary

The 5,033 built-in English–Turkish terms work offline. On first launch the app automatically obtains the original [Demir Çelik Sözlüğü (English–Turkish Technical Dictionary) from Metalurjik](https://www.metalurjik.com/ingilizce-turkce-teknik-sozluk) and verifies its SHA-256 before processing the 71 pages locally. Your papers, selected text and questions are never sent to Metalurjik.

The combined glossary indexes 8,568 terms and aliases. All 3,957 Metalurjik entries are searchable with source page numbers. The reader normalizes spelling and keeps ambiguous entries available for lookup. Open **Glossary** to compare usage and original definitions. Paper Reader and Review Research Studio share the same local supplement.

The dictionary downloads only once per user account on this computer. After a successful import, both apps load the saved terms without contacting Metalurjik. If the first download fails or the saved file is missing or invalid, the apps use the built-in terms and retry on the next launch. **Retry download** and manual PDF import are also available in Glossary. Set PAPER_READER_OFFLINE=1 before launch to skip the glossary download. The Metalurjik PDF and its extracted entries are not redistributed in the installers.

## Use selected text in other apps

Select text in a web article, comment, note or document and use **Ctrl + right-click** on a fresh Windows 2.1.4 installation. On macOS and Linux 2.1.3 the default is **Ctrl+Alt+Q**. Existing shortcuts are preserved. The selection assistant translates into Turkish. If **Önce Google** (Google first) is on, it sends the selection to Google and falls back to offline translation when unavailable. Turn this option off before selecting confidential text. Choose **Explain selection**, **Summarize selection** (Windows 2.1.4) or **Summarize text** (2.1.3), or ask a question. **Summarize PDF** applies to an attached PDF. Choose the PDF manually when it cannot be detected.

- **Windows** · Keep the tray helper running. Change the shortcut or sign-in preference in Settings. The shortcut supports keyboard or mouse combinations.
- **macOS** · Keep Paper Reader open or minimized. Use **Control+Option+Q** and allow Accessibility access when prompted. You can change the key combination in Settings.
- **Linux** · Keep Paper Reader open or minimized. X11 uses the primary selection. On Wayland, approve the shortcut assigned by the desktop portal. Automatic capture depends on the desktop and its primary selection support. The wl-clipboard utility can help when available.

Protected fields and apps that restrict copying can prevent capture. Open **Selection assistant** and paste text manually if needed. On Windows and macOS, the shortcut can use the system clipboard. Other clipboard tools may retain copies. Windows can check the foreground viewer title to prepare the local model for a PDF. Disable this in Settings if desired.

## Uninstall Paper Reader

Save your work and quit Paper Reader first. Your papers, settings, shared technical glossary and Ollama models stay on your computer.

- **Windows** · Right-click the open-book icon in the notification area and choose **Çıkış** (Exit). In **Settings → Apps → Installed apps**, find **Paper Reader** and choose **Uninstall**.
- **macOS** · Move Paper Reader from Applications to the Trash in Finder.
- **Linux** · Remove the package *paper-reader-2* with your software installer, or delete the extracted folder.

**Memory use** · The offline translator can run without Qwen. Qwen can check technical terms on demand. PDF preloading is skipped when little memory is available. The default idle timeout is 300 seconds. Set **Keep model loaded** to 0 to skip preloading and release the model after each use.
