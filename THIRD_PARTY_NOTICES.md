# Third-Party Open-Source Licenses & Attribution

Phone Vault Recording Assistant (`com.phonevault.recordingassistant`) is adapted in part from and references the following open-source project:

## 1. ACR Phone Helper (APH) — NLL APPS
- **Repository:** https://github.com/NLLAPPS/ACRPhoneHelper
- **Documentation:** https://acr.app/
- **Copyright:** Copyright (c) NLL APPS (ACR Phone Helper contributors)
- **License:** GNU General Public License, Version 3.0 (GPL-3.0) — full license text preserved in [LICENSE](LICENSE).
- **Referenced / Adapted Architecture:**
  - Minimal non-intrusive `AccessibilityService` declaration (`canRetrieveWindowContent="false"`, empty `accessibilityEventTypes`, `foregroundServiceType="microphone"`) for Android 10–16 call-recording eligibility (`AssistantAccessibilityService`, `assistant_accessibility_service.xml`), modeled on `AccessibilityCallRecordingService.kt` and `helper_call_recording_accessibility_service.xml`.
  - Real-time `Settings.Secure.ENABLED_ACCESSIBILITY_SERVICES` `ContentObserver` monitoring plus immediate `onServiceConnected()` state dispatch (to address the Android 11+ `ContentObserver` delay), modeled on `AccessibilityChangeObserver.kt`.
  - Highlighted Accessibility Settings deep-link intent (`:settings:fragment_args_key` / `:settings:show_fragment_args`) and battery optimization exemption guidance (`ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`), modeled on `AccessibilityCallRecordingService.kt` and `ui/MainActivity.kt`.
  - `AudioRecord` 6× minimum buffer sizing and configurable PCM16 software recording gain (adapted with integer clamping to prevent 16-bit overflow), modeled on `MediaCodecAudioEncoder2.kt`.
- **Important Boundaries:**
  - No proprietary ACR Phone client (`com.nll.cb`) source code was accessed or copied (the ACR Phone client is closed-source, as stated in APH's README).
  - Unrelated ACR Phone integrations (Remoter/Parceler IPC, ACRA crash reporting, store update checkers, Magisk root modules) were intentionally omitted in favor of Phone Vault's signature-authenticated Companion IPC (`IpcContract` / `CompanionRecordingService`).
  - In accordance with GPL-3.0, this derivative/adapted recording assistant preserves all required copyright notices and the GPL-3.0 license file ([LICENSE](LICENSE)).
