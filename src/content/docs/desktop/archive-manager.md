---
title: 壓縮檔：封存管理員
description: Ubuntu 桌面可用「檔案」直接解壓縮。裝好封存管理員（file-roller）並設成預設程式，就能先看內容再決定要不要解壓。
---

只適用於 Ubuntu 桌面。

## 為什麼要裝

Ubuntu 26.04 桌面的「預設選項」由「檔案」（Nautilus）處理壓縮檔。「延伸選項」則含有封存管理員。當預設程式是 Nautilus 時，**雙擊壓縮檔會直接解壓縮**。若想先瀏覽內容，可以改用封存管理員。 [Ubuntu 桌面安裝選項](https://ubuntu.com/desktop/docs/en/26.04/tutorial/install-ubuntu-desktop/#type-of-installation)

另一個常見的狀況：沒裝辦公軟體時，雙擊 `.xlsx`、`.docx` 會打開一個新的檔案總管視窗。這些檔案本質上是 zip 壓縮檔，系統的檔案類型資料庫把它們登記成 `application/zip` 的子類型。找不到專門開它們的程式時，系統改用能開 zip 的程式，也就是 Nautilus。

裝回封存管理員並設成預設程式後：

- 雙擊壓縮檔會先開視窗顯示內容，要解壓再按「解壓縮」
- 想直接解壓，在檔案上按右鍵選「解壓縮」，這是 Nautilus 的功能，不受影響

## 安裝

```bash
sudo apt install file-roller
dpkg-query -W file-roller
```

應列出 `file-roller` 和已安裝的版本。

## 設成壓縮檔的預設程式

`gio mime <檔案類型> <程式>` 會把該類型的預設程式寫進使用者自己的 `~/.config/mimeapps.list`，不需要 sudo。下面一次設定常見的壓縮格式：

若要保留原設定，先備份現有的 `~/.config/mimeapps.list`。要整份還原時，先確認設定後有無做過其他預設程式變更。

```bash
for t in application/zip application/x-7z-compressed application/vnd.rar application/x-rar \
         application/x-tar application/x-compressed-tar application/x-bzip-compressed-tar \
         application/x-xz-compressed-tar application/zstd application/x-zstd-compressed-tar \
         application/gzip application/x-gzip; do
  gio mime "$t" org.gnome.FileRoller.desktop >/dev/null || break
done
```

若有錯誤，迴圈會停止，請先處理畫面上的訊息。用 `gio mime` 加上檔案類型查設定。以 ZIP 為例，預設程式應顯示 `org.gnome.FileRoller.desktop`。

```bash
gio mime application/zip
```

沒有辦公軟體處理這些格式時，`.xlsx`、`.docx` 可能會用封存管理員打開，看到的是裡面的 XML 檔。裝好辦公軟體後，如果雙擊仍打開封存管理員，可以在「檔案」的「開啟方式」中指定辦公軟體。

如果只想把 ZIP 改回由 Nautilus 解壓，可以修改 ZIP 的關聯再查一次：

```bash
gio mime application/zip org.gnome.Nautilus.desktop
gio mime application/zip
```

預設程式應顯示 `org.gnome.Nautilus.desktop`。要還原其他格式，請逐項指定原本的預設程式，或確認備份後沒有其他要保留的變更，再還原整份設定檔。

## 參考

- [File Roller 專案說明](https://github.com/GNOME/file-roller/blob/master/README.md)
- [gio 指令手冊](https://manpages.ubuntu.com/manpages/resolute/en/man1/gio.1.html)（`gio mime` 一節）
- [Ubuntu 討論：從預設安裝移除封存管理員的提案](https://discourse.ubuntu.com/t/proposal-remove-archive-manager-from-default-install/32765)
