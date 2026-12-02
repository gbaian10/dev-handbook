---
title: 找游標：Wiggly
description: 多螢幕或大螢幕找不到滑鼠游標時，快速晃動滑鼠，游標就暫時放大，跟 macOS 的「搖動滑鼠指標以定位」一樣。GNOME 擴充套件，Wayland 可用。
---

只適用於 Ubuntu 桌面（GNOME，Wayland）。

## 問題

接了兩三個螢幕、或螢幕很大時，常常找不到滑鼠游標在哪裡。

X11 上的 [find-cursor](https://github.com/arp242/find-cursor) 會在游標周圍畫一個圈。這個工具依賴 X11 的視窗及游標介面。GNOME 的 Wayland 工作階段可使用下方的內建功能或 Shell 擴充套件。

## 先試 GNOME 內建的「定位指標」

GNOME 內建定位功能。開啟後，**單按一下左 <kbd>Ctrl</kbd>**，游標周圍會出現一圈擴散的波紋。

```bash
gsettings set org.gnome.desktop.interface locate-pointer true
gsettings get org.gnome.desktop.interface locate-pointer
```

讀回應顯示 `true`。也可以在「設定 → 無障礙功能 → 指向與點擊」開啟「定位滑鼠指標」。設定介面提供開關。 [GNOME 50 的介面文字](https://github.com/GNOME/gnome-control-center/blob/50.0/po/zh_TW.po#L7776-L7794) · [Mutter 的預設觸發鍵](https://github.com/GNOME/mutter/blob/50.0/data/org.gnome.mutter.gschema.xml.in#L128-L134)

## 解法：Wiggly 擴充套件

[Wiggly](https://extensions.gnome.org/extension/8969/wiggly/) 偵測到滑鼠**快速來回晃動**時，把游標暫時放大，停下來就縮回原本大小，跟 macOS 的「搖動滑鼠指標以定位」一樣。找不到游標時手本來就在滑鼠上，晃一下比去按快捷鍵直覺。支援 GNOME 46 到 51。

擴充套件會定時讀取游標位置，偵測到晃動時繪製放大的圖示，也會讀取內附或自訂的游標圖片。GNOME 擴充套件跑在 GNOME Shell 裡、權限很大，安裝前建議先檢視該版本的程式碼。 [Wiggly 的圖示載入實作](https://github.com/Arch-Lover/wiggly/blob/master/effect.js)

同類的擴充套件還有晃動時畫一個大圓圈的 [Wiggle Finder](https://extensions.gnome.org/extension/10767/wiggle-finder/)，以及用快捷鍵開關、常駐顯示游標光圈的 [Hati Cursor Highlighter](https://extensions.gnome.org/extension/9209/hati-cursor-highlighter/)（適合簡報、錄影）。

### 安裝

用圖形介面：

1. 安裝 Extension Manager：`sudo apt install gnome-shell-extension-manager`
2. 開啟 Extension Manager，切到「瀏覽」，搜尋 `Wiggly`，按安裝

也可以讓 GNOME Shell 直接從擴充套件網站挑選相容版本並安裝：

```bash
gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell \
  --method org.gnome.Shell.Extensions.InstallRemoteExtension wiggly@mojarch
```

畫面上會跳出確認視窗，按「安裝」。

透過上面任一方式安裝後，可直接檢查擴充套件是否啟用。如果要安裝自己檢視過的同一份 ZIP，可在擴充套件網站挑選相容版本並下載，先檢視 ZIP 裡的程式碼，再用 `gnome-extensions install 檔案.zip` 安裝。Wayland 上須重新登入並啟用，做法見〈[視窗切到前面：No 'Window is ready'](/desktop/no-window-is-ready/)〉。

確認啟用成功：

```bash
LC_ALL=C gnome-extensions info wiggly@mojarch | grep State
```

顯示 `ACTIVE` 後，快速左右晃動滑鼠，游標會放大。

### 調整

在 Extension Manager 開啟 Wiggly 的設定，或執行 `gnome-extensions prefs wiggly@mojarch`：

| 設定                  | 預設             | 說明                                                                    |
| --------------------- | ---------------- | ----------------------------------------------------------------------- |
| Cursor Size           | 96               | 放大後的大小，設定畫面最大 256。想要 macOS 那種超大的效果，直接調到 256 |
| Cursor Icon Path      | 空白（黑色箭頭） | 放大時顯示的圖片，填 SVG 或 PNG 的完整路徑                              |
| Hide Original Cursor  | 開               | 放大時把原本的游標藏起來，只顯示放大的圖示                              |
| Magnify Duration 等   | 250 等（毫秒）   | 放大、縮回的動畫時間，以及停下來後等多久才縮回                          |
| Distance Threshold 等 | 180 等           | 晃動要多快、多大才觸發。常誤觸發就調高                                  |

也可以用指令改，例如把大小調到 256：

```bash
gsettings --schemadir ~/.local/share/gnome-shell/extensions/wiggly@mojarch/schemas \
  set org.gnome.shell.extensions.wiggly cursor-size 256
gsettings --schemadir ~/.local/share/gnome-shell/extensions/wiggly@mojarch/schemas \
  get org.gnome.shell.extensions.wiggly cursor-size
```

讀回應顯示 `256`。Wiggly 會依游標熱點和縮放比例放置圖片。換成自訂圖案後，可以晃動滑鼠確認位置。圖片可放在 `~/.local/share/` 底下便於長期使用。

### 已知限制

**放大時碰到超連結、輸入框，放大的游標會馬上消失**。Wiggly 讀不到系統游標的圖案時，會當成程式把游標藏起來了（例如全螢幕影片），於是停止放大。在 Wayland 上，瀏覽器把游標換成手指形狀時，圖案是瀏覽器自己提供的，Wiggly 讀不到，就誤判成游標被藏起來。找游標時通常晃一下、看到就停，影響不大。

### 移除

可在 Extension Manager 關掉，或用 `gnome-extensions disable wiggly@mojarch` 停用。要移除：

```bash
gnome-extensions uninstall wiggly@mojarch
```

## 參考

- [Wiggly（GNOME 擴充套件網站）](https://extensions.gnome.org/extension/8969/wiggly/)
- [原始碼](https://github.com/Arch-Lover/wiggly)
- [GNOME 50 的 gnome-extensions 指令手冊](https://github.com/GNOME/gnome-shell/blob/50.0/subprojects/extensions-tool/man/gnome-extensions.rst)
- [GNOME Shell 的遠端下載與載入實作](https://github.com/GNOME/gnome-shell/blob/50.0/js/ui/extensionDownloader.js)
