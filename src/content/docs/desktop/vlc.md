---
title: 影音播放：VLC
description: 用 apt 在 Ubuntu 桌面安裝 VLC，再把常見影音格式設成用它開。
---

只適用於 Ubuntu 桌面。

## 為什麼要裝

Ubuntu 26.04 桌面以「預設選項」安裝時，影音檔可能沒有關聯的播放器。「延伸選項」則含有 Showtime 和 Rhythmbox。 [Ubuntu 桌面安裝選項](https://ubuntu.com/desktop/docs/en/26.04/tutorial/install-ubuntu-desktop/#type-of-installation)

VLC 幾乎能播所有常見的影音格式，音樂和影片都能用同一個程式開，也有字幕、音軌、播放速度這些常用功能。

只想要更輕巧的播放器時，也可以考慮：

| 播放器    | 特色                               |
| --------- | ---------------------------------- |
| mpv       | 極簡、啟動快，主要用鍵盤操作       |
| Celluloid | mpv 加上 GNOME 風格的介面          |
| Showtime  | GNOME 官方的影片播放器，介面最簡潔 |

## 安裝

用 Ubuntu 官方套件庫的版本：

```bash
sudo apt install vlc
vlc --version
```

應印出 VLC 的版本。VideoLAN 另外有發布 snap 版，版本可能比較新。snap 版存取外接媒體或其他掛載的磁碟會受沙盒介面的限制，可用 `snap connections vlc` 查 `removable-media` 是否已連接。apt 版屬於 Ubuntu 的 Universe，安全更新由社群盡力維護，Ubuntu Pro 另有 ESM Apps。 [Ubuntu 的 VLC 套件](https://packages.ubuntu.com/resolute/vlc) · [Ubuntu 安全更新](https://documentation.ubuntu.com/security/security-updates/) · [Snap 的 removable-media 介面](https://snapcraft.io/docs/reference/interfaces/removable-media-interface/)

## 設成影音檔的預設程式

用 `gio mime` 把常見的音訊與影片類型設成用 VLC 開，設定會寫進使用者自己的 `~/.config/mimeapps.list`，不需要 sudo。要保留原設定時，先備份現有的檔案。

```bash
for t in audio/x-wav audio/wav audio/mpeg audio/mp4 audio/flac audio/x-flac audio/ogg audio/aac audio/x-m4a \
         video/mp4 video/x-matroska video/webm video/quicktime video/x-msvideo video/mpeg video/ogg; do
  gio mime "$t" vlc.desktop >/dev/null || break
done
```

若有錯誤，迴圈會停止，請先處理畫面上的訊息。用 `gio mime` 加上檔案類型查設定。以 MP4 影片為例，預設程式應顯示 `vlc.desktop`。

```bash
gio mime video/mp4
```

不確定某個檔案屬於哪個類型時，先查它的類型，再查這個類型的預設程式：

```bash
xdg-mime query filetype 檔案.wav
gio mime audio/x-wav
```

GNOME 的「檔案」用 GIO 查預設程式，GIO 也會檢查更一般的上層 MIME 類型。`xdg-mime query default` 的一般查詢流程會找該 MIME 類型的預設值與登記的程式，兩個指令的結果可能不同。 [GIO 查詢預設程式的實作](https://github.com/GNOME/glib/blob/main/gio/gdesktopappinfo.c) · [xdg-mime 的實作](https://gitlab.freedesktop.org/xdg/xdg-utils/-/blob/v1.2.1/scripts/xdg-mime.in)

要改回時，逐一用 `gio mime <檔案類型> <原本的桌面檔名稱>` 改回原本的程式。若設定後沒有其他要保留的變更，也可以還原備份。

## 參考

- [VLC 官方網站](https://www.videolan.org/vlc/)
- [VLC 的 Linux 安裝說明](https://www.videolan.org/vlc/download-ubuntu.html)
- [gio 指令手冊](https://manpages.ubuntu.com/manpages/resolute/en/man1/gio.1.html)（`gio mime` 一節）
