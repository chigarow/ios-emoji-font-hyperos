# iOS Emoji Font for Xiaomi HyperOS

One TTF gives a Xiaomi phone Apple-style emoji with healthy link underlines, without root. Two installation methods are supported: zFont 3 and a store-font cache swap through the Themes app. Tested on Mi 10 (HyperOS 1, Android 13) and Xiaomi 17 (HyperOS 4, Android 17), Global IDXM region.

> [!NOTE]
> This is an emoji-only theme font. System text, including Latin text and digits, intentionally falls back to the installed MiSans font.

## The Problem

An iOS-style emoji font placed directly in the theme font slot can break link underlines in any app that renders hyperlinks (WhatsApp, Telegram, browsers, chat and note apps, and most other major apps). The underline overlaps the text, and digits and spacing may look wrong.

The root cause is recorded in the font tables and verified against Skia and FreeType source:

- Apple-derived emoji fonts commonly set `post.underlinePosition` to `-1244` at `upem 2048`, about `-60.7%` of the em. Healthy text fonts are closer to `-7.3%`.
- Skia passes this value through without clamping.
- Some Apple-derived emoji fonts also map ASCII space, digits, `#`, and `*` with unusually large advances.
- The theme slot font is first in Android font fallback. Its space and digit metrics can therefore win over system text.

Store-bought "iOS emoji" fonts have shown the same problem. One tested store font was byte-identical to stock Noto Color Emoji and had the same underline metrics.

## The Fix: This Font

`MiSansText-iOSEmoji-v5.ttf` is an emoji-only bitmap font.

```text
SHA-256: ea98cdb3e4a7b0e886d15cdaadfa276bf45c9202c34275fb2297a79e1c646ca0
Size:    35,321,932 bytes
```

What it contains:

- iOS 26.4 color emoji bitmaps using CBDT/CBLC, with one 109-pixel PNG strike.
- `upem 2048`.
- A cmap purged of 13 ASCII codepoints: `0x20`, `0x23`, `0x2A`, and `0x30` through `0x39`. Text therefore falls back to system MiSans instead of using this font.
- `post.underlinePosition = -154` and `post.underlineThickness = 102`, scaled from MiSans values `-75` and `50` at `upem 1000`.
- hhea and OS/2 vertical metrics matched to MiSans, with `usWeightClass 400`.

> [!WARNING]
> Keycap emoji such as `1️⃣` render as plain digits. This is an intentional trade-off of the ASCII purge.

A useful discriminator is the face with bags under eyes, `U+1FAE9` (`🫩`). If it renders correctly, the active set includes the newer iOS emoji artwork.

## Hard Constraints

1. A single TTF cannot provide both scalable text and color emoji on Android 13+. FreeType clears the scalable flag whenever CBLC or CBDT table tags exist (`src/sfnt/sfobjs.c`). The stable design is therefore an emoji-only slot font plus system text fallback.
2. The slot font is first in Minikin fallback. It must not map characters that normal text needs.
3. Themes apply is a blind byte copy. It does not validate parsing or integrity. A successful apply toast is not proof that the intended font landed.
4. Telegram can render its own bundled Apple emoji assets. Verify on system surfaces such as the Gboard emoji grid, Instagram, and system UI instead of relying on Telegram alone.
5. `adb shell` cannot write `/data/system/theme/fonts` on these user builds because of SELinux. User-level apps can still write the Themes app's Android/data cache through FUSE.
6. On Xiaomi 17 (HyperOS 4) the font survived reboots and a major OTA from HyperOS 3 to 4, then reverted on its own after a few days (user-reported; developer options stayed off after installation, so not captured with adb). Do not assume any build is exempt from reversion.
7. On Mi 10 (HyperOS 1) MIUI revalidates the theme font slot on a repeating ~2-hour `CHECK_TIME_UP` broadcast; when the slot font fails DRM validation the slot is wiped. With Zyper active the broadcast is aborted; without it, re-apply the theme after a wipe.

## Quick Start

1. Download `MiSansText-iOSEmoji-v5.ttf` from this repository.
2. Confirm its hash:

```bash
shasum -a 256 MiSansText-iOSEmoji-v5.ttf
```

Expected output:

```text
ea98cdb3e4a7b0e886d15cdaadfa276bf45c9202c34275fb2297a79e1c646ca0  MiSansText-iOSEmoji-v5.ttf
```

3. Use one of the installation methods below. Both tested builds can revert the font on their own: Zyper is required on Mi 10 (HyperOS 1) and recommended on Xiaomi 17 (HyperOS 4), where the font has held for over 24 hours with it (user-verified; see Keeping the Font Applied: Zyper).
4. Check the active slot hash and perform the visual verification described later.

## Method 1: zFont 3

This is the simplest method.

Install [zFont 3 from Google Play](https://play.google.com/store/apps/details?id=com.htetznaing.zfont2) (developer: Khun Htetz Naing). For the apply step, zFont 3 needs a file handler: [Shizuku Next](https://github.com/rushiranpise/Shizuku-Next/releases) (actively maintained fork; also works with [official Shizuku](https://shizuku.rikka.app/)). Start Shizuku through Wireless debugging pairing, then in zFont 3 open Settings > File Handler > Shizuku and grant the prompt (per the official guide at zfont.app/filehandler/shizuku). Turn Shizuku and developer options off after installing.

1. Enable Developer options: open **Settings > About phone**, tap the OS version until developer mode is enabled. Then open **Settings > Additional settings > Developer options** and enable USB debugging and Wireless debugging.

> [!NOTE]
> Some banking applications react to developer mode or debugging. Disable developer options after installation if needed.

2. Pair and connect wireless ADB from the computer:

```bash
adb pair <ip:port> <pairing-code>
adb connect <ip:port>
adb devices -l
```

3. Copy the font to the phone's Download folder:

```bash
adb push MiSansText-iOSEmoji-v5.ttf /sdcard/Download/
```

4. Open **zFont 3 > Local import**, select the TTF, choose the **FONT** category rather than the emoji category, and tap apply. When the **Choose a Method** dialog appears, pick **Method 4 - Apply with new method**; the developer recommends Method 4 for Xiaomi users whose fonts revert after a few hours. It applied the font on Global HyperOS 1 and HyperOS 4 in our tests; both tested builds can revert on their own (see Keeping the Font Applied: Zyper). Follow its prompts; a Mi Account prompt may appear on Global builds.

5. Verify the result using the checks below.

6. To revert, use **zFont 3 > Reset Font**, or apply MiSans or Default from the Themes app.

## Method 2: Themes Store-Font Wrapper Swap

This method uses the Themes app without requiring zFont.

The Themes app stores free fonts as `.mrc` cache files. These are bare TTF bytes. The procedure is:

1. In Themes, download a free font whose preview letterforms are visually distinct from MiSans. You must be able to tell whether the wrapper font or the real font is active. Do not identify the wrapper by download order; downloads made close together can have the same timestamp.
2. Connect to the phone with ADB and locate the wrapper cache entry:

```text
/storage/emulated/0/Android/data/com.android.thememanager/files/MIUI/theme/.data/content/fonts/<uuid>.mrc
```

3. Back up the wrapper before changing it:

```bash
adb pull /storage/emulated/0/Android/data/com.android.thememanager/files/MIUI/theme/.data/content/fonts/<uuid>.mrc wrapper-pristine.mrc
shasum -a 256 wrapper-pristine.mrc
```

4. Replace that cache entry with the TTF:

```bash
adb push MiSansText-iOSEmoji-v5.ttf /storage/emulated/0/Android/data/com.android.thememanager/files/MIUI/theme/.data/content/fonts/<uuid>.mrc
```

5. Stop the Themes process so it does not retain stale cache data:

```bash
adb shell chmod 644 /storage/emulated/0/Android/data/com.android.thememanager/files/MIUI/theme/.data/content/fonts/<uuid>.mrc
adb shell am force-stop com.android.thememanager
```

6. Open Themes and apply the wrapper entry. This can work offline because entitlement checks are local.

7. Verify the slot hash and perform the visual checks below.

To recover, re-apply any valid theme entry such as MiSans or Default. Restore the wrapper backup only if you also want the original wrapper font back.

On both tested builds the applied font can revert; keep Zyper active (required on Mi 10; recommended on Xiaomi 17; see Keeping the Font Applied: Zyper).

> [!IMPORTANT]
> Always verify the active slot after applying. The Themes success toast alone is not reliable evidence.

## Keeping the Font Applied: Zyper (when the font reverts)

Zyper is not an installation method. It is a companion app that keeps an applied theme font from being wiped. It is required on Mi 10 (HyperOS 1) and recommended on Xiaomi 17 (HyperOS 4), where the font has held for over 24 hours with it (user-verified). It needs no developer options or ADB.

On Mi 10 (HyperOS 1) MIUI runs a repeating ~2-hour alarm broadcast (`miui.intent.action.CHECK_TIME_UP`). When the slot font fails theme-rights validation, `ThemeReceiver` resets the theme and wipes `/data/system/theme/fonts/`; emoji fall back to stock Noto Color Emoji.

[Zyper: for HyperOS & MIUI](https://play.google.com/store/apps/details?id=com.htetz.zyper) by Khun Htetz Naing (same developer as zFont 3, package `com.htetz.zyper`) runs a foreground service that aborts that broadcast, so the sweep never runs.

Verified on Mi 10 (HyperOS 1, Android 13): with Zyper active, four consecutive broadcasts over ~6 hours were aborted (`ZyperLogger: Aborted - Success`) and the slot file kept the v5 bytes (slot SHA-1 `10197cdc...`, matching `MiSansText-iOSEmoji-v5.ttf`, SHA-256 `ea98cdb3...`).

User-reported: Xiaomi 17 (HyperOS 4) also reverted the applied font on its own after a few days, after surviving reboots and a HyperOS 3 to 4 OTA. Its mechanism was not captured because developer options stayed off after installation. After Zyper was enabled and the theme re-applied, the font has stayed applied for over 24 hours (user-verified; not captured with adb).

Setup:

1. Install Zyper from Google Play.
2. Open the app and complete its checklist: Notifications allowed, Battery optimization off (unrestricted/whitelisted), Autostart enabled.
3. Confirm the app shows Active and the "Zyper is active" notification stays in the shade.

Notes:

- Do not press "Apply MTZ" inside Zyper. It is an optional shortcut for newer Themes builds only; on HyperOS 1 it force-closes the app because it launches `com.android.thememanager/.ApplyThemeForScreenshot`, an activity missing on that build (`ActivityNotFoundException`). Apply themes in the Themes app as usual.
- Zyper has held for over 24 hours on Xiaomi 17 (see above), although its mechanism there was not captured. Do not assume any build is exempt from reversion.
- If the service is killed (force stop, reboot without autostart, battery optimization), the next broadcast wipes the slot. First make Zyper Active again (complete the checklist, confirm the notification), then re-apply the theme in Themes, then re-check the slot hash.
- Checks: `adb shell dumpsys activity services com.htetz.zyper` should list `ZyperService` with `isForeground=true`; `adb shell dumpsys deviceidle whitelist | grep zyper` should list `user,com.htetz.zyper`.

## Coding-Agent Runbook

Use this deterministic sequence when automating installation.

**Preflight**

- ADB is available.
- Wireless debugging is enabled and paired.
- The TTF hash is `ea98cdb3e4a7b0e886d15cdaadfa276bf45c9202c34275fb2297a79e1c646ca0`.
- On both tested builds (Mi 10 HyperOS 1, Xiaomi 17 HyperOS 4), set up Zyper before applying (required on Mi 10; recommended on Xiaomi 17, where the font has held for over 24 hours with it, user-verified): install Zyper from Google Play, ask the user to complete its checklist, then confirm `adb shell dumpsys activity services com.htetz.zyper` lists `ZyperService` with `isForeground=true` and `adb shell dumpsys deviceidle whitelist | grep zyper` lists `user,com.htetz.zyper`.

**Steps and pass criteria**

1. Run `adb devices -l`. Confirm exactly one target device, or pin every command with `-s <serial>`.
2. Record the baseline slot and back it up:

```bash
adb shell sha256sum /data/system/theme/fonts/Roboto-Regular.ttf
adb pull /data/system/theme/fonts/Roboto-Regular.ttf baseline-slot.ttf
```

3. Inventory the Themes cache. Hash every `.mrc` entry and identify the wrapper by its download and visual identity:

```bash
adb shell ls -la /storage/emulated/0/Android/data/com.android.thememanager/files/MIUI/theme/.data/content/fonts/
adb shell sha256sum /storage/emulated/0/Android/data/com.android.thememanager/files/MIUI/theme/.data/content/fonts/*.mrc
```

If a Themes UI entry has no cache file, applying it may trigger a re-download that overwrites swapped bytes. Download its content first.

4. Pull and hash the wrapper backup. Verify it before editing.
5. Push the TTF over the wrapper cache entry. Read the resulting SHA-256 and stop if it does not match the TTF hash.
6. Run the `chmod` and force-stop commands from Method 2, then re-read the cache SHA-256.
7. Ask the user to apply the wrapper entry in Themes. Do not treat the success toast as proof.
8. Verify the slot hash. Then check the visual gates:

```bash
adb shell sha256sum /data/system/theme/fonts/Roboto-Regular.ttf
```

The slot hash must equal `ea98cdb3e4a7b0e886d15cdaadfa276bf45c9202c34275fb2297a79e1c646ca0`. Also confirm Apple-style emoji in the Gboard emoji grid, a link underline below rather than through text in any hyperlink-rendering app, and normal-width digits.

9. Re-check the slot after a two-hour soak and after one reboot. On both tested builds, keep the Zyper service active through the soak and the reboot (on Xiaomi 17 the font has held over 24 hours with it, user-verified).

**Optional negative test**

Replace the wrapper with one megabyte of random bytes, apply it, and observe whether Themes reports success while the slot contains garbage. The system should degrade safely: text falls back to MiSans and emoji to Noto. Restore the wrapper by applying a valid theme entry.

**Gotchas**

- Identify the wrapper visually, not by timestamp.
- Pin ADB serials when more than one device is connected.
- A `chmod` command can exit successfully while the listing still shows `rw-rw----`; this is harmless.
- If the ADB connection is lost during a cache swap, stop. Do not mutate anything until the connection is restored.
- In zFont 3 on Xiaomi, the developer recommends Method 4 (Apply with new method) when fonts revert after a few hours; Shizuku is the recommended file handler (zfont.app/filehandler/shizuku).
- Cache UUIDs are device-specific. Never copy a UUID from another device.
- Keep Zyper active on builds where the font reverts (required on Mi 10, recommended on Xiaomi 17): foreground service, battery whitelist, autostart. Never tap "Apply MTZ" in Zyper; it crashes on HyperOS 1.

## Verification and Rollback

The authoritative check is the active slot file:

```bash
adb shell sha256sum /data/system/theme/fonts/Roboto-Regular.ttf
```

For this release, expect:

```text
ea98cdb3e4a7b0e886d15cdaadfa276bf45c9202c34275fb2297a79e1c646ca0
```

Visual checks:

- Gboard's emoji grid uses the Apple-style bitmap set.
- Link underlines sit below the text, not through it, in any app that renders hyperlinks (WhatsApp, Telegram, browsers, and similar).
- Digits use normal text width and render through system MiSans.

Rollback is one theme apply away. Apply MiSans or Default in Themes to restore the original slot font. If you kept the wrapper backup, restore those cache bytes as well.

## FAQ

**Why do other iOS fonts break underlines?**

Apple-derived fonts often carry the extreme `post.underlinePosition` value described above, and the Android text stack does not clamp it for this theme path.

**Is the installation permanent?**

Not by itself. Mi 10 (HyperOS 1) wipes the theme font slot on a repeating ~2-hour `CHECK_TIME_UP` broadcast unless Zyper is active to abort it. The Xiaomi 17 (HyperOS 4) also reverted on its own after a few days. Its mechanism was not captured, but with Zyper enabled the font has held for over 24 hours (user-verified). Re-verify the slot after updates and reboots.

**Is root required?**

No. Both methods operate in user space.

**Can text and emoji share one TTF on modern Android?**

Not reliably on Android 13+. The FreeType CBLC/CBDT rule disables scalable outlines, while Android's theme fallback expects the slot font to be text-safe. An emoji-only slot font with system MiSans fallback is the stable design.

**Will banking apps complain?**

They may react to developer mode or USB debugging rather than the font itself. Disable developer options after installation.

**Does Telegram prove the emoji font works?**

No. Telegram can use its own bundled emoji assets. Use the Gboard emoji grid and system applications as additional checks.

## Credits

- Apple iOS 26.4 emoji bitmaps via the MFFMEmoji Magisk module font community build.
- MiSans metrics from Xiaomi's MiSans VF 230601.
- Underline mechanism research from Skia `SkFontHost_FreeType.cpp` and FreeType `sfobjs.c` source audits.
- zFont 3 and Zyper by Khun Htetz Naing (play.google.com/store/apps/details?id=com.htetznaing.zfont2, play.google.com/store/apps/details?id=com.htetz.zyper, zfont.app).
- Shizuku Next by rushiranpise (github.com/rushiranpise/Shizuku-Next), fork of Shizuku by RikkaApps.

> [!WARNING]
> This font embeds Apple's emoji artwork for personal use on your own device. Do not redistribute it commercially.
