---
title: 視窗切到前面：No 'Window is ready'
description: 在 GNOME 上，從終端機或編輯器開的網頁有時會留在背景。這個擴充套件會把要求注意的視窗切到前面。
---

只適用於 Ubuntu 桌面（GNOME，Wayland）。

## 問題

在編輯器、終端機或其他程式裡點連結、按「登入」時，網頁有時會開在背景的瀏覽器視窗。GNOME 可能顯示「某某視窗已就緒」的通知。需要在瀏覽器完成的登入流程會等待使用者操作。

按 <kbd>Super</kbd> 進活動概覽，查看瀏覽器是否已經開啟該分頁。

## 原因

Wayland 提供 `xdg-activation` 協定，讓程式在要求切換焦點時傳遞使用者操作的憑證。GNOME Shell 依工作階段和焦點狀態決定是否接受請求。如果終端機或編輯器開瀏覽器時沒有傳遞有效的憑證，GNOME 可能只顯示「視窗已就緒」。

## 解法：No 'Window is ready' 擴充套件

[No 'Window is ready'](https://extensions.gnome.org/extension/11486/no-window-is-ready/) 把 GNOME 原本的「顯示已就緒通知」改成直接把要求注意的視窗切到前面。支援 GNOME 45 到 51。

程式只有二十幾行：停用 GNOME 處理「視窗要求注意」的預設動作，改成呼叫 `Main.activateWindow()` 切換視窗。沒有連網、沒有讀寫檔案。GNOME 擴充套件跑在 GNOME Shell 裡、權限很大，安裝任何擴充套件前都建議先看過程式碼。

### 安裝

用圖形介面：

1. 安裝 Extension Manager：`sudo apt install gnome-shell-extension-manager`
2. 開啟 Extension Manager，切到「瀏覽」，搜尋 `No 'Window is ready'`，按安裝

也可以用指令從擴充套件網站下載。先依[裝機頁](/setup/new-machine/#更新系統裝基本套件)裝好 `curl` 與 `unzip`，再下載並檢視原始碼：

```bash
uuid=no-window-is-ready@diskettefox.github.com
shell_version=$(gnome-shell --version | awk '{print int($3)}')
extension_dir=$(mktemp -d) &&
  curl -fSL -o "$extension_dir/nwr.zip" "https://extensions.gnome.org/download-extension/$uuid.shell-extension.zip?shell_version=$shell_version" &&
  unzip -p "$extension_dir/nwr.zip" metadata.json extension.js
```

確認下載和檢視都成功後，在同一個終端機安裝剛檢視的 ZIP。這裡用 GNOME 的本機安裝指令，適合檢閱後再安裝。

```bash
gnome-extensions install "${extension_dir:?請先下載並檢視擴充套件}/nwr.zip"
```

在 Wayland 下，GNOME 要重新登入才會載入新裝的擴充套件。登出再登入後，執行：

```bash
gnome-extensions enable no-window-is-ready@diskettefox.github.com
```

確認啟用成功：

```bash
LC_ALL=C gnome-extensions info no-window-is-ready@diskettefox.github.com | grep State
```

顯示 `ACTIVE` 就完成了。接著可重試原本留在背景的操作，確認要求注意的視窗會切到前面。

### 副作用

- 任何程式要求注意時都會直接切到前面，不只瀏覽器。例如正在打字時，聊天程式剛好要求注意，焦點會被拉走
- 被標成「緊急」的視窗也不會再顯示已就緒通知

可在 Extension Manager 關掉，或用 `gnome-extensions disable no-window-is-ready@diskettefox.github.com` 停用。要移除：

```bash
gnome-extensions uninstall no-window-is-ready@diskettefox.github.com
```

## 參考

- [No 'Window is ready'（GNOME 擴充套件網站）](https://extensions.gnome.org/extension/11486/no-window-is-ready/)
- [原始碼](https://codeberg.org/DisketteFox/no-window-is-ready)
- [GNOME 50 的 gnome-extensions 指令手冊](https://github.com/GNOME/gnome-shell/blob/50.0/subprojects/extensions-tool/man/gnome-extensions.rst)
- [Understanding GNOME Shell's focus stealing prevention（GNOME Shell 開發者部落格）](https://blogs.gnome.org/shell-dev/2024/09/20/understanding-gnome-shells-focus-stealing-prevention/)
