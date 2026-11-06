# User Demand and Pain Points: Local (No-Cloud) Phone Photo/Video Backup to a PC (as of Oct 2026)

> **How the evidence was collected (read first):** Reddit blocks both the search tool and the fetch tool used here. Reddit threads were found through the **PullPush Reddit archive API** (api.pullpush.io), which returns titles, dates, post text and comments. **Scores (s=) and comment counts (c=) for Reddit threads are archive snapshots, usually taken soon after posting, so they understate final upvotes.** Read them as lower bounds, not real popularity. Hacker News numbers (points and comments) come from the live HN/Algolia API and are reliable. All Reddit links use the canonical `reddit.com/r/<sub>/comments/<id>/` form.

---

## 1. How often do people ask "how do I back up phone photos to my PC without cloud / cable / Google Photos"? What gets recommended, and what's wrong with each recommendation?

### Takeaway
People ask this constantly, across many subreddits. A narrow set of about 24 archive queries returned about 180 on-topic threads from 2024–2026. The threads with the most comments are iPhone→Windows horror stories. Every common recommendation fails on at least one axis that Pherry targets:
- **USB/MTP** is flaky at 20k+ files.
- **Phone Link** shows only 2,000 photos, and Microsoft has removed its Photos feature.
- **Syncthing** is fiddly, and its official Android app was discontinued.
- **Immich** needs a server and its Android background backup fails silently.
- **LocalSend** is a manual, foreground-only transfer tool.
- **PhotoSync** charges for full-quality transfers, and some users report silent failures.

### Cited Findings

**Volume and intensity of the question (Reddit, 2026 unless noted)**
- "Why is transferring photos from phone to pc so hard?" (r/iphone, 2026-04-24, s≥34, c≥54). The OP has 160 GB / 7 years of photos and doesn't want to pay for iCloud. "I tried windows importer and spent 8hours having my phone plugged in. After the entire thing was completed it looks like only 40gb was actually transferred and the rest are showing as cannot be opened/corrupted." Copying directly from DCIM "gets interrupted in between." — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)
  - Commenter u/charlottekeery: "I'm pretty tech savvy and have never had such a difficult experience… I've tried several times, all of which have taken over 7 hours, only to be met with failure." — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)
  - Commenter u/Professional-Tax3077: "I do the same for the last 20 years, saving everything in External Drives. Since I have iPhone, it became a nightmare." — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)
- "Why is transferring photos and videos from iphone to pc so troublesome?" (r/iphone, 2026-07-27, s≥16, c≥40). The OP says they're reconsidering an iPhone upgrade over this. Top comment (s≥13): "Using a USB cable failed horrendously for me recently… 200+ gigs full, and the progress bar didn't even move." Another commenter: "'Unstable' is a good word for it. Sometimes it works, sometimes not." — [Reddit](https://www.reddit.com/r/iphone/comments/1v85227/)
- "Transferring 35k photos from Mi 12 Pro to Windows PC" (r/AndroidQuestions, 2026-02-04): "Windows Explorer will hang up when transferring large quantities of photos… Backups are important and I have lost a lot of data before." Replies recommend a USB-C SSD, Quick Share/LocalSend, ADB, an FTP server in CX File Explorer, File Commander, or an ADB file-manager GitHub project. Nobody named a purpose-built tool. — [Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1qvgerm/)
- "What are the options for transferring a 60gb photos folder from phone to pc?" (r/techsupport, 2026-01-08): 120k screenshots. "Every single method that I try just breaks because of the sheer amount of files. Via USB cable, wireless transfer via LocalSend, FTP or bluetooth, and even tried uploading them on OneDrive, nothing works." Replies suggest robocopy or FreeFileSync, "anything else that can rerun automatically to pick up where it left off when interrupted," or splitting the folder by hand ("Huge time waster"). — [Reddit](https://www.reddit.com/r/techsupport/comments/1q7a6vi/)
- "Samsung S22+ lost ~80GB of camera videos after Windows Cut & Paste (MTP). PC folder is 0 bytes." (r/AndroidQuestions, 2026-07-05). "Windows said the transfer completed, but it finished much faster than I expected." Reply: "This does happen with MTP cut paste." — [Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1uo73hz/)
- "What's the best way to back up photos from Android phone automatically?" (r/debian, 2025-05-19). The user moved from Windows to Linux and needs "a replacement for PhotoSync. Photosync would automatically back up all photos from my Android phone daily, without backing up the same photos it had backed up before." KDE Connect is "geared more towards transferring one or two files." Replies: Syncthing (F-Droid), FolderSync over SFTP/SMB ("All these fancy apps with client, server, their own protocol, failed me at some point"), Immich, and ADB scripts. — [Reddit](https://www.reddit.com/r/debian/comments/1kq2d1h/)
- "is there a FREE iOs app for syncing photos to computer?" (r/ios, 2026-06-13): "apps like photosync costs money… if there is an app like immich but free and *actually* works is also welcome." On LocalSend: "it doesnt perform quite well on iOS. often got stuck and hangs." — [Reddit](https://www.reddit.com/r/ios/comments/1u4c6n0/)
- "Backup photos from iOs to Linux; How are you doing it?" (r/homelab, 2026-07-08, c≥23): "I cant seem to find a workflow that i feel confident and safe about." The ideal described is an automatic copy to an "inbox" folder plus "a view of photos, where i can see which photos are synced and which can safely be deleted from the phone." — [Reddit](https://www.reddit.com/r/homelab/comments/1uqnz17/)
- "How do YOU backup photos?" (r/GrapheneOS, 2026-08-31). The user used to swap an SD card into a PC; Pixels have no SD slot. Answers: USB cable, Syncthing → NAS, Immich on NAS, Nextcloud, Proton Drive/Mega, Koofr, Zeitkapsl. — [Reddit](https://www.reddit.com/r/GrapheneOS/comments/1w3bipm/)
- Other 2025–2026 threads of the same shape:
  - "How Can I just Transfer Photos from an iPhone to a PC?" — [r/iphone 2026-06-13](https://www.reddit.com/r/iphone/comments/1u4etdf/)
  - "Is fully downloading iCloud pics to a Win11 PC really this hard?" — [r/iCloud 2025-12-18](https://www.reddit.com/r/iCloud/comments/1pq1k5w/)
  - "Need a no-loss iPhone backup to Windows 10" — [r/applehelp 2025-12-26](https://www.reddit.com/r/applehelp/comments/1pw7veo/)
  - "I can't transfer photos from iPhone to PC" — [r/iCloud 2026-04-24](https://www.reddit.com/r/iCloud/comments/1suhklo/)
  - "Free backup photos app recommendation?" (Google Photos 15 GB limit) — [r/androidapps 2026-08-08](https://www.reddit.com/r/androidapps/comments/1viqg8a/)
- Hacker News:
  - "Ask HN: What's the best way to de-Google photos?" (2025-01-25, 7 pts, 16 comments) — [HN](https://news.ycombinator.com/item?id=42824871)
  - "Ask HN: Alternatives to Google Photos" (2024-05-12, 11 pts, 18 comments) — [HN](https://hn.algolia.com/api/v1/search?query=phone%20photo%20backup&tags=story&numericFilters=created_at_i>1704067200)
  - "Ask HN: What's the 2025 stack for a self-hosted photo library with local AI?" (2025-06-30, 230 pts, 121 comments) — [HN Algolia](https://hn.algolia.com/api/v1/search?query=google%20photos&tags=story&numericFilters=points>150,created_at_i>1704067200)

**Recommendation → complaints**

- **USB cable / MTP / Windows File Explorer**
  - Hangs on large libraries, partial copies, silent data loss on cut/paste (threads above).
  - MTP is known to be slow at listing thousands of files. — [AnandTech forums](https://forums.anandtech.com/threads/mtp-loads-file-lists-slowly.2323500/post-35098809)
  - iPhone: DCIM is split into month folders, and users copy "1 month at a time." — [Reddit](https://www.reddit.com/r/iphone/comments/1v85227/)
  - Non-Pro iPhones are still USB 2. — [Reddit](https://www.reddit.com/r/iphone/comments/1v85227/)

- **Windows Photos "Import"**
  - Re-importing a previously imported folder creates duplicates named like `IMG_1234 (1).jpg`. The documented advice is "you should not manually select any folders." — [Digital Foundations (Win10-era, undated)](https://www.digitalfoundations.com.au/blog/windows-10-photos-imports-duplicates/)
  - The 2026 iPhone case: 8 hours, about 40 GB of 160 GB usable. — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)

- **Microsoft Phone Link**
  - Shows only "the 2,000 most recent photos and screenshots," and only from the Camera Roll/Screenshots folders. — [Microsoft Support](https://support.microsoft.com/en-us/topic/troubleshooting-photos-in-the-phone-link-37986f18-faa6-dd03-4277-f9543e90ec6f) (via [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/3937184/why-isnt-phone-link-syncing-recent-photos-with-my))
  - In Nov 2025 Microsoft began **removing the Photos feature from Phone Link** and pointing users to File Explorer. — [Windows Latest, 2025-11-07](https://www.windowslatest.com/2025/11/07/windows-11-phone-link-app-is-losing-photos-feature-android-gallery-moving-to-file-explorer/); [Windows Central](https://www.windowscentral.com/microsoft/windows-11/microsoft-is-removing-yet-another-handy-windows-11-feature-the-ability-to-view-photos-in-the-phone-link-app); [PCWorld](https://www.pcworld.com/article/2965868/microsoft-is-removing-one-of-the-best-features-of-phone-link.html)
  - The File Explorer replacement has no iPhone support "for now." — [Windows Latest, 2025-12-20](https://www.windowslatest.com/2025/12/20/microsoft-wants-you-to-use-windows-11-file-explorer-for-viewing-android-phones-photos-not-phone-link-app-no-iphone-support-for-now/)
  - Bug report (Jan 13, 2026): the File Explorer view showed no photos after Nov 22, 2025 (1,223 listed vs 1,344 over USB). A volunteer moderator replied that "Microsoft has stopped support for Photos in the Phone link." — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/5706198/bug-phone-link-does-not-show-photos-dated-after-no)

- **Syncthing**
  - The official Android app was discontinued in Oct 2024, with the last release in Dec 2024. The cause was Google Play's "all files access" permission review ("Demands by Google… were vague"). — [Syncthing forum](https://forum.syncthing.net/t/discontinuing-syncthing-android/23002)
  - HN thread: 418 pts, 277 comments (2024-10-20). — [HN](https://news.ycombinator.com/item?id=41895718)
  - The surviving Syncthing-Fork had a murky maintainer and signing-key handover in late 2025, which raised supply-chain alarm. — [heise](https://www.heise.de/en/news/Key-handover-in-the-dark-Syncthing-fork-community-raises-alarm-11107337.html); [HN](https://news.ycombinator.com/item?id=46184730)
  - Usability: "Are others able to use Syncthing? Am I just missing something?" (r/hexos, 2026-06-02). Photos "aren't syncing at all even though the syncthing GUI says its identified." The thread turns into POSIX/ACL permission debugging. — [Reddit](https://www.reddit.com/r/hexos/comments/1tupxrb/)
  - An HN user who uses it: "Syncthing which of course is not a mass market app, but I'm a software developer." — [HN](https://news.ycombinator.com/item?id=49290545)

- **Immich (self-hosted)**
  - Needs a server, Docker, Postgres and Redis. "Redis, Postgres and Docker just to look at your photos? Eugh"; "Followed by 300 lines of obscure config commands." — [HN, Sep 2026](https://news.ycombinator.com/item?id=49538375)
  - "Immich is unfortunately a pain in the ass." — [Reddit r/degoogleindia 2026-06-06](https://www.reddit.com/r/degoogleindia/comments/1tyc6wr/)
  - A dev built a lighter alternative "because Immich killed my old laptop" (ML models overwhelmed it). — [Reddit r/opensource 2026-01-29](https://www.reddit.com/r/opensource/comments/1qq0kum/)
  - Deleting a photo on the phone deletes it from Immich too, which confuses "free up space" users. — [Reddit r/immich 2025-10-26](https://www.reddit.com/r/immich/comments/1og8fvx/)
  - Android background backup failures: [GitHub #26115](https://github.com/immich-app/immich/issues/26115), [#24111](https://github.com/immich-app/immich/issues/24111), [#1051](https://github.com/immich-app/immich/issues/1051), [Discussion #9205](https://github.com/immich-app/immich/discussions/9205)
  - Android Police (2026-08-09), "I almost lost a week of photos before realizing my phone was sabotaging my backups": "Nothing had warned me, and nothing looked broken." — [Android Police](https://www.androidpolice.com/self-hosted-photo-backups-were-failing-until-changed-two-settings/)

- **LocalSend**
  - "LocalSend is not automatic backup software… it has no folder watching and no background sync." — [Relaaay blog](https://www.relaaay.com/blog/localsend-folder-synchronization-alternative); [PhonePhotoGuide review](https://phonephotoguide.ca/localsend-review/)
  - Open issues: auto-accept works only with the app in the foreground ([#3326](https://github.com/localsend/localsend/issues/3326)); Android transfers stop in the background even with battery optimization disabled ([#2805](https://github.com/localsend/localsend/issues/2805)); a request to preserve Live Photos/original file integrity ([#2947](https://github.com/localsend/localsend/issues/2947)).
  - It broke on 120k files in the r/techsupport case above. — [Reddit](https://www.reddit.com/r/techsupport/comments/1q7a6vi/)

- **PhotoSync**
  - Full-quality transfers are paywalled. The free tier converts RAW/HEIC to JPEG. — [mwm.ai](https://mwm.ai/apps/photosync-transfer-photos/415850124)
  - 1–3★ reviews: "Reports success even if upload fails"; "Only less than the 134 latest photos/videos actually exist on my Mac"; "My PC is no longer recognised." — [JustUseApp](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews)
  - No Linux desktop path (implied by the r/debian thread above).

- **Google Photos / iCloud** (the default answer for non-technical users)
  - The 15 GB / 5 GB caps push people out (see Q2).
  - Google Photos "doesn't even record the directory structure it sucks photos from… It's backup with no proper restore function." — [Reddit r/AndroidQuestions 2026-07-03](https://www.reddit.com/r/AndroidQuestions/comments/1umhkgp/)
  - iCloud web download: "Doesn't iCloud only let you download 1,000 at a time?" (user claim). Also: the plain download button "will convert all photos to JPEG, compress them and lower the resolution" (user claim, not verified). — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)

- **Other suggestions seen:** USB-C flash drive or SSD plugged into the phone (the top answer, s≥8, in a pre-factory-reset thread) — [Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1umhkgp/). Also FolderSync, Nextcloud, ADB, robocopy/FreeFileSync, ACDSee Mobile Sync, Parachute (iOS), and 3uTools.

### Inferences
- The question recurs weekly or more across r/iphone, r/iCloud, r/applehelp, r/AndroidQuestions, r/androidapps, r/techsupport, r/homelab, r/selfhosted, r/degoogle, r/GrapheneOS and others. There is no canonical answer; each thread produces 5–10 different workarounds. That fragmentation is itself a demand signal.
- The threads with the highest emotion and comment counts are **iPhone→Windows**. That supports prioritizing the planned iOS sender. On Android the pain is concentrated in **large libraries (20k–120k files)**, which matches Pherry's resumable, verified, incremental design.
- The recurring wish list in users' own words maps closely to Pherry's features:
  - "pick up where it left off when interrupted" → resumable transfers
  - "which photos are synced and which can safely be deleted" → per-file saved receipts
  - "without backing up the same photos it had backed up before" → incremental re-runs
  - "respects folders" → normal folders
  - "catch where it left off if i change my phone" → multiple phones / incremental

### Gaps
- No absolute query volume (Google Trends or Reddit search counts) could be obtained. Reddit is blocked and the archive caps results at 100 per query. The ~180-thread figure is a lower bound from a limited query set, not a market measure.
- Final upvote counts for Reddit threads are unavailable (archive snapshots only).
- Subreddit-specific archive queries (r/degoogle, r/DataHoarder, r/selfhosted, r/privacy, r/googlephotos) were rate-limited and didn't complete, so those communities are under-sampled.

---

## 2. What drives demand: storage limits and pricing, privacy, de-Googling, Takeout pain

### Takeaway
Three forces push people toward local backup:
1. **Storage caps that haven't moved in years.** Google's 15 GB is shared with Gmail and Drive. iCloud's 5 GB hasn't changed since 2011.
2. **Upsell dark patterns** around those caps.
3. **Privacy and account-lock fears.**

Price increases exist but are regional. The strongest pull is "I don't want another subscription" plus "I don't trust a single cloud account."

### Cited Findings

**Storage limits and pricing**
- Google: 15 GB is shared across Drive, Gmail and Photos, and going over the limit interrupts all three. — [Google One Help](https://support.google.com/googleone/answer/17231329?hl=en)
- Google One price increases:
  - Feb 18, 2025: Australia, Brazil, Chile, Colombia, Egypt, Ghana, Indonesia, Japan, Kazakhstan, Mexico, Nigeria, Pakistan, Paraguay, Peru, Philippines, Sri Lanka, Türkiye and Tanzania. — [Google One Help](https://support.google.com/googleone/answer/17231329?hl=en)
  - July 27, 2026: Algeria, Egypt, Nigeria, Pakistan and Turkey (renewals on or after Aug 26, 2026). — [Google One Help](https://support.google.com/googleone/answer/17251824?hl=en)
  - No 2025–26 US/EU storage-tier increase was found.
- US price point as users report it: "I pay 20 dollars a year for 100gigs" ([Reddit 2026-07-03](https://www.reddit.com/r/AndroidQuestions/comments/1umhkgp/)); "roughly $2/month for 100GB" ([HN, Sep 2026](https://news.ycombinator.com/item?id=49538375)).
- Google One reached **150M subscribers**, up 50% from 100M in Feb 2024, with growth driven partly by the $19.99 AI plan. — [Sherwood News](https://sherwood.news/tech/google-one-the-search-giants-paid-storage-and-ai-service-now-has-150-million/); [Android Police](https://www.androidpolice.com/google-one-subscriber-base-grows-50-in-15-months/)
- Pixel free storage: the original Pixel had unlimited original quality. Pixel 2–5 get unlimited "Storage saver" (compressed). Pixel 6 and later get **no free Photos storage**. — [ScreenRant](https://screenrant.com/pixel-6-google-photos-free-unlimited-backups-explained/); [Tom's Guide](https://www.tomsguide.com/news/google-pixel-6-wont-get-unlimited-photo-storage-after-all)
  - Users still route photos through old Pixels via Syncthing-Fork to get free storage. — [Reddit r/GooglePixel 2026-04-11](https://www.reddit.com/r/GooglePixel/comments/1silkkn/)
- iCloud: 5 GB free since June 2011. Paid tiers: 50 GB $0.99, 200 GB $2.99, 2 TB $9.99, 6 TB $29.99, 12 TB $59.99 per month. "50GB is probably barely enough for most peoples iPhone backup at this point." — [9to5Mac, 2025-01-26](https://9to5mac.com/2025/01/26/apple-rethink-icloud-storage-tiers/)
- iCloud class action (filed 2024) alleges Apple keeps the free tier at 5 GB to push paid plans. — [TechTimes, 2024-03](https://www.techtimes.com/articles/302249/20240303/apple-faces-legal-battle-over-icloud-storage-limits-alleging-exploitation-users.htm); [Interesting Engineering](https://interestingengineering.com/culture/is-apples-5gb-icloud-a-ploy-lawsuit-says-yes). A legal-guide site says Apple's motion to dismiss was denied ([Lawfold](https://lawfold.com/icloud-storage-class-action-lawsuit/)). That claim is not verified against court records.
- HN, "iCloud backup – 5GB available, but I can't use it" (2026-09-16, 8 pts): iCloud won't partially back up a library larger than the free quota. One user plans "a usb drive… no need to upload to yet-another-saas." — [HN](https://news.ycombinator.com/item?id=49721254)
- **Western Digital survey** (Feb 2025, n=6,118, 10 countries):
  - 60% "have run out of free cloud storage space in the past six months"
  - 56% upgraded to paid plans after exhausting free storage
  - 87% back up in some form; 63% have lost data
  - Note the bias: WD sells local storage. — [TechSpot](https://www.techspot.com/news/107304-surprisingly-87-people-back-up-their-data-but.html)

**Upsell dark patterns**
- HN, "How do I permanently disable random Google Photos popup to backup photos?" (2026-08-13, **236 pts, 181 comments**). The prompt offers only "Yes"/"Ask Me Later."
  - u/dt3ft: "Older people (seen it at 65+) will just click the nag… and end up beaming up all photos to google cloud."
  - u/nom: "It fills up your accounts cloud storage… This flow is intentional."
  - u/JimDabell: "there is no delete all feature." — [HN](https://news.ycombinator.com/item?id=49290545)
- Google, stop uploading my photos and saying that storage is full (2025-12-18). — [HN](https://news.ycombinator.com/item?id=46315760)

**Privacy, account-lock risk and de-Googling**
- From the HN Google Photos thread:
  - u/hunter2_: "Losing your cloud account (credential theft, alleged ToS violation, bankruptcy, etc.) is also a very real failure mode."
  - u/tehlike uses Immich "as a 'backup' to google, in case my account gets flagged by an AI with no immediate recourse." — [HN](https://news.ycombinator.com/item?id=49290545)
- "I dont' trust anyone… I lost my photos 3 times. Account blocked…" (s≥5). — [Reddit r/immich 2026-06-19](https://www.reddit.com/r/immich/comments/1u9r1jy/)
- Ask HN de-Google photos (Jan 2025): the OP's motive is "account lockouts and data loss." — [HN](https://news.ycombinator.com/item?id=42824871)
- Android SafetyCore "scans all your photos" story (2025-03, 172 pts, 78 comments). It turned out to be a local-only API, but it fed distrust ("Google's scale gives them all the power in the relationship"). — [HN](https://news.ycombinator.com/item?id=43228390)
- Immich HN thread on Google Photos costs (Sep 2026, 114 pts, 137 comments):
  - "it's worth it to me to be answerable to no one"
  - "It's data privacy… Google is dirt cheap when it comes to storage"
  - Several commenters doubt self-hosting saves money. — [HN](https://news.ycombinator.com/item?id=49538375)
- Cisco 2024 Consumer Privacy Survey (n≈2,600, 12 countries):
  - 75% won't buy from a company they don't trust with their data
  - 51% of "Privacy Actives" have switched companies over data practices
  - 49% of ages 25–34 have switched — [Cisco newsroom](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2024/m10/cisco-survey-shows-strong-relationship-between-privacy-awareness-and-trust-in-ai.html); [Report PDF](https://www.cisco.com/c/dam/en_us/about/doing_business/trust-center/docs/cisco-consumer-privacy-report-2024.pdf)
- Parents' use case: "wanted Google Photos. I said no, privacy concerns and the subscription creep." — [Reddit r/opensource 2026-01-29](https://www.reddit.com/r/opensource/comments/1qq0kum/)

**Google Takeout pain (the exit cost)**
- Takeout returns files with stripped or incorrect EXIF, plus separate JSON sidecars. Files without internal dates get the export date as their modified time.
- Since 2024 the sidecars are named `*.supplemental-metadata.json`, which breaks older fixer tools. — [DEV Community](https://dev.to/nobody_4fb7fd10637d3b88a3/why-a-google-photos-takeout-scrambles-your-timeline-and-how-the-dates-get-back-in-10j9); [MetadataFixer](https://metadatafixer.com/learn/google-takeout-json-files-explained)
- Several open-source tools exist only to repair this. — [google-photos-exif](https://github.com/mattwilson1024/google-photos-exif); [takeout-date-fixer](https://github.com/laurentlbm/google-photos-takeout-date-fixer)
- "Google Takeout to iCloud Photos - data loss??" (r/iCloud, 2025-10-16). — [Reddit](https://www.reddit.com/r/iCloud/comments/1o88xo2/)

### Inferences
- The best-supported driver is **cap pressure plus subscription reluctance**, not price hikes (outside emerging markets). WD's "60% ran out of free storage in 6 months" is the strongest number, but it comes from a storage vendor.
- **Account-lock and "single point of failure" fear** comes up repeatedly, even among Google Photos users. That suggests a "second copy on your own PC" positioning alongside the cloud, not only instead of it. This widens the market beyond privacy purists.
- Takeout pain argues for backing up from the phone (original files, EXIF intact) before users ever need to leave a cloud. That's a marketing angle: "get your originals out while they're still on your phone."

### Gaps
- No reliable data on what share of Google/iCloud users hit the free cap. The WD survey is broad and vendor-funded.
- No 2025–2026 US/EU Google One storage-tier price change was found. If one occurred, it wasn't in sources reached.

---

## 3. Do users pay for this category?

### Takeaway
Yes, at small scale and modest prices:
- **PhotoSync** has sold transfer and backup (one-time and subscription) since **Feb 2011**, with about 32.8K iOS ratings at 4.7★. Reviews explicitly call it "worth" paying for.
- **Ente** (privacy-first photo cloud) has roughly 12k–22k paying customers.
- **Immich** sells voluntary $25/$100 lifetime "supporter" keys with no features attached.

Willingness to pay clusters around **$5–$25 one-time**. At the same time, "free" is the reflexive ask, and free open-source options anchor technical users at $0.

### Cited Findings
- **PhotoSync** (touchbyte GmbH):
  - First released Feb 2011, still updated. — [mwm.ai](https://mwm.ai/apps/photosync-transfer-photos/415850124); [Google Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en_US)
  - iOS: 4.7/5 from 32.8K ratings, 1M+ downloads (milestone reached Nov 2020). — [mwm.ai](https://mwm.ai/apps/photosync-transfer-photos/415850124)
  - Android: about 2.5M downloads per a search-result snippet citing AppBrain. AppBrain returned 403 and this could not be verified. — [AppBrain](https://www.appbrain.com/app/photosync-transfer-photos/com.touchbyte.photosync)
  - Pricing: one-time purchases about $6–$25, subscriptions about $1–$7/month, plus a limited free tier. — [JustUseApp](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews)
  - Positive payment quotes: "Worth the low annual premium cost for this peace of mind"; "$5 is a fair price"; lifetime purchase "to support developer"; premium yearly at $6.49 "offers value." — [JustUseApp](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews)
  - Review-theme counts: "Reliable backup" (48), "Easy to use" (42), "Original media quality" (28) vs "Pricing and subscription" concerns (18), "users frustrated with shift toward subscription-based advanced features." — [mwm.ai](https://mwm.ai/apps/photosync-transfer-photos/415850124)
  - Used as the backup engine even by NAS owners: "PhotoSync for backup, Synology Photos only for viewing." — [Reddit r/synology 2025-11-21](https://www.reddit.com/r/synology/comments/1p35fsf/)
- **Ente** (E2EE photo cloud, open source) publishes live metrics. A copy of the page saved Oct 2026 shows:
  - Jan 2026 revenue from active subscriptions: **$780,996**, with **12,018 paying customers** and 290,703 registered accounts
  - Higher 2026 values on the same chart: **$1,413,012** and **21,807 paying customers** (490,639 accounts)
  - The scrape doesn't label which month the higher values belong to, so treat them as the 2026 range. — [ente.com/open](https://ente.com/open/)
  - Ente launched publicly against Google Photos. — [TechCrunch 2025-04-01](https://techcrunch.com/2025/04/01/ente-wants-to-take-on-google-photos-with-its-privacy-first-photo-storage-service/)
- **Immich** "supporter" keys: $25 individual and $100 family/server, lifetime, "will not grant you any additional features." — [buy.immich.app](https://buy.immich.app/)
  - Launched July 2024. The initial "licensed/unlicensed" wording caused backlash and was changed to "supporter." — [GitHub #11226](https://github.com/immich-app/immich/discussions/11226); [AlternativeTo](https://alternativeto.net/news/2024/7/immich-introduces-licensing-options-to-support-development-in-its-latest-update)
- People pay cloud rent to avoid hassle: "the $2.99/month I pay for 200GB of backup space is worth not having to be angry all the time." — [HN](https://news.ycombinator.com/item?id=49721254)
- Price resistance in the category:
  - "apps like photosync costs money… if anyone have a decent FREE app recommendations." — [Reddit r/ios 2026-06-13](https://www.reddit.com/r/ios/comments/1u4c6n0/)
  - "Free backup photos app recommendation?" — [Reddit r/androidapps 2026-08-08](https://www.reddit.com/r/androidapps/comments/1viqg8a/)
  - "I'd gladly trade manual but bulletproof sync over paying a fee forever." — [HN](https://news.ycombinator.com/item?id=46095087)
- **Competitors and indie entrants seen in 2026**, which signal that others read the same demand:
  - **PicHaven** (r/droidapptesters, 2026-09-14), closed beta on Google Play. **This is nearly identical to Pherry**: "copies photos and videos from an Android phone to a Windows PC in the same Wi-Fi, whenever the phone is charging at home. Originals only, sorted by year and month, nothing ever gets deleted, no cloud, no account. Phone and PC pair once with a QR code." — [Reddit](https://www.reddit.com/r/droidapptesters/comments/1wg2d31/)
  - Sendlyy, a browser/WebRTC phone→PC transfer (2026-08-16). — [Reddit](https://www.reddit.com/r/SideProject/comments/1vpyvm3/)
  - VaultDrive: USB Backup (iPhone/Android → USB drive, "75% off," 2026-09-09). — [Reddit](https://www.reddit.com/r/apps/comments/1wbze3c/)
  - Pluto Photos, a local desktop photo organizer (2026-02-28). — [Reddit](https://www.reddit.com/r/selfhosted/comments/1rgq5xl/)
  - Kinvault, a lightweight self-hosted backup (2026-01-29). — [Reddit](https://www.reddit.com/r/opensource/comments/1qq0kum/)
  - PhotoVideoBackup (SMB/SSD, iOS). — [Reddit](https://www.reddit.com/r/homelab/comments/1uqnz17/)
  - A "Sync" DCIM-folder app. — [Reddit](https://www.reddit.com/r/androidapps/comments/1viqg8a/)
  - ACDSee Mobile Sync ("Wireless, full quality, sorted by date… sync multiple devices… in seperate folders"). — [Reddit](https://www.reddit.com/r/iphone/comments/1v85227/)

### Inferences
- The category supports a durable small business (PhotoSync, about 15 years) rather than a breakout one. PhotoSync's rating volume suggests a user base in the hundreds of thousands to low millions, with a minority paying.
- Ente's roughly 4% paying-to-registered ratio (12k/290k in Jan 2026) is a useful benchmark for privacy-positioned photo products. Ente sells storage, though, which is an easier recurring-value story than a local utility.
- Willingness to pay concentrates where the product removes anxiety ("peace of mind," "reliable backup"). Pherry's verification and receipts are the most monetizable features, more than speed.
- **PicHaven is a direct, same-concept competitor entering at the same time.** Differentiation (iOS sender, Linux, multi-phone, verification and receipts, share-sheet flow) matters.

### Gaps
- No revenue estimates (Sensor Tower or data.ai) for PhotoSync or similar apps were reachable. AppBrain and other estimate sites were blocked or didn't publish figures.
- No direct "I would pay $X one-time for this" survey for local photo backup was found. Price points are inferred from existing products and reviews.
- PicHaven's pricing and model are unknown.

---

## 4. Attitudes toward subscriptions vs one-time vs ads; open source vs closed source for apps that handle private photos

### Takeaway
2024–2026 sentiment is strongly anti-subscription for "simple" utilities, and users explicitly ask for one-time or lifetime options. Market data shows lifetime and hybrid options are common in Photo & Video. Privacy-minded users (Pherry's core early adopters) lean heavily toward open source and audited apps, and they react strongly to opaque ownership changes or guilt-inducing payment wording.

### Cited Findings

**Subscriptions vs one-time**
- Android Police (2025-04-05), "The problem with Android app subscriptions." Quoted user: "I will move on whenever I see there is a subscription. There are plenty of free alternatives." The article argues for hybrid subscription-or-one-time pricing. — [Android Police](https://www.androidpolice.com/problem-with-android-app-subscriptions/)
- RevenueCat **State of Subscription Apps 2026**:
  - "One in four apps offer a lifetime plan."
  - **Photo & Video: 33% offer lifetime plans (highest of any category)**, with a median trial conversion of 22.2% and D35 download-to-paid of 1.6%.
  - Utilities: median monthly price $9.99, D30 download-to-trial 6.5%.
  - Median yearly price rose from $31.60 to $34.80 (+10.1%).
  - "Nearly a third of all subscription cancellations on Google Play are involuntary billing failures — more than double the rate on the App Store (14%)."
  - iOS accounts for 77% of new subscription-app launches. — [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps); [Utilities page](https://www.revenuecat.com/state-of-subscription-apps-2026-utilities)
- RevenueCat 2025 reported that 35% of apps mix subscriptions with consumables or lifetime purchases. — [Subscription Insider](https://www.subscriptioninsider.com/article-type/news/revenuecats-state-of-subscription-apps-2025-report-ais-dominance-retention-challenges-and-the-shift-away-from-pure-subscriptions). The 2026 report says only about 10% run "true hybrid" models; the definitions differ.
- In PhotoSync reviews the subscription shift is a top negative theme ("Pricing and subscription" concerns, 18 mentions), while one-time "$5 is a fair price" is praised. — [mwm.ai](https://mwm.ai/apps/photosync-transfer-photos/415850124); [JustUseApp](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews)
- Generic subscription-fatigue stats circulate ("41% report subscription fatigue," "52% canceled at least one subscription"), but they come from aggregator blogs with unclear primary sources. — [Adapty glossary](https://adapty.io/glossary/subscription-fatigue/); [TechRT](https://techrt.com/subscription-fatigue-statistics/). Low confidence.
- Ads: users steer away from ad-funded storage on privacy grounds ("Terabox… just ads and privacy hell"). — [Reddit r/androidapps 2026-08-08](https://www.reddit.com/r/androidapps/comments/1viqg8a/)

**Open source and trust**
- Privacy-community recommendations for photos are almost all open source: Immich, Ente ("open source, audited end-to-end encrypted"), Syncthing, Nextcloud, Fossify Gallery. — [PrivacyTools.io](https://privacytools.io/apps); [MakeUseOf](https://www.makeuseof.com/open-source-android-apps-photographer-should-have/); [HN](https://news.ycombinator.com/item?id=42824871)
- The Syncthing-Fork handover shows what users fear with closed processes. A new maintainer received the signing key with "no publicly traceable, verifiable handover," which means someone "could theoretically now push arbitrary code… to a large number of devices." The community called the communication "evasive." — [heise](https://www.heise.de/en/news/Key-handover-in-the-dark-Syncthing-fork-community-raises-alarm-11107337.html); [Lemmy PSA](https://lemmy.world/post/38929150); [lobste.rs](https://lobste.rs/s/urbcpw/potential_security_breach_syncthing)
- Immich's 2024 "licensed/unlicensed" wording was read as shaming non-payers and as conflicting with the AGPL. The team switched to "supporter." The follow-up got 208 heart reactions. — [GitHub #11226](https://github.com/immich-app/immich/discussions/11226)
- Ente publishes its revenue and customer metrics openly as a trust signal. — [ente.com/open](https://ente.com/open/)
- EU-based providers are chosen for jurisdiction ("I use Zeitkapsl (because it's EU-based)"). — [Reddit r/GrapheneOS 2026-08-31](https://www.reddit.com/r/GrapheneOS/comments/1w3bipm/)
- "Do you trust immich enough to use it as your primary sync mechanism?" (r/immich, 2026-06-19, s≥41, c≥50). The top answer (s≥50): "Its not immich you need to trust - its your backup." Also: "backups that aren't tested don't count." — [Reddit](https://www.reddit.com/r/immich/comments/1u9r1jy/)

### Inferences
- For Pherry, a **one-time purchase (or a lifetime option next to an optional subscription)** fits the category and the sentiment better than subscription-only.
  - Photo & Video already leads in lifetime-plan adoption.
  - Google Play's high involuntary-churn rate weakens Android subscription economics.
  - "Free core + paid unlock" mirrors PhotoSync. That works, but pain points that feel like paywalls (for example, original-quality transfers) generate resentment.
- A LAN-only, no-account design is itself a trust feature. Closed source will cost credibility with r/degoogle, r/privacy and r/selfhosted early adopters, who default to open source. Options to consider: source-available code, reproducible builds, or a published network/permissions audit. If it goes open source, use "supporter" framing, not "licensed."
- Ads are a poor fit for an app that handles private photos.

### Gaps
- No 2024–2026 survey specifically measuring whether mainstream (non-technical) users care about open source for photo apps. The evidence is from enthusiast communities only.
- No primary-source survey of one-time vs subscription preference for utility apps specifically. RevenueCat measures what developers offer, not what users prefer.

---

## 5. Specific UX pain points

### Takeaway
The dominant pain is **trust in completeness**: did everything actually copy? That's followed by:
- Android background killing and silent failures
- Large-library choking
- Format and metadata fidelity (HEIC/HEVC on Windows, Live/Motion Photos, EXIF dates)
- Folder structure
- Duplicates on re-import

These line up with Pherry's verification, receipts, resumable/incremental design and normal-folder output.

### Cited Findings

**Silent failures and verification**
- Immich user: "Nothing had warned me, and nothing looked broken" (a week of photos missed). — [Android Police 2026-08-09](https://www.androidpolice.com/self-hosted-photo-backups-were-failing-until-changed-two-settings/)
- PhotoSync: "Reports success even if upload fails." — [JustUseApp](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews)
- MTP cut/paste "completed" but the folder was 0 bytes (80 GB lost). — [Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1uo73hz/)
- iPhone import: only 40 of 160 GB usable after 8 hours. — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)
- Phone Link/File Explorer was missing 121 photos with no error. — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/5706198/bug-phone-link-does-not-show-photos-dated-after-no)
- "Number of photos on PC and iCloud do not match, says it's fully synced." — [Reddit r/iCloud 2024-12-30](https://www.reddit.com/r/iCloud/comments/1hptn3l/)
- Users want to see "which photos are synced and which can safely be deleted from the phone." — [Reddit](https://www.reddit.com/r/homelab/comments/1uqnz17/)
- Immich users cite SHA-256 deduplication as the reason re-imports are safe. — [Reddit](https://www.reddit.com/r/homelab/comments/1uqnz17/)

**Android killing background transfers and battery**
- DontKillMyApp ranks OEMs by how aggressively they kill background work. Samsung was at the top after One UI 3. — [DontKillMyApp/Samsung](https://dontkillmyapp.com/samsung); [Android Police](https://www.androidpolice.com/2019/01/13/dontkillmyapp-com-shames-oems-that-needlessly-kill-useful-background-processes-to-save-battery-life/) (2019, older)
- Immich: background sync still fails with "Unrestricted" battery, autostart enabled, and so on. — [GitHub #26115](https://github.com/immich-app/immich/issues/26115). Immich 3.0 added setup warnings about battery optimization. — [Android Police](https://www.androidpolice.com/self-hosted-photo-backups-were-failing-until-changed-two-settings/)
- LocalSend Android transfers stop in the background "even with battery optimizations disabled." — [GitHub #2805](https://github.com/localsend/localsend/issues/2805)
- PhotoSync negatives include "battery drain when running in the background." — [search summary of PhotoSync reviews](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews)
- The Syncthing-Fork Pixel guide tells users to keep the phone on battery saver, and so on. Configuration burden is high. — [Reddit](https://www.reddit.com/r/GooglePixel/comments/1silkkn/)

**iOS background limits (relevant to the planned iOS sender)**
- Before iOS 26.1, third-party apps "typically pause uploads when closed or after a few minutes of inactivity." **iOS 26.1 (Oct 2025) added a PhotoKit Background Resource Upload extension.** The system schedules uploads even when the device is locked, handling "network connectivity, power management, and timing." — [9to5Mac 2025-10-24](https://9to5mac.com/2025/10/24/ios-26-1-third-party-photos-backup-background/); [MacObserver](https://www.macobserver.com/news/ios-26-1-will-let-third-party-photo-apps-back-up-images-automatically/)
- HN commenters: iOS background work is "best-effort at best, and explicitly discouraged." "Immich is one of the only apps on iOS that properly does background sync." One user moved family to a Pixel 8 for reliable sync. — [HN](https://news.ycombinator.com/item?id=46095087)

**Large libraries**
- Explorer hangs at 35k photos ([Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1qvgerm/)). Every method failed at 120k files ([Reddit](https://www.reddit.com/r/techsupport/comments/1q7a6vi/)). iPhone 160–300 GB imports failing ([Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)). "When I tried to backup 300gb it became really clear how icloud-first the gallery is designed." ([same thread](https://www.reddit.com/r/iphone/comments/1sur7qx/))
- Copying photos and videos together "errors" on iPhone import, per one user. — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)

**Formats: HEIC/HEVC, Live Photos, Motion Photos**
- Windows needs the HEVC Video Extensions ($0.99 since Microsoft removed the free one in 2023) to view most iPhone HEIC/HEVC files. — [Windows Latest 2025-07-16](https://www.windowslatest.com/2025/07/16/can-you-get-hevc-codec-for-free-on-windows-11/); [HelpDeskGeek](https://helpdeskgeek.com/how-to-install-hevc-video-extensions-codecs-in-windows-11-free-paid/)
- The iPhone "Transfer to Mac or PC → Automatic" setting converts HEIC→JPEG on the fly, which is slow and makes transfers "fail randomly." Users recommend "Keep Originals." — [Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)
- Live Photos and Portrait/edits preservation is a recurring migration worry:
  - "iCloud to Immich: how to automatically preserve edits, Portrait mode, and Live Photos?" — [r/immich 2026-03-17](https://www.reddit.com/r/immich/comments/1rw46so/)
  - Same question for Nextcloud. — [r/NextCloud 2026-03-26](https://www.reddit.com/r/NextCloud/comments/1s4dwwd/)
  - LocalSend issue requesting Live Photo/original integrity. — [GitHub #2947](https://github.com/localsend/localsend/issues/2947)
- Samsung/Pixel Motion Photos:
  - "Using Photosync to backup to NAS or OneDrive, does it preserve motion photos and other Pixel image trickery?" — [Reddit r/googlephotos 2024-09-27](https://www.reddit.com/r/googlephotos/comments/1fqfevv/)
  - Samsung Community says Motion Photos become stills when shared as images, and the official workaround is per-photo "Export → Video." — [Samsung Community](https://eu.community.samsung.com/t5/galaxy-a-series/how-do-i-save-several-motion-photos-ito-be-saved-in-video-modeat/td-p/4527857); [PhoneArena](https://www.phonearena.com/news/I-have-a-bunch-of-Motion-Photos-on-the-Galaxy-S7-and-no-way-to-share-them-anywhere_id82671)
  - Note: sources conflict on whether a plain file copy strips the embedded video or Windows viewers just can't play it. The latter is technically more plausible, but this wasn't verified.

**Dates and EXIF**
- "How to safely back up all photos… keeping the dates too. Last time I did it wrong and lost most of my photos and the ones I kept weren't dated right." — [Reddit r/AndroidQuestions 2026-07-03](https://www.reddit.com/r/AndroidQuestions/comments/1umhkgp/)
- "Photos backup timestamp issue." — [r/DataHoarder 2024-01-16](https://www.reddit.com/r/DataHoarder/comments/197rsld/)
- PhotoSync "date problem sending images to NAS." — [r/synology 2024-02-29](https://www.reddit.com/r/synology/comments/1b2rn84/)
- Takeout date scrambling (Q2).

**Folder structure**
- "Am I weird for wanting a cloud photo app that respects folders?" (2026-06-06): "Camera photos belong in Camera. Screenshots belong in Screenshots. WhatsApp images belong in WhatsApp… I like knowing where things come from." Plus "it can catch where it left off if i change my phone." — [Reddit](https://www.reddit.com/r/degoogleindia/comments/1tyc6wr/)
- Proton Drive Photos feature request (2025-09-06, s≥20): imitate OneDrive/Samsung "sorting into folders and easy accessibility." — [Reddit](https://www.reddit.com/r/ProtonDrive/comments/1na092q/)
- "photos taken in messaging apps are often stored in the Photos folder, not just the DCIM folder!" — [Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1umhkgp/)
- Phone Link only sees Camera Roll and Screenshots. — [Microsoft Support](https://support.microsoft.com/en-us/topic/troubleshooting-photos-in-the-phone-link-37986f18-faa6-dd03-4277-f9543e90ec6f)

**Duplicates**
- Windows Photos re-import creates "(1)" duplicates. — [Digital Foundations](https://www.digitalfoundations.com.au/blog/windows-10-photos-imports-duplicates/) (Win10-era)
- iCloud duplicates questions. — [r/iCloud 2024-09-06](https://www.reddit.com/r/iCloud/comments/1fah57m/)
- "Personal photo organizer/sorting/deduplication" Ask HN. — [HN 2025-01-08](https://news.ycombinator.com/item?id=42633774)

**Multiple phones per computer**
- ACDSee Mobile Sync praised for syncing "mine, wifes, childs… all in seperate folders." — [Reddit](https://www.reddit.com/r/iphone/comments/1v85227/)
- "I use the same apple account on 3 iPhones… Can I back them up… separately." — [Reddit r/iphonehelp 2026-02-10](https://www.reddit.com/r/iphonehelp/comments/1r1giy1/)

### Inferences
- "Verify nothing was missed" is the most under-served need. Almost every failure story is a silent one. A visible per-file receipt plus a final "N of N saved, hash-verified" summary directly addresses the most emotional complaints and is a natural paid-tier or marketing anchor.
- The iOS 26.1 background-upload API may make the planned iOS sender far more viable than before. Whether it supports a LAN/local-PC destination (rather than an internet cloud endpoint) needs technical verification.
- Pherry should explicitly handle and message: HEIC kept as original (and the Windows HEVC codec caveat), Live Photo pairs (HEIC+MOV), Samsung/Pixel Motion Photos (embedded MP4 kept intact), EXIF/date preservation, and messaging-app folders beyond DCIM.

### Gaps
- No quantitative data on how often Android OEM background-killing breaks backup apps in 2025–2026 beyond issue trackers and anecdotes.
- Whether iOS 26.1's Background Resource Upload extension permits uploads to a local-network server was not confirmed.
- Motion Photo behavior on plain file copy wasn't verified with a primary technical source.

---

## 6. Market-size signals

### Takeaway
The self-hosting and de-Googling communities are large and growing fast:
- r/selfhosted about 790k members (+~42%/yr)
- r/degoogle about 515–552k
- Immich 55k→87k GitHub stars in 2025
- LocalSend 93k stars and 5M+ downloads

The mass market still pays for cloud: Google One has 150M subscribers. Pherry's reachable market is the overlap of "won't or can't pay for cloud" with "won't run a server." That group is plausibly large (frequent posts from non-technical users) but has never been directly measured.

### Cited Findings
- **Immich:** GitHub stars went from 55,000 to 87,000 during 2025 and passed 90,000 on Jan 27, 2026. The community has 42,000+ Reddit members, 35,000+ Discord members and about 1,700 contributors. — [Immich 2025 year in review](https://immich.app/blog/2025-year-in-review); [v2.5.0 90k stars](https://github.com/immich-app/immich/discussions/25577)
  - Stable v2.0.0 shipped 2025-10-01. — [Immich blog](https://immich.app/blog/v2.0.0-release)
  - HN traction:
    - "Google flags Immich sites as dangerous" — 1,464 pts, Oct 2025
    - "Self-hosting my photos with Immich" — 662 pts, Nov 2025
    - "Immich 3.0" — 650 pts, Jul 2026
    - "Immich v2.0.0" — 547 pts, Oct 2025 — [HN Algolia](https://hn.algolia.com/api/v1/search?query=immich&tags=story&numericFilters=points>100)
- **Ente** HN launch thread: 964 pts (Mar 2024). "Memories – FOSS Google Photos alternative": 797 pts (Mar 2024). — [HN Algolia](https://hn.algolia.com/api/v1/search?query=google%20photos&tags=story&numericFilters=points>150,created_at_i>1704067200)
- **LocalSend:** about 93.2k GitHub stars (Oct 2026), and its site claims 5M+ downloads. — [GitHub](https://github.com/localsend/localsend); [localsend.org](https://localsend.org/)
- **r/selfhosted:** about 790k members, with about 250k joining in the past year (+41.6%). — [The Hive Index](https://thehiveindex.com/communities/r-selfhosted/)
  - selfh.st annual self-host user survey: 4,081 responses in 2025 vs about 3,700 the prior year. — [selfh.st](https://selfh.st/weekly/2025-11-07/)
- **r/degoogle:** 552k members, +11.9% over 90 days, top 1% growth ([GummySearch](https://gummysearch.com/r/degoogle/)). Another tracker shows 515,055 ([redditli.st](https://redditli.st/subreddit/degoogle)). The two snapshots conflict.
- **Google One:** 150M paying subscribers (2025). — [Sherwood News](https://sherwood.news/tech/google-one-the-search-giants-paid-storage-and-ai-service-now-has-150-million/)
- **Consumer NAS:** market-research estimates for 2025 range from about $3.8B to $7.7B, with "home users" at 67.9%. These come from low-transparency report mills. — [Fundamental Business Insights](https://www.fundamentalbusinessinsights.com/industry-report/consumer-nas-market-2917); [Global Growth Insights](https://www.globalgrowthinsights.com/market-reports/consumer-nas-market-105865). Low confidence.
- "Self-hosting market $15.6B (2024) → $85.2B (2034)" is quoted by DreamHost's blog with an unclear primary source. — [DreamHost](https://www.dreamhost.com/blog/self-hosting/). Low confidence.
- **Backup behavior:** 87% back up in some form and 60% ran out of free cloud storage in 6 months (WD, Feb 2025, n=6,118). — [TechSpot](https://www.techspot.com/news/107304-surprisingly-87-people-back-up-their-data-but.html)
  - An app-developer stats page claims "72% of iPhone users have never backed up photos to a computer or external drive" and "1 in 3 iPhone users report losing some or all of their photos." The primary source is not identified. — [DB Labs](https://dblabsapps.com/statistics/iphone-storage-photos-statistics/). Treat as unverified.
- **Non-technical demand is visible:** parents and moms ([r/immich](https://www.reddit.com/r/immich/comments/1og8fvx/); [r/opensource](https://www.reddit.com/r/opensource/comments/1qq0kum/)), older users clicking upsell nags ([HN](https://news.ycombinator.com/item?id=49290545)), and people without servers ("eventually I want a home server but I just don't have the money for that"). — [Reddit r/GrapheneOS](https://www.reddit.com/r/GrapheneOS/comments/1w3bipm/)

### Inferences
- The enthusiast segment is large and growing: hundreds of thousands of community members, Immich adoption in the hundreds of thousands to low millions. But these users are also the most likely to choose free open-source tools.
- The more monetizable segment is people without a NAS or server who just have a Windows/Linux PC. Many of them post in r/iphone, r/AndroidQuestions and r/techsupport, not r/selfhosted. They're under-served because nearly every recommended "no-cloud" option assumes a server (Immich, Nextcloud) or technical setup (Syncthing, ADB, FTP).
- A rough sizing frame (inference, not measured): even 0.1% of the roughly 3B+ Android users would be about 3M people. Comparables such as PhotoSync (around 1M+ iOS downloads) and Ente (12–22k paying) suggest a realistic indie outcome of thousands to tens of thousands of paying users, not millions.

### Gaps
- No measured count of Android or iPhone users who back up locally to a PC.
- No reliable home-NAS install-base figure (only report-mill revenue estimates).
- No Immich active-install or mobile-download figures. Immich doesn't publish them.
- No historical r/selfhosted or r/degoogle subscriber time series from a primary source (only third-party trackers).
