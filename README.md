# NexChat for Android — Official Releases

End-to-end encrypted messaging, voice/video calling, and encrypted Google Drive backups for **Android 9.0 (API 28) and newer**.

- [**Download Latest Stable Release**](https://github.com/CodeCloudX/NexChat-Releases/releases/latest) *(Recommended for daily use)*
- [**View All Releases & Beta Builds**](https://github.com/CodeCloudX/NexChat-Releases/releases) *(Early-access builds marked **Pre-release**)*

---

## Install on Your Phone (3 Simple Steps)

1. Open the [**Latest Release**](https://github.com/CodeCloudX/NexChat-Releases/releases/latest) page and tap **`nexchat-v*-arm64-v8a.apk`** under **Assets**.
   *(Use **`armeabi-v7a`** only if you have an older 32-bit Android phone.)*
2. Open the downloaded `.apk` file from your notifications or **Files** app.
3. If Android prompts, enable **"Allow from this source"** and tap **Install**.

> **Updating NexChat?** Download the newer APK and install it directly over your existing app—your chats and encryption keys stay intact.

---

## Release Channels

| Channel | Badge on Releases | Purpose | Update Feed |
| --- | --- | --- | --- |
| **Stable** | `Latest` | Tested releases recommended for all users | `latest.json` |
| **Beta** | `Pre-release` | Early-access preview builds for testers | `beta.json` |

---

<details>
<summary>Security & Integrity Verification (For Security Auditors & Power Users)</summary>

Every official APK is built reproducibly in CI, stripped of debug flags (`isDebuggable = false`), and signed with NexChat's hardware-protected ECDSA P-384 release certificate.

Open **Security Verification & Checksums (SHA-256)** inside any release's notes to inspect its exact file hashes and signing certificate fingerprint, then verify locally before installing:

- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\nexchat-v*-arm64-v8a.apk -Algorithm SHA256
  ```
- **Linux / macOS:**
  ```bash
  sha256sum nexchat-v*-arm64-v8a.apk
  ```
- **Android Build Tools (Certificate Verification):**
  ```bash
  apksigner verify --verbose --print-certs nexchat-v*-arm64-v8a.apk
  ```

</details>
