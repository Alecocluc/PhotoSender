# Open-source and self-hosted alternatives to Pherry (phone -> computer photo/video backup without a third-party cloud), state as of 2026-10-03

Notes on method and dating:
- GitHub star counts, last-push dates, license IDs and latest-release tags were pulled from the GitHub REST API on 2026-10-03. They are cited to each repo's GitHub page.
- Google Play download bands, ratings, prices and "In-app purchases" flags were scraped from the US Play listings on 2026-10-03. They are cited to the listing URL.
- Open Collective figures come from Open Collective's legacy public JSON endpoint (`opencollective.com/<slug>.json`, retrieved 2026-10-03). Values there are in cents. The meaning of its `yearlyIncome` field isn't documented, so treat it as approximate (it is probably OC's estimate of annualized contributions). Liberapay figures come from `liberapay.com/<user>/public.json` (retrieved 2026-10-03).
- Anything older than 2026 is labeled with its date.

---

## Q1. Project-by-project landscape: what each one does compared with Pherry's job, setup, UX, maturity, license, funding

### Takeaway
The field splits into three groups. **Ad-hoc LAN senders** (LocalSend, PairDrop, KDE Connect, Warpinator, Quick Share clones) need no setup but are manual, with no incremental backup. **Sync engines** (Syncthing and its Android forks) are incremental and serverless, but they have sync semantics: deletions propagate, the UI is technical, and the Android app has been unofficial since late 2024. **Server-based photo platforms** (Immich, Ente self-host, Nextcloud, PhotoPrism, Seafile, Piwigo) run auto-backup to a server you host, usually Docker plus a database, and store files in a library rather than "normal folders on my PC". The one project that matched Pherry's concept exactly, PhotoBackup, has been inactive since 2021–2022.

### Cited Findings

#### LocalSend (ad-hoc LAN sender, the closest to Pherry in UX and philosophy)
- 93,203 GitHub stars. Latest release v1.18.2 (2026-08-21), last push 2026-10-02. — [GitHub localsend/localsend](https://github.com/localsend/localsend)
- License: **changed from MIT to Apache-2.0 on 2024-08-17** (commit "chore: change to apache 2.0 (#1649)"). It had been MIT since 2022-12-23. — [GitHub LICENSE history](https://github.com/localsend/localsend/commits/main/LICENSE)
- Google Play: 10M+ downloads, 4.6 stars, free, listing shows "In-app purchases" (these are in-app donations), updated 2026-08-21. — [Google Play](https://play.google.com/store/apps/details?id=org.localsend.localsend_app)
- Also on the Apple App Store. — [App Store](https://apps.apple.com/us/app/localsend/id1661733229)
- How it works: devices talk over a REST API with HTTPS on the LAN, with no internet or third-party servers. — [GitHub](https://github.com/localsend/localsend)
- **No incremental sync or backup.** Issue #2127 asks for "incremental updates" because re-sending a folder re-transmits files the receiver already has. Issue #2606 asks for folder sync or an rsync interface. A 2026 blog says plainly that LocalSend "is a manual, one-time transfer tool with no folder watching and no background sync". — [Issue #2127](https://github.com/localsend/localsend/issues/2127); [Issue #2606](https://github.com/localsend/localsend/issues/2606); [Relaaay blog](https://www.relaaay.com/blog/localsend-folder-synchronization-alternative)
- Common complaints:
  - Discovery fails behind multicast blocking, AP/client isolation, VPNs or firewalls (port 53317).
  - Writes to Android are slow, "sometimes under 5 MB/s", which is blamed on the Storage Access Framework.
  - Occasional failed transfers.
  — [android-file-transfer-mac.com](https://www.android-file-transfer-mac.com/localsend-not-working/); [TheWindowsClub](https://www.thewindowsclub.com/localsend-not-working-or-finding-device-on-windows-pc); [Issue #2454](https://github.com/localsend/localsend/issues/2454)
- Funding: GitHub Sponsors (creator Tien Do Nam, "Tienisto") plus in-app donations, and nothing else is listed (no ads, no paid tier). — [localsend.org/donate](https://localsend.org/donate)
- Tienisto's GitHub Sponsors page (retrieved 2026-10-03):
  - 50 current and 323 past sponsors.
  - Goal "100 monthly sponsors", shown at 36%.
  - Tiers: $5, $25, $100 (logo in LocalSend README), $150, $500 and $1,000/month.
  - Pledge: "I will work one day per week on open source projects."
  — [GitHub Sponsors: Tienisto](https://github.com/sponsors/Tienisto)
- Hacker News attention: front page on 2026-04-28 with 923 points and 275 comments. Earlier front pages in Oct 2023 (563 points) and Mar 2024 (447 points). — [HN 2026](https://news.ycombinator.com/item?id=47933208); [HN 2023](https://news.ycombinator.com/item?id=37938183); [HN 2024](https://news.ycombinator.com/item?id=39662721)

#### Syncthing and its Android situation (serverless, incremental, but a sync engine)
- syncthing/syncthing: 89,101 stars, MPL-2.0, latest v2.1.5 (2026-09-08). — [GitHub syncthing/syncthing](https://github.com/syncthing/syncthing)
- **Official Android app discontinued.** The announcement came in Oct 2024 and the repo is now archived (last push 2024-12-03). The two stated reasons were that Google Play publishing became "between hard and impossible" (all-files storage access was rejected) and that there was no active maintenance. — [Syncthing forum announcement (Oct 2024)](https://forum.syncthing.net/t/discontinuing-syncthing-android/23002); [GitHub syncthing/syncthing-android (archived)](https://github.com/syncthing/syncthing-android); [It's FOSS (Oct 2024)](https://itsfoss.com/news/syncthing-android-app-no-more/)
- HN discussion of the shutdown (2024-10-20, 418 points). Comments cite Google demanding SAF instead of direct filesystem access, with demands that "were vague"; one says "SAF is a slow, buggy mess… directory listing operation is 25-50 times slower"; others describe hobbyist burnout from constant Play policy upgrades. — [HN (Oct 2024)](https://news.ycombinator.com/item?id=41895718)
- **Successor: Syncthing-Fork.** It was originally maintained by Catfriend1. In **Dec 2025** the repo moved to a new account, "researchxxl", without a verifiable public handover. Catfriend1 became unreachable and set his profile private. The community worried about who holds the signing keys (comparisons to xz), and an F-Droid issue was opened titled "potential security breach in syncthing-fork". heise also reports three repository resets during 2025. Reviewers found no malicious changes, and F-Droid builds the app reproducibly. — [heise (2025-12-08)](https://www.heise.de/en/news/Key-handover-in-the-dark-Syncthing-fork-community-raises-alarm-11107337.html); [F-Droid data issue #3712](https://gitlab.com/fdroid/fdroiddata/-/work_items/3712); [HN (2025-12-07, 166 pts)](https://news.ycombinator.com/item?id=46184730)
- State of the fork as of Oct 2026:
  - researchxxl/syncthing-android has 2,967 stars, latest v2.1.5.0 (2026-09-08) and is actively pushed (2026-10-01). The old Catfriend1 URL redirects there. — [GitHub researchxxl/syncthing-android](https://github.com/researchxxl/syncthing-android)
  - Developer nel0x joined and acts as Play release manager. The Play listing (package com.github.catfriend1.syncthingandroid) now shows **developer "nel0x"**, 500K+ downloads, 4.3 stars, updated 2026-08-14. — [Google Play Syncthing-Fork](https://play.google.com/store/apps/details?id=com.github.catfriend1.syncthingandroid); [nel0x developer page](https://play.google.com/store/apps/dev?id=7504833775206696376&hl=en); [Syncthing forum thread](https://forum.syncthing.net/t/is-the-android-version-of-syncthing-fork-the-same-as-the-github-one/26636)
- **UX problems for photo backup.**
  - "Send Only" on the phone still propagates deletions. A developer on the forum: "Send-only does not mean that deletes don't propagate, they also get 'sent'".
  - "Receive Only" on the PC still accepts deletions.
  - The `ignoreDelete` workaround is discouraged: the folder shows permanently "Out of Sync", and turning it off floods in the pending deletions.
  - Users fall back on file versioning (`.stversions`) as a safety net.
  — [Syncthing forum: unexpected deletions](https://forum.syncthing.net/t/using-syncthing-to-backup-mobile-photos-and-unexpected-file-deletions/14545); [Syncthing forum: ignoreDeletes](https://forum.syncthing.net/t/android-one-way-backup-photos-and-ignoredeletes/17691); [Syncthing forum: Google Photos deletions](https://forum.syncthing.net/t/backed-up-photos-getting-deleted-by-syncthing-after-deletion-by-google-photos/12573)
- Funding: the Syncthing Foundation (Swedish "stiftelse") pays for infrastructure (website, discovery and relay servers, build servers) and may give grants. It takes donations via Liberapay, GitHub Sponsors and others. — [Syncthing Foundation](https://syncthing.net/foundation/); [Donations](https://syncthing.net/donations/)
- Liberapay (2026-10-03): €164.26/week from 304 patrons, about €8.5k/year annualized (my arithmetic). — [Liberapay Syncthing](https://en.liberapay.com/Syncthing/donate)
- **Audited annual reports (in SEK):**
  - 2024: income SEK 277,780, costs SEK 97,512, surplus SEK 180,268, cash at year-end SEK 814,485, zero employees.
  - 2023: income SEK 237,782, costs SEK 83,307.
  - 2022: income SEK 206,474, costs SEK 66,166.
  - SEK 277,780 is roughly €24k or $26k at 2024 average rates (my rough conversion).
  — [Syncthing Foundation annual-report-2024.pdf](https://github.com/syncthing/foundation/blob/main/annual-report-2024.pdf); [annual-report-2023.pdf](https://github.com/syncthing/foundation/blob/main/annual-report-2023.pdf)

#### Immich (self-hosted Google Photos replacement; needs a server)
- immich-app/immich: 115,478 stars, AGPL-3.0, latest v3.2.4 (2026-09-28). — [GitHub immich-app/immich](https://github.com/immich-app/immich)
- Milestones:
  - v2.0.0, the first stable release, on 2025-10-01 (after "1,337 days", 271 releases).
  - "Immich 3.0" on HN 2026-07-02 (650 points).
  — [Immich blog v2.0.0](https://immich.app/blog/v2.0.0-release); [HN Immich 3.0](https://news.ycombinator.com/item?id=48761944)
- Google Play: 500K+ downloads, 4.7 stars, free, no IAP flag. — [Google Play](https://play.google.com/store/apps/details?id=app.alextran.immich)
- **FUTO backing.** The core team joined FUTO in May 2024 to work full-time. In the June 2026 "two years later" post:
  - The team grew from 3 full-time people to "~10 people".
  - FUTO provides "financial, technical, legal, and administrative support", including trademark protection.
  - The license is still AGPL, unchanged.
  - Product keys have "seen a lot of success" but **no figures are published**.
  — [Immich joins FUTO](https://immich.app/blog/immich-joins-futo); [FUTO, 2 years later (2026-06-01)](https://immich.app/blog/futo-two-years-later)
- **Product keys** are lifetime and optional, and no features are paywalled:
  - Server key $100 (covers all users on a server).
  - Individual key $25 (one user, any server).
  - At launch in July 2024 the prices were $99.99 and $24.99.
  — [Immich product keys blog](https://immich.app/blog/immich-product-keys); [Discussion #11186 (July 2024)](https://github.com/immich-app/immich/discussions/11186); [Linuxiac (July 2024)](https://linuxiac.com/immich-introduces-licensing-in-the-latest-update/)
- Revenue signal (July 2024): the team said "the amount of purchases in the first 24 hours has been overwhelming", and a thread edit (citing a screenshot) says "we made more money in the past 24 hours of the license change than we made with the donation model". — [Discussion #11226](https://github.com/immich-app/immich/discussions/11226)
- Immich's Open Collective is negligible today: balance $466.69, "yearlyIncome" $457.59, 20 backers (2026-10-03). — [Open Collective immich](https://opencollective.com/immich)
- **Mobile backup reliability is mixed.**
  - Positive on HN (Nov 2025): "Immich is one of the only apps on iOS that properly does background sync"; "On wifi it's basically seamless."
  - Many open Android background-backup issues in 2025–2026: background backup stopped working in v1.139→1.140 (#21707); the beta background backup "does nothing for hours" (#21643); uploads run only when the app is open on a Pixel 9a with Android 16 (#23087); the app freezes or ANRs while backing up about 15,261 photos (#23088); no background sync even with battery optimization disabled (#26115); "Background backup doesn't work at all" (discussion #19698); the app is "severely reduced" with very large libraries (#14841).
  — [HN Nov 2025](https://news.ycombinator.com/item?id=46095087); [#21707](https://github.com/immich-app/immich/issues/21707); [#21643](https://github.com/immich-app/immich/issues/21643); [#23087](https://github.com/immich-app/immich/issues/23087); [#23088](https://github.com/immich-app/immich/issues/23088); [#26115](https://github.com/immich-app/immich/issues/26115); [Discussion #19698](https://github.com/immich-app/immich/discussions/19698); [#14841](https://github.com/immich-app/immich/issues/14841)
- Immich has been rebuilding its sync and upload path: a new timeline and sync mechanism in v1.136 (Jul 2025), backup-queue tracking in v1.139, and beta background sync plus concurrent hashing in v1.140 (Aug 2025). — [AlternativeTo 1.136](https://alternativeto.net/news/2025/7/immich-1-136-adds-new-timeline-sync-and-upload-mechanism-and-brings-widgets-to-android); [AlternativeTo 1.139](https://alternativeto.net/news/2025/8/immich-1-139-brings-new-image-rendering-pipeline-better-backup-asset-tracking-and-more); [AlternativeTo 1.140](https://alternativeto.net/news/2025/8/photo-and-video-management-platform-immich-1-140-adds-background-sync-read-only-mode-and-more)
- Data-portability worry from users: "My biggest worry with Immich is how to future-proof the albums", set against folder-based tools ("Ente could go out of business tomorrow and I'd still have all my photos, neatly organized into folders"). — [HN Nov 2025](https://news.ycombinator.com/item?id=46095087)
- Brand risk: "Google flags Immich sites as dangerous" (HN 2025-10-22, 1,464 points). — [HN](https://news.ycombinator.com/item?id=45675015)

#### Ente Photos (open-source end-to-end encrypted cloud, monetized by storage; can be self-hosted)
- ente/ente monorepo (renamed from ente-io/ente): 29,208 stars, AGPL-3.0, latest photos-v1.3.64 (2026-09-24). — [GitHub ente/ente](https://github.com/ente/ente)
- Google Play: 100K+ downloads, 4.3 stars, in-app purchases. — [Google Play](https://play.google.com/store/apps/details?id=io.ente.photos)
- Pricing (third-party summaries dated 2026):
  - Free plan: 10 GB.
  - 50 GB: $2.49/mo.
  - 200 GB: $4.99/mo.
  - 1 TB: $9.99/mo.
  - 2 TB: $19.99/mo.
  - Family sharing with up to 5 people.
  — [Ente storage and plans FAQ](https://ente.com/help/photos/faq/storage-and-plans); [Contabo comparison 2026](https://contabo.com/blog/immich-vs-photoprism-vs-ente/)
- Self-hosting: the server ("Museum", Go + PostgreSQL + S3/MinIO) was open-sourced in March 2024 and runs in Docker. — [Contabo comparison 2026](https://contabo.com/blog/immich-vs-photoprism-vs-ente/)
- **Public "open startup" metrics**, taken from the chart data embedded on the page and retrieved 2026-10-03:
  - Monthly revenue: $65,083 (Jan 2026) → $71,427 (Feb) → $82,302 (Apr) → $93,976 (Jun) → $104,435 (Aug) → $111,408 (Sep) → **$117,751 (Oct 2026)**. The page's "Yearly" figure of $1,413,012 is exactly Oct × 12, so it is a run-rate.
  - Paying customers: 12,018 (Jan 2026) → 21,807 (Oct 2026).
  - Registered accounts: 290,703 (Jan 2026) → 490,639 (latest), with a note "Removed inactive accounts in July".
  - The October value already appears on Oct 3, so it may be MRR or month-to-date. The page doesn't say.
  — [ente.com/open](https://ente.com/open/)
- TechCrunch (2025-04-01): bootstrapped, deliberately no VC, 12 employees, "over 150,000 registered customers", 165M+ photos stored, dedicated support offered to self-hosters. — [TechCrunch](https://techcrunch.com/2025/04/01/ente-wants-to-take-on-google-photos-with-its-privacy-first-photo-storage-service/)
- Tracxn and other aggregators say Ente crossed "$1 million ARR". This is consistent with the open metrics but secondary. — [Tracxn](https://tracxn.com/d/companies/ente/__C-WQjshq6TQzDPYVFj0rV6sIcwCHPP3LRoj9gHAT030)

#### Nextcloud (self-hosted cloud with an "Auto upload" feature)
- nextcloud/server: 36,979 stars, AGPL-3.0. nextcloud/android: 5,611 stars, GPL-2.0. — [GitHub nextcloud/server](https://github.com/nextcloud/server); [GitHub nextcloud/android](https://github.com/nextcloud/android)
- Google Play: 1M+ downloads, 4.7 stars, free. — [Google Play](https://play.google.com/store/apps/details?id=com.nextcloud.client)
- **Auto-upload reliability complaints are chronic:**
  - "Auto upload photos is unreliable", working "about 80% of the time" (#17212).
  - "Auto upload still unreliable with 33.1" (#16993).
  - "Failed auto-uploads are not retried" (#14233).
  - Consecutive photos get missed (#16332).
  - Uploads stopped after app v3.32 (forum).
  — [#17212](https://github.com/nextcloud/android/issues/17212); [#16993](https://github.com/nextcloud/android/issues/16993); [#14233](https://github.com/nextcloud/android/issues/14233); [#16332](https://github.com/nextcloud/android/issues/16332); [Nextcloud forum](https://help.nextcloud.com/t/auto-upload-of-photos-not-working-since-nextcloud-android-app-v3/228187)

#### PhotoPrism (self-hosted photo library; open core plus membership)
- photoprism/photoprism: 40,268 stars. GitHub reports the license as "NOASSERTION" because of a dual license: the Community Edition is AGPL and member features fall under a separate "Plus License". — [GitHub](https://github.com/photoprism/photoprism); [PhotoPrism editions](https://www.photoprism.app/editions/)
- Memberships are billed annually:
  - **Essentials from €2/month**: extra roles, 3D and satellite maps, better geocoding.
  - **Plus from €6/month**: user-management UI, CLI, session monitoring, custom AI labels, private chat.
  - Managed hosting via PikaPods from $6.50/month.
  - Note: my fetch of the editions page rendered "€200/€600"; the €2/€6 figures come from search snippets of the same page and from the FAQ, so this was likely a parsing artifact.
  — [PhotoPrism editions](https://www.photoprism.app/editions/); [Membership FAQ](https://www.photoprism.app/membership/faq/)
- PhotoPrism's Open Collective is effectively unused ($3.84 balance). — [Open Collective photoprism](https://opencollective.com/photoprism)

#### Seafile (self-hosted file sync)
- haiwen/seafile: 15,303 stars (GitHub reports the license as NOASSERTION). — [GitHub](https://github.com/haiwen/seafile)
- Pro Edition is free for up to 3 users. List price is $100/user/year, with volume pricing of about $48/user/year for 10–249 users (per pricing summaries). — [Seafile pricing](https://www.seafile.com/en/pricing/); [SaaSworthy](https://www.saasworthy.com/product/seafile/pricing)
- Android app: 100K+ downloads, 3.8 stars. — [Google Play](https://play.google.com/store/apps/details?id=com.seafile.seadroid2)

#### Piwigo (self-hosted web gallery)
- Piwigo/Piwigo: 3,865 stars, GPL-2.0. — [GitHub](https://github.com/Piwigo/Piwigo)
- Its Android app on Play is now titled "**Piwigo (deprecated)**": 10K+ downloads, 2.2 stars. — [Google Play](https://play.google.com/store/apps/details?id=org.piwigo.android)
- It is monetized through the hosted Piwigo.com service. I did not find pricing. — [search context](https://www.hostpapa.com/apps/piwigo/)

#### KDE Connect (device integration that includes file sending)
- KDE/kdeconnect-kde has 4,038 stars and KDE/kdeconnect-android has 1,465 (GPL-2.0). — [GitHub kdeconnect-kde](https://github.com/KDE/kdeconnect-kde); [GitHub kdeconnect-android](https://github.com/KDE/kdeconnect-android)
- Google Play: 1M+ downloads, 4.0 stars, free. — [Google Play](https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp)
- Described as excellent for sending files or keeping a shared folder, but "not a full system backup". — [primeinspire summary](https://primeinspire.com/blog/free-phone-backup-pc)
- HN commenters in 2026 found LocalSend more reliable than KDE Connect. — [HN 2026](https://news.ycombinator.com/item?id=47933208)

#### PairDrop and Snapdrop (browser-based WebRTC LAN sharing)
- Snapdrop (19,736 stars) **was acquired by LimeWire** (users noticed in Feb 2025). snapdrop.net now uploads files to LimeWire's servers and returns a share link, instead of transferring directly between devices. — [GitHub SnapDrop/snapdrop](https://github.com/SnapDrop/snapdrop); [johannsetzer.com](https://www.johannsetzer.com/articles/snapdrop-is-gone-what-happened-and-the-best-alternatives); [Hexbear thread](https://hexbear.net/post/4473929)
- PairDrop, the GPL-3.0 community fork, has 11,517 stars. Its last release was v1.11.2 (2025-02-24) and its last push 2026-04-22, so activity is slowing. In Mar 2024 its repo briefly disappeared (HN thread "Did the whole pairdrop repo just vanish", 102 points). — [GitHub PairDrop](https://github.com/schlagmichdoch/PairDrop); [HN (Mar 2024)](https://news.ycombinator.com/item?id=39665668)

#### Warpinator (Linux Mint LAN sender)
- linuxmint/warpinator: 1,590 stars, GPL-3.0, pushed 2026-09-21. — [GitHub](https://github.com/linuxmint/warpinator)
- The Android client is third-party ("Warpinator (unofficial)" by slowscript): 100K+ downloads, 4.2 stars, free. — [Google Play](https://play.google.com/store/apps/details?id=slowscript.warpinator)

#### NearDrop and RQuickShare (Quick Share protocol on macOS and Linux)
- NearDrop (macOS) has 6,285 stars under the Unlicense, latest v2.2.2 (2026-09-19). It is **receive-only** (Android or Windows to Mac) and Wi-Fi LAN only. — [GitHub NearDrop](https://github.com/grishka/NearDrop); [XDA](https://www.xda-developers.com/how-use-nearby-share-macos/)
- RQuickShare (Linux and macOS) has 3,629 stars under GPL-3.0. Its last release was v0.11.5 (2025-02-23), with a push in May 2026. One review reports it failing to work reliably on some Linux setups. A small fork, rquickshare-x (14 stars), adds Windows. — [GitHub RQuickShare](https://github.com/Martichou/rquickshare); [rquickshare-x](https://github.com/oop7/rquickshare-x); [Tech2Geek](https://www.tech2geek.net/quick-share-comes-to-linux-thanks-to-packet-heres-how-to-use-it/)

#### Older and abandoned projects
- **PhotoBackup** ("free the photos you take with your mobile devices and keep them on your own server, at home") was conceptually the closest predecessor to Pherry:
  - An Android client plus server implementations in Python, Perl, Node.js, Go and PHP, with an F-Droid package.
  - The Android client (48 stars) was last updated 2022-02-28.
  - server-bottle (37 stars) was last updated 2021-04-29; server-node in Sep 2021; server-asp in 2017.
  — [photobackup.github.io](https://photobackup.github.io/); [GitHub PhotoBackup org](https://github.com/PhotoBackup); [client-android](https://github.com/PhotoBackup/client-android); [F-Droid](https://f-droid.org/packages/fr.s13d.photobackup/)
- Snapdrop (acquired, see above) and Simple Mobile Tools (sold, see Q5) both "died" as independent open-source projects through acquisition rather than abandonment.

#### Other open-source tools found
- **Open Android Backup** (mrrfv): 1,412 stars, GPL-3.0, pushed 2026-09-13. A shell script plus Flutter app that does whole-device backup (including wireless), encrypted and compressed. This is a different job from camera-roll backup into plain folders. — [GitHub](https://github.com/mrrfv/open-android-backup)
- **AbirHasanSupta/backup_server**: 0 stars, very new (pushed 2026-10-02). It describes itself as "a self-hosted… photo, video, and file backup & restore ecosystem over LAN" with a Windows desktop control center (FastAPI + CustomTkinter) and a React Native/Expo Android app that does background sync. Conceptually it is very close to Pherry but it has no traction. — [GitHub](https://github.com/AbirHasanSupta/backup_server)

### Inferences
- No single open-source project combines all three of Pherry's pillars: (1) no server or Docker, (2) plain dated folders on a desktop, and (3) incremental, verified, resumable full-library backup with per-file receipts and a polished consumer UI.
- Pherry's closest neighbors are LocalSend (UX and no-setup, but ad-hoc only), Syncthing-Fork (incremental and serverless, but sync semantics plus governance risk), and Immich (backup UX, but a server and a database-centric library).
- Projects that have consumer-grade polish (LocalSend, Immich, Ente) either don't do incremental backup (LocalSend) or need a server or cloud (Immich, Ente).

### Gaps
- PhotoPrism's own mobile-upload story (it relies on WebDAV and third-party apps such as PhotoSync) was not verified in this pass.
- Piwigo.com pricing and Nextcloud GmbH revenue were not found or not researched.
- KDE e.V. and Linux Mint funding figures, which indirectly fund KDE Connect and Warpinator, were not collected.
- Microsoft Store and Flathub install counts for LocalSend were not available.

---

## Q2. Is there an open-source app that already does exactly Pherry's job well? Where are the gaps?

### Takeaway
No. As of Oct 2026, no widely used open-source app does "LAN-only, no server, phone → normal folders on my computer, incremental full-camera-roll backup with verification and receipts" well.
- The only dedicated attempt (PhotoBackup) has been dormant since 2021–2022.
- The popular tools each miss a critical piece: LocalSend has no incremental mode, Syncthing has sync semantics and a fragile Android story, and Immich, Nextcloud, Ente and PhotoPrism need a server and have their own backup-reliability problems.

### Cited Findings
- LocalSend can't sync or skip already-transferred files. Users explicitly ask for incremental transfer using size, mtime or hash checks, and for folder sync. — [Issue #2127](https://github.com/localsend/localsend/issues/2127); [Issue #2606](https://github.com/localsend/localsend/issues/2606)
- One 2026 review says LocalSend "does not replace backups, cloud storage, or long-term photo organization". — [phonephotoguide.ca](https://phonephotoguide.ca/localsend-review/)
- Syncthing's model is replication, not backup. In practice:
  - Deletions propagate even with Send Only, and Receive Only still accepts them.
  - Avoiding that needs discouraged advanced settings (`ignoreDelete`) or versioning workarounds.
  — [Syncthing forum](https://forum.syncthing.net/t/using-syncthing-to-backup-mobile-photos-and-unexpected-file-deletions/14545); [Syncthing forum ignoreDeletes](https://forum.syncthing.net/t/android-one-way-backup-photos-and-ignoredeletes/17691); [budgethomelab guide](https://budgethomelab.com/guides/immich-syncthing-photo-backup/)
- Syncthing on Android depends on an unofficial fork whose ownership changed opaquely in Dec 2025. — [heise](https://www.heise.de/en/news/Key-handover-in-the-dark-Syncthing-fork-community-raises-alarm-11107337.html)
- Immich needs a self-hosted server (Docker Compose is the usual path; HN users call this easy, others prefer NixOS). Its Android background backup has many open issues in 2025–2026, including freezes around 15k photos and backups that run only while the app is open. — [HN Nov 2025](https://news.ycombinator.com/item?id=46095087); [#23088](https://github.com/immich-app/immich/issues/23088); [#23087](https://github.com/immich-app/immich/issues/23087)
- Nextcloud auto-upload reportedly works "about 80% of the time", with silent skips and no automatic retries. — [#17212](https://github.com/nextcloud/android/issues/17212); [#14233](https://github.com/nextcloud/android/issues/14233)
- Android's Storage Access Framework is a common technical pain:
  - It slows LocalSend's writes on Android (<5 MB/s reports).
  - Google's SAF/all-files policy helped kill the official Syncthing Android app ("SAF… 25-50 times slower" directory listings).
  — [android-file-transfer-mac.com](https://www.android-file-transfer-mac.com/localsend-not-working/); [HN Oct 2024](https://news.ycombinator.com/item?id=41895718)
- The idea of a LAN backup app with a desktop control center and an Android client is being re-attempted by hobby projects (backup_server, 0 stars, 2026), but nothing has traction. — [GitHub backup_server](https://github.com/AbirHasanSupta/backup_server)
- Users value folder-based storage over database lock-in ("I'd still have all my photos, neatly organized into folders"). — [HN Nov 2025](https://news.ycombinator.com/item?id=46095087)

### Inferences
Pherry's main differentiator is the combination of three things:
- **Backup semantics without sync semantics**: never delete on the PC, incremental re-runs, receipts and verification.
- **Plain folders** with no server or database.
- **LocalSend-grade simplicity**: QR pairing, no Docker.

Two technical risks are already visible in competitors:
- **SAF and Play-policy friction for reading the whole library.** Pherry reads via MediaStore, which is likely less contentious than all-files access, but Play review of broad media permissions could still be a risk. This is unverified.
- **Android background-execution limits**, which drive most of the Immich and Nextcloud reliability complaints.

### Gaps
- I found no structured user survey comparing these tools for camera-roll backup specifically. Evidence is anecdotal (forums, issues, HN).
- Commercial closed-source competitors (PhotoSync, Resilio, FolderSync) were out of scope and not researched here.

---

## Q3. What do users say about the UX of LocalSend vs Syncthing vs Immich for this job?

### Takeaway
- **LocalSend** is praised as simple and "incredibly reliable" for one-off sends. Its complaints are discovery problems on restrictive networks, slow writes on Android, and no sync.
- **Syncthing** is respected for "just works" sync but is seen as technical, dangerous for one-way photo backup because of deletions, and is now unofficial and politically messy on Android.
- **Immich** has the best overall photo UX ("better in every way than Google Photos") and good iOS background sync. But it requires a server, and its Android background-backup reliability and large-library performance draw recurring issue reports.

### Cited Findings
- LocalSend, from the HN 2026 thread:
  - "much more reliable than AirDrop"
  - "Localsend is a 2 or 3 click operation and very robust" for large video transfers
  - "incredibly reliable and will move anything from one machine to another"
  - Criticism: needs the same network (unlike AirDrop's ad-hoc links). One user called it a "heavy electron app" with high CPU use; note that LocalSend is actually built with Flutter, so that comment is technically inaccurate but reflects how heavy it feels.
  — [HN 2026](https://news.ycombinator.com/item?id=47933208)
- LocalSend discovery complaints are "by far the most reported issue" (multicast, AP isolation, firewall on port 53317). — [android-file-transfer-mac.com](https://www.android-file-transfer-mac.com/localsend-not-working/); [Issue #2454](https://github.com/localsend/localsend/issues/2454)
- LocalSend vs Syncthing as summarized from user reviews: LocalSend "for sharing files once in a while", Syncthing "better for syncing folders"; Syncthing "after minimal setup, it just works". — [SaaSHub compare](https://www.saashub.com/compare-localsend-vs-syncthing)
- Syncthing for photos: users hit unexpected deletions and the developers' warnings against `ignoreDelete`. Workarounds involve versioning folders. — [Syncthing forum](https://forum.syncthing.net/t/using-syncthing-to-backup-mobile-photos-and-unexpected-file-deletions/14545); [Syncthing forum](https://forum.syncthing.net/t/files-getting-deleted-even-with-recieve-only-option/16291)
- An older HN comment (2021): "i love syncthing. but it is difficult to make backups from my phone…" — [HN 2021](https://news.ycombinator.com/item?id=27150314)
- Immich (HN, Nov 2025):
  - "Immich put the joy back in photography for me"
  - "Self hosting used to mean conceding on something…Immich is better in every way than Google Photos"
  - "one of the only apps on iOS that properly does background sync"
  - Downsides: face recognition is weaker than Google's, and there are worries about future-proofing albums stored in Immich's database.
  — [HN Nov 2025](https://news.ycombinator.com/item?id=46095087)
- Immich Android background-backup issues in 2025–2026: [#21707](https://github.com/immich-app/immich/issues/21707), [#21643](https://github.com/immich-app/immich/issues/21643), [#23087](https://github.com/immich-app/immich/issues/23087), [#23088](https://github.com/immich-app/immich/issues/23088), [#26115](https://github.com/immich-app/immich/issues/26115), [Discussion #19698](https://github.com/immich-app/immich/discussions/19698)
- Play ratings (2026-10-03): LocalSend 4.6 (10M+), Immich 4.7 (500K+), Syncthing-Fork 4.3 (500K+), Nextcloud 4.7 (1M+), KDE Connect 4.0 (1M+), Ente 4.3 (100K+). — [LocalSend](https://play.google.com/store/apps/details?id=org.localsend.localsend_app); [Immich](https://play.google.com/store/apps/details?id=app.alextran.immich); [Syncthing-Fork](https://play.google.com/store/apps/details?id=com.github.catfriend1.syncthingandroid); [Nextcloud](https://play.google.com/store/apps/details?id=com.nextcloud.client); [KDE Connect](https://play.google.com/store/apps/details?id=org.kde.kdeconnect_tp); [Ente](https://play.google.com/store/apps/details?id=io.ente.photos)

### Inferences
- The gap users describe falls between "LocalSend's simplicity" and "Syncthing's automation". Many guides chain tools (Syncthing → Immich, for example), which signals that no single tool covers both.
- LocalSend's 10M+ Play installs show strong demand for no-account LAN transfer. It is the obvious tool to position against: "LocalSend, but it remembers what's already backed up".

### Gaps
- Reddit threads (r/selfhosted, r/DataHoarder) weren't directly retrievable in this pass. User voice comes from HN, GitHub issues and forums instead.

---

## Q4. What funding and monetization models do these projects use, and what revenue figures are public?

### Takeaway
Donation-only projects bring in small, tens-of-thousands-per-year sums or less:
- Syncthing Foundation: about SEK 278k (≈€24k) income in 2024.
- LocalSend: 50 current GitHub sponsors.
- AntennaPod, Termux, Fossify and Organic Maps: low single-digit thousands per year on Open Collective.

The models that produce real money are:
- **Paid hosted storage** (Ente: about $118k/month revenue and 21.8k paying customers by Oct 2026).
- **A patron company** (FUTO pays roughly 10 Immich staff, with optional $25/$100 product keys on top).
- **Open core or memberships** (PhotoPrism from €2–€6/mo; Seafile Pro from $48–$100/user/yr).
- **Paid-on-Play / free-on-F-Droid** (DAVx5 at $6.49).

### Cited Findings
- **Ente** (paid end-to-end cloud, AGPL code, self-host allowed): revenue $65,083 (Jan 2026) → $117,751 (Oct 2026), a run-rate of about $1.41M/yr; paying customers 12,018 → 21,807; accounts 290,703 → 490,639. It is bootstrapped with no VC (2025). — [ente.com/open](https://ente.com/open/); [TechCrunch 2025-04-01](https://techcrunch.com/2025/04/01/ente-wants-to-take-on-google-photos-with-its-privacy-first-photo-storage-service/)
- **Immich**: FUTO salaries plus optional lifetime product keys ($100 server / $25 individual). The team is about 10 (June 2026). No revenue numbers are published, beyond a claim in July 2024 that the first 24h of key sales beat the entire donation model. Open Collective balance is $466.69. — [Immich blog June 2026](https://immich.app/blog/futo-two-years-later); [Immich product keys](https://immich.app/blog/immich-product-keys); [Discussion #11226](https://github.com/immich-app/immich/discussions/11226); [Open Collective](https://opencollective.com/immich)
- **FUTO's own apps** (Grayjay and others) use the non-OSI "Source First License". The model is "We offer a way to pay for the app once. The app will function identically without paying", and FUTO says it makes money because "We sell licenses". — [Grayjay FAQ](https://grayjay.app/faq.html); [Grayjay LICENSE](https://github.com/futo-org/grayjay-android/blob/master/LICENSE.md); [isitreallyfoss](https://isitreallyfoss.com/projects/grayjay/)
- **Syncthing Foundation**: 2024 income SEK 277,780 (≈€24k), 2023 SEK 237,782, 2022 SEK 206,474. 2024 costs were SEK 97,512, and cash was SEK 814,485 at end-2024. It has no employees; the foundation funds infrastructure, not salaries. Liberapay alone brings €164.26/week from 304 patrons (Oct 2026). — [annual-report-2024.pdf](https://github.com/syncthing/foundation/blob/main/annual-report-2024.pdf); [annual-report-2023.pdf](https://github.com/syncthing/foundation/blob/main/annual-report-2023.pdf); [Liberapay](https://en.liberapay.com/Syncthing/donate); [Syncthing Foundation](https://syncthing.net/foundation/)
- **LocalSend**: GitHub Sponsors (50 current / 323 past sponsors, 36% of a 100-monthly-sponsor goal, tiers $5–$1,000/mo) plus in-app donations on mobile. No dollar total is public. — [GitHub Sponsors Tienisto](https://github.com/sponsors/Tienisto); [localsend.org/donate](https://localsend.org/donate); [Google Play IAP flag](https://play.google.com/store/apps/details?id=org.localsend.localsend_app)
- **PhotoPrism**: open core. AGPL Community Edition, plus Essentials (from €2/mo) and Plus (from €6/mo) memberships billed annually, plus a PikaPods hosting partnership ($6.50+/mo). No revenue numbers were found. — [PhotoPrism editions](https://www.photoprism.app/editions/)
- **Seafile**: commercial Pro Edition, free for ≤3 users, about $100/user/yr list price, volume pricing around $48/user/yr. — [Seafile pricing](https://www.seafile.com/en/pricing/); [SaaSworthy](https://www.saasworthy.com/product/seafile/pricing)
- **Tasks.org**: free app; "Tasks.org Cloud" subscription at $2.49/mo ($29.99/yr); "name-your-price" from $0.99/yr unlocks pro features including self-hosted CalDAV/DAVx5 sync. — [Tasks.org pricing](https://tasks.org/pricing/)
- **Open Collective snapshots** (2026-10-03; balance / yearlyIncome / backers):

  | Project | Balance | yearlyIncome | Backers |
  |---|---|---|---|
  | AntennaPod | €6,652.65 | €2,164.28 | 462 |
  | Termux | $651.12 | $8,891.00 | 375 |
  | Fossify | $1,276.71 | $3,915.01 | 231 |
  | Organic Maps | $7,155.50 | $2,879.15 | 120 |
  | Immich | $466.69 | $457.59 | 20 |

  These are only the Open Collective channel; projects may get more via GitHub Sponsors, grants or direct donations.
  — [OC AntennaPod](https://opencollective.com/antennapod); [OC Termux](https://opencollective.com/termux); [OC Fossify](https://opencollective.com/fossify); [OC Organic Maps](https://opencollective.com/organicmaps); [OC Immich](https://opencollective.com/immich)
- **DAVx5** is paid on Google Play ($6.49, 100K+ downloads, Oct 2026) and free on F-Droid. bitfire's stated reason is that it "was and still is much work to create and maintain DAVx5", while the code is GPLv3 and can always be compiled for free. — [Google Play DAVx5](https://play.google.com/store/apps/details?id=at.bitfire.davdroid); [davx5.com/download](https://www.davx5.com/download); [GitHub davx5-ose](https://github.com/bitfireAT/davx5-ose)

### Inferences
- For an indie MIT-licensed app with no cloud costs, the realistic open-source revenue options are:
  - Donations or GitHub Sponsors: likely only hundreds to low thousands of dollars per month, even for very popular apps. LocalSend has 93k stars and 10M+ installs yet only 50 current sponsors.
  - Paid store builds (DAVx5-style).
  - Optional "supporter" keys (the Immich and FUTO model, which demonstrably beat donations).
  - An open-core desktop or "pro" tier (PhotoPrism or Tasks.org style).
- Ente shows that recurring revenue in this category comes from providing ongoing storage or service. A LAN-only app has no hosting cost to justify a subscription, so one-time purchases or supporter keys fit better.

### Gaps
- Immich and FUTO product-key revenue and PhotoPrism membership revenue: not public.
- LocalSend's dollar sponsorship total isn't public, because GitHub Sponsors hides amounts.
- I couldn't retrieve GitHub Sponsors counts for Syncthing, PairDrop, NearDrop or RQuickShare reliably (the pages load via JavaScript).

---

## Q5. Have any of these projects suffered clones, trademark disputes, license changes, or ownership changes?

### Takeaway
Yes, several, and mostly through **ownership transfers rather than ad-laden clones**:
- Simple Mobile Tools was sold to an ad-monetizing publisher (Dec 2023), which led to the Fossify fork.
- Snapdrop was acquired by LimeWire (early 2025) and turned into cloud upload, which pushed users to PairDrop.
- Syncthing-Fork changed maintainers opaquely (Dec 2025).
- Organic Maps had a governance revolt that produced the CoMaps fork (2025).
- LocalSend relicensed from MIT to Apache-2.0 (Aug 2024).
- Immich faced backlash over "license" wording (July 2024) and had its sites flagged by Google (Oct 2025).
- PhotoPrism uses a dual AGPL/"Plus License" open-core model.

I found no documented case of repackaged ad-laden LocalSend or Immich clones on Google Play.

### Cited Findings
- **Simple Mobile Tools → ZipoApps (Dec 2023).** The Israeli publisher "specializ[es] in purchasing mobile apps and monetizing them with ads and paid subscriptions". Play listings gained "Contains ads", and later reports describe tracking, extra permissions and ads. Contributor Naveen Singh forked the apps as **Fossify**. — [Android Authority (2023-12-04)](https://www.androidauthority.com/simple-mobile-tools-acquisition-3391041/); [AlternativeTo (Dec 2023)](https://alternativeto.net/news/2023/12/simple-mobile-tools-bought-by-zipoapps-sparks-controversy-over-future-of-open-source-apps); [MakeUseOf](https://www.makeuseof.com/simple-mobile-tools-privacy-risk-use-alternative/)
- Before the sale, Simple Gallery Pro sold for $2.99 on Play and still lists 1M+ downloads. Fossify Gallery (free) now has 500K+ Play downloads and 3,751 GitHub stars. — [Google Play Simple Gallery Pro](https://play.google.com/store/apps/details?id=com.simplemobiletools.gallery.pro); [Google Play Fossify Gallery](https://play.google.com/store/apps/details?id=org.fossify.gallery); [GitHub FossifyOrg/Gallery](https://github.com/FossifyOrg/Gallery)
- **Snapdrop → LimeWire (noticed Feb 2025).** The repo states it was acquired by LimeWire, and transfers now go through LimeWire's servers. — [GitHub SnapDrop](https://github.com/SnapDrop/snapdrop); [johannsetzer.com](https://www.johannsetzer.com/articles/snapdrop-is-gone-what-happened-and-the-best-alternatives)
- **Syncthing-Fork handover (Dec 2025).** There is no verifiable handover from Catfriend1, the signing keys are in question, and F-Droid opened a "potential security breach" issue. nel0x now publishes the Play build. — [heise](https://www.heise.de/en/news/Key-handover-in-the-dark-Syncthing-fork-community-raises-alarm-11107337.html); [F-Droid #3712](https://gitlab.com/fdroid/fdroiddata/-/work_items/3712); [Lemmy PSA](https://lemmy.world/post/38929150)
- **Organic Maps → CoMaps (2025).** Contributors sent an open letter on 2025-03-21 (made public 2025-04-16) to the shareholders of Organic Maps OÜ, citing lack of financial and decision transparency and proprietary dependencies. The CoMaps fork shipped an Android preview on 2025-06-01. — [Wikipedia CoMaps](https://en.wikipedia.org/wiki/CoMaps); [CoMaps news](https://www.comaps.app/news/2025-04-20/CoMaps-Launches-ORGANIC-MAPS-App-Fork-Development/); [Inquirer](https://technology.inquirer.net/147812/comaps-and-the-right-to-fork)
- **LocalSend relicensed** from MIT to Apache-2.0 on 2024-08-17 (PR #1649). — [GitHub LICENSE history](https://github.com/localsend/localsend/commits/main/LICENSE)
- **Immich "license" backlash (July 2024).** The team apologized and dropped the "licensed/unlicensed" wording in favor of supporter-style terms. — [Discussion #11226](https://github.com/immich-app/immich/discussions/11226); [Discussion #11313](https://github.com/immich-app/immich/discussions/11313)
- FUTO handles Immich's trademark security. — [Immich blog](https://immich.app/blog/futo-two-years-later)
- **Google flagged Immich sites as dangerous** (Oct 2025). — [HN](https://news.ycombinator.com/item?id=45675015)
- **Grayjay "open source" naming controversy.** FUTO first called it open source, then switched to "Source First" after community pushback. — [isitreallyfoss](https://isitreallyfoss.com/projects/grayjay/); [hiphish blog (2023-10-18)](https://hiphish.github.io/blog/2023/10/18/grayjay-is-not-open-source/)
- **PairDrop repo vanished briefly** (Mar 2024 HN thread). — [HN](https://news.ycombinator.com/item?id=39665668)
- The official Android client for Piwigo is now marked deprecated on Play. — [Google Play](https://play.google.com/store/apps/details?id=org.piwigo.android)

### Inferences
- For an MIT-licensed Pherry, the main risks are:
  - Repackaging: MIT allows closed, ad-supported redistribution.
  - A future sale or handover eroding trust (the Simple Mobile Tools and Syncthing-Fork precedents).
- Mitigations seen in the ecosystem:
  - Copyleft (GPL or AGPL, as Immich, Ente and Fossify use) or Apache-2.0 with clear trademark policy (LocalSend's move).
  - Registering or protecting the name (FUTO for Immich).
  - Reproducible F-Droid builds.
  - A transparent maintainer and key-succession plan.
- The Organic Maps crisis shows that a company owning an "open" project can trigger forks when finances and decisions are opaque. A for-profit indie app should be upfront about its model.

### Gaps
- I found no documented case of ad-laden LocalSend, Immich or Syncthing clones on Google Play. Searches returned generic impersonation articles only. This is absence of evidence, not proof.
- No trademark lawsuits were found for any project covered.

---

## Q6. Open-source apps that are free on GitHub/F-Droid but paid on Google Play or the App Store: how does it work out?

### Takeaway
The "free on F-Droid / paid on Play" model is real but niche. DAVx5 sustains a small company with it ($6.49 on Play, 100K+ installs), and Simple Mobile Tools ran Pro versions at $2.99 with 1M+ installs before selling out. Most major open-source Android apps (AntennaPod, Aegis, Organic Maps, Fossify, Syncthing-Fork, Immich, LocalSend) are **free on Play** and rely on donations, in-app donations or subscriptions. Tasks.org and FUTO use free apps with optional purchases ("name your price", one-time keys) instead of a paywalled store listing.

### Cited Findings

| App | Play price (2026-10-03) | Play installs | Other funding |
|---|---|---|---|
| DAVx5 | $6.49 | 100K+ | Free on F-Droid; "much work to create and maintain" |
| Simple Gallery Pro | $2.99 | 1M+ | Pre-sale model |
| Tasks.org | Free + IAP | 500K+ | Cloud $29.99/yr; name-your-price |
| AntennaPod | Free (IAP flag) | 1M+, 4.8★ | OC ≈ €2.2k/yr |
| Organic Maps | Free | 5M+ | OC ≈ $2.9k/yr |
| Termux | Free | 10M+ | OC ≈ $8.9k/yr |
| Aegis | Free | 500K+, 4.7★ | No OC income |
| Fossify Gallery | Free | 500K+ | OC ≈ $3.9k/yr |
| Warpinator (unofficial) | Free | 100K+ | none |
| Conversations (XMPP) | Free | 100K+ | historically sold on Play (unverified) |

- DAVx5 is paid on Play and free on F-Droid. — [Google Play](https://play.google.com/store/apps/details?id=at.bitfire.davdroid); [davx5.com/download](https://www.davx5.com/download)
- Simple Gallery Pro ($2.99 on Play, 1M+). — [Google Play](https://play.google.com/store/apps/details?id=com.simplemobiletools.gallery.pro)
- Tasks.org is free with optional subscriptions. — [Google Play](https://play.google.com/store/apps/details?id=org.tasks); [Tasks.org pricing](https://tasks.org/pricing/)
- AntennaPod: free on Play, 1M+, 4.8 stars, listing shows an IAP flag; Open Collective yearlyIncome ≈ €2,164, balance ≈ €6,653. — [Google Play](https://play.google.com/store/apps/details?id=de.danoeh.antennapod); [OC](https://opencollective.com/antennapod)
- Organic Maps: free on Play, 5M+; Open Collective yearlyIncome ≈ $2,879. — [Google Play](https://play.google.com/store/apps/details?id=app.organicmaps); [OC](https://opencollective.com/organicmaps)
- Termux: free on Play, 10M+; Open Collective yearlyIncome ≈ $8,891 from 375 backers. — [Google Play](https://play.google.com/store/apps/details?id=com.termux); [OC](https://opencollective.com/termux)
- Aegis: free on Play, 500K+, 4.7 stars; no Open Collective income. — [Google Play](https://play.google.com/store/apps/details?id=com.beemdevelopment.aegis); [OC](https://opencollective.com/aegis)
- Fossify Gallery: free on Play, 500K+; Fossify Open Collective yearlyIncome ≈ $3,915. — [Google Play](https://play.google.com/store/apps/details?id=org.fossify.gallery); [OC](https://opencollective.com/fossify)
- Warpinator (unofficial): free on Play, 100K+. — [Google Play](https://play.google.com/store/apps/details?id=slowscript.warpinator)
- Conversations (XMPP): currently shows "Install" (free) on Play, 100K+. — [Google Play](https://play.google.com/store/apps/details?id=eu.siacs.conversations)
- FUTO apps (Grayjay and others): free to use with an optional one-time payment. "Source First" is not an OSI license, and its non-commercial redistribution clause prevents paid clones. — [Grayjay FAQ](https://grayjay.app/faq.html); [isitreallyfoss](https://isitreallyfoss.com/projects/grayjay/)
- Immich: free on Play with no Play IAP flag (product keys are sold via buy.immich.app; I didn't verify how the app links to them). LocalSend: free with Play IAP donations. — [Google Play Immich](https://play.google.com/store/apps/details?id=app.alextran.immich); [Google Play LocalSend](https://play.google.com/store/apps/details?id=org.localsend.localsend_app)

### Inferences
- The paid-store model monetizes convenience: Play auto-updates, and users who don't know about F-Droid. It works best for utility apps with a clear, durable job (DAVx5) and a technical audience willing to pay a few dollars.
- In a category where LocalSend is free with 10M+ installs, a paid Play listing for Pherry would be hard to justify unless the job is clearly different ("verified full-library backup"). A free app with a one-time supporter unlock (the Immich and FUTO pattern), or a paid desktop "pro" tier, is likely lower-friction.
- With an MIT license, nothing stops a third party from publishing a cheaper or ad-supported rebuild. The DAVx5-style model works partly because its GPL keeps derivatives open, and partly because trademark and brand recognition matter on Play.

### Gaps
- No public sales figures for DAVx5 Play revenue, Simple Mobile Tools Pro revenue before the sale, or the ZipoApps purchase price.
- I couldn't confirm Conversations' current versus historical Play pricing in this pass.
- No App Store "paid on iOS, free elsewhere" open-source examples were verified in this pass.
- Termux's Play listing history (the 2020 deprecation and later return) was not re-verified.
