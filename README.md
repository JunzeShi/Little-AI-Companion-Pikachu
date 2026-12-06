# Little AI Companion Pikachu

Little Companion is a macOS desktop pet that connects to local models in Bionic, LM Studio, or Ollama, or to the official DeepSeek API. It can help with a document, read a selected part of the screen when using a local model, run a Pomodoro, and celebrate when you finish.

## Install on a Mac

The release is a universal Mac app for Apple silicon and Intel. It requires macOS 13 or later. Screen capture requires macOS 14 or later.

1. Download the Mac ZIP from **Releases**. To move the app between Macs, share that same ZIP in Finder using **Share → AirDrop**. [Apple’s AirDrop guide](https://support.apple.com/guide/mac-help/mh35868/mac)
2. Open the ZIP on the destination Mac, move **Little Companion.app** into **Applications**, and open it. The build is ad hoc signed and has no Apple notarization. macOS may block the downloaded copy. Use the source build below as an alternative. [Apple’s guide to opening downloaded apps](https://support.apple.com/en-us/102445)
3. For local models, install **Bionic**, **LM Studio**, or **Ollama** on that Mac and download or import a model that fits its memory. In Bionic, turn on the server under **Settings → Local Model API**. In LM Studio, start the server in **Developer**. For Ollama, open the app or run `ollama serve`. [LM Studio local server](https://lmstudio.ai/docs/developer/core/server), [Ollama macOS setup](https://docs.ollama.com/macos)
4. Open Little Companion settings and choose **Model provider**. Local defaults are `http://127.0.0.1:1235/v1` for Bionic, `http://127.0.0.1:1234/v1` for LM Studio, and `http://127.0.0.1:11434/v1` for Ollama. For **DeepSeek API**, choose **Manage API key**, save your key in Keychain, click **Detect**, select a model, and save. The app remembers each provider’s model choice. [DeepSeek API models and base URL](https://api-docs.deepseek.com/quick_start/pricing/), [DeepSeek authentication](https://api-docs.deepseek.com/api/deepseek-api/), [LM Studio compatibility endpoints](https://lmstudio.ai/docs/developer/openai-compat), [Ollama compatibility endpoints](https://docs.ollama.com/api/openai-compatibility)

If LM Studio has **Require Authentication** enabled, create a token in LM Studio and enter it under **Manage API token** in Little Companion. Standard local Ollama needs no token. The Ollama token slot is for a local gateway that requires a bearer token. Tokens are stored by server and address in your Mac’s Keychain. Enter them again on the destination Mac. For fully local Ollama inference, use a downloaded model and disable cloud features in Ollama. [LM Studio authentication](https://lmstudio.ai/docs/developer/core/authentication), [Ollama local mode](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features)

The ZIP contains the app and its bundled art and fonts. Model files, previous chats, system permissions, and credentials are separate. Set **Your name (optional)** in Settings if you want a personalized greeting.

## What it does

- **Chat** streams replies, saves conversations locally, and lets you archive or delete them. Older turns can be summarized when a request approaches the estimated model context limit. The original transcript stays available in chat history.
- **Files and folders** support common documents, spreadsheets, slides, and images. The app supplies selected excerpts and searches a chosen folder by keyword. Results can miss details, and interpreting an image requires a compatible vision model.
- **Screen awareness** captures a display, window, application, or selected area on demand. A compatible local vision model can interpret the image. Otherwise, the app uses on-device text recognition when available.
- **Everyday tools** include arithmetic, model-based translation, dictation, countdown timers, a stopwatch, and Pomodoro. The morning greeting, raised-paw cheer, and fireworks for finished timers, focus sessions, and explicit “I get it” moments are adjustable in **Settings → Pet routines**. Use **Celebrate** to trigger the effect manually.

## Local data and optional services

- Local providers accept loopback HTTP addresses. DeepSeek uses only `https://api.deepseek.com` over HTTPS; when selected, chat content is sent to DeepSeek and billed under your DeepSeek account. The API key stays in this Mac’s Keychain and must be entered separately on each Mac. Screen awareness is disabled for DeepSeek, so captured screen images or recognized screen text are never sent to it. Chat files are stored in `~/Library/Application Support/com.localcompanion.pet/Chats`, and app preferences use macOS preferences. Screen captures and selected document excerpts are temporary. A reply that refers to them can still appear in the saved conversation.
- New chats start with web search set to **Offline**. **Auto** and **Always** can send search queries to a search provider. Auto may use recent messages to resolve what a follow-up is asking about. Web search is skipped on requests that use selected file, folder, or screen context. You can optionally enter your own Tavily key in Settings. macOS Keychain stores the key. Free RSS sources are also available, with more limited results.
- macOS requests permission when you first use screen capture, the microphone, or notifications. Dictation uses on-device speech recognition when supported. Apple’s network speech service requires opt-in.

## Build from source

Install the Xcode Command Line Tools with `xcode-select --install`, then run these commands from the project folder.

```sh
./build-macos.sh
open 'build.noindex/Little Companion.app'
```

To install under `~/Applications`, run `./install-macos.sh`. The installer updates an existing copy with the same bundle identifier. The model server is set up separately.

To make your own transferable ZIP, run `./package-macos.sh`. It builds for your Mac and places the ZIP in `build.noindex/`. To build one ZIP for Apple silicon and Intel, run `./package-macos.sh --universal` with a macOS SDK that supports both architectures. If your default SDK lacks Intel support, set `COMPANION_MACOS_SDK` to the path to an installed SDK with Intel support, such as macOS 26.5.

The native app uses Swift, AppKit, and a local WKWebView interface. The Swift sources in `Sources/` handle the model and native tools. `index.html`, `renderer.js`, and `styles.css` implement the interface.

## Attribution

Little Companion is an unofficial fan project. Pikachu and Pokémon belong to their respective rights holders. Bundled KaTeX is distributed under its [MIT license](vendor/katex/LICENSE).
