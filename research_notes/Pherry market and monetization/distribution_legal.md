# Distribution channels, costs and legal/admin requirements for Pherry (indie dev in Spain), as of 3 October 2026

Scope: Android (Kotlin/Compose) app plus Electron desktop app (Windows and Linux now; macOS receiver and iOS app planned). The app does local-network photo backup. Research date: 2026-10-03. Each claim carries an inline source. Anything announced but not yet in force, or not confirmed, is flagged.

---

## 1. Google Play: fees, account rules, DSA trader status, service fees, and policies that affect a photo backup/file-transfer app

### Takeaway
Google Play costs a one-time US$25 and needs a government-ID identity check. Personal accounts created after 13 Nov 2023 still have to run a 12-tester, 14-day closed test before production (confirmed on the live help page in Oct 2026). Once you sell anything (paid app or IAP), Google Play shows your full address publicly. Since 30 June 2026 the fee in the EEA has two parts: a 10% service fee on the first US$1M plus a 5% billing fee when Play Billing is used, so the effective rate is still 15%. For Pherry, the policies that bite are: the Photo & Video Permissions declaration (READ_MEDIA_IMAGES needs an approved core use case), the ban on using MANAGE_EXTERNAL_STORAGE for media, Play's foreground-service-type declarations together with Android 15's 6-hour dataSync cap, and target API 36 for all new apps and updates since 31 Aug 2026.

### Cited Findings
**Registration, identity, account types**
- Google Play charges a one-time US$25 registration fee. — [Play Console Help: Get started](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en)
- You must complete verifications when you set up a Play Console developer account. Google says this keeps bad actors from distributing malware. — [Play Console Help: Verify your developer identity](https://support.google.com/googleplay/android-developer/answer/10841920?hl=en)
- There are two account types, Personal and Organization. Organizations need a D-U-N-S number. It is free from Dun & Bradstreet but "can take up to 28 days". — [Android Developer Console Help: Understanding developer verification](https://support.google.com/android-developer-console/answer/16561738?hl=en); [Play Console Help: Required information](https://support.google.com/googleplay/android-developer/answer/13628312?hl=en)

**Closed-testing requirement (still in force)**
- Personal accounts created after 13 Nov 2023 must "run a closed test for their app with a minimum of 12 testers who have been opted in continuously for at least 14 days." Testers who leave before 14 days don't count. You then click "Apply for production" and fill in a 3-part form: about the closed test, about the app, and about production readiness. — [Play Console Help: App testing requirements for new personal developer accounts](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)
- The rule was originally 20 testers and was later reduced to 12. Personal accounts created before 13 Nov 2023 are exempt. — [Testers Community (secondary)](https://www.testerscommunity.com/blog/google-play-closed-testing-requirements-2026); [PrimeTestLab (secondary)](https://primetestlab.com/blog/google-play-changed-20-to-12-testers)

**What becomes public / DSA trader status**
- "For personal accounts, only the email address is shown." Organization accounts must give a verified phone number and email, and both are shown on Google Play. "In certain regions, developers are required to provide additional information which may be displayed on Google Play, like their phone number or full address." — [Play Console Help: Keeping your developer account information up to date](https://support.google.com/googleplay/android-developer/answer/13634888?hl=en)
- "To comply with consumer protection laws, merchant accounts (developer accounts with apps that monetize via paid apps or in-app purchases) must show their full address on Google Play." The name and address come from the Google payments profile picked when the account was created. — [Play Console Help: View and manage your developer account information](https://support.google.com/googleplay/android-developer/answer/13634081?hl=en)
- Secondary sources say developers must declare a DSA trader status before they can submit new apps or updates for EU distribution, and that traders' address, phone and email appear on the listing. — [Makaka trader-status tutorial 2026 (secondary)](https://makaka.org/unity-tutorials/trader-status); [GitHub issue summarizing both stores (secondary)](https://github.com/ACMaster03/asia-nomad-trip-planner/issues/128)
- How to tell if you are a "trader" (European Commission factors, as set out in Apple's DSA help): you earn revenue from the app (IAP, paid, ads), you promote it commercially, you are VAT-registered, you develop it as part of your trade or profession. "If you're a hobbyist and you developed your app with no intention of commercializing it, you may not be considered a trader." — [Apple: Manage EU DSA trader requirements](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/)

**Service fees (changed in 2026)**
- The old structure was 15% on the first US$1M of annual earnings (after enrolling in the 15% tier), 30% above that, and 15% on subscriptions. — [Play Console Help: Service fees](https://support.google.com/googleplay/android-developer/answer/112622?hl=en)
- From 30 June 2026 in the EEA, UK and US (30 Sept 2026 in Australia and Japan), the fee is split. The service fee is "10% on your first $1M (USD) in annual earnings" and 10% on all auto-renewing subscriptions. A further "billing fee is set at 5%" applies only when Google Play Billing is used: "For transactions processed via alternative billing or external web links, the billing fee does not apply." — [Android Developers Blog, June 2026](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html); [Play Console Help: Service fees](https://support.google.com/googleplay/android-developer/answer/112622?hl=en)
- Above US$1M, one-off purchases pay 20% for users who installed on or after the rollout date and 25% for users who installed before it. A "new install" is a user "whose first-time install or first update of the app from Google Play occurred on or after the regional rollout date." — [Play Console Help: Service fees](https://support.google.com/googleplay/android-developer/answer/112622?hl=en); [PPC Land (secondary)](https://ppc.land/google-play-developers-face-25-percent-fee-under-new-structure/)
- This change followed the March 2026 Epic Games settlement. — [LaunchShots (secondary)](https://launchshots.app/blog/google-play-15-percent-service-fee-2026)

**VAT / merchant of record**
- "Google is responsible for determining, charging, and remitting VAT for all Google Play Store purchases of digital content and services by EU customers using Google Play's billing system." Developers outside Ireland (so including Spain) do not charge VAT on the supply to Google. — [Play Console Help: Tax rates and VAT](https://support.google.com/googleplay/android-developer/answer/138000?hl=en)

**Payments / donations policy**
- "Apps may not lead users to a payment method other than Google Play's billing system", with exceptions only for apps enrolled in the alternative-billing or external-offers programs in eligible regions. — [Play Console Help: Payments policy](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en)
- History (2022): Play reviewers rejected the FOSS app StreetComplete for linking to GitHub Sponsors, Liberapay and Patreon, and even for linking to a homepage that had donation info. Google allowed donation links only for validated charities. — [The Register, 2022](https://www.theregister.com/2022/03/02/google_blocks_android_foss_donations/); [StreetComplete issue #3768](https://github.com/streetcomplete/StreetComplete/issues/3768)

**Permissions and background-work policies that matter for Pherry**
- Photo & Video Permissions: apps targeting API 33+ may request READ_MEDIA_IMAGES/READ_MEDIA_VIDEO only if "system pickers… are not sufficient for your app to provide core functionality". Gallery and photo-management apps that need broad access are the main allowed case. Apps must submit a declaration in Play Console. Full compliance has been required since 28 May 2025, and non-compliant apps are removed. — [Play Console Help: Photo and Video Permissions policy](https://support.google.com/googleplay/android-developer/answer/14115180)
- Apps with a one-time or occasional need should use the photo picker. Apps that need persistent or frequent access must pass an access review. — [Play Console Help: Required actions by Jan 22, 2025](https://support.google.com/googleplay/android-developer/answer/15800983?hl=en)
- All files access (MANAGE_EXTERNAL_STORAGE): permitted for file managers and for "backup and restore apps" that need to "automatically access multiple directories outside of its app-specific storage space for the purpose of backup and restore". Explicitly not allowed for media file access (use MediaStore instead) or where the user picks individual files (use SAF instead). It needs a Permissions Declaration Form and approval. — [Play Console Help: All files access](https://support.google.com/googleplay/android-developer/answer/10467955)
- Foreground service types: apps targeting Android 14+ must declare FGS types in the manifest and in Play Console's App Content. Each declaration needs a description, the user impact if the task is deferred, and a demo video. Google's dataSync guidance contrasts "selecting a specific photo for cloud backup versus automatic daily backup", meaning dataSync is for user-initiated work. User-initiated data transfer jobs are recommended for network transfers the user explicitly starts. — [Play Console Help: Foreground service types](https://support.google.com/googleplay/android-developer/answer/13392821)
- Android 15: dataSync (and mediaProcessing) foreground services may run 6 hours in total per 24 hours, shared across all of an app's dataSync services. After that the system calls `Service.onTimeout()`, and the timer resets when the user brings the app to the foreground. — [developer.android.com: Foreground service timeouts](https://developer.android.com/develop/background-work/services/fgs/timeout); [Android 15 behavior changes](https://developer.android.com/about/versions/15/behavior-changes-15)

**Other live requirements**
- Since 31 Aug 2026, new apps and updates must target Android 16 (API 36), and existing apps must target at least API 35. Extensions are available until 1 Nov 2026. — [Play Console Help: Target API level requirements](https://support.google.com/googleplay/android-developer/answer/11926878?hl=en)
- Policy announcement of 15 July 2026: all Play apps must be registered in Play Console (developer verification) or risk removal, and registration is also required for apps distributed outside Play on certified devices. — [Play Console Help: Policy announcement July 15, 2026](https://support.google.com/googleplay/android-developer/answer/17134731)
- Every app must complete the Data safety form, including apps on testing tracks. Apps that collect no data must still complete it and link a privacy policy. — [Play Console Help: Data safety section](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en)

### Inferences
- Pherry checklist for Play: US$25; ID verification; 12 testers × 14 days (personal account); privacy policy URL plus a "no data collected" Data safety form; a Photo & Video Permissions declaration arguing that photo backup needs broad, persistent access (or the photo picker for manual selection only); FGS-type declaration with a demo video; target API 36; DSA trader declaration.
- Pherry should not request MANAGE_EXTERNAL_STORAGE for photos. The policy sends media access to MediaStore. The "backup and restore" exemption is for multi-directory file backup, so a photo-only backup app citing it risks rejection.
- For long transfers on Android 15+, the 6-hour dataSync cap and Play's "user-initiated" framing point to user-initiated data transfer jobs for manual "back up now" actions, and WorkManager/JobScheduler for automatic or periodic backup, rather than one long dataSync service.
- If Pherry monetizes on Play with a personal account, the developer's full home address becomes public (merchant-account rule), and DSA trader status will likely apply too. Common workarounds are a business or virtual address in the payments profile. That address must match verification documents, which secondary sources stress but which was not checked here.
- Effective Play fee for an indie in Spain on new installs: 10% + 5% = 15% with Play Billing, 10% with alternative billing or external links (plus that program's own costs and rules). Above US$1M the rate rises.
- Putting donation links inside the Play build is historically risky. A Play-specific flavor without donation links is the safe choice; this is the usual FOSS practice.

### Gaps
- I could not find the official Google Play help page specifically on DSA trader declaration (deadlines, the exact fields shown, the consequences of declaring "non-trader"). The Google Play DSA details come only from secondary sources plus Google's general merchant-address rule.
- The exact Play Console help text listing "backup apps" as an approved core use case for READ_MEDIA_IMAGES was not retrieved verbatim. One search summary said backup apps are listed, but the fetched official page only clearly names gallery and photo-management apps. Check the Play Console declaration form directly.
- Not confirmed whether Play's donation-link stance changed after the 2026 EEA external-offers and fee changes. The donation-rejection evidence dates from 2022.
- The "Apps Experience program" (5-point reduction) is not defined on the fetched page.

---

## 2. Android developer verification for sideloaded apps: timeline, tiers, ADB, current status, effect on F-Droid/GitHub APKs

### Takeaway
Enforcement began 30 Sept 2026 in Brazil, Indonesia, Singapore and Thailand, for apps installed from "participating stores" on certified devices running Android 7+. Global expansion is planned for 2027 and is not yet in force. Spain and the rest of the EU are not affected in October 2026. Developers can register through Play Console (which auto-registers 99% of Play apps) or through the Android Developer Console ($25 plus government ID). There is also a free "limited distribution" tier (up to 20 devices, no ID). ADB installs stay unrestricted, and a one-time "advanced flow" (24-hour wait) lets users install unverified apps. F-Droid calls the scheme an existential threat. Google has published a mechanism for registering store-re-signed (F-Droid) keys.

### Cited Findings
- Official timeline: August 2026, developer APIs, limited distribution accounts and the power-user advanced flow launch. 30 Sept 2026, "protections begin for users installing apps from participating stores in Brazil, Indonesia, Singapore, and Thailand" on certified devices running Android 7+. "2027 and beyond": expanded globally to all apps on certified devices. — [developer.android.com: Android developer verification](https://developer.android.com/developer-verification)
- Conflicting detail: the Android Developer Console Help page lists only Indonesia, Singapore and Thailand for 30 Sept 2026. Android Authority (1 Oct 2026) confirms Brazil is included. — [Android Developer Console Help](https://support.google.com/android-developer-console/answer/16561738?hl=en); [Android Authority, 1 Oct 2026](https://www.androidauthority.com/android-sideloading-developer-verification-first-wave-rollout-3717921/)
- Participating stores: Google Play, Samsung Galaxy Store, HONOR App Market, OPPO App Market, Xiaomi GetApps, vivo V-Appstore and Transsion's Palm Store. — [Android Authority, 18 June 2026](https://www.androidauthority.com/android-sideloading-changes-timeline-3679204/); [Android Authority, 1 Oct 2026](https://www.androidauthority.com/android-sideloading-developer-verification-first-wave-rollout-3717921/)
- Scope in phase 1: "Users can continue to install apps from unverified developers outside these stores, even in regions where developer verification is enforced." The same article says the rules also affect apps hosted on GitHub and F-Droid. — [Android Authority: How to bypass, 1 Oct 2026](https://www.androidauthority.com/how-to-bypass-android-developer-verification-sideloading-rules-3718002/)
- Account types: (1) Play Console, which distributes on and off Play and "automatically registers 99% of apps"; (2) Android Developer Console, for distribution only outside Play; (3) Limited Distribution accounts for students, teachers and hobbyists: "up to 20 devices", no government ID, no registration fee. — [developer.android.com: Android developer verification](https://developer.android.com/developer-verification)
- Fees and ID: "$25 fee for a full distribution Android Developer Console account". Individuals need government-ID verification. Organizations need a D-U-N-S number. — [Android Developer Console Help](https://support.google.com/android-developer-console/answer/16561738?hl=en)
- ADB: "Developers and power users can still use Android Debug Bridge (ADB) to build, test, and install modified or unverified apps on their own devices." — [Android Developer Console Help](https://support.google.com/android-developer-console/answer/16561738?hl=en). Android Authority adds that ADB has "no waiting restrictions here, nor any reboots needed", and that Shizuku, root and custom ROMs (LineageOS, GrapheneOS) are also exempt. — [Android Authority](https://www.androidauthority.com/how-to-bypass-android-developer-verification-sideloading-rules-3718002/)
- Advanced flow: Settings > System > Developer options > "Allow apps from unverified developers". It is a "one-time process [that] will take 24 hours", after which you choose to "keep the advanced flow on for seven days or indefinitely". Users still see warnings and must tap "Install anyway". — [Android Help: Allow app installs from unverified developers](https://support.google.com/android/answer/17588095?hl=en). It requires authenticating, confirming no one is pressuring you, rebooting, and a biometric or PIN check after the wait. — [Android Developers Blog, March 2026](https://android-developers.googleblog.com/2026/03/android-developer-verification.html); [9to5Google, 18 Aug 2026](https://9to5google.com/2026/08/18/google-gradually-rolling-out-androids-advanced-sideloading-ahead-of-developer-verification/)
- Registering open-source or store-re-signed apps: register the package name with your own SHA-256 certificate fingerprint and also the store's fingerprint (for example F-Droid's re-signing key). For existing apps with 50+ installs, an ownership step adds an `assets/adi-registration.properties` file to a new release. "If you are distributing the app through a store that integrates with the Android Developer Console API, the store can handle the package name and key registration process on your behalf." There is no extra fee beyond the account. The page was last updated 2026-09-30. — [developer.android.com: Open-source app registration guide](https://developer.android.com/developer-verification/guides/open-source-app-registration)
- F-Droid's response: an open letter (24 Feb 2026) opposing mandatory registration. — [F-Droid blog](https://f-droid.org/2026/02/24/open-letter-opposing-developer-verification.html). F-Droid board member Marc Prud'hommeaux called it an "existential threat" that will "kill F-Droid". — [The New Stack](https://thenewstack.io/f-droid-says-googles-android-developer-verification-plan-is-an-existential-threat-to-alternative-app-stores/)
- F-Droid's concerns: about 85% of its catalog is built from source and signed with F-Droid's key; it hosts pseudonymous developers who cannot verify their identity; it signed the letter with EFF and FSFE. F-Droid 2.0 shipped on 24 Sept 2026 (Kotlin/Compose rewrite, Android 7 minimum, auto-updates on by default). — [Pinggy blog (secondary)](https://pinggy.io/blog/f_droid_2_0_android_developer_verification/); [Slashdot, 25 Sept 2026](https://news.slashdot.org/story/26/09/25/0344225/f-droid-20-foss-android-appstore-continues-updating-despite-googles-pending-developer-verification-plan)
- Obtainium pulls APKs straight from GitHub Releases, so its users will hit the same verification block once it applies in their region if the developer isn't registered. — [HighCircl (secondary)](https://www.highcircl.com/en/blog/android-developer-verification-september-30); [PrivacyGear Obtainium review](https://privacygear.nl/en/reviews/obtainium-review/)

### Inferences
- For a Spanish developer in October 2026 nothing is enforced yet for users in Spain. The planned 2027 global rollout is the deadline to plan for. If Pherry is on Play, the Play Console account already covers registration. Registering the F-Droid signing key fingerprint on the same package name keeps F-Droid and GitHub APK users on the normal install path.
- The limited-distribution tier (20 devices) suits beta testers who sideload, not public distribution.
- The exact phase-1 scope is ambiguous: participating stores only, versus all installers. Global 2027 wording ("all apps on certified Android devices") suggests browser- and F-Droid-installed APKs will be covered later.

### Gaps
- The 2027 global date is not fixed (only "2027 and beyond"). It is unclear whether F-Droid will integrate the Developer Console API to register on developers' behalf, or whether Google will make any F-Droid-specific concession. No source confirmed either.
- No confirmation of whether Google publishes a verified developer's legal name or country on the install prompt or anywhere else.

---

## 3. F-Droid inclusion, donations, IzzyOnDroid, Obtainium

### Takeaway
F-Droid needs a fully FLOSS app built from source with a FLOSS toolchain, and bans proprietary trackers and SDKs (Google Play Services, Firebase, Crashlytics). Anti-features flag concerns without blocking inclusion, and donation links must be verified by the upstream developer. IzzyOnDroid is faster and lighter: it ships your own signed APK from tagged GitHub/GitLab/Forgejo releases, up to 30 MB, and checks reproducibility when possible. Obtainium installs straight from GitHub Releases.

### Cited Findings
- F-Droid: "All applications in the repository must be Free, Libre and Open Source Software (FLOSS) – for example, released under a GPL or Apache license." — [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/)
- F-Droid: "proprietary tracking or advertising libraries and analytics tools such as Google Play Services and Firebase and Crashlytics… are strictly forbidden." Apps need FLOSS alternatives or a separate build flavor. — [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/)
- F-Droid: "The complete application building process requires a 100% FLOSS toolchain including Debian-packaged tools." F-Droid checks that distributed binaries match the source. Anti-Features are labels that warn users about privacy or freedom concerns without automatically disqualifying an app. — [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/)
- F-Droid donation links must be verified by the upstream developer, via `funding.json`, `FUNDING.yml`, or authenticated messages from the source account, so third parties can't change them. — [F-Droid Inclusion Policy](https://f-droid.org/docs/Inclusion_Policy/)
- IzzyOnDroid: FOSS under an OSI/FSF-approved license, code publicly hosted, "no proprietary components" (analytics, ads, tracking). APKs must be signed by the developer with a release key (not debuggable or testOnly), at most 30 MB per APK, with at most 3 versions kept. APKs are taken from tagged releases on GitHub, GitLab or Gitea/Forgejo. — [IzzyOnDroid App Inclusion Policy](https://izzyondroid.org/docs/general/AppInclusionPolicy/)
- IzzyOnDroid runs rbtlog-based verification builders. Apps that rebuild to an identical APK are marked reproducible, and reproducible builds are not a hard requirement for inclusion. — [IzzyOnDroid background info](https://apt.izzysoft.de/fdroid/index/info); [IzzyOnDroid FAQ](https://izzyondroid.org/faq/)
- Obtainium pulls updates directly from GitHub Releases, with no intermediary. — [PrivacyGear Obtainium review](https://privacygear.nl/en/reviews/obtainium-review/)

### Inferences
- For Pherry on F-Droid, the Android app needs a fully FLOSS dependency tree (no Firebase/Crashlytics/Play Services, or an `fdroid` flavor without them). F-Droid will re-sign the app unless reproducible builds let it ship the developer's signature. That re-signing key must be registered for developer verification (see question 2).
- The F-Droid client shows donation links (verified through FUNDING.yml or funding.json) and Play does not allow them. That makes F-Droid and IzzyOnDroid the natural home for a donations-funded build.

### Gaps
- No specific source retrieved on F-Droid's reproducible-build mechanics (developer-signed APKs via `Binaries:`/AllowedAPKSigningKeys). Only the general statement that binaries are checked against source.
- No source on whether IzzyOnDroid will register developer keys for verification.

---

## 4. Windows: SmartScreen, code signing (OV/EV, Azure Artifact Signing, SignPath, Certum), Microsoft Store, MSIX, winget

### Takeaway
An unsigned .exe triggers a "strong SmartScreen block". A self-signed one blocks installation for the public. As an individual in Spain, the developer cannot use Azure Artifact Signing (individuals are limited to the USA and Canada), and since 2024 EV no longer skips SmartScreen. The realistic paths are: (a) the Microsoft Store with MSIX, where registration is free for individuals and Microsoft signs the package with no warnings; (b) an OV certificate (US$150–300/yr, hardware or cloud HSM, now at most 460-day validity); (c) the Certum Open Source cloud certificate (€49) or SignPath Foundation (free) if Pherry is fully open source. Store revenue share for non-game apps is 0% with your own commerce, or 15% with Microsoft's.

### Cited Findings
- Microsoft's comparison (page updated 2026-08-29):
  - Store MSIX: free; Microsoft re-signs the package; "No warnings".
  - Store MSI/EXE: the publisher must sign with a certificate that chains to a Trusted Root Program CA.
  - Azure Artifact Signing: "~$9.99/month". Organizations in the USA, Canada, EU and UK are eligible; "Individuals: USA and Canada only". Reputation builds over time.
  - OV certificate: "$150–300/year".
  - EV certificate: "$400+/year", "Same as OV since 2024 — no longer instant bypass".
  - Self-signed: "Blocks installation for public users".
  - No signature: "Strong SmartScreen block; enterprises may block entirely".
  — [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)
- Same page: "As of June 2023, the CA/Browser Forum requires private keys for OV certificates to be stored on a hardware security module (HSM) or hardware token." Artifact Signing needs no hardware token and works in CI/CD such as GitHub Actions. — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)
- Same page: "If your project is open source, SignPath Foundation offers free code signing for qualifying open-source projects." — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options)
- Artifact Signing tiers: Basic about US$9.99/month (5,000 signatures, 1 certificate profile); Premium US$99.99/month (100,000 signatures, 10 profiles). — [innFactory (secondary)](https://innfactory.de/en/cloud/azure/products/artifact-signing/); [DevClass, Jan 2026](https://www.devclass.com/security/2026/01/14/code-signing-windows-apps-may-be-easier-and-more-secure-with-new-azure-artifact-service/4079554)
- Public code-signing certificates issued on or after 24 Feb 2026 (Ballot CSC-31) cannot exceed 459/460 days (about 15 months). The previous maximum was 39 months. — [DigiCert knowledge base](https://knowledge.digicert.com/alerts/code-signing-certificates-459-day-validity); [SSLInsights](https://sslinsights.com/code-signing-certificate-validity-reduced-460-days/)
- SignPath Foundation conditions: an "OSI-approved Open Source license" and no commercial dual-licensing; "may not contain any proprietary, non open-source component"; actively maintained; the binary must be an automated build from source; reputation is verified. The certificate is in SignPath Foundation's name, not the developer's. — [SignPath Foundation terms](https://signpath.org/terms)
- Certum Open Source Code Signing (SimplySign cloud): €49. The certificate shows the natural person's data "prefixed with 'Open Source Developer'". No card or reader needed (cloud). Limit of 5,000 signatures per month. Certum says it is "Trusted by Microsoft, also for building the reputation of Microsoft SmartScreen Filter." — [Certum Shop](https://shop.certum.eu/open-source-code-signing-on-simplysign.html). A standard Certum cloud certificate for individuals costs about US$139/yr. — [SSLmentor (reseller)](https://www.sslmentor.com/certum/certumcodecloudindividual)
- Microsoft Store individual registration: "The $19 registration fee is waived in the new flow". Identity is checked with a government ID and a selfie, the flow is available in nearly 200 markets, and it must be started at storedeveloper.microsoft.com. — [Microsoft Learn: Free developer registration for individual developers](https://learn.microsoft.com/en-us/windows/apps/publish/whats-new-individual-developer); [Windows Developer Blog, 10 Sept 2025](https://blogs.windows.com/windowsdeveloper/2025/09/10/free-developer-registration-for-individual-developers-on-microsoft-store/)
- Store revenue: with your own commerce platform you keep 100% for non-game apps; with Microsoft's commerce the fee is 15% for apps and 12% for games. — [Microsoft Learn: Get started with Microsoft Store](https://learn.microsoft.com/en-us/windows/apps/publish/get-started)
- Electron in the Store: electron-builder can produce `.msix`/`.msixbundle`/`.msixupload` for Partner Center. With the EXE/MSI route, the installer must sit at a stable, unchanging URL and be signed with a Trusted Root CA certificate. — [electron-builder MSIX docs](https://www.electron.build/docs/msix/); [Microsoft Learn: MSI/EXE package requirements](https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/app-package-requirements)
- winget: the winget-pkgs repository has no code-signing rule. Unsigned installers are accepted, but the validation pipeline runs SmartScreen and Defender checks, and an unknown publisher may be flagged. — [winget-pkgs PR discussions (secondary)](https://github.com/microsoft/winget-pkgs/pull/443240); [Inside winget (secondary)](https://nicolasuter.medium.com/inside-windows-package-manager-winget-c8c05afcc28e)

### Inferences
- Cheapest clean Windows path for a Spanish individual: Microsoft Store with MSIX (free account, free signing, no SmartScreen warnings, and own payment allowed at 0% for a non-game app). For direct .exe downloads, the options are an OV certificate or the Certum open-source cloud certificate, renewed roughly yearly under the 460-day cap, or SignPath if fully open source. SignPath and Certum OSS both need a genuinely open-source project. SignPath also forbids commercial dual-licensing and puts "SignPath Foundation" as publisher.
- If the developer later forms a company (sociedad) in the EU, Azure Artifact Signing becomes available at about US$9.99/month.
- No signing option gives instant SmartScreen trust any more. Reputation builds from consistent signed releases.

### Gaps
- Not confirmed whether Certum's Open Source certificate can be used for a project that also sells paid or closed builds. Its eligibility terms live on a separate support page that wasn't fetched.
- No primary Microsoft source retrieved on whether Store submissions under the free individual flow can sell paid apps or IAP straight away, or whether a payout/tax profile is needed. This is likely, but unverified.
- winget's SmartScreen-check details come from community and secondary sources, not official docs.

---

## 5. Apple: fees, Small Business Program, notarization, EU DMA terms (from 1 Oct 2026), App Review constraints for a local-network photo app

### Takeaway
The Developer Program costs US$99/yr (99 € in Spain) and is required both for the App Store and for notarized Developer ID distribution of the macOS receiver outside the Mac App Store. Since macOS 15, users can't Control-click past an unnotarized app. New EU terms took effect 1 Oct 2026: App Store IAP 15% for Small Business Program members (26% standard); a 5% Core Technology Commission for alternative marketplaces and web distribution (which replaces the old per-install fee); web distribution limited to entities that pass financial-stability tests. A local-network iOS app needs the Local Network permission. Truly automatic background photo upload depends on iOS 26.1's PhotoKit background upload extension, which requires a hardcoded upload URL base and so doesn't fit a user-chosen LAN address.

### Cited Findings
- Fee: US$99 per membership year, charged as 99 € per year in Spain. Fee waivers apply only to nonprofits, accredited educational institutions and governments. — [Analytics Insight (secondary)](https://www.analyticsinsight.net/app-development/apple-developer-program-membership-costs-and-benefits); [Apple Developer Forums](https://developer.apple.com/forums/thread/746992)
- Notarization is required for Developer ID-signed software distributed outside the Mac App Store. It needs the hardened runtime, a Developer ID certificate and Program membership, and is done with `notarytool`. — [Apple: Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution). Notarization costs nothing extra for members. — [Apple Developer Forums](https://developer.apple.com/forums/thread/121113)
- macOS 15 Sequoia removed the Control-click Gatekeeper override. Users now have to use System Settings > Privacy & Security > "Open Anyway". — [Michael Tsai blog](https://mjtsai.com/blog/2024/07/05/sequoia-removes-gatekeeper-contextual-menu-override/); [iDownloadBlog](https://www.idownloadblog.com/2024/08/07/apple-macos-sequoia-gatekeeper-change-install-unsigned-apps-mac/)
- Mac App Store guideline 2.4.5: apps "must be appropriately sandboxed"; "packaged and submitted using technologies provided in Xcode; no third-party installers allowed"; "may not auto-launch or have other code run automatically at startup or login without consent"; "must use the Mac App Store to distribute updates". — [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- EU changes effective 1 Oct 2026:
  - App Store with Apple IAP: "26 percent" standard, "15 percent" for Small Business Program and other qualifying developers.
  - Alternative payment processing: 20% (10% for qualifying developers).
  - Link-outs to the web: 15% (10%).
  - Alternative marketplaces or web distribution: "a simple 5 percent commission on digital transactions" (the Core Technology Commission).
  - Every alternatively distributed app still goes through Notarization.
  — [Apple Newsroom, Aug 2026](https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/); [TechCrunch, 18 Aug 2026](https://techcrunch.com/2026/08/18/apple-overhauls-its-eu-app-store-fees-loosens-rules-for-alternative-app-stores/)
- Web distribution eligibility: you must meet one of these: "a moderate financial-stability bar as scored by Dun & Bradstreet"; be publicly traded; have venture funding; have completed a financial audit by a licensed accountant; or be a government, educational or nonprofit entity. — [Apple Newsroom, Aug 2026](https://www.apple.com/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/); [Apple: Getting started with Web Distribution in the EU](https://developer.apple.com/support/web-distribution-eu)
- The Core Technology Fee (per-install) was announced in June 2025 to be replaced by the CTC. — [RevenueCat](https://www.revenuecat.com/blog/growth/apple-eu-dma-update-june-2025)
- DSA trader on the App Store: individual traders must provide an address or P.O. Box (with documentation proving the link), a phone number and an email, all shown on the product page in the 27 EU states. If you declare non-trader status, "consumers in the EU will be informed that consumer rights… won't apply". — [Apple: Manage EU DSA trader requirements](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/). About 135,000 apps went inactive in EU storefronts around 18 Feb 2025 for missing trader status. — [TechCrunch](https://techcrunch.com/?p=2967719)
- Guidelines on money: 3.1.1, unlocking features "must use in-app purchase", and license keys and QR codes are banned; tipping the developer via IAP is allowed. 3.1.3(f): "Free apps acting as a stand-alone companion to a paid web based tool… do not need to use in-app purchase, provided there is no purchasing inside the app, or calls to action for purchase outside of the app." 5.1.1(i): "All apps must include a link to their privacy policy." 2.5.4: background services only "for their intended purposes: VoIP, audio playback, location, task completion, local notifications, etc." — [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- iOS Local Network permission: since iOS 14, discovering or connecting to LAN devices (Bonjour/mDNS, direct connections) triggers a user prompt and needs an `NSLocalNetworkUsageDescription` purpose string. Bonjour service types must be declared in Info.plist. — [Nil Coalescing](https://nilcoalescing.com/blog/GettingReadyForNewiOS14LocalNetworkPrivacyRestrictions/); [Apple Developer Forums: Local Network Privacy FAQ](https://developer.apple.com/forums/thread/663775)
- macOS 15 also added local-network privacy. Third-party apps or launch agents must ask the first time they browse the LAN; root launch daemons are exempt (see TN3179). — [Michael Tsai: Local Network Privacy on Sequoia](https://mjtsai.com/blog/2024/10/02/local-network-privacy-on-sequoia/); [Eclectic Light](https://eclecticlight.co/2025/03/10/manage-privacy-protection-for-network-devices-and-others/)
- iOS 26 BGContinuedProcessingTask lets a task the user started in the foreground (export, upload) keep running in the background with visible progress. — [WWDC25 "Finish tasks in the background"](https://developer.apple.com/videos/play/wwdc2025/227/)
- iOS 26.1 PhotoKit background upload extension (`PHBackgroundResourceUploadExtension`): "Apple forces developers to hardcode the URL that the photos will be uploaded to" (`BackgroundUploadURLBase` in Info.plist), and the HTTP body can carry only asset data, with no multipart fields. That makes it hard for self-hosted servers with user-configured addresses. Immich developers discussed 307-redirect workarounds. — [Immich discussion #23245](https://github.com/immich-app/immich/discussions/23245)

### Inferences
- For Pherry's macOS receiver: shipping outside the Mac App Store still needs the US$99/yr membership plus a Developer ID certificate and notarization. Without them, Sequoia users face the System Settings "Open Anyway" hurdle. The Mac App Store requires sandboxing, Store-only updates and consent for login items, which may clash with a background receiver that starts at login.
- For iOS: alternative EU distribution (marketplaces or web) is effectively closed to an individual without a D&B score or audit. The App Store with Small Business Program (15% EU IAP) is the practical route. Automatic background backup to a LAN PC is the weakest part. The 26.1 extension expects a fixed URL base, BGContinuedProcessingTask covers only user-started uploads, and other background work is limited by guideline 2.5.4.
- A free iOS companion to a paid desktop product would have to avoid any purchase calls to action in the app (3.1.3(f)). Unlocking features inside the iOS app requires IAP.

### Gaps
- No primary Apple page fetched confirming the 99 € Spain price (secondary only), or the current non-EU Small Business Program terms (15% under US$1M is the long-standing rule but wasn't re-verified here).
- Not verified whether `BackgroundUploadURLBase` accepts private IP or `.local` hosts, or whether App Review accepts a redirect-proxy workaround.
- No source on whether Electron apps pass Mac App Store sandbox review easily for a LAN server role (network.server entitlement).

---

## 6. Linux: AppImage, Flatpak/Flathub (payments/donations), Snap

### Takeaway
Flathub accepts proprietary apps if they are redistributable. Source-available apps must be built entirely from source (Electron exceptions are case-by-case), and permissions must be minimal, using portals. Flathub's own payments/donations system had not launched as of late 2025, and its October 2026 status is unconfirmed. Snap Store releases strictly confined snaps to stable without human review, but classic confinement needs manual approval. AppImage has no store gatekeeper (no source retrieved).

### Cited Findings
- Flathub: "all content hosted on Flathub must allow legal redistribution". "All source available submissions must be built entirely from source code." Exceptions for prebuilt binaries are "granted to well-known vendors on a case-by-case basis". Static permissions must be kept to "an absolute minimum", portals must be used, and there is no network access during builds. Domain verification uses `/.well-known/org.flathub.VerifiedApps.txt`. Voluntary donations are "excluded from the scope" of the monetization policy. — [Flathub docs: Requirements](https://docs.flathub.org/docs/for-app-authors/requirements)
- Flathub payments: in October 2024 Flathub staff said Flathub had incorporated as an LLC under the GNOME Foundation and planned to launch payments and donations within 12 months (Endless grant). Paid apps were not yet available. — [Flathub Discourse](https://discourse.flathub.org/t/when-are-paid-applications-supported/7757). In Nov 2025 a Flathub contributor wrote that payments are "not ready yet". — [Siosm's blog, Nov 2025](https://tim.siosm.fr/blog/2025/11/24/building-better-app-store-flathub/); [tracking issue](https://github.com/flathub-infra/website/issues/256)
- Snap: "Only snaps which use strict confinement can be released to the stable channel in the snap store with no human review". Classic confinement needs manual review and Store-team approval. Electron apps typically use strict confinement with interface plugs. — [Snapcraft docs: Reviewing classic confinement snaps](https://snapcraft.io/docs/reference/administration/reviewing-classic-confinement-snaps/); [electron-builder snap docs](https://www.electron.build/docs/snap/)

### Inferences
- Pherry's desktop receiver needs network access (listening on the LAN) and filesystem write access to a destination folder. On Flathub that means justifying `--share=network` and choosing a filesystem/portal strategy. On Snap, strict confinement with `network-bind` plus home/removable-media plugs should avoid classic review.
- Flathub can't currently be counted on as a monetization channel. Donation links in metainfo are allowed.

### Gaps
- Flathub payments/donations status as of Oct 2026 is unconfirmed; no 2026 source was found.
- No source retrieved on Snap Store developer account cost (believed free) or on AppImage distribution specifics (AppImageHub).

---

## 7. Spain/EU tax and legal basics for app income

### Takeaway
Spanish law sets no minimum income below which selling apps is exempt. What decides it is "habitualidad", and the Supreme Court has reaffirmed (Feb 2026) that earning under the SMI does not by itself exempt you from registering as autónomo (RETA). Registering with Hacienda (modelo 036) is needed for any economic activity. The 2026 autónomo social-security fee is €80/month under the tarifa plana for year 1, then €200–590/month by income bracket. Google and Apple act as merchant of record and handle consumer VAT, but the developer then invoices Google Ireland or Apple as an intra-EU B2B service, which means joining the ROI register and filing modelo 349. Selling direct through Paddle or Lemon Squeezy (MoR) avoids OSS; Stripe alone doesn't. Free-amount donations are likely not subject to IVA, but regular donation income is treated as activity income. Stores require a privacy policy even when no data is collected. A website with economic activity needs an LSSI legal notice (name, NIF, address). The EU Cyber Resilience Act's reporting duty began 11 Sept 2026 for commercial products.

### Cited Findings
**Autónomo / habitualidad**
- STS 162/2026 of 16 Feb 2026: earning below the SMI "does not automatically exclude" habitualidad or the duty to register in RETA. Income level is one indicator among several, never the only factor. STS 941/2025 (10 July 2025) analyzed the same question. For pensioners, the SMI is the real threshold (net income). — [idealista/news, Dec 2025](https://www.idealista.com/news/fiscalidad/2025/12/16/876509-autonomos-el-supremo-aclara-como-influyen-los-ingresos-inferiores-al-smi-en-la-obligacion-de); [Iberley](https://www.iberley.es/noticias/el-ts-aclara-ingresos-smi-alta-reta-autonomos-pensionistas-35716); [Consultoría Bosch](https://consultoriabosch.com/es/noticia/sentencia-habitualidad-autonomos/); [BOE legal yearbook article](https://www.boe.es/biblioteca_juridica/anuarios_derecho/articulo.php?id=ANU-L-2026-00000003346)
- Selling apps is a business activity. There is no legal turnover threshold that exempts you from registering, and habitualidad decides. The first step is modelo 036 with the AEAT, which can be filed up to 60 days before starting. — [EmprenderLowCost, 2026](https://emprenderlowcost.com/blog/autonomos/cuando-es-obligatorio-darse-de-alta-autonomo); [e-autonomos](https://e-autonomos.es/los-costes-de-vender-tu-app); [Allges](https://allges.es/conoce-las-obligaciones-fiscales-al-vender-online/)
- 2026 autónomo fees: tarifa plana €80/month for the first 12 months, extendable for another 12 if net income is below the SMI. Otherwise 15 brackets from €200/month (net income ≤ €670) to €590/month (> €6,000/month). The bracket can be changed up to six times a year. — [Infoautónomos](https://www.infoautonomos.com/seguridad-social/cuota-de-autonomos-cuanto-se-paga/); [Taxfix](https://taxfix.com/es-es/autonomos/nuevos-autonomos/tarifa-plana-de-autonomos/); [Verifacturamos](https://verifacturamos.com/cuota-autonomos-2026-tramos)
- IRPF: you pay 20% of net profit (income without IVA minus deductible expenses) every quarter (modelo 130). — [e-autonomos](https://e-autonomos.es/los-costes-de-vender-tu-app); [Xataka Android](https://www.xatakandroid.com/play-store/como-se-declaran-en-hacienda-la-venta-de-aplicaciones-en-google-play)
- VeriFactu (certified invoicing software) becomes mandatory for autónomos on 1 July 2027 under Real Decreto-ley 15/2025 (second postponement). It is not yet in force. — [Infoautónomos](https://www.infoautonomos.com/blog/verifactu-cuando-es-obligatorio-a-quien-afecta/)

**IVA / merchant of record**
- On Google Play, Google determines, charges and remits VAT for EU customers who pay through Play Billing. — [Play Console Help: Tax rates and VAT](https://support.google.com/googleplay/android-developer/answer/138000?hl=en)
- Google pays EU developers through Google Commerce Limited (Ireland). Income invoiced to Google Ireland is invoiced without VAT, so you must join the ROI (Registro de Operadores Intracomunitarios) and file modelo 349 each quarter. — [AsesoraEmprende](https://asesoraemprende.com/que-hacer-si-recibes-un-pago-de-google/); [Alonso Ruibal](https://www.alonsoruibal.com/vender-en-google-play-desde-espana/); [Wikidata: Google Commerce Limited](https://www.wikidata.org/wiki/Q129177141)
- Selling direct to EU consumers: under €10,000 a year of cross-border B2C sales, Spanish VAT applies. Above that, the buyer's country VAT applies through OSS (register with modelo 035, file modelo 369 quarterly). With a merchant of record such as Paddle or Lemon Squeezy, the MoR handles VAT, no OSS is needed, and you declare the B2B sale to the MoR. — [Zerogest, May 2026](https://zerogest.es/blog/facturacion/iva-oss-ventanilla-unica-vender-ue)
- Paddle and Lemon Squeezy both charge 5% + 50¢ per transaction. — [Dodo Payments comparison (secondary, competitor)](https://dodopayments.com/blogs/paddle-vs-lemon-squeezy)

**Donations (GitHub Sponsors, Ko-fi, Patreon)**
- Voluntary donations of a free amount with nothing agreed in return are not subject to IVA (CJEU Tolsma case; DGT ruling V1895-24). When the activity is habitual, recurring monetized income (subscriptions, donations) is still an economic activity that requires registering with Hacienda (036) and RETA. — [Gestoría 24/7, 2026](https://gestoria247.com/blog/impuestos-streamer-twitch-espana-2026)
- "Aunque lo llames 'donación', Hacienda lo ve como ingreso profesional" (even if you call it a donation, Hacienda sees it as professional income), so it is taxed as an economic activity and invoiced. — [Club Asesor Fiscal](https://clubasesorfiscal.com/cobros-por-onlyfans-ko-fi-o-buymeacoffee-que-hacer-si-es-puntual/)
- Reward-based crowdfunding (Patreon-style) is taxed as rendimientos de actividades económicas (business income). — [TaxDown, 2026](https://taxdown.es/blog/crowdfunding-fiscalidad-micromecenazgo). Pure gifts to an individual are taxed under the Impuesto sobre Sucesiones y Donaciones (modelo 651, within 30 days). — [TaxDown: Donaciones](https://taxdown.es/informacion-impuestos/donaciones)
- If something is given in return (a product or perk), IVA applies. — [SuperContable](https://www.supercontable.com/boletin/C/articulos/fiscalidad_impuestos_onlyfans_patreon_plataformas_streaming_video_online.html)

**Privacy / consumer / web legal**
- Google Play: all apps must complete the Data safety form and provide a privacy policy, even if they collect no data. — [Play Console Help](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en)
- Apple: "All apps must include a link to their privacy policy" (5.1.1(i)). — [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- LSSI-CE art. 10: a website with economic activity must publish the owner's name, address, email and NIF. Failing to publish this is a minor ("leve") infringement, fined up to €30,000. — [Legiscope](https://www.legiscope.com/blog/modelo-aviso-legal-web.html); [Certix LSSI guide](https://certix.es/noticias/normativa/lssice-ley-servicios-sociedad-informacion-guia-completa/)
- DSA trader status (both stores) publishes the trader's address, phone and email in the EU, and revenue generation and VAT registration count toward trader status. — [Apple DSA help](https://developer.apple.com/help/app-store-connect/manage-compliance-information/manage-european-union-digital-services-act-trader-requirements/)

**EU Cyber Resilience Act**
- From 11 Sept 2026, manufacturers must report actively exploited vulnerabilities and severe incidents: an early warning within 24 hours, a notification within 72 hours, and a final report within 14 days of a fix being available. Reports go through ENISA's Single Reporting Platform. — [European Commission: CRA reporting obligations](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting)
- Open-source software supplied outside a commercial activity is exempt. Monetization (premium versions, paid support, and in some cases donations) creates obligations. — [Patchstack CRA guide (secondary)](https://patchstack.com/whitepaper/cyber-resilience-act-checklist/); [LPI](https://www.lpi.org/blog/2025/09/09/the-cyber-resilience-act-and-open-source/)

### Inferences
- Minimum compliance once Pherry earns anything regularly (store sales, IAP or recurring donations):
  1. Alta censal with modelo 036 (IAE epigraph for software), including ROI registration if paid by Google Ireland or Apple's Irish entity.
  2. RETA registration (€80/month tarifa plana in year 1).
  3. Quarterly modelo 130 and modelo 303 (store payouts declared as intra-EU services not subject to Spanish VAT) plus modelo 349.
  4. Annual IRPF return.
  5. Privacy policy.
  6. LSSI legal notice on the website.
  7. DSA trader declaration in the stores.
  8. CRA vulnerability-reporting readiness.
- Occasional one-off donations without perks are the grey zone. The Feb 2026 Supreme Court line means low income alone is no safe harbour, so a gestoría should confirm before monetizing.
- Selling desktop licenses directly through a MoR (Paddle or Lemon Squeezy) keeps VAT simple: one B2B invoice to the MoR. Using Stripe directly would require OSS registration once EU cross-border B2C sales pass €10,000, and Spanish 21% IVA below that.
- Apple (Apple Distribution International, Ireland) and Microsoft payouts likely follow the same intra-EU B2B pattern as Google Ireland, but this was not verified here.

### Gaps
- No primary AEAT or Seguridad Social page was fetched. Spanish tax points rely on gestoría blogs and legal news (2025–2026).
- Not verified: which Apple and Microsoft legal entities pay Spanish developers (and so the IVA/349 treatment). Paddle's paying entity (UK Paddle.com Market Ltd vs an EU entity) is also unclear; one secondary source says "Paddle BV".
- Not researched: whether Spain applies the EU SME VAT exemption scheme (in force EU-wide since 1 Jan 2025) to small domestic sellers. Spain historically has no general VAT franchise threshold.
- Not verified: the CRA's main obligations start date (believed 11 Dec 2027) and whether store-distributed mobile apps fall clearly within "products with digital elements".
- No authoritative DGT ruling found specifically on GitHub Sponsors or Ko-fi income for software developers.
