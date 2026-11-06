# Monetization and Licensing Models for Indie Utility Apps (Open vs Closed Source), as of October 2026

Context: Pherry is a local-network, no-account, no-cloud phone-to-computer photo/video backup app (Android + Electron desktop for Windows/Linux; macOS/iOS planned). It is currently MIT-licensed, has no server costs, and the developer (Spain) wants some income, as many users as possible, and to give back. Research done 2026-10-03. Older data is labelled with its date. Figures from GitHub Sponsors, Open Collective and Liberapay pages were read on 2026-10-03 unless stated otherwise.

---

## 1. Donation-only reality: what do open-source apps earn from donations, and what share of users donate?

### Takeaway
Donations for single-purpose consumer FOSS apps usually come to tens or hundreds of euros a month, and at best a few thousand. Only huge projects that ask for money inside the app, every year, earn more. Thunderbird is one: about $10.3M in 2024 from about 335k donors, roughly 1–2% of its ~20M users. For a typical app, expect well under 1% of users to donate. Donations alone will almost certainly not fund a serious side project the size of Pherry.

### Cited Findings
**Large projects that ask inside the app (the best case):**
- Thunderbird raised $10.3M in 2024 (+19% year on year) from more than 335,000 donors across 539,000+ transactions. The average gift was $18.88 and the median $16.66. 53% of gifts were $20 or less, 94% were $35 or less, and 25% were recurring (average monthly gift $6.25). The top 10 countries (Germany, US, France, UK, Switzerland, NL, Japan, Italy, Austria, Canada) gave 83% of the money. The project funds 43 full-time staff. — [State of the Bird 2024/25 (Oct 8, 2025)](https://blog.thunderbird.net/2025/10/state-of-the-bird-2024-25/)
- Thunderbird donations were $6.44M in 2022 after it added an in-app donation appeal at the end of 2022 (Thunderbird 102). It describes itself as having "over 20 million users". — [gHacks (May 2023)](https://www.ghacks.net/2023/05/10/thunderbird-donations-have-jumped-by-over-100-in-2022/); [Thunderbird 2022 financial report](https://blog.thunderbird.net/2023/05/thunderbird-is-thriving-our-2022-financial-report/)
- Thunderbird for Android is building a similar in-app "Donation Appeal", with display logic and counters for existing users, in 2026. — [thunderbird-android issue #11496](https://github.com/thunderbird/thunderbird-android/issues/11496); [PR #11630](https://github.com/thunderbird/thunderbird-android/pull/11630)
- Krita (2019): the donation page shown after download brought in about €2,000–2,700/month, with a median donation of €10. A yearly fundraiser raised €20k–40k. Store sales (Windows Store, Steam) plus special projects came to about €6,000–10,000/month and paid for the full-time developers. — [Krita "The Inside View" (2019)](https://krita.org/en/posts/2019/the-inside-view-how-krita-is-developed/)

**Popular consumer FOSS apps (more typical):**
- LocalSend (MIT, the closest analogue to Pherry). The creator's GitHub Sponsors page shows 50 current sponsors and 323 past ones, against a goal of 100 monthly sponsors. The goal is to fund "one day per week" of open-source work. Tiers run from $5 to $1,000/month. No income figure is disclosed. Donations are also taken via Ko-fi. — [GitHub Sponsors @Tienisto](https://github.com/sponsors/Tienisto); [LocalSend donate page](https://localsend.org/donate)
- Despite those small numbers, LocalSend has 79.6k GitHub stars (April 2026) — [byteiota (Apr 28, 2026)](https://byteiota.com/localsend-cross-platform-airdrop-alternative-79k-stars/). A later search snippet reports 93.2k stars — [HelloGitHub](https://hellogithub.com/en/repository/localsend/localsend).
- NewPipe: the TeamNewPipe Liberapay team receives €423.38/week from 858 patrons, about €1,830/month. All of it goes to NewPipe e.V. The NewPipe_e.V. Liberapay account shows about €449/week, but these are the same funds, because the team aggregates to the e.V. Do not add the two together. — [Liberapay TeamNewPipe](https://liberapay.com/TeamNewPipe/); [Liberapay NewPipe_e.V.](https://liberapay.com/NewPipe_e.V./donate)
- Syncthing: 139 current GitHub Sponsors and 236 past ones. Donations go to the Syncthing Foundation (a Swedish stiftelse) and mainly pay for infrastructure (discovery servers, build servers, website) plus occasional feature grants. No amounts are published. — [GitHub Sponsors @syncthing](https://github.com/sponsors/syncthing); [syncthing.net/donations](https://syncthing.net/donations/)
- AntennaPod (a popular podcast app; install count not checked): €11,659.83 raised in total on Open Collective. Estimated annual budget €2,164, 464 contributors. There are no paid developers; spending goes to upstream donations, operations and merchandise. — [Open Collective AntennaPod](https://opencollective.com/antennapod)
- Fossify (the community fork of Simple Mobile Tools): $5,520.91 raised in total on Open Collective. Estimated annual budget $3,915, and $60 of a $1,000/month goal (6%). — [Open Collective Fossify](https://opencollective.com/fossify)
- Organic Maps: Open Collective shows $12,770 raised in total and an estimated annual budget of about $2,961, mostly through GitHub Sponsors. The project collects most of its donations through other channels, so this understates its income. — [Open Collective Organic Maps](https://opencollective.com/organicmaps)
- Cautionary tale about trust in donations: in April–May 2025, Organic Maps contributors published an open letter about governance, donation transparency and a proprietary component injected into store builds. It alleged that some shareholders used donations as personal money; these are allegations, not proven findings. The dispute led to the CoMaps fork, with a first release on 1 June 2025. — [It's FOSS](https://itsfoss.com/news/organic-maps-fork-comaps/); [CoMaps Wikipedia](https://en.wikipedia.org/wiki/CoMaps)

**Developer write-ups and outliers:**
- Caleb Porzio reported reaching $100k/year on GitHub Sponsors (2020). This is a developer-tools case built on paid screencasts, not a consumer app. — [calebporzio.com](https://calebporzio.com/i-just-hit-dollar-100000yr-on-github-sponsors-heres-how-i-did-it); [HN thread](https://news.ycombinator.com/item?id=23613719)
- Ardour (GPL DAW) earns about $14,052/month from 5,724 subscribers. This comes from paid binaries rather than pure donations; see Q2. In 2005 the developer had earned only $6,000 over five years from donations alone. — [Ardour subscribe page](https://community.ardour.org/subscribe); [Wikipedia](https://en.wikipedia.org/wiki/Ardour_(software))
- Commercial open-source conversion of downloaders to buyers is typically "well below 1%". LibreOffice received less than €0.01 per active user in donations in Q4 2015. — [Packt "Economics of Open Source Donations"](https://www.packtpub.com/en-us/learning/how-to-tutorials/economics-open-source-donations/)

**Platform fees for donations:**
- GitHub Sponsors takes 0% from personal accounts and up to 6% from organization sponsors. Open Source Collective takes 10%. Ko-fi takes 0% platform fee on donations, plus payment processing. Liberapay takes 0%, plus processor fees of about 2–3%. — [Open Source Collective docs](https://docs.oscollective.org/campaigns-and-partnerships/github-sponsors); [donatr.ee comparison 2026](https://donatr.ee/blog/github-sponsors-alternatives/)

### Inferences
- Thunderbird: about 335k donors out of about 20M users is roughly 1.7%, and that is with an aggressive, recurring in-app appeal and a 20-year brand. For apps without in-app asks (AntennaPod, Fossify, Organic Maps on Open Collective), the donor-to-user ratio looks like 0.01–0.1%. That is consistent with the "well below 1%" figure.
- LocalSend is the best structural analogue: MIT, local-network, free, very popular. It still has only about 50 monthly sponsors after years of growth. A newcomer like Pherry should plan on donations of €0–300/month in the first year.
- The two things that move donation revenue are (a) asking inside the app at the right moment, and (b) being transparent about where the money goes. Thunderbird's jump came from the in-app appeal; Organic Maps' crisis came from opacity.

### Gaps
- No public donation totals for LocalSend, Aegis, Obtainium, K-9 Mail before Thunderbird, or Syncthing in money terms. Their sponsor pages show counts, not amounts.
- No reliable "I made $X from donations" write-up for a consumer Android utility in 2025–2026. The specific small-number anecdotes in aggregator articles could not be traced to primary sources, so they are left out.
- No current Thunderbird MAU figure in the 2024/25 report, so the ~1.7% donor rate uses the "20M users" figure from 2023.

---

## 2. "Open source but paid on stores": the code is free, the store build costs money

### Takeaway
This model has worked for years for a small group of GPL/MIT apps: DAVx5, Conversations, Krita, Maccy, Shattered Pixel Dungeon and Ardour. Revenue is usually modest: from a few thousand euros a year up to one or a few full-time salaries. Clones did not visibly destroy any of these case studies. The bigger problems were store bureaucracy and keeping momentum. Paid binaries are also how some FOSS projects earn many times more than donations (Ardour about $14k/month).

### Cited Findings
- **DAVx5** (GPLv3, CalDAV/CardDAV sync): $6.49 one-time on Google Play, free on F-Droid. It also sells optional in-app "badges" for extra support and takes donations (Liberapay, Bitcoin). The stated rationale: the work is big, so "it was decided to put it in commercial stores for a small fee". — [davx5.com download](https://www.davx5.com/download); [GitHub davx5-ose](https://github.com/bitfireAT/davx5-ose)
- **Conversations** (XMPP, GPL): paid on Google Play for 12.5 years (launched March 24, 2014; an older RedFlagDeals post lists it at $7.49), with free source and free F-Droid builds. It had over 100,000 installs, and the developer paid Google "more than 1,000 EUR every year" in commission. On **September 24, 2026** the developer stopped paid Play distribution and moved to F-Droid. He cited arbitrary removals and a 14-day review queue that held security patches. — [SaaS City (2026)](https://saascity.io/blog/google-play-fees-2026-why-indie-devs-are-leaving); [Gultsch Mastodon](https://gultsch.social/@daniel/117109809726763499); [RedFlagDeals](https://forums.redflagdeals.com/google-play-android-conversations-jabber-xmpp-7-49-free-limited-time-offer-2736470/)
- **Krita** (GPL): sold on the Windows Store and Steam while free on krita.org. In 2018 the Windows Store produced about 125 downloads/week against 30,000/week from krita.org, but that income was enough for the maintainer to work full-time. Microsoft made Krita remove the line in its Store listing saying it was free on krita.org (Store policy 10.8.5). By 2019, Steam income paid two more full-time developers. — [Krita Windows Store update (Jul 30, 2018)](https://krita.org/en/posts/2018/krita-in-the-windows-store-an-update/); [Krita Inside View (2019)](https://krita.org/en/posts/2019/the-inside-view-how-krita-is-developed/). In 2016 Steam brought in about €500/month — [Krita funding 2016](https://krita.org/en/posts/2016/funding-kritas-development/)
- **Ardour** (GPL DAW): since 2007, ready-built binaries from the website require payment, either a subscription ($1, $4 or $10/month; $50 for institutions) or a one-time purchase. The source stays GPL. Today 5,724 subscribers pay $14,052/month. — [Ardour subscribe](https://community.ardour.org/subscribe); [Wikipedia](https://en.wikipedia.org/wiki/Ardour_(software)); [LWN "The future of Ardour" (2014)](https://lwn.net/Articles/604718/)
- **Aseprite** (pixel-art editor): originally GPLv2, later moved to a proprietary EULA. The source stays visible and you may compile it for personal use, but you may not redistribute it. Third-party estimates: about 514k Steam units and about $7.3M Steam revenue. Another estimate gives about $14.9M gross since launch. These are estimates, not company-reported figures. — [Aseprite FAQ](https://www.aseprite.org/faq/); [Sensor Tower VGI](https://app.sensortower.com/vgi/game/aseprite); [Steam revenue calculator](https://steam-revenue-calculator.com/app/431730/aseprite)
- **Maccy** (macOS clipboard manager, MIT): the full app is free on GitHub/Homebrew and sold for $9.99 on the Mac App Store and through Setapp "to support the development", with nothing gated. — [maccy.app](https://maccy.app/); [App Store listing](https://apps.apple.com/us/app/maccy/id1527619437?mt=12)
- **Rectangle** (macOS window manager, MIT): the free open-source app sits alongside a separate paid Rectangle Pro at $9.99 one-time (mid-2026), with a 10-day trial and up to 3 devices. — [shiftplus.app guide (2026)](https://shiftplus.app/blog/rectangle-app-mac/)
- **Shattered Pixel Dungeon** (GPLv3 game, solo developer): free on Google Play with optional supporter purchases, and paid on the App Store and Steam, plus Patreon. "In late 2023 … passed 100,000 units sold across all platforms", which turned it from a hobby into a full-time job. — [Shattered Pixel Dungeon in 2024](https://shatteredpixel.com/blog/shattered-pixel-dungeon-in-2024.html)
- **Mindustry** (GPLv3): free on Google Play and F-Droid, $9.99 on Steam, $1.99 on the App Store. — [Wikipedia](https://en.wikipedia.org/wiki/Mindustry)
- **Tasks.org** (GPL): on Google Play, a subscription unlocks sync and some features ($2.99/month or $29.99/year, with a 7-day trial; a "name your price" option goes down to $0.99/year). On F-Droid, all features are free. The developer argues one-time purchases fail because "when sales dry up developers abandon apps". — [tasks.org subscribe docs](https://tasks.org/docs/subscribe/); [F-Droid listing](https://f-droid.org/en/packages/org.tasks/)
- **Simple Mobile Tools** (GPL, 24 apps, 70M+ downloads, 4.6 average rating): monetized first with a $1.09 "Simple Thank You" unlock app and later with separately listed paid "Pro" apps, all free on F-Droid. In **December 2023** the developer sold the suite to ZipoApps, citing a declining Android ecosystem. Play listings then showed "Contains ads", and the apps left F-Droid. Contributors forked everything as Fossify. — [Simple Thank You GitHub](https://github.com/SimpleMobileTools/Simple-Thank-You); [adamsdesk](https://www.adamsdesk.com/posts/simple-mobile-tools-android-applications/); [AlternativeTo (Dec 4, 2023)](https://alternativeto.net/news/2023/12/simple-mobile-tools-bought-by-zipoapps-sparks-controversy-over-future-of-open-source-apps)
- **Immich** (AGPL, self-hosted photos): in July 2024 it introduced an honor-system "license" with no locked features ($24.99 individual, $99.99 server, both lifetime). The announcement got 134 upvotes and 285 downvotes over the wording ("license", "unlicensed" status), so the team reworded it as "supporter". In June 2026 the team said it has "seen a lot of success" but published no numbers. FUTO funds the core team full-time. — [Discussion #11186](https://github.com/immich-app/immich/discussions/11186); [Discussion #11226](https://github.com/immich-app/immich/discussions/11226); [Immich "FUTO — 2 years later" (Jun 1, 2026)](https://immich.app/blog/futo-two-years-later); [Immich joins FUTO](https://immich.app/blog/immich-joins-futo)
- **FUTO apps** (source-available "Source First" license): Grayjay $9.99 and FUTO Keyboard $6.99 via FUTO Pay or $11.99 via Google Play. Both run on an honor system where the app works fully without paying. — [Grayjay FAQ](https://grayjay.app/faq.html); [FUTO Keyboard docs](https://docs.keyboard.futo.tech/); [Payment for FUTO Keyboard on Play](https://play.google.com/store/apps/details?id=org.futo.keyboardpayment&hl=en_US)
- **Store friction is a real risk for this model.** The official Syncthing Android app was discontinued (last release December 2024), partly because Google Play kept rejecting it over the "all files access" permission, and partly because of a lack of maintainers. — [Syncthing forum announcement](https://forum.syncthing.net/t/discontinuing-syncthing-android/23002); [It's FOSS](https://itsfoss.com/news/syncthing-android-app-no-more/)

### Inferences
- Conversations' revenue can be estimated from its commission: €1,000+/year in fees at the 15%–30% rates in force before mid-2026 means roughly €3,300–6,700/year gross. That is a useful realistic benchmark for a niche GPL app that is paid on Play.
- Krita's numbers suggest the paying store audience is self-selected (convenience and auto-updates) and does not eat into free downloads. The free channel stayed about 240x larger, yet store revenue still paid a salary.
- None of the case studies reports clones as the main threat. The problems that actually ended or changed these models were store policy and bureaucracy (Conversations, Syncthing-android), owner burnout or sale (Simple Mobile Tools), and governance (Organic Maps).
- For Pherry, a "free on GitHub/F-Droid, paid or unlockable on Play, Microsoft Store and Mac App Store" setup copies a proven pattern. The Electron desktop on the Microsoft Store is notable because Microsoft takes 0% if you use your own payment system (see Q6).

### Gaps
- No disclosed revenue for DAVx5, Maccy, Rectangle Pro, Tasks.org, Immich licenses, FUTO apps or Simple Mobile Tools' paid apps.
- No primary-source data on how many paying users clones took from any of these apps.
- Organic Maps is not a "paid on stores" case. It is free everywhere and relies on donations and partnerships.

---

## 3. Open-core / paid feature tiers: which features people pay for in photo backup and sync

### Takeaway
In this category, the features that sell are: automatic or background backup, removal of quality or size caps, extra targets (NAS/SMB, S3/Backblaze, cloud), encryption, and pro or camera workflows. Manual one-off transfer is almost always free. Competitors price mostly as one-time unlocks of $5–7 on mobile, with a premium lifetime tier of about $20–25. Desktop sync suites are $40–60 lifetime.

### Cited Findings
- **PhotoSync** (closed source, the closest commercial competitor). It is free, but transfers are lower quality until you buy Pro ($5 one-time). Premium costs $23 lifetime, or $1/month or $6.49/year. Premium-only features: **Autotransfer (automatic background backup, including location-triggered)**, PhotoSync Camera, client-side encryption, Amazon S3/Backblaze/Wasabi targets, Wi-Fi/USB camera support, SD-card downloads and advanced Siri Shortcuts. — [Macworld PhotoSync 4 review](https://www.macworld.com/article/233500/photosync-4-review.html) (older, c. 2020–21); [photosync-app.com premium page](https://www.photosync-app.com/pages/premium) (current feature list, no prices shown)
- **Möbius Sync** (paid iOS Syncthing client): free up to 20MB of synced data, then $4.99 one-time to unlock. Also sold upfront as "Möbius Sync Pro" at $4.99 for corporate devices that block in-app purchases. — [Möbius Sync FAQ](https://mobiussync.com/faq/); [App Store](https://apps.apple.com/us/app/m%C3%B6bius-sync-pro/id1671184333)
- **FolderSync** (Android sync to cloud/SMB/SFTP): free with ads; Pro is $6.99 one-time and removes ads and unlocks all features. — [AppBrain FolderSync Pro](https://www.appbrain.com/app/foldersync-pro/dk.tacit.android.foldersync.full); [listicler 2026](https://listicler.com/tools/foldersync)
- **Resilio Sync Home Pro**: lifetime one-time license, normally $59.99 (seen discounted to $20). An older price was $39.99. It sells features beyond the free tier. — [OzBargain](https://www.ozbargain.com.au/node/324500); [Resilio help: Free vs Pro](https://help.resilio.com/hc/en-us/articles/115000508484-Sync-Home-Sync-Business-Free-vs-Pro?mobile_site=true); [Resilio blog](https://www.resilio.com/blog/sync-2-2-now-available)
- **Tasks.org**: sync and some features sit behind the Play subscription (a FOSS open-core example). — [tasks.org](https://tasks.org/docs/subscribe/)
- **Immich and FUTO** chose the opposite approach: no paywalled features at all, with payment purely voluntary. Immich's commitment under FUTO is "no paywalled features". — [Immich joins FUTO](https://immich.app/blog/immich-joins-futo); [Immich 2 years later](https://immich.app/blog/futo-two-years-later)
- Privacy Guides lists "Should support photo backups from iOS and Android" among its file-sync criteria, which signals that this is a core expectation rather than a premium extra in privacy circles. — [Privacy Guides file sharing](https://www.privacyguides.org/en/file-sharing/)

### Inferences
- In this category the "pay for the robot" model is common: manual backup is free, and automatic background backup is paid (PhotoSync). For Pherry, the natural paid features would be background auto-backup on a schedule or on joining home Wi-Fi, multiple phones per computer, NAS/SMB targets, and the future macOS/iOS versions.
- Gating background backup clashes with the "maximum users" goal, because that is the core value of a backup app. Free users who back up manually may never actually be protected. A softer split could be:
  - free: unlimited manual plus automatic backup for one phone;
  - paid: multiple phones, NAS/SMB targets, speed or parallel mode, mirror/deletion rules, and a supporter badge.
- If the code stays OSI-licensed, any feature gate in the source can be removed by forks. The gate then works as a polite request rather than real protection, which is what DAVx5, Tasks.org and FUTO effectively rely on.

### Gaps
- No public conversion data for PhotoSync, FolderSync or Möbius Sync.
- PhotoSync's exact 2026 prices for Android and Windows could not be confirmed from the official site. The prices above come from an older Macworld review.
- No evidence was found on willingness to pay for "high-speed mode" or "mirror deletion" specifically.

---

## 4. One-time purchase vs subscription vs ads for utility apps

### Takeaway
RevenueCat's 2026 benchmarks put freemium download-to-paid conversion at about 2% (versus about 10.7% for hard paywalls). Photo & Video has the weakest trial conversion on Google Play. For an app with no server costs, used occasionally and mostly in the background, subscriptions invite backlash and ads earn very little. Ads also directly contradict a privacy pitch, as the Simple Mobile Tools sale showed. One-time or lifetime unlocks fit best.

### Cited Findings
- **RevenueCat State of Subscription Apps 2026** (2025 data):
  - Hard paywalls convert about 5x better than freemium: 10.7% vs 2.1% download-to-paid by day 35.
  - Median download-to-paid is 2.9% on the App Store and 2.6% on Google Play.
  - Trial-to-paid medians are 32.6% (iOS) and 32.5% (Google Play), but **Photo & Video is the lowest category on Google Play at 17.1%**.
  - 50% of paid conversions happen on Day 0.
  - Trials of 17+ days convert at 42.5% versus 25.5% for short trials.
  - [RevenueCat SOSA 2026](https://www.revenuecat.com/state-of-subscription-apps)
- RevenueCat Utilities page: download-to-trial is about 6.5% median; D14 revenue per install about $0.31; about 25–29% of apps offer a lifetime option. The page summary cites a global median download-to-paid of 2.0%, which conflicts with the 2.6–2.9% per-store medians above (possibly a different cut of the data). — [RevenueCat SOSA 2026 Utilities](https://www.revenuecat.com/state-of-subscription-apps-2026-utilities)
- **Subscription hostility.** Coverage in 2025–2026 describes users moving to one-time purchases and open-source tools and cancelling aggressively. It notes that local-first products "reduce the need for perpetual server costs, enabling one-time pricing", and that developers are bringing lifetime licenses back. — [Android Police](https://www.androidpolice.com/problem-with-android-app-subscriptions/); [influencers-time (2026)](https://www.influencers-time.com/subscription-fatigue-why-one-time-purchases-are-rising/) (low-authority blog; treat as directional)
- The counter-argument: the Tasks.org developer says subscriptions keep developers motivated because "when sales dry up developers abandon apps". — [tasks.org](https://tasks.org/docs/subscribe/). Ardour's $1–10/month subscriptions for binaries work at about $14k/month. — [Ardour](https://community.ardour.org/subscribe)
- **Ad economics (2026).** Banner eCPM is about $0.50–1.50, interstitial about $5–8, rewarded video about $10–20+. Apps whose users are mostly in Tier-1 countries (US, UK, DE, AU, JP) earn about 3x the ad revenue of Tier-2/3 apps. "Session duration … is the biggest lever." — [Choicely (Mar 2026, updated Jul 2026)](https://www.choicely.com/blog/in-app-ad-revenue-how-to-forecast-and-maximize-your-apps-return). Other 2026 benchmark pages report Tier-1 interstitial eCPMs of $6–12 and global banner averages of $0.25–0.90. — [revenuelab.fyi](https://www.revenuelab.fyi/blog/admob-ecpm-benchmarks-2026); [MonetizeMore](https://www.monetizemore.com/blog/ecpm-insights/)
- **Trust damage from ads.** After ZipoApps bought Simple Mobile Tools (Dec 2023), the Play listings gained "Contains ads", users called the buyer an adware company, and the community forked the apps as Fossify. MakeUseOf called the apps "a privacy risk". — [AlternativeTo](https://alternativeto.net/news/2023/12/simple-mobile-tools-bought-by-zipoapps-sparks-controversy-over-future-of-open-source-apps); [MakeUseOf](https://www.makeuseof.com/simple-mobile-tools-privacy-risk-use-alternative/)
- NewPipe publishes an explicit position against online advertising. — [NewPipe blog](https://newpipe.net/blog/pinned/newpipe-and-online-advertising/). Immich's FUTO terms promise "no ads, data mining/selling". — [Immich joins FUTO](https://immich.app/blog/immich-joins-futo)
- F-Droid rejects proprietary libraries such as Firebase and Google Mobile Services, which includes Google's ad SDKs (AdMob is part of GMS), in its main repository. — [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/)

### Inferences
- Rough ad-revenue estimate for Pherry: 10,000 monthly users × about 4 foreground sessions/month × 1 interstitial × $5 eCPM ÷ 1000 ≈ **$200/month**. That would come at the cost of an ad SDK (network access and tracking) inside a "no-cloud, no-account" app, losing F-Droid main-repo eligibility, and alienating r/degoogle and r/selfhosted users. Ads are the worst fit of the three models.
- Freemium conversion of about 2% applied to 10,000 users at €5 net per unlock is about €1,000 one-off. To earn €1,000/month, Pherry would need about 10,000 *new* users every month at 2% conversion, or a higher price, or a desktop license.
- A subscription is hard to justify when nothing runs on a server. If recurring revenue is wanted, frame it as optional and recurring (Ardour-style supporter subscription, Thunderbird recurring donations) rather than gating features behind it.

### Gaps
- RevenueCat does not isolate download-to-paid for Utilities on Google Play versus iOS. No category data for one-time purchases (RevenueCat focuses on subscriptions).
- No survey data specifically measuring hostility to subscriptions for offline or local-only apps. The evidence is mostly editorial.
- No eCPM data specific to Spain or the EU for utility apps.

---

## 5. Clone risk and license choices (MIT vs GPL/AGPL vs source-available), trademarks, CLAs

### Takeaway
Ad-stuffed repackaged clones of popular FOSS apps do appear on Google Play; NewPipe is a documented case. No license prevents this. GPL only forces clones to publish source, which bad actors ignore anyway. The practical defence is a **registered trademark plus a written trademark policy**. The EUIPO fee is €850 for one class, and the SME Fund can reimburse part of it. A clear official-distribution story helps too. Source-available licenses (FUTO SFL, PolyForm, FSL) prevent legitimate commercial forks but cost F-Droid eligibility and community goodwill. A CLA keeps dual-licensing open but adds friction for contributors.

### Cited Findings
- **Clones in practice.** In Nov 2022 a fake NewPipe (`com.newpipe.protube`) appeared on Google Play, "filled with ads" with a pop-up before use. The report was closed as a duplicate, meaning such reports recur. — [NewPipe issue #9459](https://github.com/TeamNewPipe/NewPipe/issues/9459). NewPipe states "NewPipe" is a registered word mark and that "infringing applications will not be tolerated". — [NewPipe GitHub README](https://github.com/TeamNewPipe/NewPipe)
- Researchers found **2,040 counterfeit apps** among more than 1 million Google Play apps; popular games were the most impersonated. — [ACM news](https://cacmb4.acm.org/news/237886-over-2000-fake-android-apps-discovered)
- Repackaging (download, modify, recompile, re-publish) is a common malware vector. It can strip or redirect ad revenue, redistribute paid apps for free, or damage the original developer's reputation. — [arXiv 2009.04718](https://www.arxiv.org/pdf/2009.04718v1); [Springer EMSE](https://link.springer.com/10.1007/s10664-019-09760-3)
- **Trademark as the defence.** Signal forbids distribution of branded builds and requires forks to rebrand. — [Signal-FOSS / TwinHelix](https://www.twinhelix.com/apps/signal-foss/). Licenses cover code, not brand; Apache-2.0 explicitly does not grant trademark rights; projects publish TRADEMARK.md fork guidelines. — [TermsFeed](https://www.termsfeed.com/blog/open-source-trademark/); [DEV "why your fork can get a C&D"](https://dev.to/alanwest/why-your-open-source-fork-can-get-a-cease-and-desist-and-how-to-fix-it-15k1)
- **EUIPO cost (2026).** €850 for an online application in one class, covering all 27 EU states. A second class costs €50, and each class from the third onward costs €150. Paper filing costs €150 more. The EUIPO SME Fund can reimburse up to €637.50 of a single-class application. — [ds.solutions EU trademark cost 2026](https://ds.solutions/en/eu-trademark-cost/); [agentiatas 2026](https://agentiatas.ro/en/blog/how-much-does-it-actually-cost-to-register-your-trademark-in-2026-with-and-without-sme-fund/); [Wikipedia EUIPO](https://en.wikipedia.org/wiki/European_Union_Intellectual_Property_Office)
- **GPL and the App Store.** VLC was pulled from the iOS App Store in January 2011 after a contributor objected that App Store DRM and terms conflicted with the GPL. VLC relicensed libVLC to LGPL (Oct 2011) and the app to MPL, and returned in 2013. — [9to5Mac](https://9to5mac.com/2011/01/07/vlc-for-ios-removed-from-the-app-store/); [Wikipedia: Software relicensing](https://en.wikipedia.org/wiki/Software_relicensing)
- **FUTO Source First License.** FUTO first called its license "open source" and faced a strongly negative reaction (HN: "either be open source or not"), so it rebranded to "source first". Opinion remains split: some call it "open source for humans, not corporations". It allows personal modification and redistribution but bans commercial redistribution. — [Tedium (Jul 2024)](https://tedium.co/2024/07/05/futo-keyboard-foss-source-first-discussion/); [HN 41000366](https://news.ycombinator.com/item?id=41000366); [FUTO statement](https://www.futo.org/about/futo-statement-on-opensource/); [hiphish "Grayjay is not Open Source"](https://hiphish.github.io/blog/2023/10/18/grayjay-is-not-open-source/)
- **Fair Source / FSL.** The Functional Source License is a non-compete license that converts to Apache-2.0 or MIT after two years. It is the flagship of Sentry's Fair Source initiative (2024). Adopters include Sentry, Keygen, Liquibase (v5.0, 2025), Sourcebot (moved from MIT, 2025) and Chartbrew. Reception is "mixed". — [fair.io licenses](https://fair.io/licenses/); [Liquibase](https://www.liquibase.com/blog/liquibase-community-for-the-future-fsl); [Sourcebot](https://www.sourcebot.dev/blog/fair-source); [InfoQ (Dec 2023)](https://www.infoq.com/news/2023/12/functional-source-license/)
- **PolyForm Shield 1.0.0** allows any use except providing a competing product. It is source-available, not OSI open source. Indie projects have moved from MIT/AGPL to PolyForm Shield or Noncommercial. — [PolyForm Shield](https://polyformproject.org/licenses/shield/1.0.0); [example relicensing PR](https://github.com/vikashruhilgit/loomwright/pull/289)
- **F-Droid requires FLOSS.** Apps in the main repo must be free software (for example GPL or Apache) "in its entirety", including dependencies, and buildable with FLOSS tools. — [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/)
- **CLA vs DCO.** A CLA can allow a project to relicense, or to distribute under both open-source and proprietary licenses at once (dual licensing). It creates friction: every contributor must sign, and some refuse on principle. A DCO is lightweight but **does not** give relicensing rights. — [Lexology](https://www.lexology.com/library/detail.aspx?g=489c0dfb-2376-4d20-a449-ca81cd2c721e); [opensource.com CLA vs DCO](https://opensource.com/article/18/3/cla-vs-dco-whats-difference); [Kyle Mitchell, "DCO is not a CLA"](https://writing.kemitchell.com/2021/07/02/DCO-Not-CLA.html). Audacity's 2021 CLA introduction caused controversy. — [Audacity discussion #932](https://github.com/audacity/audacity/discussions/932)

### Inferences
- **MIT vs GPL for Pherry.** With MIT, anyone (including a ZipoApps-style buyer or a cloner) can ship a closed, ad-laden rebrand legally, as long as they keep the copyright notice. GPLv3 or AGPL at least forces published source and makes closed commercial forks legally risky. Neither stops a scam clone; trademark takedowns do. NewPipe is GPLv3 and was still cloned; its trademark is what gives it the right to have clones removed.
- **The iOS/macOS App Store matters.** As sole copyright holder, the developer can ship their own GPL app on the App Store. Once outside contributions are accepted without a CLA, App Store distribution of GPL code becomes legally contested (the VLC precedent). Options are: stay MIT or MPL-2.0, use GPL plus an explicit App Store exception, or require a CLA.
- A source-available license (FSL, PolyForm, FUTO SFL) would cost Pherry the main F-Droid repo (FUTO apps are not FLOSS by F-Droid's definition), Privacy Guides' "must be open source" criterion (see Q7), and some r/selfhosted goodwill. It gains protection against legitimate competitors reselling the app, which is not the main threat here.
- Changing license later: as long as Pherry has no outside contributors, the developer can relicense freely. Adding a CLA, or at least a copyright-assignment clause, before accepting PRs keeps dual licensing possible. A DCO does not.

### Gaps
- No quantitative data on how often FOSS Android apps in the utility category, rather than games, are cloned on Play, or on revenue lost.
- No documented LocalSend clone incidents found, although LocalSend is the most comparable app.
- No published outcome statistics for EUIPO-trademark-backed Play Store takedowns by indie developers.

---

## 6. Pricing points, regional pricing, pay-what-you-want and supporter badges

### Takeaway
Comparable apps cluster at **$5–7 one-time on mobile** (PhotoSync Pro $5, Möbius $4.99, DAVx5 $6.49, FolderSync Pro $6.99). Supporter or honor-system tiers sit at **$7–25** (FUTO Keyboard $6.99/$11.99, Grayjay $9.99, Immich $24.99). Desktop and macOS utilities sit at **$10–60 lifetime** (Maccy and Rectangle Pro $9.99, PhotoSync Premium $23 lifetime, Resilio Sync Home Pro $59.99). Store fees for an indie under $1M are now about 15% everywhere, or 0% on the Microsoft Store with your own payment system.

### Cited Findings
- **Mobile one-time:**
  - PhotoSync Pro $5; Premium $23 lifetime or $1/month or $6.49/year — [Macworld](https://www.macworld.com/article/233500/photosync-4-review.html)
  - Möbius Sync $4.99 — [Möbius FAQ](https://mobiussync.com/faq/)
  - DAVx5 $6.49 — [davx5.com](https://www.davx5.com/download)
  - FolderSync Pro $6.99 — [AppBrain](https://www.appbrain.com/app/foldersync-pro/dk.tacit.android.foldersync.full)
  - Conversations: an older listing shows $7.49 — [RedFlagDeals](https://forums.redflagdeals.com/google-play-android-conversations-jabber-xmpp-7-49-free-limited-time-offer-2736470/)
- **Honor system / supporter:**
  - FUTO Keyboard is $6.99 via FUTO Pay but $11.99 on Google Play. Pricing direct sales below the store price is a pattern. — [makeuseof / FUTO](https://www.makeuseof.com/still-using-androids-default-keyboard-missing-out-better-alternative/)
  - Grayjay $9.99 — [Grayjay FAQ](https://grayjay.app/faq.html)
  - Immich $24.99 individual / $99.99 server — [Immich #11186](https://github.com/immich-app/immich/discussions/11186)
  - DAVx5 sells in-app "badges" as voluntary extra support — [davx5-ose](https://github.com/bitfireAT/davx5-ose)
- **Desktop and macOS:**
  - Maccy $9.99 on the Mac App Store (free on GitHub) — [maccy.app](https://maccy.app/)
  - Rectangle Pro $9.99, 3 devices — [shiftplus](https://shiftplus.app/blog/rectangle-app-mac/)
  - Resilio Sync Home Pro $59.99 list — [OzBargain](https://www.ozbargain.com.au/node/324500)
  - Mindustry $9.99 on Steam vs $1.99 on the App Store — [Wikipedia](https://en.wikipedia.org/wiki/Mindustry)
- **Subscriptions:** Tasks.org $2.99/month or $29.99/year, with a minimum "name your price" of $0.99/year — [tasks.org](https://tasks.org/docs/subscribe/). Ardour $1, $4 or $10/month — [Ardour](https://community.ardour.org/subscribe).
- **What donors actually give:** Thunderbird average $18.88, median $16.66; 94% of gifts were $35 or less; recurring donors average $6.25/month — [State of the Bird](https://blog.thunderbird.net/2025/10/state-of-the-bird-2024-25/). Krita's median donation was €10 (2019) — [Krita](https://krita.org/en/posts/2019/the-inside-view-how-krita-is-developed/).
- **Google Play fees (from June 30, 2026, in the EEA, UK and US).** Google now charges the service fee and the billing fee separately. The service fee is **10% on the first $1M of annual earnings** and on all auto-renewing subscriptions. A further **5% billing fee** applies only when Google Play Billing is used, and not to alternative billing or external links. Rollout: Australia from Sep 30, 2026; Korea and Japan from Dec 31, 2026; the rest of the world from Sep 30, 2027. — [Android Developers Blog (Jun 24, 2026)](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html?m=1); [pricepush](https://pricepush.app/blog/google-play-subscription-fees-2026-real-math); [TechCrunch (Mar 2026)](https://techcrunch.com/2026/03/04/google-settles-with-epic-games-drops-its-play-store-commissions-to-20)
  - Conflict: secondary sources say one-time purchases outside the $1M tier pay 20% for new installs or 25% for installs from before June 30, 2026. One article claims a paid app like Conversations pays 25%+5%. The fetched Google blog summary describes 20% and 25% as tiers above $1M and $7M. Either way, a small developer under $1M/year pays **about 15% total** (10% + 5%) with Play Billing. — [SaaS City](https://saascity.io/blog/google-play-fees-2026-why-indie-devs-are-leaving); [ecorpit](https://ecorpit.com/google-play-service-fee-split-2026-app-economics/)
- **Microsoft Store:** non-game apps can use their own payment system and keep 100% of revenue, or use Microsoft's and pay 15%. Individual developer registration became free in 2025. — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/why-distribute-through-store); [TechCrunch (May 2025)](https://techcrunch.com/2025/05/19/itll-soon-be-free-to-publish-apps-to-the-microsoft-store/)
- **Apple:** the App Store Small Business Program charges 15% for developers earning under $1M/year. — [Apple Small Business Program](https://developer.apple.com/app-store/small-business-program/)
- **Spain (practical).** Even a single app sale counts as business activity for Spanish tax purposes. You register with the Agencia Tributaria (Modelo 036, IAE section for programmers) and declare the income in IRPF. Whether you must also register as autónomo (self-employed) is commonly tied to the income being habitual and above the minimum wage (SMI). This criterion is widely repeated but legally debated; confirm with a gestor. — [e-autonomos](https://e-autonomos.es/los-costes-de-vender-tu-app); [Alonso Ruibal](https://www.alonsoruibal.com/vender-en-google-play-desde-espana/); [faqsandroid](https://faqsandroid.com/aeat-como-declarar-los-ingresos-por-la-venta-de-apps-o-publicidad/)

### Inferences
- A defensible Pherry price ladder:
  - Android unlock or supporter at about €4.99–6.99 (in line with PhotoSync, DAVx5 and FolderSync);
  - a desktop "Pro/Supporter" lifetime license at about €12–25, covering several phones and NAS targets (between Maccy/Rectangle at $9.99 and PhotoSync Premium at $23);
  - optionally a pay-what-you-want or honor tier with a floor, and a visible supporter badge (DAVx5 badges, Immich supporter status).
- Selling the desktop license directly (via a merchant-of-record or your own checkout on the Microsoft Store at 0%) and pricing it below the Play price follows FUTO's pattern ($6.99 direct vs $11.99 on Play). It also keeps more of each sale.
- Because Google's 10% + 5% rate applies to everyone under $1M, price differences between stores are now small. Store choice is about reach and friction more than fees.

### Gaps
- No primary data found on how well regional or PPP pricing converts for indie utilities, or on how pay-what-you-want averages compare with fixed prices for apps.
- Current (2026) official prices for PhotoSync and Resilio could not be confirmed on their own sites; the figures above come from reviews or deal posts.
- No source checked for Apple's EU DMA alternative terms as they would apply to a future Pherry iOS app.

---

## 7. Trust and marketing: does being open source help adoption of a privacy app that handles personal photos?

### Takeaway
Yes, mostly as a requirement for entry rather than as a growth driver in itself. In privacy communities, open source decides whether an app gets recommended or ignored: Privacy Guides' photo category lists "Must be open source" as a minimum requirement, and F-Droid requires FLOSS. The strongest analogue, LocalSend (MIT), reached about 80–93k GitHub stars and an 850-point HN post on the strength of "open-source, no cloud, cross-platform". Mislabelling a license ("open source" for source-available) causes backlash.

### Cited Findings
- **Privacy Guides, Photo Management minimum requirements:** "...Must allow for easy exports of all files/documents. **Must be open source.**" Best case: "Should have a published audit from a reputable, independent third party." Currently only Ente Photos is recommended. — [Privacy Guides Photo Management](https://www.privacyguides.org/en/photo-management/). The general criteria prefer open source over proprietary equivalents. — [Privacy Guides criteria](https://www.privacyguides.org/en/about/criteria/). The community has debated whether source-available or "source-first" should qualify. — [Privacy Guides forum](https://discuss.privacyguides.net/t/should-privacy-guides-require-open-source-source-first-or-source-available-as-a-criteria-for-all-tools/22684)
- **LocalSend** (MIT): 79.6k stars and 4.3k forks as of April 2026. It is distributed on the Microsoft Store, winget, the Mac App Store, Homebrew, Flathub, Snap, AUR, Google Play, F-Droid, Amazon and iOS. Adoption has been driven by Hacker News front-page appearances and frustration with AirDrop/Quick Share lock-in. — [byteiota (Apr 2026)](https://byteiota.com/localsend-cross-platform-airdrop-alternative-79k-stars/). One HN post reached 850 points (top trending that day), and stars later reached 93.2k. — [HelloGitHub](https://hellogithub.com/en/repository/localsend/localsend); [Fresh HN](https://fresh-hacker-news.deno.dev/item?id=47933208)
- **F-Droid** only lists FLOSS apps with FLOSS dependencies (no Firebase/GMS), which makes it a privacy-trust signal and a discovery channel that is closed to source-available or ad-supported apps. — [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/)
- **Backlash over labels.** FUTO calling a source-available license "open source" drew HN and community pushback and forced a rebrand to "Source First". — [Tedium](https://tedium.co/2024/07/05/futo-keyboard-foss-source-first-discussion/); [HN](https://news.ycombinator.com/item?id=41000366). Immich's "license" wording got 285 downvotes against 134 upvotes, even though no features were locked. — [Immich #11186](https://github.com/immich-app/immich/discussions/11186)
- **Trust is lost when ownership or monetization changes.** The Simple Mobile Tools sale to an ad company triggered press warnings ("privacy risk") and a community fork. — [MakeUseOf](https://www.makeuseof.com/simple-mobile-tools-privacy-risk-use-alternative/). Organic Maps' opacity about donations and a proprietary component in store builds led to the CoMaps fork. — [It's FOSS](https://itsfoss.com/news/organic-maps-fork-comaps/)
- **Funding with no paywall can keep goodwill.** Immich under FUTO promises AGPL, no paywalled features and no ads or data selling. — [Immich joins FUTO](https://immich.app/blog/immich-joins-futo)

### Inferences
- For a phone-photo backup tool with "no cloud, no account" as its core promise, an OSI license plus reproducible F-Droid builds plus a public trademark policy is the most credible trust package. It unlocks Privacy Guides, F-Droid, r/selfhosted, r/degoogle and HN audiences at no marketing cost. This fits the goal of maximum users.
- Recommendations from these communities depend on the app staying clean: no trackers, no ads, and the same code in store builds as on GitHub (the Organic Maps lesson). Any paid unlock should not need network calls or tracking; a local license key or store-native purchase is fine.
- Positioning matters: "open source, paid builds on stores for convenience and support" (Krita, DAVx5, Maccy) is accepted by these communities. "Open source" applied to a non-OSI license is punished.

### Gaps
- No quantitative study links an open-source license to higher installs or conversion for privacy apps. The evidence is indirect: recommendation criteria, stars, HN reception.
- F-Droid publishes no download counts, so its discovery value for a new app cannot be measured.
- No data found on the effect of third-party security audits on adoption of small indie apps; only Privacy Guides' "best case" criterion.
