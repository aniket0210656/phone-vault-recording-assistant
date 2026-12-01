# Phone Vault Recording Assistant

Single-engine **Accessibility-based call recording companion** for **Phone Vault** (`com.phonevault.app`), modeled on the publicly available **ACR Phone Helper (APH)** architecture (`https://github.com/NLLAPPS/ACRPhoneHelper`, GPL-3.0).

- **Package Name:** `com.phonevault.recordingassistant`
- **Min SDK:** Android 11 (API 30) | **Compile / Target SDK:** Android 16 (API 36)
- **Debug APK:** `C:\PhoneVaultRecordingAssistant\app\build\outputs\apk\debug\app-debug.apk`
- **Recording Engine:** Accessibility-based microphone + acoustic speakerphone recording (single engine; no Shizuku, no ADB).

## Architecture Boundaries

- **Phone Vault (`com.phonevault.app`)** remains the default dialer (`InCallService`), owns incoming/outgoing calling, contacts, call history, M4A/WAV recording management, and Google Drive OAuth & backup.
- **Phone Vault Recording Assistant (`com.phonevault.recordingassistant`)** provides:
  - Minimal privacy-respecting `AccessibilityService` (`canRetrieveWindowContent="false"`, zero window/UI event inspection).
  - `AudioRecord` capture (`VOICE_RECOGNITION` primary with `MIC` / `VOICE_COMMUNICATION` / `UNPROCESSED` fallback, 6× buffer headroom, configurable software gain).
  - Rolling audio quality monitor (RMS dBFS, peak, clipping, silence, voice activity, conservative remote-voice audibility estimation).
  - Optional `Automatic Speakerphone for Low Remote Audio` (default OFF) with honest Android route-change verification and manual fallback notification when OS restrictions prevent non-default-dialer route overrides.
  - Bluetooth/wired headset and Wi-Fi Calling acoustic warnings.
  - Atomic playable WAV local staging + metadata preservation and signature-authenticated Companion IPC streaming to Phone Vault.

## Android 13–16 Restricted Settings & Enhanced Confirmation Notice

As noted in the public APH documentation, Android 13+ **Restricted Settings** and Android 15–16 **Enhanced Confirmation Mode (ECM)** may block Accessibility Service activation for sideloaded APKs unless explicitly permitted:
1. Open **App Info** -> tap the **⋮** menu (top right) -> **Allow restricted settings** (if shown), or install via ADB (`adb install`).
2. Return to **Settings -> Accessibility -> Phone Vault Recording Assistant** and enable the service.

## Build & Test

```powershell
.\gradlew.bat testDebugUnitTest lint assembleDebug --no-daemon
```
