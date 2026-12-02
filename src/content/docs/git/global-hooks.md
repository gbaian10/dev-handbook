---
title: 全域 prek hook
description: 用 git 的設定式 hook，讓每個有 .pre-commit-config.yaml 的 repo 自動跑 prek，不必逐一 install。
---

[prek](https://github.com/j178/prek) 是 [pre-commit](https://pre-commit.com) 的 Rust 重寫版：讀同一份 `.pre-commit-config.yaml`、同樣的 hook repo，
指令也幾乎一樣（`prek run`、`prek install`），但本身是單一執行檔、不需要 Python，執行也比較快。

不管用 prek 還是 pre-commit，平常都要在每個 repo 執行一次 `install`，忘了就沒有檢查。
git 2.54 起可以在設定檔裡定義 hook，寫在 `~/.gitconfig` 一次就套用到所有 repo。

這頁的全域設定適用於自己的使用者帳號。在共用伺服器上，如需檢查，可在信任的 repo 裡手動執行 `prek run`。請勿在多人共用的帳號啟用以下全域設定。

:::caution[先了解風險]
啟用全域 hook 後，在任何含 prek 設定檔的 repo 執行 commit 或 push，都可能執行該 repo 為對應事件指定的指令。
`--skip-on-missing-config` 只會跳過沒有設定檔的 repo。`prek.toml`、`.pre-commit-config.yaml` 和 `.pre-commit-config.yml` 都可能觸發執行。 [prek 支援的設定檔](https://prek.j178.dev/configuration/#choose-a-config-file)
pre-commit 官方因此不建議全域安裝，prek 的文件也提醒只對信任的 repo 啟用。

在陌生 repo 先檢查設定檔及其指向的程式。若尚未確認可信，可在該 repo 停用全域 hook，方法見〈[跳過或關掉 hook](#跳過或關掉-hook)〉。
:::

## 為什麼用 prek

| 項目          | 說明                                                                                                                    |
| ------------- | ----------------------------------------------------------------------------------------------------------------------- |
| 設定檔相容    | 既有的 `.pre-commit-config.yaml` 原封不動就能用；CI 或同事還在用 pre-commit 也沒關係，讀的是同一份                      |
| 不需要 Python | 單一執行檔；hook 需要的 Python 環境用 uv 建立，缺的 Python 版本會自動下載                                               |
| 比較快        | 讀設定、挑檔案、啟動 hook 這些框架本身的時間比較短；`pre-commit-hooks` 的常用檢查會自動改用內建的 Rust 實作，差距更明顯 |
| 環境共用      | 同一個工具鏈在不同 hook 之間共用，快取比較小，放在 `~/.cache/prek`（跟 pre-commit 的 `~/.cache/pre-commit` 分開）       |

prek 還有自己的 `prek.toml` 設定格式，但 pre-commit 讀不懂。CI 或同事還在用 pre-commit 時，繼續用 YAML。
[prek 與 pre-commit 的相容性](https://prek.j178.dev/compatibility/) · [效能比較](https://prek.j178.dev/benchmark/)

## 需要什麼

- **git 2.54 以上**。Ubuntu 26.04 內建的 2.53 尚未支援設定式 hook，可依[新電腦從零開始](/setup/new-machine/)裡的 PPA 步驟升級。 [Git 2.54 的 hook 手冊](https://git-scm.com/docs/git-hook/2.54.0)
- **prek，而且在 PATH 裡**。用 `mise use -g prek` 裝到全域，官方的 `mise use prek` 則套用到目前專案。用 `git --version` 和 `prek --version` 確認，啟用後若 Git 找不到 prek，commit 或 push 會失敗。 [prek 安裝說明](https://prek.j178.dev/installation/#mise)

## 設定

```ini title="~/.gitconfig（附加）"
[hook "prek.pre-commit"]
	event = pre-commit
	command = prek hook-impl --hook-type=pre-commit --skip-on-missing-config --
[hook "prek.commit-msg"]
	event = commit-msg
	command = prek hook-impl --hook-type=commit-msg --skip-on-missing-config --
[hook "prek.pre-push"]
	event = pre-push
	command = prek hook-impl --hook-type=pre-push --skip-on-missing-config --
```

或用指令寫入：

```bash
for ev in pre-commit commit-msg pre-push; do
  git config --global hook.prek.$ev.event $ev
  git config --global hook.prek.$ev.command "prek hook-impl --hook-type=$ev --skip-on-missing-config --"
done
```

prek 官方的全域範例只設定 `pre-commit` 事件，這裡再依相同格式加入 `commit-msg` 與 `pre-push`。 [prek 的全域 hook 說明](https://prek.j178.dev/cookbook/#enable-a-global-hook-with-git-config) · [git hook 手冊](https://git-scm.com/docs/git-hook)

| 地方                       | 為什麼                                                                                                        |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| hook 名稱用 `prek.<事件>`  | 名稱不能跟 Git 的事件名稱（`pre-commit`、`commit-msg`…）一樣，見下方說明                                      |
| `hook-impl`                | `prek install` 寫進 `.git/hooks/` 的腳本，裡面呼叫的也是這個指令；這裡讓 Git 直接呼叫它                       |
| 結尾的 `--`                | 將 Git 傳入的參數與 prek 的 hook 選擇條件分開。少了它，`commit-msg` 收不到訊息檔名，`pre-push` 收不到遠端資訊 |
| `--skip-on-missing-config` | 沒有設定檔的 repo 直接跳過，不然每個 repo 都會報錯                                                            |

:::note[名稱跟事件名稱一樣會怎樣]
git 2.55 起，hook 名稱等於任何已知的事件名稱都會直接報錯。最常見的是早期寫成 `[hook "pre-commit"]`（pre-commit 這個工具剛好跟事件同名）：

```text
fatal: hook friendly-name 'pre-commit' collides with a known event name; please choose a different friendly-name
```

而且只在真的觸發 hook 時才出錯（commit、checkout、clone 等），看起來像隨機發作。2.54 沒有這個檢查，所以從 2.54 升上來才會突然壞掉。
名稱只要不等於事件名稱就好，`prek.pre-commit`、`prek-pre-commit` 在 2.54、2.55 都能用。
:::

## 從 pre-commit 換過來

原本全域 hook 用 pre-commit 的話，先裝好 prek。用 `git config --global --get-regexp '^hook\.'` 確認原有的區段，先備份全域 Git 設定。以下適用於原本名為 `pre-commit.<事件>`、尚未配置同名 `prek.<事件>` 的區段：

```bash
for ev in pre-commit commit-msg pre-push; do
  git config --global --rename-section "hook.pre-commit.$ev" "hook.prek.$ev" &&
    git config --global "hook.prek.$ev.command" "prek hook-impl --hook-type=$ev --skip-on-missing-config --"
done
```

如果某個事件的舊區段不存在，略過該事件的轉換。要補上缺少的事件，可依上方「設定」一節加入。若出現其他錯誤，先核對目前設定再決定是否還原備份。各 repo 的 `.pre-commit-config.yaml` 不用改。prek 的環境快取跟 pre-commit 分開，初次執行需要的工具環境若尚無快取，會重新建立。 [Git 設定檔與區段改名](https://git-scm.com/docs/git-config)
pre-commit 可以先留著，等確定都不用了再移除。

## 不要再執行 install

`prek install`（或 `pre-commit install`）會在 repo 的 `.git/hooks/` 再裝一份，加上全域這份，每個 hook 會跑兩次。
用了全域 hook，只要確認這三種事件沒有重複掛上 hook。其他工具仍可能各自有 hook。

已經裝過的 repo，在該 repo 裡移除（看當初是誰裝的，用對應的工具；不確定就打開 `.git/hooks/<事件>` 看內容）：

```bash
prek uninstall
prek uninstall --hook-type commit-msg
prek uninstall --hook-type pre-push
# 當初用 pre-commit 裝的，就把 prek 換成 pre-commit
```

## 確認

到一個有 `.pre-commit-config.yaml` 的 repo：

```bash
for ev in pre-commit commit-msg pre-push; do
  printf '%-11s → ' "$ev"
  git hook list "$ev"
done
# pre-commit  → prek.pre-commit
# commit-msg  → prek.commit-msg
# pre-push    → prek.pre-push
```

若多出 `hook from hookdir`，檢查 `.git/hooks/<事件>` 是否也是 prek 或 pre-commit 產生的 hook。可先執行 `git config --show-origin --get core.hooksPath`。若有輸出，請改查設定所指定的 hook 目錄。 [Git 的 hook 手冊](https://git-scm.com/docs/git-hook)

手動檢查用 `prek run`（只看暫存的檔案）或 `prek run --all-files`。

## 跳過或關掉 hook

| 想要                          | 做法                                                 | 範圍                                                                         |
| ----------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| 某個 repo 永遠不跑全域 hook   | 在該 repo 執行下方的 `git config`（不加 `--global`） | 寫在該 repo 的 `.git/config`，不進版控；GUI 工具、systemd 服務 commit 也生效 |
| 某個 repo 固定跳過某幾個 hook | 在該 repo 的 `mise.local.toml` 設 `SKIP` 環境變數    | 只在有啟動 mise 的終端機生效                                                 |
| 只跳過這一次                  | `git commit --no-verify`、`git push --no-verify`     | 這一次                                                                       |
| 只關掉這一次的某個事件        | `git -c hook.prek.pre-push.enabled=false push`       | 這一次                                                                       |

### 整個 repo 關掉

在該 repo 裡執行，只影響這個 repo：

```bash
for ev in pre-commit commit-msg pre-push; do
  git config hook.prek.$ev.enabled false
done
git hook list pre-commit   # 顯示 disabled
```

要恢復就 `git config --unset hook.prek.<事件>.enabled`。

### 固定跳過某幾個 hook

prek 會讀 `PREK_SKIP` 環境變數，也接受 pre-commit 的 `SKIP`，值是用逗號分隔的 **hook id**。要跳過整個事件時，使用上表的 Git 選項。 [prek 的跳過說明](https://prek.j178.dev/running-hooks/#skip-hooks-for-one-commit)

```bash
SKIP=ruff,mypy git commit -m "…"
```

想在某個專案固定生效，寫進該專案的 `mise.local.toml`（已經在[全域忽略檔](/git/config/#git-全域忽略檔)裡，不會被提交）：

```toml title="mise.local.toml"
[env]
SKIP = "ruff,mypy"
```

`SKIP` 只存在 mise 有啟動的 shell 裡；從 GUI 工具或 systemd 服務 commit 時不會生效。

:::note[`.pre-commit-config.yaml` 裡的 `ci: skip`]
設定檔裡的 `ci:` 區塊（例如 `skip: [...]`）是給 [pre-commit.ci](https://pre-commit.ci) 雲端服務用的，本機跑 hook 時不會讀。
:::

## 要知道的副作用

- **單點依賴**：所有 repo 都靠這份設定。刪除設定會停用全域檢查，命令失效則可能讓 commit 或 push 中止
- **PATH**：GUI 程式或 systemd 服務可能找不到 `prek`。用 mise 裝的 prek 在 mise 的 shims 目錄，那個目錄要在這些環境的 PATH 裡。見 [PATH 擺法](/setup/path/#實際案例服務裡-commit-找不到-hook-指令)
