# Pherry Can Win a Durable, Modest Niche

Pherry is a feasible product. No established app found in October 2026 offers its exact combination: LAN-only, no-account backup of the whole camera roll into plain folders, with resumable, SHA-256-verified transfers, per-file receipts, multiple phones and a Linux receiver. The job is real and badly served. People keep asking how to get 20,000–120,000 photos off a phone without cloud or cable, and every standard answer fails on reliability, setup or price. The ceiling is the honest catch. PhotoSync, the closest commercial incumbent, has done most of this for about 15 years and keeps Android prices anchored at **€2.49–€5.99 one-time**. LocalSend, the best-loved free tool (**10M+ installs**), is open source and costs nothing. And PicHaven, an almost identical indie app, entered closed beta in September 2026. The realistic outcome is a durable niche product earning low thousands to low tens of thousands of euros a year, not a breakout. In Spain, autónomo contributions (**€80/month in year one, at least €200/month after**) can swallow small revenue. The model that best serves all three of your goals is a hybrid:

- Relicense to GPLv3 before the first public release.
- Ship the same open-source app through F-Droid, GitHub, Google Play, the Microsoft Store and Flathub.
- Keep the full verified backup free, with no caps and no ads.
- Sell a one-time "Pherry Pro" household license for automation and multi-phone use: **about €9.99, rising to €12.99** once macOS and iOS ship.

The biggest threats are platform policy (Android background limits, Play's photo-permission review, an iOS background-upload API built for a fixed internet URL) and one developer being spread across five platforms too early.

*How to read this report: a statement with an inline citation is evidence from the research notes (store listings, official documentation, forums and reviews, mostly captured on 3 October 2026). A paragraph that starts with **Inference** is my judgment built on that evidence. The final plan is all inference, and each row of it names the evidence it rests on.*

## Demand is loud and scattered, and nobody ships Pherry's exact combination

"How do I get my photos off my phone without the cloud?" never gets a settled answer. Each thread produces a new pile of workarounds:

- In April 2026 an r/iphone user with **160 GB of photos spent 8 hours on the Windows importer and ended up with only about 40 GB usable**. The rest showed as "cannot be opened/corrupted" ([Reddit](https://www.reddit.com/r/iphone/comments/1sur7qx/)).
- An r/techsupport user with 120,000 screenshots tried USB, LocalSend, FTP, Bluetooth and OneDrive: "nothing works." The advice they got was to find "anything else that can rerun automatically to pick up where it left off" ([Reddit](https://www.reddit.com/r/techsupport/comments/1q7a6vi/)).
- Windows Explorer hangs when copying 35,000 photos ([Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1qvgerm/)).
- A Samsung owner lost **about 80 GB of video in an MTP cut-and-paste that Windows reported as complete** ([Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1uo73hz/)).
- A user who moved to Linux asked for "a replacement for PhotoSync" that backs up daily "without backing up the same photos it had backed up before" ([Reddit](https://www.reddit.com/r/debian/comments/1kq2d1h/)).
- Another wanted a view of "which photos are synced and which can safely be deleted from the phone" ([Reddit](https://www.reddit.com/r/homelab/comments/1uqnz17/)).

Put together, these wish lists read like Pherry's feature list.

The default answers have also got worse. Microsoft's Phone Link only ever showed **the 2,000 most recent photos** ([Microsoft Support](https://support.microsoft.com/en-us/topic/troubleshooting-photos-in-the-phone-link-37986f18-faa6-dd03-4277-f9543e90ec6f)). In November 2025 Microsoft began removing the Photos feature entirely, pointing users to manual browsing in File Explorer ([Windows Latest](https://www.windowslatest.com/2025/11/07/windows-11-phone-link-app-is-losing-photos-feature-android-gallery-moving-to-file-explorer/)). The official Syncthing Android app was discontinued in October 2024 after Google Play's storage-permission review made publishing "between hard and impossible" ([Syncthing forum](https://forum.syncthing.net/t/discontinuing-syncthing-android/23002)).

Structural pressure sits underneath all of this:

- Google's free 15 GB is shared across Gmail, Drive and Photos ([Google One Help](https://support.google.com/googleone/answer/17231329?hl=en)).
- iCloud's free tier has been 5 GB since 2011 ([9to5Mac](https://9to5mac.com/2025/01/26/apple-rethink-icloud-storage-tiers/)).
- In a February 2025 Western Digital survey, 60% of respondents said they had run out of free cloud storage in the previous six months. Western Digital sells local storage, so discount that accordingly ([TechSpot](https://www.techspot.com/news/107304-surprisingly-87-people-back-up-their-data-but.html)).
- A Hacker News thread on turning off Google Photos' backup nag drew **236 points and 181 comments**, and commenters called the flow intentional ([HN](https://news.ycombinator.com/item?id=49290545)).

Most people still pay for convenience: Google One has 150 million subscribers ([Sherwood News](https://sherwood.news/tech/google-one-the-search-giants-paid-storage-and-ai-service-now-has-150-million/)). The privacy-minded minority is growing, though. r/selfhosted has about 790,000 members, up about 42% in a year ([The Hive Index](https://thehiveindex.com/communities/r-selfhosted/)).

The competitors fall into nine groups. Each does part of Pherry's job:

| Group | Representative apps (evidence) | What it misses compared with Pherry |
|---|---|---|
| Commercial LAN backup | **PhotoSync**: 1M+ Play installs, 4.6★ from 19.9K reviews, free Windows/Mac companion, background Autotransfer as a €2.49 add-on ([Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync&hl=en&gl=es); [Autotransfer](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.autotransfer&hl=en&gl=es)) | Automation costs extra, the free tier has ads, no native Linux companion ([PhotoSync downloads](https://www.photosync-app.com/downloads)) |
| Generic sync engines | **FolderSync**: SMB/SFTP, €6.99 Pro, new desktop app ([foldersync.io](https://foldersync.io/)). **Resilio Sync**: bought by Nasuni in March 2026 ([Nasuni](https://www.nasuni.com/nasuni-acquires-resilio/)) | Technical setup. A reviewer says Resilio's Android app "won't run in the background", and it was last updated in October 2025 ([Play](https://play.google.com/store/apps/details?id=com.resilio.sync&hl=en&gl=es)) |
| Manual transfer tools | **Photo Transfer App**: now Mobileware Studio SL in Madrid, 5 items per batch free ([phototransferapp.com](https://www.phototransferapp.com/android/)). **Simple Transfer**: iOS only, free mode sends the oldest 50 items per album ([App Store](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506)). **Droid Transfer**: Windows, user-initiated "not yet saved" export ([GetApp](https://www.getapp.com/collaboration-software/a/droid-transfer/)) | No set-and-forget backup, harsh free limits |
| Ad-funded sharing and suites | SHAREit (1B+), Xender (500M+), AirDroid (50M+) ([SHAREit](https://play.google.com/store/apps/details?id=com.lenovo.anyshare.gps&hl=en&gl=es); [AirDroid pricing](https://www.airdroid.com/pricing/airdroid-personal/)) | Ads, accounts, no incremental backup |
| OS built-ins | Quick Share drops files into Downloads\Quick Share ([Google Help](https://support.google.com/android/answer/13801258?hl=en)). Apple's Windows import needs a USB cable ([Apple](https://support.apple.com/en-us/120267)) | Manual only |
| Open-source LAN senders | **LocalSend**: 93k GitHub stars, 10M+ Play installs, Apache-2.0 ([GitHub](https://github.com/localsend/localsend); [Play](https://play.google.com/store/apps/details?id=org.localsend.localsend_app)). Also KDE Connect and Warpinator | One-shot transfers. Incremental re-sends are an open feature request ([issue #2127](https://github.com/localsend/localsend/issues/2127)) |
| Sync engine | **Syncthing** and its fork, which changed maintainers opaquely in December 2025 ([heise](https://www.heise.de/en/news/Key-handover-in-the-dark-Syncthing-fork-community-raises-alarm-11107337.html)) | Sync semantics: deletions propagate even in "Send Only" ([Syncthing forum](https://forum.syncthing.net/t/using-syncthing-to-backup-mobile-photos-and-unexpected-file-deletions/14545)) |
| Self-hosted and cloud photo platforms | **Immich**: 115k stars, AGPL, server required ([GitHub](https://github.com/immich-app/immich)). Also Nextcloud and Ente | Needs Docker or a paid cloud, and stores photos in a database library rather than plain folders |
| Same concept | **PicHaven**: closed beta September 2026. Android to Windows on the same Wi-Fi while charging, year/month folders, never deletes, QR pairing ([Reddit](https://www.reddit.com/r/droidapptesters/comments/1wg2d31/)). **PhotoBackup**: dormant since 2022 ([GitHub](https://github.com/PhotoBackup/client-android)) | PicHaven, as described, covers Android and Windows only. Its pricing is unknown |

**Inference.** The answer to "do apps like Pherry exist?" is yes, in pieces, plus one new direct rival:

- **PhotoSync** is the commercial benchmark: it is reliable enough to have lasted 15 years.
- **LocalSend** is the UX and philosophy benchmark.
- **PicHaven** is the clock you are racing.

No product combines all four of these:

- backup semantics: never delete on the computer, skip what is already saved;
- plain folders with no server;
- LocalSend-level simplicity;
- proof of what arrived.

The most valuable users are people with a PC but no NAS or server. They post in r/iphone, r/AndroidQuestions and r/techsupport, not r/selfhosted. The Linux receiver is a real wedge, because PhotoSync has no Linux companion and Linux converts are already asking for one.

## Silent failure, not visual polish, is the category's real UX problem

No hands-on UX audit was done. This section rests on store ratings, reviews, issue trackers and forum threads.

The leaders score well:

- PhotoSync: 4.6★ on Play.
- LocalSend: 4.6★ ([Play](https://play.google.com/store/apps/details?id=org.localsend.localsend_app)).
- Immich: 4.7★ ([Play](https://play.google.com/store/apps/details?id=app.alextran.immich)).

The tail does not:

- Mylio: 3.4★ ([Play](https://play.google.com/store/apps/details?id=com.myliollc.mylio&hl=en&gl=es)).
- Synology Photos: 3.3★ ([Play](https://play.google.com/store/apps/details?id=com.synology.projectkailash&hl=en&gl=es)).
- Feem: 3.1★ ([Play](https://play.google.com/store/apps/details?id=com.feeperfect.airsend.android&hl=en&gl=es)).

The complaints, though, converge on one failure: **the app said it was done, and it wasn't.**

- A FolderSync Pro reviewer in August 2026 found it "hasn't been backing up for a month. No notifications, no warnings… showing green 'success'" ([Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.full&hl=en&gl=es)).
- PhotoSync's low-star reviews include "Reports success even if upload fails" ([JustUseApp](https://justuseapp.com/en/app/415850124/photosync-transfer-photos/reviews)).
- A PhotoSync Bundle buyer syncing 2,000+ pictures saw errors that stop "all file transfer. It doesn't tell you what the problem is" ([Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.fullfeatured&hl=en&gl=es)).
- An Immich user told Android Police: "Nothing had warned me, and nothing looked broken" ([Android Police](https://www.androidpolice.com/self-hosted-photo-backups-were-failing-until-changed-two-settings/)).
- Immich's tracker has the app freezing while backing up about 15,000 photos ([#23088](https://github.com/immich-app/immich/issues/23088)), and uploads running only while the app is open on Android 16 ([#23087](https://github.com/immich-app/immich/issues/23087)).
- Nextcloud's auto-upload works "about 80% of the time" ([#17212](https://github.com/nextcloud/android/issues/17212)).
- Simple Transfer "always closes after 800 photos" and renames files away from their original IMG names ([App Store](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506)).

The second tier of complaints is about paywalls and ads. PhotoSync's free iOS tier reduces quality and converts RAW/HEIC to JPEG ([App Store](https://apps.apple.com/es/app/photosync-transfer-photos/id415850124)). SHAREit users describe a "limitless amount of ads popping up" ([Play](https://play.google.com/store/apps/details?id=com.lenovo.anyshare.gps&hl=en&gl=es)).

Where users praise UX, they praise simplicity:

- LocalSend is "a 2 or 3 click operation and very robust" ([HN](https://news.ycombinator.com/item?id=47933208)). Its most-reported problem is devices failing to find each other on networks that block multicast or isolate clients ([android-file-transfer-mac.com](https://www.android-file-transfer-mac.com/localsend-not-working/)).
- Immich is called "better in every way than Google Photos" ([HN](https://news.ycombinator.com/item?id=46095087)), but its setup draws "Redis, Postgres and Docker just to look at your photos? Eugh" ([HN](https://news.ycombinator.com/item?id=49538375)).
- One Syncthing user summed it up as "not a mass market app, but I'm a software developer" ([HN](https://news.ycombinator.com/item?id=49290545)).

Fidelity details matter too:

- Windows needs a $0.99 HEVC extension to show most iPhone HEIC/HEVC files ([Windows Latest](https://www.windowslatest.com/2025/07/16/can-you-get-hevc-codec-for-free-on-windows-11/)).
- Users want source folders kept: "Camera photos belong in Camera… WhatsApp images belong in WhatsApp" ([Reddit](https://www.reddit.com/r/degoogleindia/comments/1tyc6wr/)).
- A family praised a tool that keeps "mine, wifes, childs… all in seperate folders" ([Reddit](https://www.reddit.com/r/iphone/comments/1v85227/)).
- Lost or wrong dates come up again and again ([Reddit](https://www.reddit.com/r/AndroidQuestions/comments/1umhkgp/)).

**Inference.** LocalSend and Immich set the bar for visual polish. Nobody has claimed the bar for trust. Pherry's receipts, a visible answer to "what is safely saved on this computer", are the UX nobody else offers, and that should lead both the product and the marketing. Three things follow:

1. **Staleness must be loud.** Show the age of the last successful backup on both phone and desktop, and warn when Android hibernates the app. FolderSync's month of green "success" is the cautionary tale.
2. **The QR code already encodes `ip:port`** (per the repo's `PRODUCT.md`). That sidesteps the discovery failure that dominates LocalSend's complaints, and it is worth saying out loud.
3. **The receiver uses plain HTTP without TLS** (also stated in `PRODUCT.md`), while LocalSend uses HTTPS on the LAN ([GitHub](https://github.com/localsend/localsend)). Privacy reviewers will compare the two. Close that gap before courting privacy communities.

## Incumbents charge once and cheaply; open-source rivals live on goodwill

Almost nothing that does automatic backup well is fully free unless someone else is paying for it: a patron company, a foundation, an operating system vendor or advertisers. Here is how the market makes money:

| App | Free tier | How it makes money (2026, EUR where available) |
|---|---|---|
| PhotoSync | Free app with ads; free desktop companion | Android one-time add-ons: €2.49 Autotransfer, €5.99 Bundle. iOS: €0.99/mo, €6.99/yr, €29.99 lifetime ([Bundle](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.fullfeatured&hl=en&gl=es); [App Store](https://apps.apple.com/es/app/photosync-transfer-photos/id415850124)) |
| FolderSync | Free with ads | Pro €6.99 one-time ([Play](https://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.full&hl=en&gl=es)) |
| Photo Transfer App | 5 items per batch, ads | iOS €4.99/mo up to €99.99 lifetime ([App Store](https://apps.apple.com/es/app/photo-transfer-env%C3%ADa-por-wifi/id365152940)) |
| Simple Transfer (iOS) | Oldest 50 items per album | €14.99/yr to €79.99 lifetime ([App Store](https://apps.apple.com/es/app/simple-transfer-photo-video/id420821506)) |
| Droid Transfer (Windows) | 100-photo trial | $30 for 6 months, $40 for 12 months, $70 lifetime ([GetApp](https://www.getapp.com/collaboration-software/a/droid-transfer/)) |
| Mylio | Single device | €29/mo or €249.99/yr on iOS, account required ([App Store](https://apps.apple.com/es/app/mylio-photos/id908787435)) |
| AirDroid | Unlimited LAN, capped remote | $3.99/mo or $29.99/yr ([AirDroid](https://www.airdroid.com/pricing/airdroid-personal/)) |
| Send Anywhere, SHAREit, Xender | Free | Ads. Removing ads in Send Anywhere costs €16.99 ([Play](https://play.google.com/store/apps/details?id=com.estmob.android.sendanywhere&hl=en&gl=es)) |
| LocalSend | Everything | GitHub Sponsors: **50 current sponsors** against a goal of 100 to fund "one day per week" of work ([GitHub Sponsors](https://github.com/sponsors/Tienisto)) |
| Syncthing | Everything | Foundation donations: **SEK 277,780 (≈€24k) income in 2024, zero employees** ([annual report](https://github.com/syncthing/foundation/blob/main/annual-report-2024.pdf)) |
| Immich | Everything (needs a server) | FUTO salaries plus optional **$25 / $100 lifetime supporter keys** that unlock nothing ([Immich](https://immich.app/blog/immich-product-keys)) |
| Ente | 10 GB | Storage subscriptions: **$117,751/month revenue, 21,807 paying customers** in October 2026 ([ente.com/open](https://ente.com/open/)) |

Donation-only funding is thin even for successful projects:

- Thunderbird raised **$10.3M in 2024 from about 335,000 donors**. That is roughly 1–2% of its user base, and it took an aggressive in-app appeal and a 20-year brand to get there ([Thunderbird](https://blog.thunderbird.net/2025/10/state-of-the-bird-2024-25/)).
- AntennaPod, a popular podcast app, shows an estimated budget of about €2,164 a year on Open Collective ([Open Collective](https://opencollective.com/antennapod)).
- Conversion of open-source downloaders into payers is typically "well below 1%" ([Packt](https://www.packtpub.com/en-us/learning/how-to-tutorials/economics-open-source-donations/)).

Asking for a defined purchase works better than asking for donations. When Immich introduced supporter keys, the team said it made more in the first 24 hours than it had under the whole donation model ([Discussion #11226](https://github.com/immich-app/immich/discussions/11226)).

On conversion more broadly, RevenueCat's 2026 benchmarks show:

- Freemium apps convert about **2.1% of downloads to paid**, against 10.7% for hard paywalls.
- Photo & Video has the **lowest trial-to-paid rate on Google Play, at 17.1%**.
- 33% of Photo & Video apps offer lifetime plans, the highest share of any category ([RevenueCat](https://www.revenuecat.com/state-of-subscription-apps)).

**Inference.** On Android, PhotoSync's paid "robot" (automatic backup) sets the reference price at a few euros. On iOS, prices run three to ten times higher, which matters for your planned iPhone sender. Donations will be a rounding error for a newcomer. Extrapolating from LocalSend's sponsor count, expect €0–300 a month in year one. What converts is a clearly named purchase: a store build, a Pro unlock or a supporter key. PhotoSync's standalone add-on apps show 50K+ and 10K+ installs against 1M+ for the free app. Play only shows install bands, so treat that as "a few percent buy," not a precise rate ([Play](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.fullfeatured&hl=en&gl=es)).

## Open source buys trust and free distribution; the store decides who pays

Your question pairs "open source" with GitHub and F-Droid, and "private" with stores. Those are actually two separate decisions. LocalSend is open source and ships on the Microsoft Store, winget, the Mac App Store, Flathub, Snap, Google Play, F-Droid and iOS ([byteiota](https://byteiota.com/localsend-cross-platform-airdrop-alternative-79k-stars/)).

Open-source apps that charge on stores have made modest but real money for years:

- **DAVx5** (GPL) costs **$6.49 on Google Play** and is free on F-Droid ([DAVx5](https://www.davx5.com/download)).
- **Krita**'s Windows Store listing drew about 125 downloads a week against 30,000 from krita.org, yet that income was enough for its maintainer to work full-time ([Krita](https://krita.org/en/posts/2018/krita-in-the-windows-store-an-update/)).
- **Maccy** is free on GitHub and $9.99 on the Mac App Store ([Maccy](https://maccy.app/)).
- **Shattered Pixel Dungeon** (GPLv3) passed **100,000 units sold** and became its solo developer's full-time job ([blog](https://shatteredpixel.com/blog/shattered-pixel-dungeon-in-2024.html)).

What ended these arrangements was store bureaucracy, not clones. Conversations sold on Play for 12.5 years. On 24 September 2026 its developer pulled the paid listing, citing a 14-day review queue that held back security patches ([Mastodon](https://gultsch.social/@daniel/117109809726763499)).

For an app like Pherry, open source opens doors:

- Privacy Guides' photo category lists **"Must be open source"** as a minimum requirement ([Privacy Guides](https://www.privacyguides.org/en/photo-management/)).
- F-Droid accepts only FLOSS and bans ad and tracking SDKs ([F-Droid](https://f-droid.org/docs/Inclusion_Policy/)).
- LocalSend's "open source, no cloud" pitch reached the Hacker News front page with **923 points** in April 2026 ([HN](https://news.ycombinator.com/item?id=47933208)).

It also changes your Windows signing costs. **SignPath Foundation signs qualifying open-source projects for free**, but it requires an OSI license, no proprietary components and no commercial dual-licensing ([SignPath](https://signpath.org/terms)). Certum sells an open-source cloud certificate for **€49** ([Certum](https://shop.certum.eu/open-source-code-signing-on-simplysign.html)). The alternative is an OV certificate at **$150–300 a year**. Azure Artifact Signing, the cheap managed option, is not open to individuals outside the USA and Canada ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)).

Open source has real costs:

- **Clones.** A fake, ad-filled NewPipe appeared on Google Play ([NewPipe #9459](https://github.com/TeamNewPipe/NewPipe/issues/9459)).
- **MIT allows closed rebrands.** It legally permits a closed, ad-laden rebrand as long as the copyright notice is kept.
- **A sale can betray users.** When Simple Mobile Tools was sold to an ad-monetizing publisher, ads appeared and the community forked the apps as Fossify ([Android Authority](https://www.androidauthority.com/simple-mobile-tools-acquisition-3391041/)).
- **Gates can be removed.** Any feature gate in open source can be stripped by a fork.

The working defence is a trademark, not a license. NewPipe's registered word mark is what lets it get infringing apps removed ([NewPipe README](https://github.com/TeamNewPipe/NewPipe)). An EU trademark costs **€850 for one class** ([ds.solutions](https://ds.solutions/en/eu-trademark-cost/)), and the EUIPO SME Fund can reimburse up to €637.50 of that ([agentiatas](https://agentiatas.ro/en/blog/how-much-does-it-actually-cost-to-register-your-trademark-in-2026-with-and-without-sme-fund/)).

The license options:

- **Stay on MIT.** That is the current choice in `desktop/package.json` and `PRODUCT.md`. There is no root LICENSE file yet. LocalSend moved from MIT to Apache-2.0 in August 2024 ([GitHub](https://github.com/localsend/localsend/commits/main/LICENSE)).
- **GPLv3.** Forks must publish their source, and F-Droid eligibility is kept. The catch is outside contributions: shipping GPL code on Apple's App Store becomes contested once others own part of it. VLC was pulled from the iOS store over exactly that in 2011 ([9to5Mac](https://9to5mac.com/2011/01/07/vlc-for-ios-removed-from-the-app-store/)). Staying the sole copyright holder, or requiring a CLA, fixes it. A DCO does not grant relicensing rights ([opensource.com](https://opensource.com/article/18/3/cla-vs-dco-whats-difference)).
- **Source-available** (FUTO's Source First, PolyForm, FSL). This blocks commercial forks but costs F-Droid eligibility. Calling it "open source" triggers backlash ([Tedium](https://tedium.co/2024/07/05/futo-keyboard-foss-source-first-discussion/)). Even Immich's honor-system wording ("licensed/unlicensed") drew **285 downvotes against 134 upvotes** before it was changed to "supporter" ([Discussion #11186](https://github.com/immich-app/immich/discussions/11186)).

**Inference, steelmanning closed source.** PhotoSync, Photo Transfer and Simple Transfer are all closed and have earned money for 10–15 years. Mainstream r/iphone users never ask to see source code (though no survey measures this either way). Closed code also keeps Pro features un-forkable and saves you F-Droid build work.

Against that:

- Pherry asks for permission to read the entire camera roll and opens a server on the LAN. That is exactly the kind of software people want to inspect.
- The strongest free competitor is open source.
- Pherry's free tier would be free anyway, so a fork mostly gains honor-gated Pro features. DAVx5, Tasks.org and FUTO show that is survivable.
- Going from closed to open later is easy and welcomed. Going from open to closed has repeatedly triggered forks and press warnings (Simple Mobile Tools; Organic Maps' governance crisis and the CoMaps fork ([It's FOSS](https://itsfoss.com/news/organic-maps-fork-comaps/))).

**The verdict is hybrid:** open-source code everywhere, with payment collected through store and direct-checkout convenience and a Pro unlock.

## A one-time household license near €10 beats ads and subscriptions

**Price anchors** cluster in four bands:

- **Android one-time unlocks:** €2.49–€6.99 (PhotoSync, FolderSync), and DAVx5 at $6.49.
- **Honor-system and supporter purchases:** $7–25. FUTO Keyboard is **$6.99 direct but $11.99 on Play**, Grayjay is $9.99 ([Grayjay FAQ](https://grayjay.app/faq.html)), Immich's individual key is $25.
- **Desktop and macOS utilities:** $9.99 (Maccy) up to $70 lifetime (Droid Transfer).
- **iOS photo-transfer lifetime unlocks:** €29.99–€99.99.

Donors who give freely settle around a median of **$16.66** (Thunderbird) or **€10** (Krita, 2019) ([Krita](https://krita.org/en/posts/2019/the-inside-view-how-krita-is-developed/)).

**Subscriptions fit badly** when nothing runs on a server:

- One user quoted by Android Police: "I will move on whenever I see there is a subscription. There are plenty of free alternatives" ([Android Police](https://www.androidpolice.com/problem-with-android-app-subscriptions/)).
- PhotoSync itself promised in 2019, "We are not following the subscription-only route! All upgrades are available as Lifetime-Purchases" ([X](https://x.com/photosync_app/status/1174339897349554176)).
- On Google Play, nearly a third of subscription cancellations are involuntary billing failures ([RevenueCat](https://www.revenuecat.com/state-of-subscription-apps)).
- Any subscription would also be measured against 100 GB of Google One at **€1.99/month** in Spain ([Google One](https://one.google.com/about/plans?hl=es&gl=ES)).

The fairest counter-argument is from Tasks.org's developer: one-time sales dry up and "developers abandon apps" ([Tasks.org](https://tasks.org/docs/subscribe/)). Ardour does prove that optional subscriptions to binaries can reach **$14,052/month** ([Ardour](https://community.ardour.org/subscribe)).

**Ads are the worst fit.** Banner eCPMs run about $0.50–1.50 and interstitials about $5–8 ([Choicely](https://www.choicely.com/blog/in-app-ad-revenue-how-to-forecast-and-maximize-your-apps-return)). My estimate, assuming 10,000 monthly users who each open the app four times a month and see one interstitial at $5 eCPM, is roughly $200 a month. That money would come at the cost of an ad SDK inside a "no-cloud" app, plus losing the F-Droid main repo.

**Where to draw the free/paid line** is suggested by the reviews:

- Negative reviews cluster around count caps (Photo Transfer's 5 items per batch, Simple Transfer's oldest 50) and quality caps (PhotoSync's free iOS tier).
- PhotoSync's paid core is automation, with a 7-day trial ([Autotransfer](https://play.google.com/store/apps/details?id=com.touchbyte.photosync.autotransfer&hl=en&gl=es)).
- RevenueCat finds trials of 17+ days convert at **42.5% against 25.5%** for short ones, and half of paid conversions happen on day 0 ([RevenueCat](https://www.revenuecat.com/state-of-subscription-apps)).

**Fees now matter less than reach:**

- **Google Play:** 10% service fee plus a 5% billing fee on the first $1M ([Android Developers Blog](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html)). Google handles EU VAT on Play purchases ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/138000?hl=en)).
- **Microsoft Store:** **0% if you use your own payment system** for a non-game app, or 15% with Microsoft's ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/publish/get-started)).
- **Apple:** EU in-app purchases cost 15% for Small Business Program members ([Apple Newsroom](https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/)).
- **Merchant-of-record checkouts** (Paddle, Lemon Squeezy): about 5% + 50¢ ([Dodo Payments](https://dodopayments.com/blogs/paddle-vs-lemon-squeezy)).

**Inference: revenue scenarios.** Assumptions:

- €9.99 price, which nets about €7 after VAT and a store or merchant-of-record fee.
- Conversion of 2% (RevenueCat's freemium median) or 5% (a PhotoSync-like outcome).
- Year-one install counts are guesses. This research found no data on new indie launches.

| Year-one installs | At 2% conversion | At 5% conversion |
|---|---|---|
| 10,000 | 200 sales ≈ €1,400 | 500 sales ≈ €3,500 |
| 50,000 | 1,000 sales ≈ €7,000 | 2,500 sales ≈ €17,500 |
| 200,000 | 4,000 sales ≈ €28,000 | 10,000 sales ≈ €70,000 |

Spain's fixed costs set the hurdle. Autónomo social security is **€80/month for the first 12 months** (the tarifa plana, extendable for 12 more if net income stays below the minimum wage). After that it is **€200–590/month** depending on income ([Infoautónomos](https://www.infoautonomos.com/seguridad-social/cuota-de-autonomos-cuanto-se-paga/)). The Supreme Court ruled in February 2026 that earning below the minimum wage does not by itself exempt you from registering ([Iberley](https://www.iberley.es/noticias/el-ts-aclara-ingresos-smi-alta-reta-autonomos-pensionistas-35716); [idealista](https://www.idealista.com/news/fiscalidad/2025/12/16/876509-autonomos-el-supremo-aclara-como-influyen-los-ingresos-inferiores-al-smi-en-la-obligacion-de)).

At about €7 a sale, the €200/month minimum alone takes **roughly 340 sales a year** to cover. The tarifa plana year takes about 140. The 10,000-install row barely clears that, while the 50,000-install row makes a real side income.

## Platform policy, a five-platform roadmap and a same-concept rival are the real risks

### Android policy

Platform policy is what kills apps in this category. Pushbullet's Portal shut down in 2021 after Android's scoped-storage changes ([Pushbullet](https://blog.pushbullet.com/2021/10/04/closing-the-portal-app/)). Play's storage-permission review ended the official Syncthing app. Today's Play rules that touch Pherry directly:

- **Photo permissions:** apps may request READ_MEDIA_IMAGES/VIDEO only when the system photo picker cannot deliver core functionality. Apps that don't comply have been removed since May 2025 ([Play policy](https://support.google.com/googleplay/android-developer/answer/14115180)).
- **All-files access** (MANAGE_EXTERNAL_STORAGE) is explicitly not allowed for media ([Play policy](https://support.google.com/googleplay/android-developer/answer/10467955)).
- **Foreground services** need a declared type and a demo video ([Play policy](https://support.google.com/googleplay/android-developer/answer/13392821)).
- **Android 15 caps dataSync foreground services at 6 hours per 24** ([Android Developers](https://developer.android.com/develop/background-work/services/fgs/timeout)).
- **Target API:** new apps and updates must target API 36 since 31 August 2026 ([Play](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en)).
- **Developer verification for sideloaded apps** expands globally in "2027 and beyond" ([Android Developers](https://developer.android.com/developer-verification)). F-Droid calls that plan an existential threat ([F-Droid](https://f-droid.org/2026/02/24/open-letter-opposing-developer-verification.html)).

**Inference.** Pherry already uses user-initiated transfer jobs on API 34+ and WorkManager for background work (`PRODUCT.md`), which matches Google's guidance. The open question is whether Play's reviewers accept "backup" as a core use case for broad photo access. The official policy page names only gallery and photo-management apps as examples. Find out during closed testing, not on launch day.

### iOS is weakest exactly where automation matters

- iOS 26.1 added a PhotoKit background upload extension ([9to5Mac](https://9to5mac.com/2025/10/24/ios-26-1-third-party-photos-backup-background/)). It requires a **hardcoded upload URL base** in Info.plist, which does not fit a computer with a user-chosen LAN address ([Immich #23245](https://github.com/immich-app/immich/discussions/23245)).
- BGContinuedProcessingTask covers only tasks the user starts ([WWDC25](https://developer.apple.com/videos/play/wwdc2025/227/)).
- Unlocking features requires in-app purchase, and license keys are banned (guideline 3.1.1). Alternative EU distribution requires a Dun & Bradstreet financial-stability score or similar, which an individual is unlikely to have ([App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/); [Apple Newsroom](https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/)).

**Inference.** The iOS sender will start as "open the app and tap Back up," not set-and-forget. It is still worth building, because the iPhone-to-Windows threads are the angriest in the whole dataset and iOS transfer apps already charge €30–100 for lifetime unlocks.

### macOS

The macOS receiver needs the **€99/year** Apple Developer Program for Developer ID signing and notarization ([Apple Developer Forums](https://developer.apple.com/forums/thread/746992); [Apple](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution)). macOS Sequoia removed the Control-click override for unnotarized apps ([Michael Tsai](https://mjtsai.com/blog/2024/07/05/sequoia-removes-gatekeeper-contextual-menu-override/)).

### Competition, administration and scope

**Competition** comes from three directions. PicHaven is building the same product right now. LocalSend has an open request for incremental re-sends ([#2127](https://github.com/localsend/localsend/issues/2127)), though its creator's stated capacity is one day per week ([GitHub Sponsors](https://github.com/sponsors/Tienisto)). PhotoSync has 15 years of trust and cross-platform reach.

**Administration** has teeth:

- Google Play shows a monetizing developer's **full address publicly** ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/13634081?hl=en)).
- EU Digital Services Act trader rules publish address, phone and email on both stores. About 135,000 apps went inactive in Apple's EU storefronts in February 2025 for missing trader details ([TechCrunch](https://techcrunch.com/?p=2967719)).
- Since 11 September 2026, the EU Cyber Resilience Act requires commercial software makers to report actively exploited vulnerabilities within 24 hours, 72 hours and 14 days ([European Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)).

**Scope** is the risk you control. Five platforms means five review processes (Play's 12-tester, 14-day closed test, App Review, Flathub, F-Droid), five packaging pipelines, and support requests from paying users on all of them.

### Still unknown

This research could not establish:

- PicHaven's pricing;
- PhotoSync's actual revenue;
- whether Play accepts backup as a photo-permission core use;
- whether iOS's upload extension accepts LAN hosts;
- whether Certum's open-source certificate allows commercially sold builds;
- whether Play lets an app honor a license bought outside Play.

**Inference: does demand justify the effort?** If money were the only goal, the evidence would not justify five platforms. With money, users and giving back weighted together, it does, on three conditions:

1. You ship soon, because PicHaven is in beta.
2. You sequence the platforms, with Android, Windows and Linux first.
3. You treat iOS as a validated second bet rather than a launch promise.

## Conclusion

Pherry's moat is not transfer speed or protocol cleverness. It is **proof**. Every angry thread in this research ends with someone discovering, too late, that "done" was a lie. That is why the free tier should give proof away and charge for automation and household scale. Proof earns the trust and the word of mouth. Automation is the convenience people already pay PhotoSync for.

A second, less obvious point: the desktop receiver is the natural place to sell. It is the hub of a household. It sits outside Google's and Apple's payment rules. And on the Microsoft Store it costs 0% in platform fees when you use your own checkout. A third point is particular to Spain: once income is habitual, taking donations triggers nearly the same tax registration as selling licenses. If you are going to register anyway, sell something people value instead of relying on tips.

## Prioritized recommendation

Everything in this section is inference. The "Basis" column points to the evidence above.

### 1. License and brand (do before the first public release)

| Priority | Recommendation | Basis |
|---|---|---|
| P0 | **Relicense Android and desktop to GPLv3** before any public release. Add a root `LICENSE` file; today only `package.json` and `PRODUCT.md` say MIT. If MIT snapshots were ever published on GitHub, those stay MIT, but every future version is GPL. | Keeps F-Droid eligibility and trust with privacy communities. Stops a closed, ad-laden rebrand of your engine, which MIT allows. |
| P0 | **Stay sole copyright holder, or require a short CLA** before accepting outside pull requests. | Keeps App Store distribution and future relicensing possible (the VLC precedent; a DCO does not grant relicensing rights). |
| P0 | **Search for and file an EU trademark for "Pherry"** in one class (downloadable software). Publish a `TRADEMARK.md` saying forks must rebrand. Apply to the SME Fund. | €850 per class, up to €637.50 reimbursed. The trademark, not the license, is what removes clones (NewPipe). |
| P1 | Use **"Pro" for real features and "Supporter" for voluntary extras**. Never use "licensed/unlicensed" wording. | Immich's wording backlash; FUTO's "open source" labeling backlash. |

### 2. Channels, in launch order

| Phase | Channels | Why and how |
|---|---|---|
| Launch, by about month 3 | **GitHub Releases** (APK plus desktop builds) and **Google Play** (free app with a Play Billing Pro unlock) | Play is where the reach is. Start the 12-tester, 14-day closed test now, and submit the photo-permission and foreground-service declarations during that test. Keep donation links out of the Play build. |
| Launch | **Microsoft Store, MSIX via electron-builder** | Free registration for individuals, Microsoft signs the package, no SmartScreen warnings, 0% fee with your own checkout ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/publish/whats-new-individual-developer)). |
| Launch | **Website with merchant-of-record checkout** (Lemon Squeezy or Paddle) for desktop Pro keys, plus an LSSI legal notice | One business-to-business invoice to the merchant of record instead of registering for EU VAT One-Stop-Shop ([Zerogest](https://zerogest.es/blog/facturacion/iva-oss-ventanilla-unica-vender-ue)). |
| Months 1–4 | **IzzyOnDroid** (fast, ships your own signed APK) and then the **F-Droid** main repo (an `fdroid` flavor, `FUNDING.yml`, reproducible builds) | Trust signal and a donation-friendly channel ([IzzyOnDroid](https://izzyondroid.org/docs/general/AppInclusionPolicy/)). Before the 2027 global rollout, register F-Droid's signing key fingerprint for Android developer verification ([guide](https://developer.android.com/developer-verification/guides/open-source-app-registration)). |
| Months 3–6 | **Flathub, AppImage and winget**. A signed direct `.exe` using Certum's €49 open-source certificate (check eligibility first) or SignPath | Flathub requires justifying network access and has no payments system as of the latest source ([Flathub](https://docs.flathub.org/docs/for-app-authors/requirements); [Siosm](https://tim.siosm.fr/blog/2025/11/24/building-better-app-store-flathub/)). |
| Months 6–9 | **macOS receiver**: Developer ID signed, notarized DMG, Homebrew cask. Skip the Mac App Store at first | €99/year. The Mac App Store's sandbox, login-item consent and Store-only updates clash with a background receiver. |
| Months 9–12, only if the gate below is met | **iOS sender on the App Store** (Small Business Program), backups started manually from the app, Local Network permission | This is the highest-pain, highest-paying audience, but automation is weak and alternative EU distribution is closed to individuals. |

**Go/no-go gate for iOS (judgment).** By month 6, aim for at least about 20,000 Android/desktop installs and Pro conversion around 2% or better. If you are well short, keep Pherry as a polished hobby on its existing platforms and do not take on iOS support.

### 3. Pricing and the free/Pro line

| Capability | Free, forever | Pherry Pro |
|---|---|---|
| Full-library backup, unlimited items, originals with no quality loss, original filenames, normal folders | Yes | Yes |
| Resumable chunked transfers, SHA-256 receipts, incremental re-runs, "what is safely saved" view | Yes | Yes |
| Staleness alerts ("last backup 9 days ago"), hibernation warnings, optional integrity re-check | Yes | Yes |
| QR pairing, share-sheet "send a few now", Shared album | Yes | Yes |
| Phones per computer | 1 | Unlimited, each in its own folder |
| Automatic backup (when charging on home Wi-Fi, or on a schedule) | **30-day trial**, then a reminder to tap "Back up now" | Yes |
| Mirror-deletion rules, routing (photos and videos to different folders), folder templates, extra destinations later (NAS/SMB, a second drive) | No | Yes |
| macOS receiver and iOS sender once shipped | Core features free | Covered by the same license |
| No ads, no account, no telemetry | Yes | Yes |

| Offer | Price | Where | Basis |
|---|---|---|---|
| **Pherry Pro**, lifetime, per household (covers every phone paired to that household's computers) | **€9.99 launch price**, rising to **€12.99 when macOS and iOS ship**. Early buyers keep the new platforms. | Desktop: Microsoft Store with your own checkout, or direct through a merchant of record. Android: Play Billing at the same price. iOS later: in-app purchase. | Above PhotoSync Android (€2.49–€5.99), level with Maccy and FUTO, well below iOS lifetime anchors (€30–100). |
| **Supporter** | Pay what you want from €19.99, with a name in the credits | Direct only | Thunderbird median gift $16.66; Immich's $25 key. |
| Donations | GitHub Sponsors, Liberapay, Ko-fi | F-Droid build, GitHub, website. Not the Play build. | Play rejected donation links in the past ([The Register](https://www.theregister.com/2022/03/02/google_blocks_android_foss_donations/)). |
| Subscription, ads | **None** | — | No server costs, subscription fatigue, conflict with F-Droid and the privacy pitch. |

Show the upgrade prompt once, at the moment of greatest relief: right after a first full backup finishes with "20,412 of 20,412 saved and verified." Make the Pro license a property of the household's receiver, so buying it on any device unlocks it for every phone paired to that computer. Before relying on that in the Play and iOS builds, check whether each store lets an app honor a license bought elsewhere (Play's payments policy, App Store guideline 3.1). Until then, offer a native in-app purchase on those stores too. Plan a paid major-version upgrade every two to three years rather than a subscription. That answers Tasks.org's "sales dry up" problem without the backlash.

### 4. Launch and admin checklist for a Spain-based developer

| When | Task | Cost | Source |
|---|---|---|---|
| Now | Book a **gestoría** to decide when to register: modelo 036 with the right IAE epígrafe, RETA/autónomo timing (tarifa plana), and whether occasional donations count as habitual income | Gestoría fee | [e-autonomos](https://e-autonomos.es/los-costes-de-vender-tu-app); [Iberley](https://www.iberley.es/noticias/el-ts-aclara-ingresos-smi-alta-reta-autonomos-pensionistas-35716) |
| Before the first store payout | Join the **ROI** (intra-EU operators register), because Google Ireland pays you as an intra-EU business. File quarterly **modelo 349**, **303** and **130** (20% income-tax prepayment), plus the annual IRPF return | — | [AsesoraEmprende](https://asesoraemprende.com/que-hacer-si-recibes-un-pago-de-google/); [e-autonomos](https://e-autonomos.es/los-costes-de-vender-tu-app) |
| On registration | **RETA**: €80/month for 12 months, then €200–590/month by income bracket | €960 in year one | [Infoautónomos](https://www.infoautonomos.com/seguridad-social/cuota-de-autonomos-cuanto-se-paga/) |
| Before monetizing on Play | Get a **business or virtual address** for Play's merchant profile and the Digital Services Act trader declarations. Secondary sources say it must match your verification documents; confirm that. | Varies | [Play Console Help](https://support.google.com/googleplay/android-developer/answer/13634081?hl=en); [Apple DSA](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/) |
| Before launch | **Privacy policy** (Play and Apple require one even if you collect no data). Play **Data safety** form: "no data collected." **LSSI legal notice** on the website with name, NIF, address and email (fines up to €30,000) | €0 | [Data safety](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en); [Legiscope](https://www.legiscope.com/blog/modelo-aviso-legal-web.html) |
| Before launch | **Google Play**: $25, ID check, 12 testers for 14 days, photo-permission declaration, foreground-service declaration with video, target API 36 | $25 | [Play testing](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en) |
| Before launch | **Microsoft Store** individual account and **merchant-of-record** account | Free; 5% + 50¢ per sale | [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/publish/whats-new-individual-developer); [Dodo Payments](https://dodopayments.com/blogs/paddle-vs-lemon-squeezy) |
| Before launch | **Cyber Resilience Act readiness**: `SECURITY.md`, a security contact, and a written 24h/72h/14-day reporting procedure. Add TLS to the LAN protocol | €0 | [European Commission](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting) |
| Before launch marketing | **EU trademark** filing plus SME Fund claim | €850, up to €637.50 back | [ds.solutions](https://ds.solutions/en/eu-trademark-cost/) |
| Before the 2027 global rollout | Register package names and the **F-Droid signing key** for Android developer verification | Covered by the Play account | [Android Developers](https://developer.android.com/developer-verification/guides/open-source-app-registration) |
| When macOS work starts | **Apple Developer Program**, Developer ID certificate, notarization | €99/year | [Apple](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) |
| By 1 July 2027, if autónomo | Invoicing software compliant with **VeriFactu** (Spain's certified invoicing system) | Software fee | [Infoautónomos](https://www.infoautonomos.com/blog/verifactu-cuando-es-obligatorio-a-quien-afecta/) |

### 5. Product and launch moves the evidence supports

Before the public launch, finish the trust features: staleness alerts on both devices, an "N of N saved and verified" summary, explicit handling of HEIC originals, Live Photo pairs, Samsung and Pixel Motion Photos, EXIF dates, and messaging-app folders outside DCIM. Also add TLS, since LocalSend sets the privacy-community baseline at HTTPS on the LAN.

Launch with a Show HN and posts in r/selfhosted, r/degoogle and r/androidapps, and submit to Privacy Guides once F-Droid builds exist. Then spend steady effort answering the recurring "how do I move 30,000 photos to my PC" threads in r/AndroidQuestions, r/techsupport and r/iphone, where the paying, non-technical users are. Localize into Spanish from day one; it costs little.

Lead with four messages:

- "Proof every file arrived."
- "LocalSend, but it remembers what's already backed up."
- "Normal folders, original filenames, no account."
- "Phone Link's Photos are gone; this is the replacement."

Each one maps to a complaint documented above.
