---
title: Python 檢查工具的全域設定
description: 為 Ruff 與 mypy 各放一份使用者設定，供沒有專案設定的單檔腳本或小專案使用。
---

適用 Ubuntu 桌面（`ubuntu-desktop`）、Windows 上的 WSL（`wsl`）和個人遠端伺服器（`personal-server`）。

兩個工具都支援**使用者設定檔**。專案沒有自己的設定時，可以用它為單檔腳本或小專案啟用額外檢查。

## 安裝

用 `uv tool install` 裝成全域指令（見〈[安裝分工](/setup/install-strategy/)〉）：

```bash
uv tool install ruff
uv tool install mypy
ruff --version
mypy --version
```

兩個指令都應各自印出版本，下方範例需要 Ruff 0.17.0 以上。Ruff 官方的 uv 範例用 `ruff@latest` 強制選最新版本。mypy 入門文件示範用 pip，這裡用 uv 將工具裝到獨立環境。 [Ruff 安裝說明](https://docs.astral.sh/ruff/installation/) · [mypy 安裝說明](https://mypy.readthedocs.io/en/stable/getting_started.html#installing-and-running-mypy)

## 全域設定檔放哪裡

| 工具 | 全域設定檔                                | 什麼時候用全域的                                                                                                           |
| ---- | ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| ruff | `~/.config/ruff/ruff.toml`                | 往上找不到任何專案設定（`ruff.toml`、`.ruff.toml`、有 `[tool.ruff]` 的 `pyproject.toml`）                                  |
| mypy | `~/.config/mypy/config`，或 `~/.mypy.ini` | 從目前目錄向上找不到專案設定（`mypy.ini`、`.mypy.ini`、有 `[tool.mypy]` 的 `pyproject.toml` 或有 `[mypy]` 的 `setup.cfg`） |

- **有自己設定的專案照用專案的**，全域設定完全不參與，兩邊不會合併
- 以預設的 XDG 設定目錄為例。若有設定 `XDG_CONFIG_HOME`，可用該目錄下的 `ruff/ruff.toml` 和 `mypy/config`
- mypy 的使用者設定檔採 INI 格式，用 `[mypy]` 區段、`True` 和逗號分隔清單。注意 XDG 路徑下的檔名是 `config`

官方說明：[ruff 的設定檔搜尋](https://docs.astral.sh/ruff/configuration/#config-file-discovery)、[mypy 的設定檔](https://mypy.readthedocs.io/en/stable/config_file.html)。

## 設定內容

這份範例讓 Ruff 啟用所有適用的規則（`select = ["ALL"]`），再依需求排除部分規則。mypy 則開啟 `strict` 並加上額外檢查。Ruff 的 `preview = true` 也會啟用尚未穩定的規則，更新後檢查結果可能改變。

Ruff 的 `ALL`、preview 與下方的規則例外（例如 Claude Code hooks、`unittest` 與中文測試名稱）是我的取捨。想從基礎設定開始，可以先只保留 `target-version` 和 `line-length`，沿用 Ruff 的預設規則。

```toml title="~/.config/ruff/ruff.toml"
required-version = ">=0.17.0"
target-version = "py314"
output-format = "concise"
show-fixes = true
line-length = 88

[lint]
preview = true
select = ["ALL"]

ignore = [
    ### Intentionally disabled
    "line-too-long",             # 格式化工具會盡量換行，仍可能超過字數上限
    "prohibited-trailing-comma", # 與 ruff format 同時使用時候，執行順序將影響結果
    "missing-trailing-comma",    # 會與 ruff format 衝突

    "assert",                                # 允許使用 assert
    "ambiguous-unicode-character-string",    # 不要使用不明確的 Unicode 字元
    "ambiguous-unicode-character-docstring", # 不要使用不明確的 Unicode 字元
    "ambiguous-unicode-character-comment",   # 不要使用不明確的 Unicode 字元
    "missing-terminal-punctuation",          # 註釋結尾應該有標點符號
    "invalid-todo-tag",                      # 禁止使用 TODO 以外的 tag
    "line-contains-fixme",                   # 註釋包含 FIXME
    "line-contains-todo",                    # 註釋包含 TODO

    "function-call-in-default-argument", # 允許在預設引數呼叫函式
    "FBT",                               # 允許將布林值用作位置引數
    "multiple-with-statements",          # 允許巢狀 with
    "EM",                                # flake8-errmsg (錯誤訊息字串要先分配給變數)
    "raise-vanilla-args",                # 允許在引發例外時直接寫長訊息
    "error-instead-of-exception",        # logging 應該用 exception 取代 error
    # "G",      # flake8-logging-format (各種對 logging 的限制)

    ### TODO: Enable gradually
    "undocumented-public-class",   # 未註釋的 public class
    "undocumented-public-package", # 未註釋的 public package
    "undocumented-public-init",    # 未註釋的 public __init__

    ### preview
    "DOC",                                    # pydoclint (docstring 需要完整寫出 return / yield / raise)
    "missing-copyright-notice",
    "non-empty-init-module",
    "blocking-path-method-in-async-function",
]

[lint.per-file-ignores]
"**/hooks/*.py" = [
    "implicit-namespace-package", # hook 腳本由 Claude Code 直接執行，非 package
]
"**/scripts/*.py" = [
    "implicit-namespace-package", # 獨立腳本，非 package
    "print",                      # CLI 腳本允許使用 print
]
"**/tests/test_*.py" = [
    "implicit-namespace-package", # unittest discover 直接收集的測試檔，非 package
    "pytest-unittest-raises-assertion", # 測試只用標準庫 unittest，沒有 pytest.raises 可用
    "D",                          # 測試名稱本身就是說明
    "ANN",                        # 測試與假物件不標型別
    "invalid-function-name",      # 測試名稱用中文描述情境，會夾英文專有名詞
    "non-ascii-name",             # 同上
    "magic-value-comparison",     # 測試裡的數字就是預期值
    "hardcoded-password-string",  # 假 token
    "no-self-use",                # 假物件的方法要照真物件的介面
    "unused-async",               # 同上
    "unused-method-argument",     # 同上
    "too-many-arguments",         # 測試資料產生器用關鍵字參數描述資料
]

[lint.isort]
split-on-trailing-comma = false

[lint.pydocstyle]
convention = "google"

[lint.flake8-type-checking]
exempt-modules = ["typing", "typing_extensions"]

# 沒有專案設定的多半是單檔腳本，門檻比一般應用程式寬；
# 真的太大的函式（約 20 個分支、60 行語句以上）仍然要拆。
[lint.mccabe]
max-complexity = 15 # default is 10

[lint.pylint]
max-returns = 8            # default is 6
max-branches = 15          # default is 12
max-args = 6               # default is 5
max-locals = 20            # default is 15
max-statements = 60        # default is 50
max-statements-in-try = 15 # default is 5

[format]
docstring-code-format = true
skip-magic-trailing-comma = false # 預設就是 false。 當你想要盡可能消除尾隨逗號時候可以暫時性開啟
```

```ini title="~/.config/mypy/config"
[mypy]
python_version = 3.14
strict = True
pretty = True
# <https://mypy.readthedocs.io/en/stable/error_code_list2.html>
enable_error_code =
    ignore-without-code,
    possibly-undefined,
    truthy-bool,
    truthy-iterable,
    redundant-expr,
    explicit-override,
    mutable-override,
    unused-awaitable,
    unimported-reveal
```

- `target-version`、`python_version` 用 Ubuntu 26.04 內建的 Python 3.14
- Python 3.14 預設延遲求值型別標註。Ruff 可依 `target-version = "py314"` 判斷只用於型別標註的匯入。執行時會解析型別標註的程式仍需保留用得到的匯入。 [Python 3.14 的型別標註變更](https://docs.python.org/3.14/whatsnew/3.14.html#pep-649-pep-749-deferred-evaluation-of-annotations) · [Ruff 的 typing-only-import 規則](https://docs.astral.sh/ruff/rules/typing-only-third-party-import/)
- mypy 沒有放 `plugins`（例如 `pydantic.mypy`）：全域設定會套到所有沒設定的地方，那裡不一定裝了那個套件。需要外掛的專案在自己的 `pyproject.toml` 設

## 確認生效

在一個沒有專案設定的資料夾：

```bash
ruff check --show-settings 檔案.py | grep 'Settings path'
mypy --verbose 檔案.py 2>&1 | grep 'Config File'
```

顯示的路徑是 `~/.config/ruff/ruff.toml`、`~/.config/mypy/config` 就是在用全域設定；在有自己設定的專案裡，會顯示專案的設定檔。
