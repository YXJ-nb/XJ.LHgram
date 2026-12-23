# XJ.LHgram

Modified Telegram Android 13.4.6 source. Package: `org.lh520.yxj`, app name: XJ.LHgram.
Changes: custom icon, splash animation, languages limited to Simplified Chinese / English / Traditional Chinese / Japanese, Standalone variant only, arm64-v8a only.

## Source download

Download all 26 parts (`XJ.LHgram-source.tar.zst.part00` … `part25`) from the
[v0.1-source release](https://github.com/YXJ-nb/XJ.LHgram/releases/tag/v0.1-source), then join and extract:

```bash
cat XJ.LHgram-source.tar.zst.part* > XJ.LHgram-source.tar.zst
tar --zstd -xf XJ.LHgram-source.tar.zst
```

## Build

Fill your own `APP_ID` / `APP_HASH` in
`Telegram-Android/TMessagesProj/src/main/java/org/telegram/messenger/BuildVars.java`, then:

```bash
cd Telegram-Android
./gradlew :TMessagesProj_AppStandalone:assembleAfatDebug
```

Needs JDK 17, Android SDK platform 36, build-tools 36.0.0, NDK 27.2.12479018, CMake 3.22.1.
