# VoyagerOTAClient
[![License](https://img.shields.io/github/license/mediocre9/voyagerota-core?color=0891B2)](LICENSE)
[![SDK](https://img.shields.io/github/v/release/mediocre9/VoyagerOTAClient?label=SDK%20Latest%20Release\&color=008000)](https://github.com/mediocre9/VoyagerOTAClient/releases/latest)

> A semver-based OTA client SDK for <a href="https://voyagerota.com">VoyagerOTA</a>. That also supports structured way for GitHub Releases and custom JSON backend for ESP32 OTA.

## Getting Started

### Quick Start (VoyagerOTA)

> **For VoyagerOTA, define `__USE_STAGING_CHANNEL__` as `true` or `false` before including `VoyagerOTAClient.h`. This macro
> determines which release channel the OTA client uses. When set to `true`, it fetches the latest staging release for testing and
> development. When set to `false`, it uses the production channel for production devices.**
> 
> **Kindly note that the firmware compiled with `__USE_STAGING_CHANNEL__` set to `true` is identified as a staging build and will be
> rejected during VoyagerOTA's artifact build inspection process. Therefore, always set `__USE_STAGING_CHANNEL__` to `false` before uploading the firmware to VoyagerOTA as a production release.**
>
> **`CURRENT_FIRMWARE_VERSION` must match the version of the release you upload, VoyagerOTA checks the uploaded binary for it.**

```cpp

// Staging mode is for for staging environment builds for testing....
// Make sure to always disable the [__USE_STAGING_CHANNEL__] flag to false
// while uploading the Binary to VoyagerOTA Platform as staging builds are not
// allowed....And by disabling it the build is treated as production build...
#define __USE_STAGING_CHANNEL__ true
#define CURRENT_FIRMWARE_VERSION "1.0.0"

#include <VoyagerOTAClient.h>
#include <WiFi.h>
using namespace Voyager;

void connectToWifi() {
    WiFi.begin("SSID", "PASSWORD");
    while (WiFi.status() != WL_CONNECTED) {
        Serial.print(".");
        delay(50);
    }
    Serial.println("Connected to Internet");
}

void setup() {
    Serial.begin(9600);
    connectToWifi();
    OTA<HTTPResponseData, VoyagerReleaseModel> ota(CURRENT_FIRMWARE_VERSION);

    ota.setCredentials("voyager-project-id-here....", "voyager-api-key-here...");
    ota.setBaseURL("https://api.voyagerota.com");

    // asks for access on the first boot, then checks for releases once approved....
    auto release = ota.fetchLatestRelease();

    // newer releases, rollbacks and staging tests are all handled here....
    if (release && ota.shouldUpdate(*release)) {
        Serial.println("New version available: " + release->version);
        Serial.println("Changelog: " + release->changeLog);
        ota.setDownloadURL(release->downloadURL);
        ota.performUpdate();
    } else {
        Serial.println("No updates available");
    }
}

void loop() {}
```

### Device Approval

On the first boot the device asks your project for access and shows up in the dashboard under **Devices**.
It only receives updates after you approve it there. Nothing extra is needed in the sketch, `fetchLatestRelease()` takes care of it.

> **Every update reports back whether it worked, with the error code when it didn't. Success is reported after the reboot,
> once the new firmware is actually running.**

### Rollback

When you revoke a release in the dashboard, devices running it go back to the previous release by themselves.
`shouldUpdate()` already handles it, `release->isRollback` tells you when it happens.

### Boot Guard (optional)

If a new firmware keeps crashing right after an update, the boot guard takes the board back to its previous firmware.
Only real crashes count, power cuts and manual resets never trigger it.

```cpp
#define __USE_STAGING_CHANNEL__ false
#define CURRENT_FIRMWARE_VERSION "1.0.0"
#define __VOYAGER_BOOT_GUARD__ true

#include <VoyagerOTAClient.h>
using namespace Voyager;

OTA<HTTPResponseData, VoyagerReleaseModel> ota(CURRENT_FIRMWARE_VERSION);

void setup() {
    // call it first, before anything that could crash....
    ota.guardBoot();
    // then Wi-Fi, credentials and the usual checks....
}
```

## Advanced Mode

Enable advanced mode for custom OTA backend support:

```cpp
#define __ENABLE_ADVANCED_MODE__ true

#include <VoyagerOTAClient.h>
```

All custom payload models must extend `Voyager::BaseModel`.

Each model inherits:

* `version` release used for semver comparison.
* `downloadURL` of the firmware binary.

**Voyager-specific features are disabled in advanced mode. Use `isNewVersion()` there, it works the same as before.**

## Examples

* [VoyagerOTA Example](examples/VoyagerOTA/VoyagerOTA.ino)
* [Device Approval Example](examples/DeviceAuth/DeviceAuth.ino) - (with Boot Guard)
* [GitHub OTA Example](examples/GithubOTA/GithubOTA.ino) - (Advanced Mode)
* [Custom Backend Example](examples/CustomOTA/CustomOTA.ino) - (Advanced Mode)

## Requirements

> [!IMPORTANT]
> Use the **Minimal SPIFFS (1.9MB APP with OTA)** partition scheme from **Tools** > **Partition Scheme**.

* ESP32 with the ESP32 Arduino core 3.x
* C++17 or higher
* [ArduinoJson](https://arduinojson.org/) version 7.0 or above
* [cpp-semver](http://github.com/z4kn4fein/cpp-semver) v0.4.0
* [HTTPUpdate](https://github.com/espressif/arduino-esp32/tree/master/libraries/Update) v3.0.7

## Legacy Version

> [!NOTE]
> The 5.x version of VoyagerOTAClient is available on the read-only [`legacy`](https://github.com/mediocre9/VoyagerOTAClient/tree/legacy) branch.

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/mediocre9/VoyagerOTAClient/blob/main/LICENSE) file for details.
