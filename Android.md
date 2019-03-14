There are multiple ports of Proxmark on Android:

Name           | PM3 version         | UI Interface | Device Interface | Needs root | Play Store | Info
---------------|---------------------|--------------|------------------|------------|------------|-----------
[Proxdroid][0] | Mainline 2.0        | Linux CLI    | Linux cdc_acm    | Yes        | No         | Cross-compiled Linux client adapted to work in Android NDK build system.
[angelsl][1]   | iceman 1.7.0 (2017) | Android      | Linux cdc_acm    | Yes        | ???        |
[AndProx][2]   | Mainline 3.1.0      | Android      | Android USB Host or TCP | No         | [Yes][3]   | Incompatible with `usb_acm` kernel module.
[Walrus][4]    | Compatible with Mainline 3.0.1, but [using a re-implementation of PM3 protocol in Java][6]                  | Android      | Android USB Host | No         | [Yes][5]   | Does not support all PM3 features.

There are multiple methods that an Android device can communicate with the Proxmark3's CDC ACM interface:

* **Linux cdc_acm**: Uses [Linux's CDC ACM kernel module](https://github.com/torvalds/linux/blob/master/drivers/usb/class/cdc-acm.c). This is _not_ included in most OEM Android distributions. This generally requires rooting your device and building the extra kernel module.

  It may be possible to alter the device permissions so that the app itself doesn't require root, but this will require altering protected areas of the Android filesystem. Newer versions of Android impose additional restrictions (eg: SELinux).

* **Android USB**: Uses [Android's USB Host APIs](https://developer.android.com/guide/topics/connectivity/usb/host.html). Does _not_ require rooting your device or loading custom kernels, provided the device complies with the [Android CDD](https://source.android.com/compatibility/android-cdd#7_7_usb).

* **TCP**: Opens a TCP socket for controlling a PM3. There is no PM3 with networking support -- this is likely only useful for [using PM3 in the Android Emulator on a PC](https://github.com/AndProx/AndProx/blob/master/docs/debugging/android-emulator.md). Mechanism doesn't really matter.

In any case, you would need a USB-C to A or USB-OTG cable to connect Proxmark3 to your Android device. Some Android devices may not supply enough power (USB-OTG = 100mA), and need a USB Y-cable and external battery, otherwise they will get strange failures.

> **Note:** While ChromeOS can run some Android applications, [the current runtime does not support USB Host](https://developer.android.com/topic/arc/manifest.html#incompat-entries). As a result, it is not possible to use the Android ports here to use Proxmark3 on ChromeOS.

## Proxdroid

Proxdroid is the first port of Proxmark3 to Android, by _marcv81_.  It is supported since r653.  Since r774 it was updated to support the new CDC/Serial interface.

![](http://i.imgur.com/r4Ub9jk.png)

* Proxdroid is an Android executable with the same functionalities of the Win/Linux versions;

* Proxdroid doesn't use Android APIs so it should work on every Android version;

* This requires the `cdc_acm` Linux kernel module to be built for your device, and read/write address to `/dev/ttyACM0`.  Root is likely required.

### Links

- [Latest proxdroid compiled releases][0]  
- [Proxdroid source code and compiling instructions](http://www.proxmark.org/forum/viewtopic.php?pid=8902#p8902)   
- [Old proxdroid repository (supporting the old libusb communication)](https://github.com/marcv81/proxdroid)   


[0]: http://www.proxmark.org/forum/viewtopic.php?id=1750&p=1
[1]: https://github.com/angelsl/proxmark3-android
[2]: https://github.com/AndProx/AndProx
[3]: https://play.google.com/apps/testing/au.id.micolous.andprox
[4]: https://walrus.app/
[5]: https://play.google.com/store/apps/details?id=com.bugfuzz.android.projectwalrus
[6]: https://github.com/TeamWalrus/Walrus/blob/master/app/src/main/java/com/bugfuzz/android/projectwalrus/device/proxmark3/Proxmark3Device.java