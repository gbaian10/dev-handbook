# 開發環境手冊

從一台全新的 Ubuntu 開始，把開發環境裝起來的步驟與背後的觀念：zsh、mise、uv、chezmoi、Docker、ssh、git。
用 [Starlight](https://starlight.astro.build)（Astro）寫成。

## 本機預覽

先準備 Bun 和 Node.js。這個版本的 Astro 需要 Node.js 22.23.4 以上，可先用 `bun --version` 與 `node --version` 確認。 [Bun 安裝說明](https://bun.com/docs/installation) · [Astro 的安裝需求](https://docs.astro.build/en/install-and-setup/)

```bash
bun install --frozen-lockfile
bun run dev              # http://localhost:4321
bun run dev -- --host    # 同一個區網的其他裝置也能看
```

`--frozen-lockfile` 依 `bun.lock` 安裝。啟動開發伺服器後，開啟終端機顯示的網址，應看到手冊首頁。 [Bun 的鎖定檔說明](https://bun.com/docs/pm/lockfile)

## 建置

```bash
bun run build            # 輸出到 dist/
bun run preview          # 預覽建置結果
```

建置成功後，`dist/` 應包含 `index.html`、`404.html` 與 `favicon.svg`。預覽時可開啟首頁和任一章節確認。

Cloudflare Workers 的設定只發布 `dist/`。確定正式網址後，請在 `astro.config.mjs` 設定 `site` 再建置，確認頁面有 canonical 網址且輸出含 sitemap。 [Cloudflare 靜態網站設定](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/) · [Astro 的 site 設定](https://docs.astro.build/en/reference/configuration-reference/#site)

## 結構

```text
src/content/docs/        # 頁面（.md、.mdx），檔名就是網址
astro.config.mjs         # 網站設定與側邊欄
src/styles/custom.css    # 樣式微調
```

新增頁面後要在 `astro.config.mjs` 的 `sidebar` 加一列，才會出現在側邊欄。

## 檢查

已啟用 [全域 prek hook](src/content/docs/git/global-hooks.md) 時，commit 會執行行尾空白、YAML、JSON、markdownlint 及 commit 訊息格式檢查。手動檢查所有檔案可執行下列指令，commit 訊息由 `commit-msg` 事件另行檢查。

```bash
prek run --all-files
```

push 前會先建置網站，再用 [lychee](https://github.com/lycheeverse/lychee) 檢查站內連結與錨點（需要 Docker），外部網址不檢查。手動執行：

```bash
prek run lychee --hook-stage manual
```

commit 訊息格式：`<gitmoji> <type>(<scope>): <描述>`，例如 `📝 docs(ssh): 補充多帳號的設定`。

## 授權

手冊採 [MIT 授權](LICENSE)。

首頁插圖與網站圖示取自 Astro Starlight 範本，同樣採 MIT 授權。 [Astro Starlight 範本](https://github.com/withastro/starlight/tree/main/examples/basics) · [Starlight 授權聲明](public/starlight-license.txt)
