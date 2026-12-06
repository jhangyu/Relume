# vivo install-scan research (2026-11-20)

**Verdict:** web research only (nothing ran on the phone). Device: vivo V2507A, OriginOS 6, Android 16, China ROM. The goal was to stop or skip the vivo pre-install scan and its "enhanced scan" prompt. No source confirms a working method on OriginOS 5/6. The documented off-switches (安全守护, 应用安全验证, 禁止安装恶意应用, i管家 外部来源应用检查) date from OriginOS 1–4 or are undated. One recent report says they are not enough on OriginOS 5. ADB disable/uninstall of `com.iqoo.secure`, network cutting, root, Device Owner, and Google-layer settings all have no evidence of stopping the scan. The wording "增强扫描 / 更安全的扫描" appears in no source. Next step: on-device checks (see end). All items below are unverified on OriginOS 6 unless stated.

## Official settings toggles
- 设置 > 安全与隐私 > 更多安全设置 > 应用安装: 安全守护 (off), 禁止安装恶意应用 (off), 应用安全验证 / 安装时进行临时身份验证 (off). Source: vivo FAQs `https://www.vivo.com.cn/service/questions/all?categoryId=155&questionId=1257` (undated, "some system versions"), `...categoryId=155&questionId=1246`, `...categoryId=170&questionId=1835`, and OriginOS 4 post `https://bbs.vivo.com.cn/newbbs/thread/37008392`.
- i管家: 外部来源应用检查; 安全检测 > gear > 自动化检测 / 联网安全检测 off; 病毒查杀 > top-right > auto scan off. Sources are ZOL and Baidu answers (summaries only). ZOL says the unknown-source risk prompt still appears and i管家 updates may re-enable the switch (single anecdote). One Zhihu answer says the check cannot be turned off.
- Counter-evidence: GitHub DSH-APP/DSHA#234 (2026-11-08, X200 Pro, OriginOS 5, Android 15): install still blocked ("未备案 / 缺乏开发者证书") with 安全守护 off, airplane mode, and unknown-app permission granted. Single report. It points to a local check independent of 安全守护 and the network.
- No source says a toggle survives reboot or update. No source documents vivo removing a toggle.

## i管家 / packageinstaller / safecenter (who owns the scan)
- Package names: `com.iqoo.secure` = i管家 (this phone has it, updated copy 9.3.20.0 over `/system/custom/app/IqooSecure`); `com.vivo.safecenter` = 安全中心. Do not use `com.vivo.imanager` (gadgetstouse, global ROM name).
- Which of i管家 / `com.android.packageinstaller` / `com.vivo.safecenter` shows the scan: not established by any source.
- Auto-update of system apps: both must be off — vivo 应用商店 > 我的 > 设置 > 应用更新设置 > 自动更新 off, and 设置 > 快捷与辅助 > 无障碍 > 系统应用WLAN自更新 off (Funtouch-era wording, ZOL summary). Side effect: scan engine and definitions stop updating.
- Cheapest identification: read the nag dialog wording and the owning app/icon on the phone.

## ADB without root
- No source shows an ADB disable or uninstall stopping the scan on OriginOS 4–6. No OriginOS 5/6 ADB report exists.
- `pm disable-user --user 0 com.iqoo.secure` was refused on a vivo S9e: `SecurityException: Cannot disable com.iqoo.secure no root permission` (`https://www.v2ex.com/t/884567`, 2022, single anecdote). `pm uninstall -k --user 0 <pkg>` is listed by debloat guides (CSDN, XDA, gist) with no effect notes. Protected apps may fail with `DELETE_FAILED_USER_RESTRICTED`. Side effects reported: net-speed indicator lost, one factory reset after uninstall.
- Reversal: `adb shell pm enable <pkg>`; `adb shell cmd package install-existing --user 0 <pkg>`; last resort factory reset.
- Google verifier keys (`verifier_verify_adb_installs`, `package_verifier_enable`) control Google's verifier, not vivo's scan. No vivo settings key was found. Suggested discovery: diff `settings list secure/global/system` before and after toggling the UI option.
- Do not touch (conservative, mostly unsourced): `com.android.packageinstaller`, `com.vivo.permissionmanager`, `com.vivo.safecenter`, `com.vivo.daemonService`, `com.vivo.cipherchain`, `com.vivo.sps`, `com.vivo.pem`/`epm`, `com.android.keychain`, `com.vivo.setupwizard`, `com.bbk.updater`. CSDN (2020) also lists `com.vivo.upslide`, `com.vivo.vtouch`, `com.vivo.fingerprint` as essential. Not retrieved: UAD `uad_lists.json` vivo ratings (grep locally).

## Alternative install paths
- `adb install` from a PC still shows vivo's "not passed security check, 继续安装" page, and sometimes asks for a vivo-account password (4 CN write-ups, 2020–2023). Reinstalling an existing app usually needs only the tap. `Get install_switch_flag: 1` can appear (CSDN Q&A).
- Developer options toggle "安装通过USB验证的应用" (S20, OriginOS 5): one post says ON skips the scanner; another says newer OriginOS removed it. Contradictory, settle on the phone.
- Shizuku / InstallerX Revived / session installs: no vivo report. Likely the same PackageInstaller path as `adb install` (inference). Replacing the default installer is reported "very hard" on OriginOS (InstallerX Revived #920 shows a lock that is not applied on RedMagic OS).
- Wireless debugging + Shizuku: restart after every reboot. Android 16 reports of "not ready" exist (dsh-Go #891).
- Cheapest check: install one test APK via the companion ADB path and via Shizuku and compare prompts.

## Network cut
- vivo's own network control cannot restrict i管家 (official: `https://www.vivo.com.cn/service/questions/all?categoryId=171&questionId=1507`).
- No vivo scan domains were found. The only list (`miav-cse.avlyun.com` etc.) is Xiaomi-only, do not assume it applies. To get vivo domains, capture them (router DNS log, AdGuard Home, PCAPdroid).
- Install blocking still happens offline (DSHA#234, one anecdote). Whether the "enhanced scan" prompt appears offline: unknown.
- VPN firewalls (NetGuard) are unreliable for system UIDs; whether `com.iqoo.secure` can be caught: untested. DNS-level block is the only UID-independent route, unproven for vivo.

## Google layer (Play Protect, verifier, developer verification)
- Play Protect toggles: Play Store > Play Protect > Settings: "Scan apps with Play Protect", "Improve harmful app detection" (`https://support.google.com/android/answer/2812853`). Real-time code-level scan prompt for unknown apps: `https://developers.google.com/android/play-protect/client-protections` (rolled out first in India; no China statement). Turning off only "Improve" does not stop scanning. Turning Play Protect off does not touch vivo's scanner (inference).
- Discriminator: the dialog's owning package, `com.google.android.gms` (Play Protect) vs vivo/i管家 (not checked).
- AOSP keys: `package_verifier_enable`, `verifier_verify_adb_installs`, `verifier_setting_visible` (secondary sources). Android 15/16 behaviour unverified. `package_verifier_user_consent` unconfirmed.
- Android developer verification (`https://developer.android.com/developer-verification`): enforcement from 2026-09-30 only in Brazil, Indonesia, Singapore, Thailand for participating stores; global in 2027; ADB installs exempt. It does not explain the vivo prompts. Whether it applies to a China ROM: unknown.

## Root / Device Owner
- No official bootloader unlock for vivo/iQOO. The X300 Pro (OriginOS 6) guide says it cannot be unlocked. Old unofficial scripts (`fastboot bbk unlock_vivo`, EDL) are not shown to work on OriginOS 6. No public root exploit found (the exploit search was refused by the tool, so unverified). No Xposed/LSPosed module that removes the install check was found, and LSPosed needs root. Not recommended: no viable route.
- `dpm set-device-owner`: usual error is "already some accounts" (remove accounts and extra users). On a vivo Y400 it failed with `onCommand block shell` even with no accounts (warleysr/dechainer#43, closed Sep 2026, no fix). vivo 原子隐私系统 (UserId 666) is reported to block it (single post). Probably blocked on OriginOS 6, and unlikely to bypass the scan (unverified).
- Shizuku via wireless debugging works on OriginOS (originos-toolkit, 39 reversible tweaks). Whether any tweak disables the install scan: not shown.

## Community survey
- Search coverage was poor (US-only tool; Coolapk, Xiaohongshu, Bilibili, Tieba, Reddit, XDA threads on OriginOS 6 not reachable). No vivo statement about a "stricter" check.
- Anecdotes: offline or file-manager install "usually goes through" (old, undated); V2EX 2025-07-17 `https://v2ex.com/t/1145825` says vivo still installs with an extra warning layer, with workarounds (go offline, freeze installer or 手机管家, "Cross Profile Test App") unverified. A Sina summary says OriginOS 6 keeps 安全守护 and 简易模式 2.0 blocks external installs by default (link deleted, unverified).

## Suggested on-device checks (not done)
1. Read the nag dialog text and owning app (i管家 / 安全中心 / Play Protect).
2. Check 设置 > 安全与隐私 > 更多安全设置 > 应用安装 and i管家 settings for the toggles above.
3. Check Developer options for "安装通过USB验证的应用".
4. Compare prompts for `adb install` vs Shizuku install of one test APK.
