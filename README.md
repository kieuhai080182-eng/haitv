# HAI TV Lite 1.1

Android TV IPTV player for Sony BRAVIA KDL-W800C. Java, Android API 21+, ExoPlayer 2.19.1. Experimental build.

Build: JDK 17, Gradle 8.9, Android SDK 35. Run `gradle assembleDebug`. GitHub Actions produces an APK artifact. Install the extracted APK on TV via USB or ADB. Debug signing is for testing only.

Features: HTTPS M3U playlists, sports and Vietnam groups, favorites, last channel, 720p preference, three playback retries, cached lists, remote navigation. Third-party streams are not guaranteed available or licensed in your region. Only use authorized streams. No DRM bypass, EPG or guaranteed VTVcab streams. Test on actual TV before relying on it.

## Age-restricted content

The 18+ group is hidden from ordinary groups, favorites and automatic resume. Set a 4–8 digit PIN on first use; it is stored as a salted PBKDF2 digest. Leaving the group or stopping the app locks playback. The private HTTPS M3U source requires PIN and every entry is restricted, even with missing metadata. Recognizable adult/rating labels in other playlists are also restricted. The group is empty unless authorized sources contain matching channels. No explicit streams or subscription bypass are bundled. Metadata-based filtering is not a complete parental-control system; unlabelled channels on ordinary sources cannot be reliably identified, and clearing app data resets the PIN. Debug APK; verify on physical TV.
