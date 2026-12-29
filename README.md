# TagLock
Locks the Android apps you choose until you scan an NFC tag or QR code

> [!NOTE]
> **TagLock is still in development.** If you have an idea for improving the app, or something needs to be fixed, [send me an email](mailto:alecjtrammell@gmail.com) at alecjtrammell@gmail.com or [contact me on GitHub](https://github.com/alecjtrammell-crypto/TagLock/issues/new). I'll try to fix your problem or add your idea in the next update.

## Install TagLock

You need Android 10 or newer.

1. Download **TagLock.apk** from the [latest release](https://github.com/alecjtrammell-crypto/TagLock/releases/latest).
2. Open it. If your phone asks, allow your browser to install apps.
3. Tap **Install**.

### If your phone blocks it

Your phone is careful with apps from outside the Play Store. Only do these steps if you trust where you got TagLock.

**Play Protect warning:** Tap **More details**, then **Install anyway**.

**Play Protect won't let you continue:**

1. Open the Play Store and tap your profile picture.
2. Tap **Play Protect**, then the gear.
3. Turn off **Scan apps with Play Protect**, and choose **Pause** if it's offered.
4. Install TagLock, then turn scanning **back on**.

**Samsung says the app is blocked:** Go to **Settings > Security and privacy > Auto Blocker** and turn it off. Install TagLock, then turn it back on. You'll need to do this for updates too.

**It says the developer isn't verified:** Some phones make you turn on a setting in Developer options, restart, and wait 24 hours. You only do this once.

## Set it up

The first time you open TagLock, a checklist walks you through these steps.

1. Open TagLock and allow **Device admin** and **Accessibility**. If Accessibility is grayed out, tap it anyway and tap **OK** on the message. Then go to **Settings > Apps > TagLock**, tap the three dots, choose **Allow restricted settings**, and try again. That option doesn't show up until you've tapped the grayed-out switch once.
2. Choose your apps and unlock time. To block only Shorts, turn on **YouTube Shorts** and leave YouTube off.
3. Add an NFC tag (NTAG213 or NTAG215) or a QR code.
4. Set a password and save it somewhere safe. It can't be recovered.
5. Tap **Turn On Lock**.

Try one app with a 1 minute timer first.

### Optional extras

**Profiles:** Block different apps in different places, such as Home and Work. Tap the small button next to TagLock, then **Add Profile**. When you're at the place, tap **Use where I am now**. TagLock switches by itself when you arrive or leave, usually soon after you turn on your screen. **Traveling** is used everywhere else.

Profiles need your location allowed all the time. It stays on your phone, and TagLock has no internet access. If your location is off, the apps from every profile are blocked until it's back on. If TagLock switches while you're still there, tap the profile, then **Name and place**, and pick a bigger size.

**Schedules:** Pick days and times, and the lock turns on and off by itself. While a schedule has it off, TagLock can be changed or uninstalled.

**Settings block:** While the lock is on, TagLock closes the settings pages that can turn it off or uninstall it. You can switch this off in **Settings**, under Protection. With it off, anyone can turn TagLock off or uninstall it from the phone's settings.

**Unlock limit:** Set how many scans you get each day, a wait between scans, or both. When you're out of scans, only your password opens your apps before midnight.

## Update or uninstall

**Turn the lock off first.** To update, install the new version over the old one. To uninstall, tap **Remove TagLock from this phone**, then uninstall it normally.

**Stuck?** Restart in safe mode, turn off TagLock under Device admin apps, and uninstall it.
