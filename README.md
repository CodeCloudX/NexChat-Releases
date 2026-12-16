# NexChat Android Releases

Official signed Android release builds for **NexChat** (`Android 9.0 / API 28+`).

## Which APK Should You Download?

Open the [**Releases**](https://github.com/CodeCloudX/NexChat-Releases/releases/latest) page and pick the APK matching your phone:

| File | Devices | Recommended |
| --- | --- | --- |
| `nexchat-v*-arm64-v8a.apk` | Modern 64-bit Android phones (most devices) | **Yes** |
| `nexchat-v*-armeabi-v7a.apk` | Older 32-bit ARM Android phones | Legacy 32-bit only |

## Verify APK Integrity (SHA-256)

Every release includes `SHA256SUMS.txt`. Verify your downloaded APK before installing:

- **Linux / macOS**:
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```
- **Windows (PowerShell)**:
  ```powershell
  Get-FileHash .\nexchat-v*-arm64-v8a.apk -Algorithm SHA256
  ```

Machine-readable release metadata is published to `latest.json` on each release.
