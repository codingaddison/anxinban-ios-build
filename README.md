# anxinban-ios-build

Builds the iPhone install file (`.ipa`) of 安心BAN from
[zeroleafx/AnXinBan-Taigi-Voice-Assistant](https://github.com/zeroleafx/AnXinBan-Taigi-Voice-Assistant)
on GitHub's macOS machines, so it can be installed from Windows.
This repository holds only the build setup, no app code.

## 做一個新的安裝檔

要編哪個分支寫在 `BUILD_REF` 這個檔案裡（一行，例如 `main` 或
`feat/fuzzy-match`）。改這個檔案並推上來，就會自動開始編。也可以到
Actions → **Build iPhone install file** → **Run workflow** 手動執行，分支欄
留空就是編 `BUILD_REF` 寫的那個。大約 5 到 15 分鐘，做好後在那一次執行的
頁面下方 Artifacts 下載 `AnXinBan-xxxxxxx`（下載下來是 zip，解開就是
`.ipa`，保留 14 天）。

## 裝到 iPhone（Windows）

1. 安裝 Apple 官網版 iTunes（不是 Microsoft Store 版）和
   [Sideloadly](https://sideloadly.io/)。
2. iPhone 用線接電腦，在手機上按「信任這部電腦」。
3. 把 `.ipa` 拖進 Sideloadly，輸入你的 Apple ID，按 Start。
   如果說 bundle ID 不能用，在 Advanced options 勾選更改 bundle ID 再試。
4. iPhone：設定 → 隱私權與安全性 → 開發者模式，打開後重新開機。
5. iPhone：設定 → 一般 → VPN 與裝置管理，信任你的 Apple ID。

免費 Apple ID 裝的 App 每 7 天要重新簽一次；Sideloadly 可以設定自動續簽。
App 第一次打開會下載約 1.08 GB 的語音模型，請連 Wi-Fi。
