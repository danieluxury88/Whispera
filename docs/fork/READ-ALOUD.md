# Whispera fork — 0.3.0-readaloud.14

Last verified: 2026-12-02

This fork keeps a Windows-only local text reader and fork-specific privacy defaults while tracking upstream development. Version 0.3.0-readaloud.14 syncs the upstream desktop, capture, library and local transcription changes through Whispera v0.2.45. It adds on-device speech transcription with Parakeet v3 or Whisper large-v3-turbo; this is separate from text-to-speech. Local transcription uses Vulkan on Windows and Metal on macOS, while video transcription and imported non-WAV audio still use Groq. It also restores the local **Uso de IA** panel for ChatGPT/Codex and Claude account quotas; see [AI usage](AI-USAGE.md).

- Choose **Use reading without Groq** in setup, then **Lectura**.
- Press either configured reading shortcut to read selected text in Windows applications; the second shortcut is available for terminal selections. UI Automation reads the selection without replacing the clipboard.
- Paste or type up to 50,000 UTF-16 text units; choose an installed Windows desktop voice and speed, then Read, Pause/Continue or Stop.
- Open a transcript in History to listen to its current text, including edits.
- The reader does not save text or send it to a provider. Selected text stays in app memory only while Whispera is running; voice, speed and shortcut preferences are stored locally. Existing transcript history and an explicitly enabled clipboard history retain their own behavior.
- An installed Spanish desktop voice is required for Spanish narration. Windows may offer other narrator voices that are not exposed to the legacy desktop synthesis API; availability is shown in the list.
- Dictation/screen recording/replay stops the reader. A running capture prevents starting playback. Closing the reader panel stops playback.
- The local reader is currently Windows-only. macOS shows an unavailable state.
- This is not a screen reader, OCR or PDF importer.
- The reading shortcuts appear in the tray menu and can be configured separately for general applications and terminals.

## Privacy changes

New profiles start with global clipboard collection off and video transcription/attachments off. Existing explicit settings are preserved. Video recropping checks the transcription preference before sending audio to Groq. Upstream update checks/installations are disabled so the original app cannot overwrite this experimental fork; the upstream What's New panel remains available from Updates.

The local reader sends no text or audio to a provider. Voice and speed preferences stay in the local profile; see [Privacy](../PRIVACY.md) for transcription, clipboard and video behavior.

The earlier audit's other retention/backups/dependency issues are not all fixed by this branch. Do not interpret local reading as making every Whispera function offline.

## Building and validation

Use the existing Node 22+/Rust MSVC/WebView2 build instructions on Windows. `build.rs` compiles `native/LocalReader.cs` with the existing Windows .NET Framework compiler and System.Speech. The result stays under ignored `src-tauri/target/reader` and is bundled as `bin/WhisperaReader.exe`. No binary is committed and no speech service/key is added.

`node tests/reader-protocol.mjs src-tauri/target/reader/WhisperaReader.exe` exercises the protocol silently. Native Rust input tests cover bounds; the browser fixture covers controls and reading edited history with mocked IPC. Full audible voice quality requires a manual test with non-sensitive text; automated checks intentionally do not play sound.

The Windows CI workflow builds an unsigned experimental installer. A successful workflow is required before treating the installer as validated. No release is automatically published from this fork. The upstream macOS release workflow is restricted to the original repository; this preview delivers a Windows installer only.

The AI usage collector is compiled from `src-tauri/native/ClaudeUsage.cs` by the Windows build and bundled as a local resource. Browser regression tests mock its IPC, while Windows Rust tests exercise quota parsing and the collector's privacy filtering.
