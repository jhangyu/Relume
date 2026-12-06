## Highlights

**companion-v1.5.1 → companion-v1.5.2** · 3 commits (2 Android-side)

Two fixes for devices with vendor-specific system behavior. On some devices (for example the Lenovo TB-Q706F) sign-in failed with http 400, because the system reports the legacy `armeabi` ABI and the server rejects it. On some vendor builds (for example Lenovo ZUI 15, Android 13) installing an app stayed at "Verifying" forever, because the system returns no signing info for downloaded APKs. **No server update is needed. The APK asset is named `relume-1.5.2-universal.apk`.**

### 🛠 Fixed & Improved

**Android app**
- Sign-in no longer fails with http 400 on devices that report the legacy `armeabi` ABI. The app now sends only the ABIs the server accepts, and shows an error if none are left.
- Installing an app no longer hangs at "Verifying" when the system returns no signing info for a downloaded APK. The app now reads the signer through the older Android signature API.
- Any unexpected error during an install step now marks the step as failed and shows the error text. The step no longer stays in "Verifying".

### 📦 Install / Upgrade

- **Server:** no update needed; 1.5.2 works with the 1.5.0 and 1.5.1 server images.
- **Android:** download `relume-1.5.2-universal.apk` from this release and install it over 1.5.1. Signing is unchanged, so no reinstall is needed. There are no permission changes.

---

## 版本重點

**companion-v1.5.1 → companion-v1.5.2** · 共 3 個 commit（Android 端 2 個）

修正兩個與廠商系統行為相關的問題。部分裝置（例如 Lenovo TB-Q706F）登入時出現 http 400，原因是系統回報舊版 `armeabi` ABI，而伺服器會拒絕它。部分廠商系統（例如 Lenovo ZUI 15、Android 13）安裝應用程式時會一直停在「驗證中」，原因是系統對下載的 APK 不回傳簽章資訊。**不需要更新伺服器。APK 檔名為 `relume-1.5.2-universal.apk`。**

### 🛠 修正與改善

**Android App**
- 回報舊版 `armeabi` ABI 的裝置，登入不再出現 http 400。App 現在只送出伺服器接受的 ABI；若全部被排除，會顯示錯誤。
- 系統對下載的 APK 不回傳簽章資訊時，安裝不再卡在「驗證中」。App 現在改用較舊的 Android 簽章 API 讀取簽署者。
- 安裝步驟中發生任何非預期錯誤時，該步驟會標示為失敗並顯示錯誤文字，不再停在「驗證中」。

### 📦 安裝／升級

- **伺服器：** 不需更新；1.5.2 可搭配 1.5.0 與 1.5.1 的伺服器映像。
- **Android：** 從本次發佈下載 `relume-1.5.2-universal.apk` 並覆蓋安裝於 1.5.1 之上。簽章不變，不需重裝，權限也沒有變動。
