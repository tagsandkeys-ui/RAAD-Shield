# RAAD Shield

Filter domain requests on Android phones, tablets, Google TV, Windows PCs and iPhones. Choose a download for your device below. Each device keeps its own settings.

## Download version 1.4

| Device | Download | What you get |
| --- | --- | --- |
| iPhone or iPad | [Family DNS profile](https://github.com/tagsandkeys-ui/RAAD-Shield/releases/download/v1.4/RAAD-Shield-Family.mobileconfig) | System DNS filtering through AdGuard Family |
| Android phone, tablet or Google TV | [Android APK](https://github.com/tagsandkeys-ui/RAAD-Shield/releases/download/v1.4/RAAD-Shield-1.4-Android.apk) | Local VPN filter for Android 7 and later |
| Windows 10 or 11 on Intel or AMD | [Windows x64 executable](https://github.com/tagsandkeys-ui/RAAD-Shield/releases/download/v1.4/RAAD-Shield-1.4-Windows-x64.exe) | Web proxy and a local dashboard |
| Windows on ARM64, x64 or x86 | [All Windows versions](https://github.com/tagsandkeys-ui/RAAD-Shield/releases/download/v1.4/RAAD-Shield-1.4-Windows.zip) | Three executables, setup guide and license notices |
| Developers | [Full source archive](https://github.com/tagsandkeys-ui/RAAD-Shield/releases/download/v1.4/RAAD-Shield-1.4-Source.zip) | Android, Windows and iOS projects, tests, blocklists and build notes |

[All release files](https://github.com/tagsandkeys-ui/RAAD-Shield/releases/tag/v1.4) · [SHA-256 checksums](SHA256SUMS.txt)

## Arabic and updates · العربية والتحديثات

Choose **Settings → Language → العربية** on Android and Google TV. On a phone, open **More** first. On Windows, select **العربية** at the top of the dashboard. Switch back with **English**. The iOS app source includes the language picker. The DNS profile has no app interface.

على أندرويد وGoogle TV افتح **الإعدادات ← اللغة ← العربية**. على الهاتف اضغط أولًا على **المزيد**. في ويندوز اضغط على **العربية** أعلى لوحة التحكم. للتحقق يدويًا من إصدار أحدث، افتح **تحديث التطبيق** ضمن الإعدادات. ملف DNS للآيفون لا يحتوي على واجهة تطبيق.

Starting with 1.4, opening the app or Windows dashboard checks the latest stable [GitHub release](https://github.com/tagsandkeys-ui/RAAD-Shield/releases/latest) at most once every 24 hours by default. Turn off automatic checks in Settings. The native iOS controls are on the Protection screen. The check sends GitHub a request for public release metadata. It does not include your domain history, installed apps or rules. Review and install updates yourself. A release check is separate from updating the domain lists.

Install version 1.4 once to get the checker. On Android, install over version 1.3 to keep your rules and counts. On Windows, turn off **Start at Windows sign-in** if enabled, choose **Stop & exit**, run the new executable and restore your sign-in choice. Language and update settings on Windows are saved in the dashboard browser.

## Start on your device

### iPhone and iPad

1. Open the Family DNS profile link in Safari. If it saves as a file, open it from Downloads. Allow the profile download when prompted.
2. Open **Settings → Profile Downloaded** within eight minutes. Review the unsigned **RAAD Shield • Family DNS** profile. It contains a single AdGuard Family DNS setting and no root certificate or device management enrollment.
3. If you trust the provider, tap **Install** and follow the prompts. Under **Settings → General → VPN & Device Management → DNS**, check that AdGuard Family DNS is selected.
4. Open the [AdGuard test page](https://adguard.com/en/test.html) and check the **AdGuard DNS** result. To remove the profile, go to **Settings → General → VPN & Device Management** and select the profile.

The profile sends system DNS lookups to AdGuard Family over HTTPS to filter ads, trackers and adult domains. It has no app icon, request dashboard or per-app rules. VPNs and apps that use their own resolvers can bypass it. The native iOS app and Safari extension are available as Xcode source only. They require Apple signing.

### Android and Google TV

Install the APK and select **Start filtering**. Review the Android VPN prompt, then select **Run check**. Starting RAAD Shield replaces another active VPN in the same Android profile. Traffic still uses your normal internet connection. The filter does not change your location or public IP.

Browse domain activity, all-time Top 500 lists and request counts. Select a domain to set an allow or block rule. App attribution requires Android 10 or later and can be unavailable for some requests. Automatic startup depends on device settings and VPN approval. Some encrypted traffic and direct IP connections cannot be classified.

### Windows

Choose one executable for your processor. The Windows executables are unsigned. Review the source before use. Run as a standard user, then choose **Start filtering** in the dashboard. This changes the web proxy for your Windows account. Applications that ignore the system proxy can bypass the filter. Choose **Stop & exit** before removing the program.

## Privacy and test coverage

Domain requests can include background activity. They do not prove that someone visited a website. Protect local history and keep the Windows dashboard URL private. Review each platform's README and verification notes before deploying. Android UI checks use Robolectric. Windows dashboard checks use a simulated proxy. The iOS project requires Xcode and signing. Physical device testing is still needed.

## Build and license

Extract **RAAD-Shield-1.4-Source.zip** and open the README in the relevant directory.

- **android** contains the Java interface, Go network engine, native build scripts and tests. Use your own signing credentials.
- **windows** contains the Go service, dashboard, bundled lists and tests.
- **iphone** contains the Xcode project, SwiftUI app, Safari content blocker and setup instructions.

RAAD Shield is distributed under [GNU GPL v3](LICENSE). Third-party code and blocklists retain their own licenses. See the platform credits and notices in the source archive.
