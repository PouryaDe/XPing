# XPing

**XPing Desktop Client for Windows (x64)** — Official binary releases only.

> This repository distributes **compiled Windows desktop releases only** (no source code is hosted here).

## Download

- **Latest Release:** [Releases → Latest](https://github.com/PouryaDe/XPing/releases/latest)
- **Installer:** `XPing-<version>-Setup-x64.exe` (recommended)
- **Portable:** `XPing-<version>-Portable-x64.zip` (`XPing.exe` + `wintun.dll` + `mullvad-split-tunnel` driver)
- **Checksums:** `SHA256SUMS.txt`

### System Requirements
- Windows 10 / 11 (64-bit)
- Microsoft Edge WebView2 Runtime (pre-installed on Windows 11 and modern Windows 10)
- Administrator privileges (required for creating the network adapter)

### Verify Download Integrity (PowerShell)
```powershell
Get-FileHash -Algorithm SHA256 .\XPing-<version>-Setup-x64.exe
```
Compare the output hash with the matching line in `SHA256SUMS.txt` from the same release.

---

<div dir="rtl">

## کلاینت دسکتاپ XPing (ویندوز ۶۴ بیتی)

این مخزن **فقط نسخه‌های نهایی و نصب‌کننده‌ی ویندوز** را منتشر می‌کند و شامل هیچ‌گونه سورس‌کد نیست.

### دانلود
- **آخرین نسخه:** [بخش Releases → Latest](https://github.com/PouryaDe/XPing/releases/latest)
- **فایل نصبی (پیشنهادی):** `XPing-<version>-Setup-x64.exe`
- **نسخه پرتابل:** `XPing-<version>-Portable-x64.zip` (شامل `XPing.exe`، `wintun.dll` و درایور `mullvad-split-tunnel`)
- **فایل بررسی صحت (Checksum):** `SHA256SUMS.txt`

### پیش‌نیازها
- ویندوز ۱۰ یا ۱۱ (۶۴ بیتی)
- Microsoft Edge WebView2 Runtime (به صورت پیش‌فرض روی ویندوز ۱۱ و نسخه‌های به‌روز ویندوز ۱۰ نصب است)
- دسترسی Administrator (برای ایجاد آداپتور شبکه)

### بررسی صحت فایل (PowerShell)
```powershell
Get-FileHash -Algorithm SHA256 .\XPing-<version>-Setup-x64.exe
```
مقدار هش نمایش‌داده‌شده را با مقدار موجود در فایل `SHA256SUMS.txt` همان نسخه مقایسه کنید.

</div>
