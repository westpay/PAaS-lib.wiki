**The hardware is primary a payment device and secondly a Android terminal**

That means that we have had to remove certain functionality from the stock Android experience and in som cases had to restrict access to certain features. In this section you will find out what you can use and when.

<br>
<br>

## Hardware limits
For our solution to work the resources available must be shared between Android, our Payment Application, our supporting apps and your App. That means that you must during your development have the following parameters in mind:

|                   |                                     |
|-------------------|-------------------------------------|
| Android version   | 6.x, **API Level 23** or lower      |
| RAM available     | 250-350mb                           |
| Storage available | 3GB                                 |
| Display           | 4" @480x800 & 160 in screen density |

You must also consider being battery efficient if you plan to use one of our battery driven terminals. You can read more about conserving power here: https://developer.android.com/topic/performance/power

<br>
<br>

## Permission limits
Your app will have to list all required Android permissions in the manifest file.
The following permissions are the only permissions that applications are allowed to use:
|                                |                                      |                        |
|--------------------------------|--------------------------------------|------------------------|
| ACCESS_NETWORK_STATE           | INTERNET                             | TRANSMIT_IR            |
| ACCESS_NOTIFICATION_POLICY     | MODIFY_AUDIO_SETTINGS                | WAKE_LOCK              |
| ACCESS_WIFI_STATE              | PACKAGE_USAGE_STATE                  | WRITE_CALENDAR         |
| BATTERY_STATS                  | READ_CALENDAR                        | WRITE_CONTACTS         |
| BROADCAST_STICKY               | READ_CONTACTS                        | WRITE_EXTERNAL_STORAGE |
| CAMERA                         | READ_EXTERNAL_STORAGE                |                        |
| FOREGROUND_SERVICE             | READ_SYNC_SETTINGS                   |                        |
| GET_PACKAGE_SIZE               | READ_SYNC_STATS                      |                        |
| GLOBAL_SEARCH                  | REQUEST_IGNORE_BATTERY_OPTIMIZATIONS |                        |

<br>
<br>

## TLS limits
The built in TLS library only supports the following cipher suites:
|                                         |
|-----------------------------------------|
| TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256 |
| TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384 |
| TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256   |
| TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA    |
| TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA      |
| TLS_RSA_WITH_AES_128_GCM_SHA256         |
| TLS_RSA_WITH_AES_256_GCM_SHA384         |
| TLS_RSA_WITH_AES_256_CBC_SHA            |

<br>
<br>

## Android limits
We are running a custom version of Android 6 where some functionality is removed
| Service                    | Test | Production | Comment                       |
|----------------------------|------|------------|-------------------------------|
| Google play services       |  ✗   |     ✗      | Not supported in OS           |
| Android Debug Bridge (ADB) |  ✓   |     ✗      | Only supported in Development |

_You will find a full list of removed apps and services further down on this page_

### Apps & Files
All software that will be installed on a payment terminal in production must be digitally signed by Westpay.
Attempt to install any of below formats without our digital signature can render the terminal to be unusable.

| File type | Description           |
|-----------|-----------------------|
|*.apk      | Android Package files |
|*.zip      | Archive File format   |
|*.so       | Shared Object files   |
|*.jar      | Java Archive files    |
|*.aar      | Android Archive files |

Read [this](https://github.com/westpay/PAaS-lib/wiki/1.-Introduction#3-production) section to understand the app installation routine

### WiFi
Below restrictions is implemented in the OS to comply with PCI
* The terminal will only accept WPA / WPA2 protected networks

### Bluetooth
Below restrictions is implemented in the OS to comply with PCI
* BLE is disabled for versions below 4.2
* Auto pair and Justworks is disabled

### Removed apps
* CABLService
* Calculator
* Calendar
* colorservice
* ConferenceDialer
* Contacts
* DeskClock
* FMRadio
* Galaxy4
* Gallery2
* HoloSpiralWallpaper
* Launcher3
* LiveWallpapers
* LiveWallpapersPicker
* Music
* MxUpdate
* NoiseField
* OpenWnn
* PhaseBeam
* PhotoTable
* PicoTts
* PPPreference
* PrimaryCardController
* QDCMMobileApp
* QTIDiagServices
* QualcommSettings
* QuickSearchBox
* SampleAuthenticatorService
* SnapdragonCamera
* StaProxyService
* Stk
* SVIService
* TimeService
* UserDictionaryProvider
* WAPPushManager
* Google play services