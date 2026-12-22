# Kagami — งานค้าง / open work

**อัปเดตล่าสุด:** 2026-12-22 (PR #72) — สถานะของ branch/PR/release ไม่เขียนไว้ที่นี่ เพราะมันเน่าทันทีที่ merge: ดูจากคำสั่งใน "วิธีเริ่ม" ข้างล่าง ไฟล์นี้เก็บเฉพาะสิ่งที่ git บอกไม่ได้ — อะไรยังไม่พิสูจน์บนเครื่องจริง ทำไม และกับดัก

## ทำอะไรอยู่ / What this is

Kagami (鏡 เดิมชื่อ Quoise, identifier เดิม `aircast`) คือโปรแกรมมิเรอร์จอ จับคู่ด้วยรหัส 6 หลัก/QR ผ่าน WebRTC (มีทาง USB)

| ฝั่ง | platform | โค้ด | สถานะ |
|---|---|---|---|
| receiver | Windows (MSI) | `receiver/main.c` GTK4 + GStreamer | ใช้งานจริง ทดสอบกับ tablet แล้ว |
| receiver | macOS arm64 (DMG) | เดียวกัน + `tools/bundle-macos.sh` | PR #71 — พิสูจน์ใน CI เท่านั้น ยังไม่เคยเปิดบน Mac จริง |
| sender | Android (APK) | `sender/lib/` Flutter | ใช้งานจริง (debug APK จาก CI) |
| sender | iOS (IPA sideload) | เดียวกัน + `sender/ios/`, `tools/ios/` | PR #70 — build ใน CI เท่านั้น ยังไม่เคยรันบน iPhone |

**บทเรียนเดิมยังจริง: CI เขียวไม่ได้แปลว่าใช้ได้ ต้อง cast จริงแล้วดูผล** — รอบ ก.ย. เจอบั๊ก 3 ตัวที่ CI จับไม่ได้ (อัดไม่ได้ภาพ, shortcut ตายบนแป้นไทย, cast ซ้ำหลังมือถือตาย) รายละเอียดใน `git log -p HANDOFF.md`

## ทำสำเร็จแล้ว / Done since last handoff

- **iOS sender (PR #70)** — Broadcast Upload Extension + App Group, build บน `macos-latest` เป็น `Kagami-sideload.ipa` ลงด้วย Sideloadly + Apple ID ฟรี (หมดอายุ 7 วัน) floor iOS 15 อ่าน `sender/ios/README.md`
- **macOS receiver (PR #71)** — `Kagami-X.Y.Z-macos-arm64.dmg` จาก Homebrew bottles, bundle พึ่งตัวเองหมด (CI พิสูจน์โดยย้าย `/opt/homebrew` ออก) ad hoc signed ไม่ notarise ต้อง Open Anyway อ่าน `receiver/README.md` §macOS
- **รอบนี้ (22 ธ.ค., PR #72)** — ลบ branch ที่ merge แล้ว 4 ตัว, debug APK ได้ `versionName` จาก tag หรือ `0.0.0-g<sha>` แทน `0.1.0` ตลอด (`ci.yml` job `android`), ตรวจเงื่อนไข SignPath แล้ว (ข้อ 3 ด้านล่าง) และซ่อม CI ที่พังเพราะเวลาผ่านไป 3 เดือน:
  - **Flutter pin 3.47.5** ทุก job (`ci.yml` ×3, `release.yml`) — stable 3.50 ประกาศเลิก `package:flutter/material.dart` ให้ใช้ `package:material_ui` แล้ว `flutter analyze` ตกเพราะ info 2 ตัว ย้ายไป material_ui เป็นงาน UI ต้องดูบน tablet (ข้อ 8)
  - **runner `macos-14` ถูกปลด** ("configuration 'macos-14-arm64-us-default' is not supported") → `macos-15` ผลคือ floor ของ Kagami.app เลื่อนเป็น **macOS 15** (Homebrew bottle ผูกกับ OS ที่ build)

## เหลืออะไร / What's left

ข้อ 1–5 ต้องคุณทำเอง (key หรือเครื่องจริง) agent ทำแทนไม่ได้

0. **cert ของ `aircast.cloud` หมดอายุ 11 ธ.ค. 2026 — ตอนนี้ทุก client ต่อ wss:// ไม่ได้** (CI job macOS ตกที่ "Unacceptable TLS certificate" ด้วยเหตุนี้ ไม่ใช่โค้ด)
   สาเหตุ: `/etc/letsencrypt/renewal/turn.aircast.cloud.conf` ชี้ `webroot_path = /var/www/html/site` แต่ nginx vhost `aircast-signal` เสิร์ฟ `/.well-known/acme-challenge/` จาก `/var/www/html` → Let's Encrypt ได้ 404 ทุกรอบ (journal เก็บย้อนถึงแค่ 15 ธ.ค. จึงไม่รู้วันที่เริ่มล้ม) `--dry-run` ด้วย `-w /var/www/html` ผ่านแล้ว รันของจริง (ssh `vps`):
   ```
   certbot renew --cert-name turn.aircast.cloud --webroot -w /var/www/html
   ```
   deploy hook `/etc/letsencrypt/renewal-hooks/deploy/aircast.sh` restart coturn + reload nginx ให้เอง
   เสร็จแล้วเช็คว่า `grep -A3 webroot /etc/letsencrypt/renewal/turn.aircast.cloud.conf` ชี้ `/var/www/html` แล้ว ไม่งั้นรอบหน้าจะล้มอีก
   แล้วสั่ง CI ของ PR รันใหม่: job `aircast.cloud certificate` กับ `receiver (macOS app)` ต้องเขียว
1. **key เซ็นอัปเดต** — `AIRCAST_UPDATE_PK[32] = { 0 }` ใน `receiver/update_check.c:34` ยังเป็นศูนย์ บล็อก release ทุกตัว
   ```
   winget install jedisct1.minisign
   minisign -G -p kagami.pub -s kagami.key      # ตั้งรหัสผ่าน
   ```
   เก็บ `kagami.key` นอกเครื่องที่ต่อเน็ต (USB) ห้ามเข้า GitHub/agent (`docs/threat-model.md:83`) ส่งมาแค่**บรรทัดที่ 2 ของ `kagami.pub`** แล้วที่เหลือ (ใส่ 32 ไบต์, README, manifest) agent ทำต่อได้ทันที
2. **keystore เซ็น APK release** — release มีแต่ `Kagami-X.Y.Z-unsigned.apk` ลงไม่ได้
   ```
   keytool -genkeypair -v -keystore kagami-release.jks -alias kagami -keyalg RSA -keysize 2048 -validity 10000
   apksigner sign --ks kagami-release.jks --out Kagami-X.Y.Z.apk Kagami-X.Y.Z-unsigned.apk
   ```
   `keytool` มากับ JDK, `apksigner` อยู่ใน Android SDK build-tools (เครื่องนี้มีแค่ platform-tools) เก็บ `.jks` คู่กับ `kagami.key` เซ็นแล้วอัปโหลดแทนไฟล์ unsigned ใน draft
3. **Windows code-signing ฟรีผ่าน SignPath Foundation — เข้าเงื่อนไขบนกระดาษ** repo public ✓ MIT ✓ build บน GitHub Actions ✓ ถ้าจะเอา:
   - เปิด 2FA บน GitHub ทุกคนที่มีสิทธิ์ repo (บังคับ)
   - เขียนหน้า code signing policy ใน repo มีข้อความ "Free code signing provided by SignPath.io, certificate by SignPath Foundation." (SignPath Foundation เป็น publisher ใน cert)
   - สมัครที่ signpath.org (แบบฟอร์ม OSS) รอรีวิว → ได้ project แล้วต่อ GitHub Action ส่ง MSI ไปเซ็น ทุก release ต้องกดอนุมัติเอง
   ไม่เอาก็ปล่อยไม่เซ็นต่อ (README §Installing มีวิธี Run anyway + เช็ค hash แล้ว) ตัดทางซื้อ cert ไปแล้ว
4. **iPhone จริง** — ลง IPA จาก CI ด้วย Sideloadly (ขั้นตอนใน `sender/ios/README.md`) แล้วตอบ 3 ข้อตามลำดับ: (1) picker มี Kagami และ desktop ได้เฟรมไหม — จุดที่น่าพังสุดคือ App Group กับ Apple ID ฟรี (2) สลับแอปเกิน 30 วิ cast ยังอยู่ไหม (3) cast นานๆ extension ไม่โดนฆ่าเพราะ memory ไหม
5. **Mac จริง** — Apple Silicon, macOS 15+ เปิด DMG → Applications → Open Anyway → cast จาก tablet ดูว่าขึ้นภาพ และ wss:// ต่อ server ได้
6. **release.yml ยังไม่แนบ DMG กับ IPA** — `ci.yml` build ทั้งสองบน tag แต่ draft release มีแค่ MSI + APK รอผลข้อ 4–5 ก่อนค่อยตัดสินว่าจะ ship แล้วเพิ่ม job ใน `release.yml`
7. **ข้อจำกัดที่รู้แล้ว ไม่รีบ**
   - มือถือตายระหว่าง**กำลังอัด**แล้ว cast ใหม่ภายใน ~700 ms: cast นั้นล้ม 1 ครั้ง กดใหม่ได้ (comment `ponytail:` ใน `on_message` "peer" บอกวิธีแก้ ต้องเทสต์กับ tablet จริงถึงจะแก้)
   - จอมือถือนิ่ง = MediaProjection ไม่ส่งเฟรม → ไฟล์อัดมี keyframe เดียว ปกติ
   - "Negotiating…" ค้างบน toolbar **ยังไม่ได้ยืนยันแยก** ว่าเป็นบั๊ก cast ซ้ำตัวเดียวกัน — รัน `tools/tablet/verify.sh` แล้วดูข้อความบน toolbar
8. **ย้าย sender ไป `package:material_ui`** — Flutter 3.50+ เลิก `material.dart` ตอนนี้ pin 3.47.5 ไว้ เปลี่ยน import ใน `sender/lib/main.dart:3`, `sender/lib/scan.dart:1` (+ dependency) แล้วต้องเทียบหน้าตาบน tablet ก่อนปลด pin

## วิธีเริ่ม / How to pick it up

```bash
git fetch -q && git log --oneline -3 origin/main      # main ล่าสุด
gh pr list --state open                               # branch ที่ยังค้าง
gh release list --limit 3                             # draft ตัวล่าสุด = release ที่ยังไม่ได้ปล่อย
gh run list --branch main --limit 2                   # รวม run รายสัปดาห์ (cron จันทร์ 03:00 UTC) ที่จับ drift/cert
gh workflow enable ci.yml                             # ถ้าหยุดไปเกิน 60 วัน: GitHub ปิด cron ของ repo สาธารณะที่นิ่งเอง
```

ทดสอบ receiver บน Windows โดยไม่ต้องติดตั้ง (ไม่ต้อง UAC):

```bash
gh run download <run-id> -n kagami-msi -D fixX          # รัน background + วน retry เน็ตที่นี่หลุดบ่อย
cd fixX && MSYS2_ARG_CONV_EXCL='*' msiexec /a "<abs>\\Kagami-0.0.0-x64.msi" /qn TARGETDIR="<abs>\\ext"
env -u HOME ext/PFiles64/Kagami/bin/kagami.exe --prebuild-registry   # ครั้งแรกช้า อย่าคิดว่าค้าง
env -u HOME GST_DEBUG=webrtcbin:4 ext/PFiles64/Kagami/bin/kagami.exe --code 424242 > run.log 2>&1 &
```

artifact อื่นจาก CI run บน main: `kagami-debug-apk`, `kagami-ios-sideload`, `kagami-macos`

**ชุดสคริปต์ทดสอบกับ tablet อยู่ใน `tools/tablet/`** (`verify.sh [kagami.exe]` เทสต์ครบชุด recast/อัด/fullscreen,
`cast.sh` สั่ง tablet พิมพ์รหัส 424242 + กดยอมแชร์จอ — พิกัด tap ผูกกับ tablet 2304x1440,
`key.ps1` ส่งปุ่มด้วย PostMessage+scan code, `cap.ps1` จับภาพด้วย PrintWindow)

**กับดัก — อ่านก่อนลงมือ** (ฉบับเต็มใน `.claude/memory/kagami-verify-loop.md`)

- **sender ที่ค้าง cast จากเทสต์ก่อนจะต่อเข้า receiver ตัวใหม่เอง** แล้ว `cast.sh` ไป force-stop มัน
  ดูเหมือน cast หลุด — force-stop sender ก่อนเริ่มทุกรอบ
- **แป้นพิมพ์เครื่องนี้เป็นไทย** — `keybd_event`/SetForegroundWindow ส่งตัวอักษรไม่ถึง GTK ใช้ `tools/tablet/key.ps1`
- **จอ tablet นิ่ง = อัดได้เฟรมเดียว** เทสต์อัดต้องขยับจอ: `adb shell cmd statusbar expand-notifications` / `collapse`
  แล้วเช็คด้วย `ffprobe -show_packets`
- **รันจาก Git Bash ต้อง `env -u HOME`** ไม่งั้น `HOME=/c/Users/...` หลุดเข้า GLib
- **msiexec ติดตั้งจริงใช้ `/qb` ห้าม `/qn`** (perMachine ต้อง UAC) และต้อง `MSYS2_ARG_CONV_EXCL='*'`
- **merge ต้องรอ CI ของ PR จบ** (`BLOCKED`) และ**เช็คว่า MERGED ก่อน tag เสมอ**; `--delete-branch`
  อาจล้มตอนเน็ตหลุดทั้งที่ merge สำเร็จ — เช็ค `git ls-remote --heads` แล้วลบเอง
- **adb** อยู่ที่ `%LOCALAPPDATA%\Microsoft\WinGet\Packages\Google.PlatformTools_*\platform-tools\adb.exe`
- APK ของ CI ลงทับได้ด้วย `adb install -r` แล้ว; APK ใน release ยังไม่เซ็น ลงไม่ได้
- **PowerShell 5.1 บนเครื่องนี้: `gh ... --jq` พัง** — pipe `--json` เข้า `ConvertFrom-Json` แทน
