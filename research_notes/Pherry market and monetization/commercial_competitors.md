# Commercial / closed-source competitors for phone → computer photo & video backup over LAN (as of 3 Oct 2026)

Method note: Google Play data (rating, review count, install band, "Contains ads", in-app-purchase price range, last-updated date, visible reviews) was pulled live on 2026-10-03 from play.google.com with `hl=en&gl=es` (so IAP ranges are in EUR, billed through Play in Spain). App Store data was pulled the same day from the Spanish storefront (apps.apple.com/es) through the iTunes Search/Lookup API and the listing pages. Spanish-storefront rating counts for iOS are small; US counts are given where fetched. Anything older is labelled with its date.

## Q1. Which apps do the "whole camera roll → normal folder on my PC, locally, incrementally" job well, and which only do ad-hoc sharing? (with per-app profiles)

### Takeaway
Only a handful of commercial apps do true unattended, incremental LAN backup of the whole camera roll to a PC folder: **PhotoSync** (with its €2.49 Autotransfer or €5.99 Bundle add-on, to its free Windows/Mac Companion or to an SMB share), **FolderSync** (SMB/SFTP folder pairs, plus a new desktop app for Windows/macOS/Linux), **Resilio Sync** (P2P folder sync; now owned by Nasuni and its Android app is described as not running reliably in the background), **Droid Transfer** (Windows only, "new photos only" exports, manual), and the NAS-tied apps (**Synology Photos/BeePhotos, QNAP QuMagie**). Everything else is either manual batch transfer (Photo Transfer App, Simple Transfer, Feem, Send Anywhere, Quick Share, Phone Link/File Explorer), a phone-to-phone sharing app full of ads (SHAREit, Xender, Zapya), a remote-management suite (AirDroid), or cloud-first (Google Photos, OneDrive, Dropbox, Amazon Photos, Mylio's optional cloud).

### Cited Findings

**A. Apps that do automatic or incremental backup to a computer or NAS**

*PhotoSync (touchbyte GmbH, Germany): the closest commercial analogue to Pherry*
- Android listing: "Wirelessly and automatically transfer, backup and share photos & videos between your Android devices, computer, iPhone, iPad, NAS, cloud and photo services"; native apps for Android, iOS, Windows & Mac; released Apr 3, 2014; last updated Sep 10, 2026 — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es)
- Free on Android: "Backup photos & videos from Android phone / tablet to computer over WiFi or Portable WiFi Hotspot", which needs "either a web browser or the recommended, FREE PhotoSync Companion utility" on the computer. Phone-to-phone and Android↔iPhone transfers are also free — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es)
- Background "Autotransfer" is paid. Its triggers are a new photo taken (instant), joining a chosen Wi-Fi SSID, arriving at a geolocation, charging, or a time schedule. It can back up to a PC/Mac, to NAS over SMB/(S)FTP/WebDAV, or to cloud services, with a 7-day trial — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es); [Autotransfer Add-On listing](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.autotransfer&hl=en&gl=es)
- PhotoSync Companion is FREE for Windows PC and Mac ("Drag & Drop Transfers", "Automatic Device Detection"). Linux has no native companion; Linux users rely on the browser or SMB target — [PhotoSync site](https://www.photosync-app.com/pages/premium); [PhotoSync downloads](https://www.photosync-app.com/downloads)
- iOS free tier is crippled: photos and videos transfer at reduced quality, and RAW/HEIC are converted to JPEG. Premium unlocks full quality, AutoTransfer, client-side encryption, and S3/Wasabi/Backblaze — [App Store ES](https://apps.apple.com/es/app/photosync-transfer-photos/id415850124)
- Account: none required for computer/NAS targets (no account mentioned in listings; cloud targets use the cloud provider's own login) — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es)

*FolderSync / FolderSync Pro (Tacit Dynamics, Denmark): a generic sync engine, used for photo backup to SMB*
- "Sync to cloud based storage to and from local folders"; 20+ cloud providers plus file protocols; Tasker automation; released May 25, 2011; updated Aug 25, 2026 — [Google Play (free)](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite&hl=en&gl=es)
- New in 2025–26: FolderSync Desktop for Windows, macOS and Linux. The site banner says "New: Lifetime License Now Included with FolderSync Desktop!" The Android version is a free download with ads, and the desktop version has a free tier. FolderSync claims ~500,000 monthly users and 2,000,000 daily sync operations (vendor claim) — [foldersync.io](https://foldersync.io/)
- A user on a Galaxy S25 Ultra uses it "to automatically back up photos" (Sep 17, 2026) — [Google Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite&hl=en&gl=es)

*Resilio Sync (Resilio Inc., acquired by Nasuni in March 2026)*
- P2P sync between phone, PC, Mac, NAS and servers; "never stores any of your information on third-party servers"; Android app last updated Oct 27, 2025 — [Google Play](https://play.google.com/store/apps/details?id=com.resilio.sync&hl=en&gl=es)
- Sync 3.0 licensing: "A license is required to activate Sync 3.0… There is no more Pro version of Sync 3.0 since all Pro features are now included for free"; available "for everyone for non-commercial use" after registering for a license key; Docker support deprecated; several 32-bit/ARM platforms dropped — [Resilio register/FAQ page](https://www.resilio.com/sync/register/)
- User review (Jan 29, 2025): "The Android app still won't run in the background really… I have to manually run the Android app, then my local files (mostly phone photos, my main use case) will sync" — [Google Play](https://play.google.com/store/apps/details?id=com.resilio.sync&hl=en&gl=es)

*Droid Transfer (Wide Angle Software, UK): Windows desktop app plus an Android companion*
- Transfers messages, photos, music, contacts and call logs from Android to PC over local Wi-Fi or USB — [GetApp](https://www.getapp.com/collaboration-software/a/droid-transfer/); [Wide Angle Software](https://wideanglesoftware.com/amp/droidtransfer/index.php)
- Differential photo export: it scans the chosen PC folder and shows "all photos on your Android that haven't been saved there yet". This is user-initiated, not background — [search summary of Droid Transfer docs/reviews](https://slickdeals.net/f/18010818-auto-backup-of-phone-to-local-pc-over-wifi) (secondary source)

*SyncMe Wireless (com.bv.wifisync): historic, now gone from Play*
- Synced Android folders to Windows SMB shares over Wi-Fi with "nothing installed on your computer". Paid extras were a router-based schedule, a weekly schedule, include/exclude filters and wake-PC — [Nerdschalk guide](https://nerdschalk.com/how-to-setup-automatic-wireless-sync-between-android-and-pc/); [AndroidCommunity, 30 Jul 2014](https://androidcommunity.com/backup-your-smartphone-photos-with-syncme-wireless-20140730/)
- The Play listing for com.bv.wifisync returned "requested URL was not found" on 2026-10-03, so it is delisted. Only APK mirrors remain — [Google Play (404)](https://play.google.com/store/apps/details?id=com.bv.wifisync&hl=en&gl=es); [APKCombo](https://apkcombo.com/syncme-wireless/com.bv.wifisync/)

*Mylio Photos (Mylio LLC): local-first, P2P photo library with an account*
- "Secure peer-to-peer connection between devices… No cloud uploads are necessary" ("I take a photo on my iPhone—it shows up on my Windows PC at home as soon as I launch Mylio Photos"). An optional E2EE "Mylio SecureCloud" exists. Platforms: Windows, macOS, Android, iOS (no Linux). **A Mylio account is required** — [mylio.com/pricing](https://mylio.com/pricing)
- A free tier exists, but cross-device sync is the paid "Mylio Photos+" feature (2023 relaunch as a free single-device app) — [Mylio News](https://news.mylio.com/announcing-free-mylio-photos-software-without-file-limits-and-improved-mylio-photos-subscription/); [Fstoppers](https://fstoppers.com/post-production/mylio-photos-relaunching-free-app-631791) (details from search summary, not fully verified)

*NAS / hardware-tied*
- Synology Photos: "You must own a Synology NAS with DiskStation Manager 7.0 or above". Offers photo backup and browsing by timeline or folder structure — [Google Play](https://play.google.com/store/apps/details?id=com.synology.projectkailash&hl=en&gl=es)
- Synology BeeStation (consumer "personal cloud" box) does automatic phone backup through the BeePhotos app. Priced at about $219.99, and the BeeStation Plus 8TB at about $409.99 — [XDA](https://www.xda-developers.com/synology-beestation-review/); [How-To Geek](https://www.howtogeek.com/synology-beestation-review/); [Neowin](https://www.neowin.net/reviews/synology-beestation-plus-review-a-worthy-upgrade-from-the-original/)
- QNAP QuMagie Mobile: "automatically upload your mobile multimedia files to the NAS"; needs QuMagie running on a QNAP NAS — [Google Play](https://play.google.com/store/apps/details?id=com.qnap.mobile.qumagie&hl=en&gl=es)

**B. Manual or batch transfer apps (no unattended incremental backup)**

*Photo Transfer App (originally Bitwise Software SL; now published as "Photo Transfer: Send via WiFi" by Mobileware Studio SL, Madrid)*
- phototransferapp.com's Android download buttons point to Play package `com.phototransfer`, whose developer is shown as "Mobileware Studio". The iOS app id365152940 (released 2010) is now sold by "Mobileware Studio SL" — [phototransferapp.com/android](https://www.phototransferapp.com/android/); [App Store ES](https://apps.apple.com/es/app/photo-transfer-env%C3%ADa-por-wifi/id365152940)
- Android: works from the share menu; receivers are Windows, macOS, iPhone/iPad, web browser and other Androids; can also push to Google Drive/Dropbox/OneDrive/Flickr or SMB/WebDAV NAS; "No Google account required… no sign-in, no cloud sync" — [phototransferapp.com/android](https://www.phototransferapp.com/android/)
- Windows receiver ("save to any folder", keeps EXIF/GPS, Windows 10 1809+/11 x64) does manual batch transfers only. No scheduled/background backup or duplicate detection is described, and Linux is not mentioned — [phototransferapp.com/win](https://www.phototransferapp.com/win/)

*Simple Transfer (Rambax LLC): iOS only*
- iPhone/iPad to Windows/Mac over Wi-Fi or USB, through a desktop app or a private web page on the computer (Linux works via browser); converts HEIC→JPG and HEVC→MOV/MP4; can auto-delete after transfer; claims "Over 7 Million Downloads" — [rambax.com](https://rambax.com/simpletransfer); [App Store ES](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506)
- No Android version found on Google Play — [Google Play search results, 2026-10-03](https://play.google.com/store/search?q=Simple%20Transfer%20photo%20video%20wifi&c=apps&hl=en&gl=es)

*Feem (FeePerfect AG): LAN file sharing*
- "Transfer… without using the Internet or uploading your files to the cloud"; "Resume interrupted transfers automatically"; sends folders and multi-GB videos; chat-style history; experimental WebShare; v6.10.0 (Aug 5, 2026); Android 9+ — [Google Play](https://play.google.com/store/apps/details?id=com.feeperfect.airsend.android&hl=en&gl=es)
- Desktop clients for Windows, macOS and Linux — [MakeUseOf](https://www.makeuseof.com/tag/transfer-files-quickly-across-devices-using-feem/); [Softpedia](https://www.softpedia.com/get/Internet/Chat/LAN-Messaging-Clients/Feem.shtml)

*Send Anywhere (Rakuten Symphony Korea)*
- One-time 6-digit key, Wi-Fi Direct, 48-hour share links, 256-bit encryption, "No login or registration required" — [Google Play](https://play.google.com/store/apps/details?id=com.estmob.android.sendanywhere&hl=en&gl=es); [App Store ES](https://apps.apple.com/es/app/send-anywhere-file-transfer/id596642855)

*Easy Photo Transfer / "Wireless Transfer App" (long tail)*
- The names are ambiguous. In the ES App Store, "Wireless Transfer" (Shenzhen Socusoft) costs €2.99 and was last updated 2020-06-22, so it is effectively abandoned. "File Sync: Easy Photo Transfer" (Sixbytes PLT) has 0 ratings. "Pasar Fotos / WiFi Album" has 4.1★ from 20 ratings and works through the computer's browser — [iTunes Search API results via App Store ES](https://apps.apple.com/es/app/wireless-transfer/id543119010); [File Sync](https://apps.apple.com/es/app/file-sync-easy-photo-transfer/id1588207923); [Pasar Fotos](https://apps.apple.com/es/app/pasar-fotos-wifi-transfer/id465587383)

**C. Phone-to-phone sharing apps (SHAREit, Xender, Zapya)**
- Xender pitches phone-to-phone sharing ("Faster… than Quick Share and AirDrop"). It contains ads and has no IAP — [Google Play](https://play.google.com/store/apps/details?id=cn.xender&hl=en&gl=es)
- SHAREit also bundles a video downloader and a file manager — [Google Play](https://play.google.com/store/apps/details?id=com.lenovo.anyshare.gps&hl=en&gl=es)
- Zapya shares to Android, iOS, Windows PC and Mac offline — [Google Play](https://play.google.com/store/apps/details?id=com.dewmobile.kuaiya.play&hl=en&gl=es)

**D. Remote-management suite: AirDroid (Sand Studio)**
- AirDroid is a "personal mobile device management suite": file transfer, screen mirroring, remote control, SMS/notifications — [Google Play](https://play.google.com/store/apps/details?id=com.sand.airdroid&hl=en&gl=es)
- LAN transfers are unlimited on the free tier. Remote transfers are capped — [AirDroid pricing](https://www.airdroid.com/pricing/airdroid-personal/)
- Uses an AirDroid account ("free account" with a remote-data quota) — [AirDroid Help](https://help.airdroid.com/hc/en-us/articles/360004250234-What-the-different-between-AirDroid-Personal-Premium-Free-account)

**E. Built-in OS options**
- Microsoft Phone Link: the Photos section was removed from Phone Link and "moved… to File Explorer" (announced Nov 2025; Windows Latest reported on Dec 20, 2025 that it was "stopping in the coming days"). Enable it via Settings > Bluetooth & devices > Mobile devices > Manage devices > "Show mobile device in File Explorer". It is manual browsing/copy with no automatic backup, can be slow or stuck on "syncing", and has no iPhone support — [Windows Latest, 7 Nov 2025](https://www.windowslatest.com/2025/11/07/windows-11-phone-link-app-is-losing-photos-feature-android-gallery-moving-to-file-explorer/); [Windows Latest, 20 Dec 2025](https://www.windowslatest.com/2025/12/20/microsoft-wants-you-to-use-windows-11-file-explorer-for-viewing-android-phones-photos-not-phone-link-app-no-iphone-support-for-now/)
- File Explorer access works best with Android 11+ and a recent Link to Windows build — [WindowsForum](https://windowsforum.com/news/wirelessly-access-android-phone-storage-in-windows-11-file-explorer.378956/)
- Google Quick Share for Windows: 64-bit Windows 10+, Android 6.0+, Bluetooth + Wi-Fi, devices within ~16 ft. A Google account is optional ("To access all options, use… your Google Account"). Visibility modes are Everyone / Contacts / Your devices / No one. Files land in Downloads\Quick Share. Manual sharing only — [Google Android Help](https://support.google.com/android/answer/13801258?hl=en)
- Samsung Smart Switch: migration tool between phones; PC version backs up the phone to the computer. Search results say PC backup needs a USB cable, while some third-party guides claim Wi-Fi works (conflicting, unverified) — [Samsung support](https://www.samsung.com/us/support/answer/ANS10002458/); [Samsung AU FAQ](https://www.samsung.com/au/apps/smart-switch/faq-smart-switch-pc-or-mac)
- Apple: to import iPhone photos on Windows you install the Apple Devices app and "connect your iPhone or iPad to your PC with a USB cable". On Mac, Photos/Image Capture import works over USB. The wireless route is iCloud Photos (cloud). AirDrop works only between Apple devices — [Apple Support 120267](https://support.apple.com/en-us/120267)

**F. Cloud-first alternatives (all need an account and cloud storage)**
- Google Photos: 15 GB free per Google account; Google One in Spain costs Basic 100 GB €1.99/mo, Google AI Plus 2 TB €9.99/mo, Google AI Pro 5 TB €21.99/mo — [Google One plans ES](https://one.google.com/about/plans?hl=es&gl=ES)
- OneDrive: 5 GB free with Camera Upload; Spain prices are Microsoft 365 Basic 100 GB €20/yr (€2/mo), Personal 1 TB €99/yr (€10/mo), Family up to 6 TB €129/yr, Premium €219/yr — [Microsoft ES](https://www.microsoft.com/es-es/microsoft-365/onedrive/onedrive-plans-and-pricing); [Google Play](https://play.google.com/store/apps/details?id=com.microsoft.skydrive&hl=en&gl=es)
- Dropbox: Basic 2 GB free; Plus 2 TB €9.99/mo; camera-roll auto-upload is in the app — [Dropbox plans ES](https://www.dropbox.com/plans?hl=es); [Google Play](https://play.google.com/store/apps/details?id=com.dropbox.android&hl=en&gl=es)
- Amazon Photos: Prime members get unlimited full-resolution photo storage plus 5 GB video (available in ES); everyone else gets 5 GB. Prime Spain is €49.90/yr — [Google Play](https://play.google.com/store/apps/details?id=com.amazon.clouddrive.photos&hl=en&gl=es); [ADSLZone](https://www.adslzone.net/noticias/ciencia/amazon-prime-guardar-fotos-ilimitadas-nube/)

### Inferences
- The "unattended, whole-library, incremental, to a plain PC folder, no account" job is served commercially by only two mainstream apps:
  - PhotoSync: polished for it, but paid add-ons, and Linux only via browser/SMB.
  - FolderSync: generic and technical, and requires SMB setup on the PC.
- Resilio could do the job in theory but is drifting:
  - Owned by an enterprise acquirer (Nasuni).
  - Android app last updated Oct 2025.
  - Background execution problems reported.
- The NAS apps do it well but require €200–€400+ hardware.
- Pherry's combination is not advertised by any commercial competitor found:
  - Dedicated desktop receiver that includes Linux.
  - Per-file verified "saved" receipts (SHA-256).
  - Multiple phones per computer.
  - QR pairing.
  - Share-sheet quick send.
- Photo Transfer App and Simple Transfer are the most commonly recommended "wireless photo transfer" apps, but both are manual batch tools with harsh free limits (5 per batch; oldest 50 per album). That leaves a gap for "set and forget".
- Built-in OS options got weaker on Windows in late 2025: Phone Link lost Photos and File Explorer access is manual. None of the built-ins does incremental backup to a chosen folder.

### Gaps
- No primary source confirmed whether PhotoSync's Android Autotransfer reliably handles 20,000+ item first runs. Evidence is anecdotal (see Q2).
- Could not load Droid Transfer's official buy page (empty render); its pricing comes from GetApp/Capterra.
- Mylio's exact free-tier limits are not verified from a primary page (the Mylio community FAQ returned 403).
- Samsung Smart Switch PC Wi-Fi capability: conflicting third-party claims, not verified on Samsung's page.

## Q2. What do users praise and complain about?

### Takeaway
Praise centres on "it just works, no cloud" and responsive developers (PhotoSync). The recurring complaints Pherry can design against:
- Background/auto backup silently stopping: Android task killing, app hibernation/"archive", Resilio not running in the background.
- Errors that abort whole batches on large libraries without saying which file failed.
- Duplicates or failure to detect already-saved photos.
- Paywalls on full quality or more than a handful of items.
- Ad overload in the sharing apps.
- Account or credit-card friction.
- Stagnating apps after ownership changes.

### Cited Findings
- PhotoSync, praise (Nov 18, 2024, 63 people found it helpful): "works well… a lot of customization… developer has been quick to respond". Complaint in the same review: "the auto sync add on doesn't always, but that's probably partly to do with background task control", and there is no way to route videos and pictures to different places automatically — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es)
- PhotoSync Bundle, large-library failure (Apr 13, 2021): "when I sync all of my 2,000+ pictures via FTP, it kicks out an error every so often and stops all file transfer. It doesn't tell you what the problem is… would be nice if the program would skip the problem file and continue… a log showing which files had problems" — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.fullfeatured&hl=en&gl=es)
- PhotoSync Bundle (Apr 28, 2020): a buyer of the bundle for Google Photos cloud sync said it failed "half the time" — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.fullfeatured&hl=en&gl=es)
- PhotoSync iOS: one reviewer called paying for original-quality transfers deceptive and uninstalled. Another (Oct 2017) found transfers unreliable and the PC not recognised, "horrible after paying". Positive reviews say it "works wonderfully" but ask for a cheaper lifetime price — [App Store ES](https://apps.apple.com/es/app/photosync-transfer-photos/id415850124)
- Third-party summary of PhotoSync reviews: a user "trying to transfer around 2,000 photos… couldn't get all of them transferred" even when split into folders of 50–300 — [search summary of review aggregators](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews) (secondary)
- FolderSync Pro (Aug 19, 2026): "Doesn't handle Android's inactive app archive so I came back and found it hasn't been backing up for a month. No notifications, no warnings… showing green 'success'… last 'successful' sync it's a month ago." The same reviewer also reported a confusing "V1 and V2 split", slow transfers, and a developer who won't reply — [Google Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.full&hl=en&gl=es)
- FolderSync free (Jul 7, 2023): a user objected to being asked to create an account and authenticate a credit card for the ad-supported version (reviewer's claim, not verified) — [Google Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite&hl=en&gl=es)
- Resilio Sync (Jan 29, 2025): the Android app "won't run in the background" and must be relaunched after every reboot — [Google Play](https://play.google.com/store/apps/details?id=com.resilio.sync&hl=en&gl=es)
- Photo Transfer App:
  - Sep 12, 2026: worked well in the past, but after updates in recent months "users were having a lot of problems"; the reviewer is "dubious about paying for the PRO version" — [Google Play](https://play.google.com/store/apps/details?id=com.phototransfer&hl=en&gl=es)
  - May 4, 2026: "This used to be consistently good at simple transfers to my lap top" — [Google Play](https://play.google.com/store/apps/details?id=com.phototransfer&hl=en&gl=es)
  - iOS, Dec 2024: updates create duplicate photos and the app "no detecta las fotos que ya tienes guardadas" ("doesn't detect photos you've already saved") — [App Store ES](https://apps.apple.com/es/app/photo-transfer-env%C3%ADa-por-wifi/id365152940)
- Simple Transfer (Oct 14, 2024): "Lo único que cierra siempre al alcanzar los 800 fotos enviadas" ("it always closes after 800 photos sent"). Aug 3, 2024: wants the original IMG… filename kept instead of a long renamed format — [App Store ES](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506)
- SHAREit (Jul 17, 2026): "barely extract and share files because of the limitless amount of ads popping up… ads just start popping up one after another." The developer replied "some ads are needed to maintain our app" — [Google Play](https://play.google.com/store/apps/details?id=com.lenovo.anyshare.gps&hl=en&gl=es)
- SHAREit security: Trend Micro (Feb 2021) disclosed flaws allowing data leaks, remote code execution and MITM APK replacement. They went unpatched for 3 months after private disclosure and were later fixed — [BleepingComputer](https://www.bleepingcomputer.com/news/security/shareit-fixes-security-bugs-in-app-with-1-billion-downloads/); [Android Central](https://www.androidcentral.com/shareits-security-flaws-are-good-reason-switch-nearby-share)
- Xender (Aug 18, 2026): a user questioned the new "AI photos and videos" tab and reported an app-install bug — [Google Play](https://play.google.com/store/apps/details?id=cn.xender&hl=en&gl=es)
- Zapya (Aug 7, 2026): the new version is "a downgrade"; APK backup/sharing and the PC controller were removed — [Google Play](https://play.google.com/store/apps/details?id=com.dewmobile.kuaiya.play&hl=en&gl=es)
- Send Anywhere:
  - Dec 6, 2024: "2 stars in memory of what this app used to be" (degraded in recent months) — [Google Play](https://play.google.com/store/apps/details?id=com.estmob.android.sendanywhere&hl=en&gl=es)
  - 2020: phone→PC delivery arrives as a .zip the user couldn't open — [Google Play](https://play.google.com/store/apps/details?id=com.estmob.android.sendanywhere&hl=en&gl=es)
  - Developer (2022): "no further plans to support languages other than Korean and English" (relevant to Spanish users) — [App Store ES](https://apps.apple.com/es/app/send-anywhere-file-transfer/id596642855)
- Feem:
  - May 29, 2021: "Does exactly what it says"; the ads are click-away, not forced — [Google Play](https://play.google.com/store/apps/details?id=com.feeperfect.airsend.android&hl=en&gl=es)
  - Jun 1, 2026: speed about 3–5 MB/s on a hotspot; a new update broke the back button — [Google Play](https://play.google.com/store/apps/details?id=com.feeperfect.airsend.android&hl=en&gl=es)
- Mylio:
  - Android, Aug 9, 2026: "crashes when trying to setup… No way i would pay a subscription for something that i am not confident about." Aug 5, 2026: "The mobile app has never remained open for more than five minute[s]" — [Google Play](https://play.google.com/store/apps/details?id=com.myliollc.mylio&hl=en&gl=es)
  - iOS: "25€ per month is way too expensive just to sync photos" — [App Store ES](https://apps.apple.com/es/app/mylio-photos/id908787435)
- AirDroid: reviewers cite controversies over security and paid plans — [Deskin blog review](https://deskin.io/resource/blog/airdroid-review) (competitor-authored, treat with caution)
- AirDroid (Sep 4, 2026): a user wants auto-logout for privacy on shared devices — [Google Play](https://play.google.com/store/apps/details?id=com.sand.airdroid&hl=en&gl=es)
- Synology Photos:
  - Feb 4, 2026: photos are not shown in original quality unless downloaded, and you "cannot share photos from other apps" — [Google Play](https://play.google.com/store/apps/details?id=com.synology.projectkailash&hl=en&gl=es)
  - 2022: no video playback in-app — [Google Play](https://play.google.com/store/apps/details?id=com.synology.projectkailash&hl=en&gl=es)
- QuMagie (Jun 9, 2026): it should show local phone copies instead of re-downloading from the NAS ("should work like Google Photos") — [Google Play](https://play.google.com/store/apps/details?id=com.qnap.mobile.qumagie&hl=en&gl=es)
- Smart Switch (Aug 23, 2024): "I really wish there was a pause function… battery in one phone ran out… I wish it just saved as it went" — [Google Play](https://play.google.com/store/apps/details?id=com.sec.android.easyMover&hl=en&gl=es)
- Phone Link → File Explorer: slower syncing, sometimes stuck at "syncing", and folder-by-folder instead of a unified gallery — [Windows Latest](https://www.windowslatest.com/2025/12/20/microsoft-wants-you-to-use-windows-11-file-explorer-for-viewing-android-phones-photos-not-phone-link-app-no-iphone-support-for-now/)
- Google Photos (Apr 20, 2026): too many memories/AI notifications and pop-ups — [Google Play](https://play.google.com/store/apps/details?id=com.google.android.apps.photos&hl=en&gl=es)

### Inferences
- These complaints map directly onto features Pherry already has:
  - Per-file receipts and resumable chunks address "error stops whole batch / no idea which file failed".
  - Hash verification and incremental runs address "duplicates / doesn't detect already-saved".
  - Resume addresses "no pause".
- The FolderSync "month without backup, still shows green" review suggests Pherry should surface staleness loudly. Examples: last-successful-backup age on both phone and desktop, and a notification when the app is hibernated or archived by Android.
- Keeping original filenames matters to users (Simple Transfer review).
- An ad-free, no-account experience is a real differentiator against SHAREit/Xender/Zapya/Feem/Send Anywhere/AirDroid, all of which "contain ads" on Play.

### Gaps
- Could not retrieve Reddit threads directly. Search queries returned mostly non-Reddit pages, so Reddit sentiment (r/Android, r/DataHoarder, r/selfhosted) is not represented here beyond store reviews.
- No quantitative failure-rate data exists for any app on 20k+ libraries.

## Q3. What does each app charge in 2026 (EUR where available)?

### Takeaway
The market splits into five models:
- Cheap one-time add-ons: PhotoSync on Android, €2.49–€5.99; FolderSync Pro, €6.99.
- Mixed subscription plus lifetime on iOS: PhotoSync €0.99/mo to €29.99 lifetime; Simple Transfer €14.99/yr to €79.99 lifetime; Photo Transfer €4.99/mo to €99.99 lifetime.
- Subscription-only suites: AirDroid $3.99/mo or $29.99/yr; Mylio €29/mo or €249.99/yr on iOS.
- Ad-funded free apps: SHAREit, Xender, Zapya, Send Anywhere, Feem.
- Free but hardware- or cloud-tied: NAS apps, and cloud storage at €1.99–€10/mo.

### Cited Findings
- **PhotoSync**, measured 2026-10-03:
  - Android: free app "Contains ads · In-app purchases", IAP range €0.99–€24.99 — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es)
  - Android: separate one-time license apps — Autotransfer Add-On €2.49 (also removes ads) and Bundle Add-On €5.99 ("all PhotoSync Autotransfer, NAS and Cloud capabilities", "save 20%") — [Autotransfer](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.autotransfer&hl=en&gl=es); [Bundle](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.fullfeatured&hl=en&gl=es)
  - iOS (ES): Premium monthly €0.99, Premium annual €6.99, Pro lifetime €6.99, Premium lifetime €29.99 (an alternate €17.99 lifetime SKU is also listed) — [App Store ES](https://apps.apple.com/es/app/photosync-transfer-photos/id415850124)
  - Companion for Windows/Mac: free — [PhotoSync](https://www.photosync-app.com/pages/premium)
  - Policy statement (Sep 2019): "We are not following the subscription-only route! All upgrades are available as Lifetime-Purchases. The Premium version is also available as subscription (including a free trial)" — [PhotoSync on X](https://x.com/photosync_app/status/1174339897349554176)
  - Older USD figures (undated aggregator): Pro lifetime $5.99, Premium lifetime $24.99, Premium $0.99/mo or $6.49/yr — [search summary](https://www.oreateai.com/blog/understanding-the-cost-of-photosync-a-comprehensive-guide/a986677c12498c02dce25fb87b6230e2)
- **Photo Transfer App** (Mobileware Studio / ex-Bitwise):
  - Free tier is limited to 5 photos or videos per batch; PRO is unlimited, with full resolution in both — [phototransferapp.com](https://www.phototransferapp.com/android/)
  - Android IAP €4.19–€25.99; "Contains ads" — [Google Play](https://play.google.com/store/apps/details?id=com.phototransfer&hl=en&gl=es)
  - iOS IAP (ES): monthly €4.99, annual SKUs €9.99 / €39.99 / €44.99, lifetime €99.99. PRO adds SMB/WebDAV NAS, USB, Live Photo motion and the web-browser receiver — [App Store ES](https://apps.apple.com/es/app/photo-transfer-env%C3%ADa-por-wifi/id365152940)
  - PRO is bought in the phone app; the Windows receiver is free on the Microsoft Store — [phototransferapp.com/win](https://www.phototransferapp.com/win/)
- **Simple Transfer** (iOS):
  - IAP (ES): Yearly Premium €14.99, Yearly €34.99, Lifetime Premium €59.99, Lifetime €79.99, Legacy Pro €22.99, Photo Cleaner €9.99 — [App Store ES](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506)
  - Free mode transfers only "the oldest 50 items per album", after a 10-item unrestricted trial — [App Store ES](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506)
- **FolderSync**:
  - Free version contains ads; IAP €4.79–€6.99 — [Google Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite&hl=en&gl=es)
  - FolderSync Pro (separate paid app): €6.99 one-time — [Google Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.full&hl=en&gl=es)
  - Desktop: free tier plus a "Lifetime License" (price not shown on the homepage) — [foldersync.io](https://foldersync.io/)
  - An older third-party source gives a $10–$80 perpetual range (undated, unverified) — [search summary](https://alternativeto.net/software/foldersync/about/)
- **Resilio Sync**:
  - Sync 3.0 is free for non-commercial use with a registered license key, and "all Pro features are now included for free". Previous Home Pro / Family licenses still work, and refunds are offered for purchases within 6 months before 3.0 — [Resilio](https://www.resilio.com/sync/register/)
  - Conflict: 2026-dated aggregators still list "Home Pro $59.99 one-time" and "Family $99/yr", which looks like stale pre-3.0 pricing — [Capterra](https://www.capterra.com/p/173194/Resilio-Sync/); [OzBargain (older deal, Home Pro normally US$59.99)](https://www.ozbargain.com.au/node/324500)
- **AirDroid Personal**:
  - Free: 2 Android devices, remote transfers capped at 30 MB per file and 200 MB total, LAN unlimited — [AirDroid pricing](https://www.airdroid.com/pricing/airdroid-personal/)
  - Premium: $3.99/mo or $29.99/yr (shown as "$2.50/month"), 3 Android devices, 1 GB per file remote, unlimited remote data — [AirDroid pricing](https://www.airdroid.com/pricing/airdroid-personal/)
  - Play IAP range €0.50–€349.99; "Contains ads" — [Google Play](https://play.google.com/store/apps/details?id=com.sand.airdroid&hl=en&gl=es)
- **Send Anywhere**: free with ads; Remove Ads is €16.99 on Play and €17.99 on iOS — [Google Play](https://play.google.com/store/apps/details?id=com.estmob.android.sendanywhere&hl=en&gl=es); [App Store ES](https://apps.apple.com/es/app/send-anywhere-file-transfer/id596642855)
- **Feem**:
  - iOS "Unlock Feem Pro" €5.99 — [App Store ES](https://apps.apple.com/es/app/feem-share-files-offline/id1046483430)
  - Android is free with ads (no IAP range shown on Play) — [Google Play](https://play.google.com/store/apps/details?id=com.feeperfect.airsend.android&hl=en&gl=es)
  - Third-party sources give conflicting Feem Pro subscription prices ($4.99/yr or $9.99/yr Personal, $49.99/yr Family, $499.99/yr Business), unverified — [search results incl. FileHorse/Softpedia](https://www.filehorse.com/download-feem-for-windows/)
- **SHAREit**: ads plus IAP €0.19–€9.49. **Xender**: ads, no IAP. **Zapya**: ads plus IAP €0.99 — [SHAREit](https://play.google.com/store/apps/details?id=com.lenovo.anyshare.gps&hl=en&gl=es); [Xender](https://play.google.com/store/apps/details?id=cn.xender&hl=en&gl=es); [Zapya](https://play.google.com/store/apps/details?id=com.dewmobile.kuaiya.play&hl=en&gl=es)
- **Droid Transfer** (Windows):
  - Free trial covers 100 photos/songs, 5 messages and 2 call logs. Paid licenses: 6-month $30, 12-month $40, lifetime $70, for unlimited Android devices — [GetApp](https://www.getapp.com/collaboration-software/a/droid-transfer/); [Capterra](https://www.capterra.com/p/276094/Droid-Transfer/)
- **Mylio Photos**:
  - iOS IAP (ES): "Mylio Premium" €29.00/month or €249.99/year — [App Store ES](https://apps.apple.com/es/app/mylio-photos/id908787435)
  - A competitor comparison page says ~$20/mo or $240/yr for new individual plans "as of June 2026" (secondary, competitor-authored) — [ShutterDev](https://shutterdev.com/compare/mylio-alternative)
- **NAS**: Synology Photos and QuMagie apps are free but require the vendor's NAS. Synology BeeStation is about $219.99 (Plus 8TB about $409.99) — [Synology Photos](https://play.google.com/store/apps/details?id=com.synology.projectkailash&hl=en&gl=es); [XDA](https://www.xda-developers.com/synology-beestation-review/); [Neowin](https://www.neowin.net/reviews/synology-beestation-plus-review-a-worthy-upgrade-from-the-original/)
- **Cloud (Spain)**:
  - Google One: 100 GB €1.99/mo, 2 TB €9.99/mo, 5 TB €21.99/mo — [Google One](https://one.google.com/about/plans?hl=es&gl=ES)
  - Microsoft 365: Basic €20/yr, Personal €99/yr, Family €129/yr — [Microsoft ES](https://www.microsoft.com/es-es/microsoft-365/onedrive/onedrive-plans-and-pricing)
  - Dropbox Plus 2 TB: €9.99/mo — [Dropbox ES](https://www.dropbox.com/plans?hl=es)
  - Amazon Photos: unlimited photos with Prime at €49.90/yr; 100 GB extra video storage about €2/mo — [ADSLZone](https://www.adslzone.net/noticias/ciencia/amazon-prime-guardar-fotos-ilimitadas-nube/); [Movilzona](https://www.movilzona.es/noticias/aplicaciones/amazon-prime-almacenamiento-ilimitado-fotos/)
- **Built-ins** (Phone Link/File Explorer, Quick Share, Smart Switch, Apple Devices/Image Capture): free, bundled with the OS or vendor — [Windows Latest](https://www.windowslatest.com/2025/12/20/microsoft-wants-you-to-use-windows-11-file-explorer-for-viewing-android-phones-photos-not-phone-link-app-no-iphone-support-for-now/); [Google Help](https://support.google.com/android/answer/13801258?hl=en); [Apple Support](https://support.apple.com/en-us/120267)

### Inferences
- The direct LAN-backup competitor (PhotoSync on Android) anchors the price for "auto backup to PC" very low: €2.49–€5.99 one-time. The direct iOS photo-transfer apps anchor much higher: €15–€45/yr or €60–€100 lifetime.
- A one-time Pherry unlock in roughly the €5–€15 range would undercut iOS-style pricing while staying above PhotoSync Android's add-on price. Any subscription would compete against Google One 100 GB at €1.99/mo (€19.99/yr equivalent), which users may see as "backup solved".
- Generous free tiers in the ad-funded sharing apps mean a free tier limited per batch (Photo Transfer's 5 items) or to the oldest items (Simple Transfer's 50) draws negative reviews. A capability-gated model (manual transfers free, auto/incremental paid) is what PhotoSync and FolderSync use.

### Gaps
- Exact individual Android IAP SKUs inside PhotoSync (what the €0.99–€24.99 range maps to on Android) could not be enumerated. Play shows only the range.
- FolderSync Desktop lifetime price not found on a primary page.
- Feem Pro's current official pricing could not be loaded (feem.io/pricing returned an HTTP error).
- Droid Transfer prices are USD from aggregators. The official buy page did not render.

## Q4. Approximate Play Store / App Store ratings and install counts (captured 2026-10-03)

### Takeaway
Mass-market sharing apps have huge install bases (SHAREit 1B+, Xender 500M+, Zapya 100M+, AirDroid 50M+, Send Anywhere 10M+). The direct LAN photo-backup niche is small: PhotoSync, FolderSync and Photo Transfer each sit in the 1M+ band, and Resilio at 500K+. NAS and Mylio apps rate poorly (2.8–3.4★).

### Cited Findings
Google Play (ES storefront):
| App | Rating (reviews) | Installs | Ads / IAP | Last updated | Source |
|---|---|---|---|---|---|
| PhotoSync | 4.6 (19.9K) | 1M+ | Ads; IAP €0.99–€24.99 | Sep 10, 2026 | [Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es) |
| PhotoSync Bundle Add-On | 4.8 (3.51K) | 50K+ | €5.99 paid | Aug 21, 2025 | [Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.fullfeatured&hl=en&gl=es) |
| PhotoSync Autotransfer Add-On | 4.4 (306) | 10K+ | €2.49 paid | — | [Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.autotransfer&hl=en&gl=es) |
| FolderSync (free) | 4.3 (36.5K) | 1M+ | Ads; IAP €4.79–€6.99 | Aug 25, 2026 | [Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite&hl=en&gl=es) |
| FolderSync Pro | 4.3 (25.8K) | 100K+ | €6.99 paid | Aug 25, 2026 | [Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.full&hl=en&gl=es) |
| Photo Transfer: Send via WiFi (ex-Bitwise) | 3.9 (8.4K) | 1M+ (claims 3.1M) | Ads; IAP €4.19–€25.99 | Sep 28, 2026 | [Play](https://play.google.com/store/apps/details?id=com.phototransfer&hl=en&gl=es) |
| Resilio Sync | 4.0 (5.82K) | 500K+ | none listed | Oct 27, 2025 | [Play](https://play.google.com/store/apps/details?id=com.resilio.sync&hl=en&gl=es) |
| AirDroid | 4.1 (629K) | 50M+ | Ads; IAP €0.50–€349.99 | Aug 13, 2026 | [Play](https://play.google.com/store/apps/details?id=com.sand.airdroid&hl=en&gl=es) |
| Send Anywhere | 4.6 (347K) | 10M+ | Ads; IAP €16.99 | Jun 19, 2026 | [Play](https://play.google.com/store/apps/details?id=com.estmob.android.sendanywhere&hl=en&gl=es) |
| Feem | 3.1 (5.04K) | 1M+ | Ads | Aug 5, 2026 | [Play](https://play.google.com/store/apps/details?id=com.feeperfect.airsend.android&hl=en&gl=es) |
| Xender | 4.4 (4.57M) | 500M+ | Ads | Sep 16, 2026 | [Play](https://play.google.com/store/apps/details?id=cn.xender&hl=en&gl=es) |
| SHAREit | 4.4 (18.3M) | 1B+ | Ads; IAP €0.19–€9.49 | Sep 16, 2026 | [Play](https://play.google.com/store/apps/details?id=com.lenovo.anyshare.gps&hl=en&gl=es) |
| Zapya | 4.4 (1.24M) | 100M+ | Ads; IAP €0.99 | Sep 6, 2026 | [Play](https://play.google.com/store/apps/details?id=com.dewmobile.kuaiya.play&hl=en&gl=es) |
| Mylio Photos | 3.4 (865) | 100K+ | — | Aug 8, 2026 | [Play](https://play.google.com/store/apps/details?id=com.myliollc.mylio&hl=en&gl=es) |
| Synology Photos | 3.3 (7.29K) | 1M+ | — | Sep 14, 2026 | [Play](https://play.google.com/store/apps/details?id=com.synology.projectkailash&hl=en&gl=es) |
| QNAP QuMagie | 2.8 (~1.1K) | 100K+ | — | Sep 11, 2026 | [Play](https://play.google.com/store/apps/details?id=com.qnap.mobile.qumagie&hl=en&gl=es) |
| Link to Windows (Phone Link) | 4.4 (1.3M) | 1B+ | — | Sep 23, 2026 | [Play](https://play.google.com/store/apps/details?id=com.microsoft.appmanager&hl=en&gl=es) |
| Samsung Smart Switch | 4.0 (534K) | 1B+ | — | Sep 3, 2026 | [Play](https://play.google.com/store/apps/details?id=com.sec.android.easyMover&hl=en&gl=es) |
| Google Photos | 4.4 (54.1M) | 10B+ | IAP | Sep 29, 2026 | [Play](https://play.google.com/store/apps/details?id=com.google.android.apps.photos&hl=en&gl=es) |
| OneDrive | 4.6 (7.35M) | 5B+ | IAP €1.00–€129.00 | Oct 2, 2026 | [Play](https://play.google.com/store/apps/details?id=com.microsoft.skydrive&hl=en&gl=es) |
| Dropbox | 4.5 (2.33M) | 1B+ | IAP €5.99–€309.99 | Sep 29, 2026 | [Play](https://play.google.com/store/apps/details?id=com.dropbox.android&hl=en&gl=es) |
| Amazon Photos | 4.7 (1.11M) | 50M+ | IAP €1.99–€19.99 | Oct 3, 2026 | [Play](https://play.google.com/store/apps/details?id=com.amazon.clouddrive.photos&hl=en&gl=es) |

Apple App Store (ES storefront unless noted; via iTunes Search/Lookup API):
- PhotoSync: 4.71★ (934 ES); US 4.75★ (8,234); updated 2026-09-04 — [App Store](https://apps.apple.com/es/app/photosync-sincronizar-fotos/id415850124)
- Photo Transfer (Mobileware Studio SL): 4.60★ (445 ES); US 4.63★ (11,470); updated 2026-09-29 — [App Store](https://apps.apple.com/es/app/photo-transfer-env%C3%ADa-por-wifi/id365152940)
- Simple Transfer (Rambax): 4.54★ (372 ES); developer claims 7M+ downloads and 41K reviews (global) — [App Store](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506); [rambax.com](https://rambax.com/simpletransfer)
- Send Anywhere: 4.72★ (3,757) — [App Store](https://apps.apple.com/es/app/send-anywhere-file-transfer/id596642855)
- SHAREit: 4.38★ (2,355). Xender: 4.12★ (522) — [SHAREit](https://apps.apple.com/es/app/shareit-compartir-archivos/id725215120); [Xender](https://apps.apple.com/es/app/xender-transfer-share-files/id898129576)
- Resilio Sync: 4.64★ (53); last updated 2025-11-19 — [App Store](https://apps.apple.com/es/app/resilio-sync/id1126282325)
- AirDroid: File & Docs Manager: 4.00★ (85); last updated 2025-04-21 — [App Store](https://apps.apple.com/es/app/airdroid-file-docs-manager/id1194539178)
- Synology Photos: 2.89★ (102). Mylio Photos: 3.86★ (7). Feem: no ES ratings — [Synology](https://apps.apple.com/es/app/synology-photos/id1484764501); [Mylio](https://apps.apple.com/es/app/mylio-photos/id908787435); [Feem](https://apps.apple.com/es/app/feem-share-files-offline/id1046483430)

### Inferences
- The addressable "LAN photo backup to PC" niche on Android is roughly a few million installs across PhotoSync, FolderSync and Photo Transfer.
- Paid conversion looks modest: PhotoSync Bundle 50K+ and Autotransfer 10K+ installs against 1M+ for the free app, which suggests on the order of a few percent buying standalone licenses. In-app purchases inside the main app aren't counted here, so the true rate is higher.
- Ratings of 4.3–4.6 are normal for the leaders. A polished, ad-free Pherry needs to stay above about 4.5 to stand out.

### Gaps
- Play doesn't expose exact installs, only bands. iOS download counts aren't public.
- QuMagie's header showed 1.12K reviews while the reviews section showed 1.04K. Both are reported here.

## Q5. Which relevant apps were discontinued, acquired or changed hands recently, and why?

### Takeaway
Android's storage and background-execution restrictions have killed or weakened several apps: Portal (2021) and Phone Link Photos (2025). Consolidation and pivots are reshaping others: Resilio went to Nasuni (2026), Snapdrop to LimeWire (2025), and Photo Transfer App moved from Bitwise to Mobileware Studio. SyncMe Wireless has disappeared from Play.

### Cited Findings
- **Portal by Pushbullet**: shut down in October 2021. Google's changes to Android (mandatory Scoped Storage, moving away from shared storage) and Chrome stopped it from working as intended. Pushbullet itself was unaffected — [Pushbullet blog, 4 Oct 2021](https://blog.pushbullet.com/2021/10/04/closing-the-portal-app/)
- **Resilio**: Nasuni announced on March 4, 2026 that it acquired Resilio to bring its sync and caching technology into the enterprise Nasuni File Data Platform, with "no immediate changes" to current products. This followed "a torrent of exec changes" — [Nasuni](https://www.nasuni.com/nasuni-acquires-resilio/); [Resilio FAQ](https://www.resilio.com/news/nasuni-acquires-resilio/); [Blocks & Files, 5 Mar 2026](https://www.blocksandfiles.com/file/2026/03/05/nasuni-buys-resilio-following-torrent-of-exec-changes/4093612)
- Earlier, Sync 3.0 eliminated the paid Home Pro tier (all Pro features free for non-commercial use with a license key) — [Resilio](https://www.resilio.com/sync/register/)
- **Snapdrop**: acquired by LimeWire, reportedly on Feb 11, 2025. snapdrop.net now uploads files to LimeWire servers and gives you a link, instead of direct WebRTC LAN transfer. The GPL fork PairDrop preserves the original behaviour — [Johann Setzer article](https://www.johannsetzer.com/articles/snapdrop-is-gone-what-happened-and-the-best-alternatives); [Hexbear discussion](https://hexbear.net/post/4473929)
- **Microsoft Phone Link Photos**: removed from Phone Link in Nov–Dec 2025 and replaced by Android-storage browsing in File Explorer — [Windows Latest, 7 Nov 2025](https://www.windowslatest.com/2025/11/07/windows-11-phone-link-app-is-losing-photos-feature-android-gallery-moving-to-file-explorer/)
- **Photo Transfer App** ownership/branding: Play package `com.phototransfer` and iOS id365152940 are now published by Mobileware Studio (SL, Madrid), while phototransferapp.com still drives downloads. Recent reviews blame updates for new problems — [phototransferapp.com/android](https://www.phototransferapp.com/android/); [App Store ES](https://apps.apple.com/es/app/photo-transfer-env%C3%ADa-por-wifi/id365152940); [Google Play](https://play.google.com/store/apps/details?id=com.phototransfer&hl=en&gl=es)
- **SyncMe Wireless**: Play listing not found as of 2026-10-03. Only APK mirrors remain — [Google Play (404)](https://play.google.com/store/apps/details?id=com.bv.wifisync&hl=en&gl=es); [APKPure](https://m.apkpure.com/syncme-wireless/com.bv.wifisync)
- **Stagnation signals**:
  - Resilio Android last updated Oct 2025 and iOS Nov 2025 — [Play](https://play.google.com/store/apps/details?id=com.resilio.sync&hl=en&gl=es); [App Store](https://apps.apple.com/es/app/resilio-sync/id1126282325)
  - AirDroid's iOS file app last updated Apr 2025 — [App Store](https://apps.apple.com/es/app/airdroid-file-docs-manager/id1194539178)
  - "Wireless Transfer" iOS last updated Jun 2020 — [App Store](https://apps.apple.com/es/app/wireless-transfer/id543119010)
- **Zapya**: a 2026 redesign removed features such as the PC controller and APK backup, per users — [Google Play](https://play.google.com/store/apps/details?id=com.dewmobile.kuaiya.play&hl=en&gl=es)
- **Google Nearby Share for Windows**: rebranded as Quick Share — [Wikipedia: Quick Share](https://en.wikipedia.org/wiki/Quick_Share)

### Inferences
- Platform risk is the main killer in this category. Pherry must track Android storage and background policy closely: Scoped Storage, MediaStore access, foreground-service-type rules, app hibernation/archiving.
- Consolidation (Nasuni/Resilio, LimeWire/Snapdrop) is pushing formerly consumer-friendly LAN tools toward enterprise or cloud, which leaves space for a focused indie product.

### Gaps
- Could not confirm whether SyncMe Wireless was removed by the developer or by Google, or when.
- Exact date and terms of the Bitwise → Mobileware Studio transition not found.

## Q6. How do these compare to Pherry's positioning (LAN-only, no account, no cloud, full camera roll, resumable, SHA-256, receipts, incremental, multi-phone, QR pairing, share-sheet)?

### Takeaway
PhotoSync is the only commercial app that overlaps most of Pherry's feature set: free Windows/Mac companion, background auto-transfer, incremental "transfer new only", no account. But it is cluttered with ads in the free tier, splits features across paid add-ons, has no native Linux receiver, and has documented large-batch error and background-reliability complaints. Pherry's clearest differentiation:
- Verified, receipt-based reliability for 20k+ libraries.
- A first-class Linux receiver.
- Multi-phone per computer.
- No ads and no account.
- Modern Compose/Electron UX.

### Cited Findings
- PhotoSync: computer transfers free; background Autotransfer €2.49; Companion free for Windows/Mac only; free Android app "Contains ads" — [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es); [Autotransfer](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.autotransfer&hl=en&gl=es); [PhotoSync](https://www.photosync-app.com/pages/premium)
- FolderSync: Android free with ads; desktop for Windows/macOS/Linux; generic sync rather than photo-specific; a reviewer complains about silent backup stoppage — [foldersync.io](https://foldersync.io/); [Google Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.full&hl=en&gl=es)
- Photo Transfer App: share-menu flow and "no account"; 5 items per batch free; manual only — [phototransferapp.com/android](https://www.phototransferapp.com/android/); [phototransferapp.com/win](https://www.phototransferapp.com/win/)
- Feem: LAN only, with automatic resume of interrupted transfers and Windows/macOS/Linux clients, but chat-style sharing and ads — [Google Play](https://play.google.com/store/apps/details?id=com.feeperfect.airsend.android&hl=en&gl=es)
- Mylio: local P2P sync but account required and €29/mo or €249.99/yr on iOS — [mylio.com/pricing](https://mylio.com/pricing); [App Store ES](https://apps.apple.com/es/app/mylio-photos/id908787435)
- Quick Share / Phone Link: free and built in, but manual. Quick Share drops files into Downloads\Quick Share — [Google Help](https://support.google.com/android/answer/13801258?hl=en); [Windows Latest](https://www.windowslatest.com/2025/12/20/microsoft-wants-you-to-use-windows-11-file-explorer-for-viewing-android-phones-photos-not-phone-link-app-no-iphone-support-for-now/)

### Inferences
Positioning matrix (Pherry ✓ vs. competitors; derived from the findings above):

| Capability | Pherry | PhotoSync | FolderSync | Photo Transfer | Simple Transfer | Feem | Resilio | Quick Share / Phone Link | NAS apps | Mylio |
|---|---|---|---|---|---|---|---|---|---|---|
| No account | ✓ | ✓ | mostly (1 complaint) | ✓ | ✓ | ✓ | license key reg. | optional / MS link | NAS account | ✗ |
| No cloud | ✓ | ✓ (optional cloud) | ✓ (optional cloud) | ✓ (optional cloud) | ✓ | ✓ | ✓ | ✓ | ✓ (own box) | ✓ (optional cloud) |
| Whole roll, incremental, unattended | ✓ | paid add-on | ✓ (setup-heavy) | ✗ | ✗ | ✗ | ✓ (bg issues) | ✗ | ✓ | paid |
| Resumable chunks / per-file verification receipts | ✓ | not advertised | not advertised | ✗ | ✗ | resume only | block-level sync | ✗ | not advertised | not advertised |
| Linux receiver | ✓ | browser/SMB only | ✓ (desktop) | ✗ | browser | ✓ | ✓ | ✗ | n/a | ✗ |
| Multiple phones → one PC | ✓ | ✓ (implicitly) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | paid |
| Share-sheet "send a few now" | ✓ | ✓ | ✗ | ✓ | n/a | ✓ | ✗ | ✓ | ✓ | ✗ |
| Ads | none | free tier | free tier | yes | — | yes | none | none | none | none |

- Pricing room: PhotoSync's €2.49–€5.99 Android one-time pricing is the reference point for Android users. iOS-style lifetime prices (€60–€100) show willingness to pay on iPhone, which matters for Pherry's planned iOS sender.
- Messaging opportunities:
  - "Proof every file arrived" (SHA-256 receipts), against reviews about silent failures.
  - "Normal folders, original filenames" (Simple Transfer filename complaint).
  - "No ads, no account" against SHAREit, Xender, Zapya, AirDroid and Send Anywhere.
  - "Works after the Phone Link Photos removal" for Windows users.
- Risks: PhotoSync's 10+ year track record and NAS/cloud breadth. Built-in Quick Share is "good enough" for ad-hoc sends. Android background limits affect every competitor's auto-backup and will affect Pherry too.

### Gaps
- None of the competitors publicly document hash verification or per-file receipts. Absence from marketing doesn't prove absence from the product (e.g., Resilio verifies blocks internally as part of its sync protocol, which was not sourced here).
- Did not assess iMazing, TouchCopy or CopyTrans (iOS-to-PC, mostly USB) in depth. They may be relevant for the planned iOS sender.
