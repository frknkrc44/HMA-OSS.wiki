## Why HMA-OSS?

The original Hide My Applist project [has become closed source](https://github.com/Dr-TSNG/Hide-My-Applist?tab=readme-ov-file#copyright-notice) and their latest code didn't contain some of the latest changes, so I created this fork [from the last open-source commit](https://github.com/Dr-TSNG/Hide-My-Applist/commit/cf85249fa80c50b89ae99fe1a77f0a5dfc5b695a) to continue it as open-source again. But since I added more than app list hiding, I decided to rename **Applist** as **Ass** and the final name is **Hide My Ass - Open Source Software**. I also designed a new logo to validate it, **an anime girl hides her ass behind wall**. (I hope HideMyAss guys will not sue me :pray:)

## What is differences between Hide My Applist and HMA-OSS?

* Open source with AGPL-3.0 license
* [Activity launch protection](#activity-launch-protection) instead of aggressive intent filter
* [Installation source spoofing](#installation-source-spoofing) for both user and system apps (replaces BetterKnownInstalled)
* [Application presets](#application-presets)
* [Settings presets](#settings-presets)
* Settings templates (more flexible than what SettingsFirewall does, also allows you to override the settings presets)
* [Propless appdata and vold appdata isolation with exclude system apps option](#propless-isolation)
* [Ignore hiding an app from Google Play services automatically if it is risky to hide](#risky-package-protection) (fixes crash issues etc.)
* Experimental [Restrict Zygote permissions](#restrict-zygote-permissions) option
* Extra opposite app list option to add:
  - More visible apps in blacklist mode
  - More invisible apps in whitelist mode
* Redesigned home screen and some other screens
* [Filter logs with categories](#filter-logs-categories)
* [Bulk config wizard](#bulk-config-wizard) (apply a config to more than one apps)
* Work profile/Private space management support (you still have to install HMA-OSS into the main profile, but HMA-OSS can manage the app configs for other profiles now)

## Basic configuration example

<pre>
Manage apps >
  Select your target app >
    Toggle "Enable hide" to ON position >
    Press "Template config" >
      Press "Using X presets" >
        Select these:
        - Detector/checker apps
        - Root managers/rooted apps
        - Shizuku/Dhizuku apps
        - Suspicious apps
        - LSPosed/Xposed modules
      Press "Using X settings presets" >
        Select these:
        - Accessibility
        - Developer options
    Then go back to "Manage apps" (or home) screen of HMA-OSS
</pre>

### Activity launch protection

Some of detector apps (eg. Disclosure, Native Detector, ...) using component names and tries to launch activities to find your hidden app list. The "Activity launch protection" simply blocks this access for target apps and tries to keep your app list undetected. This protection is enabled as default, but you can disable it globally or invert the global selection for per-app.

#### How the invert toggle works?

- If you enabled protection globally, that toggle will disable protection for target app.
- If you disabled protection globally, that toggle will enable protection for target app.

### Installation source spoofing

It is a method to remove the market detection, but this method will not damage your packages.xml and only applied to the target app. This option also allows you to remove UNKNOWN_INSTALLED status.

### Application presets

Did you tired from prepare templates then apply them for apps? There's a solution called as "presets"! This option works like a semi-automatically updated blacklist template. There's a few categories for now:

- Accessibility apps (non-system apps are listed here)
- Custom ROM apps (LineageOS, EvolutionX, AOSPA,... system apps)
- Detector apps
- Rooted apps/root managers (kernel managers, root managers and possibly rooted apps)
- Shizuku/Dhizuku apps (Shizuku, Dhizuku, and Shizuku/Dhizuku dependent apps)
- Suspicious apps (file managers (including rooted ones), possibly non-rooted but can be suspicious apps)
- LSPosed/Xposed modules (automatically updated LSPosed/Xposed module list)

### Settings presets

Did you tired from install bunch of modules to hide some settings and configure them for different apps separately? The "settings presets" are a solution for you! There's a few categories for now:

- Accessibility (hide all accessibility related settings, hide enabled accessibility apps)
- Developer options (developer options, adb - you'll need to hide props manually because [HMA-OSS cannot do it](#additional-notes))
- Input method (configurable over settings templates - defaults to Gboard)

### Propless isolation

This option is developed to improve Android's isolation techniques. You can only force-enable them for now. Also "Exclude system apps" for "Vold app data isolation" is recommended to avoid bootloop or long boot time.

Note that switches in the settings screen not indicates to the system's default values but forcefully enabling the isolation. You'll see "Overwritten" instead of "Enabled" if you enable switches. Also this option is reported as not working on Samsung stock ROMs due to Samsung developers' pointless source code edits. You can still use the property values to enable in these ROMs manually.

### Risky package protection

If any app connects to Play services by using any method and you hide them from Play services, that app can crash or become useless. A patch is added to avoid that issue. The scan process works at boot time and package updates.

### Restrict Zygote permissions

If any app abuses some of unnecessary permission to hunt your root access, here is a solution! It basically removes some of granted permissions before the app launched. There's descriptions for permission types from AOSP documentation:
* **SDCARD_RW_GID**: Defines the GID for the group that allows write access to the internal media storage. (sdcardfs indicator)
* **MEDIA_RW_GID**: Defines the GID for the group that allows write access to the internal media storage. (fuse indicator)
* **PACKAGE_INFO_GID**: Access to installed package details. (looks like none of apps using it but still added as a solution)
* **EXTERNAL_STORAGE_GID**: GID that gives access to USB OTG (unreliable) volumes on /mnt/media_rw/`<volume>`
* **EXT_DATA_RW_GID**: GID that gives write access to app-private data directories on external storage (used on devices without sdcardfs only).
* **EXT_OBB_RW_GID**: GID that gives write access to app-private OBB directories on external storage (used on devices without sdcardfs only).
* **INET_GID**: GID that corresponds to the INTERNET permission. Must match the value of AID_INET. **(can cause crashes, use carefully)**
* **SHARED_USER_GID**: Defines the gid shared by all applications running under the same profile. **(blocks all /sdcard access)**

**NOTE:** We have better solutions to hide files and folders in FUSE environment today. You can check the [FuseHide](https://github.com/XiaoTong6666/FuseHide) project.

### Filter logs categories

You should remember that the counters only count the number of intercepts.

- Package manager ( :package: )
- Activity launch ( :rocket: )
- Settings ( :gear: )
- Installer spoofing ( market icon )
- Others ( :grey_question: )

### Bulk config wizard

Did you tired from applying same configurations to different apps one-by-one? This option aims to make this process more easy. You just select apps, edit a configuration then press the "Apply" button :) It will be applied for more than one apps at the same time!

## Additional notes

- **This module cannot work with LSPatch**, because this module works over System framework hooks and it is not possible to do without root access.
- **This module cannot spoof props**, because:
  - It comes from `libc`, not from a shared service. [(source code)](https://github.com/aosp-mirror/platform_bionic/blob/main/libc/system_properties/system_properties.cpp)
  - HMA-OSS cannot hook apps to prevent them for property read attempts due to system framework only hook, and hooking over apps causing detection points because of modified memory space so it is not even an ideal solution.
- This module cannot fix FUSE stat, ZWC or Ignorable CodePoint detections; because they are filesystem issues and not about HMA-OSS's scope.
- This app only needs the Internet connection for:
  - Check for new updates
  - Load the translator images

## Sick mode

This is an addition after so many incompatibility reports to ensure that this module isn't causing any compatibility issues with the others. The listed modules are heavily conflicting, and this module refuses to run if one of them is detected:

- Hide My Applist (HMA)
- Hide My AppList (HMAL)
- Privacy Space

You may also see this when the module crashes. You should check the logs and send them if you see "Sick mode" without the "Fix the issue" button. We'll try to find a solution.

## Troubleshooting

**Q:** I cannot add/edit/delete anything or cannot see the target apps after using a one-click hide tool.

**A:** Open a terminal and execute this command:
```
su
chmod system:system -R /data/misc/hide_my_applist*
```
then open the app and long press on the status indicator, or just reboot your phone to be sure.

**Q:** Chunqiu detectors showing "App list hiding is active (2)"

**A:** This project will not accept any bug reports containing this specific detection, because it is not in my module's scope. You don't need to worry about this detection; none of the real apps try to detect that deep. You may use some other modules to fix this issue, but it's not guaranteed they'll work or not.