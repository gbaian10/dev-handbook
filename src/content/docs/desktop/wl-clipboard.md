---
title: 終端機剪貼簿：wl-clipboard
description: 在 Wayland 上用 wl-copy、wl-paste 從終端機讀寫剪貼簿，也可用來測試剪貼簿是否含有圖片。
---

只適用於 Ubuntu 桌面（Wayland）。

## 是什麼

`wl-clipboard` 提供兩個指令，讓終端機和腳本直接讀寫 Wayland 的剪貼簿：

| 指令       | 用途             |
| ---------- | ---------------- |
| `wl-copy`  | 把內容放進剪貼簿 |
| `wl-paste` | 讀出剪貼簿內容   |

圖形程式（瀏覽器、檔案總管）的複製貼上由程式自己的介面函式庫處理，不需要它，所以 Ubuntu 預設沒有安裝。X11 時代對應的工具是 `xclip`、`xsel`，名稱開頭的 x 代表 X11。

## 為什麼要裝

- **AI CLI 貼圖**：Claude Code 支援透過 `wl-paste` 讀取 Wayland 剪貼簿中的圖片。重新登入後，已在執行的 tmux 窗格可能仍指向舊的 Wayland 通訊端（`WAYLAND_DISPLAY`）或 XWayland 授權檔（`XAUTHORITY`）。若讀取失敗，先用新開的桌面終端機測試 `wl-paste --list-types`。重新連上 tmux 後，可在新窗格再測一次。 [Claude Code 變更紀錄](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md#2052) · [Wayland 用戶端連線說明](https://wayland.freedesktop.org/docs/html/apb.html) · [tmux 環境變數更新](https://man.openbsd.org/tmux#update-environment)
- **腳本與終端機**：指令輸出直接放進剪貼簿，或把剪貼簿裡的圖存成檔案

## 安裝

```bash
sudo apt install wl-clipboard
```

## 用法

```bash
cat app.log | wl-copy             # 把檔案內容放進剪貼簿
printf '%s' 'echo hello' | wl-copy  # 放一段文字（printf 不會多加換行）
wl-paste                          # 印出剪貼簿的文字
wl-paste --list-types             # 列出剪貼簿裡有哪些格式，例如 image/png
(set -C; wl-paste --type image/png > shot.png)  # 把圖存到新檔，保護已存在的同名檔案
```

確認安裝成功：

```bash
printf '%s' 'wl-clipboard ok' | wl-copy && wl-paste
```

會印出 `wl-clipboard ok`，在其他程式按 `Ctrl + V` 也能貼上同一段文字。

## 限制

- **GNOME 沒有完整支援背景程式讀寫剪貼簿的協定**（data-control），`wl-clipboard` 在 GNOME 上用變通方式運作。一般使用沒有問題，但螢幕鎖定時可能讀寫失敗
- **需要連到 Wayland 工作階段**：透過 SSH 執行時，只有能連上遠端主機的 Wayland 工作階段，才會寫入那個工作階段的剪貼簿。要寫入本機剪貼簿，可使用支援 OSC 52 的終端機

## 參考

- [wl-clipboard 原始碼與說明](https://github.com/bugaevc/wl-clipboard)
- [wl-copy 指令手冊](https://manpages.ubuntu.com/manpages/resolute/en/man1/wl-copy.1.html)
