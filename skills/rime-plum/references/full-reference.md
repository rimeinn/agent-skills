# 東風破² 配方管理

## 安裝或升級工具

東風破² 使用 `rime-cli` 提供的 `rime` 命令。macOS、Linux 或 Git Bash 用以下命令安裝或更新工具。

```sh
curl -fsSL https://raw.githubusercontent.com/rime/plum/master/rime-install | bash
```

Windows PowerShell 使用官方安裝程式。

```powershell
irm https://raw.githubusercontent.com/rime/plum/master/rime-install.ps1 | iex
```

開啟新終端後，執行 `rime --version` 確認版本，執行 `rime env` 查看工作區與前端路徑。[官方入門與部署說明](https://rime.im/blog/rime-recipe-manager/)

## 選擇配方

| 目標 | 寫法 | 解析方式 |
|------|------|----------|
| 名錄中的方案或配方集 | `luna-pinyin`、`:preset` | 依生效名錄查找；本地的 `:name` 也可指向具名配方 |
| GitHub 倉庫 | `lotem/rime-zhung`、`lotem/rime-octagram-data@hant` | 可用分支或標籤指定版本 |
| 具名子配方 | `emoji:customize`、`.:extra` | 在指定倉庫或當前目錄尋找 `<name>.recipe.toml`，其次查該倉庫名錄 |
| 本地配方 | `.`、`../my-rime`、`./menu.recipe.toml` | 從目錄或指定的 TOML 檔案讀取 |

參數緊跟所屬配方。例中 `luna-pinyin` 是套件簡稱，`luna_pinyin` 是要套用語言模型的方案 ID。

```sh
rime install --frontend auto --deploy luna-pinyin :octagram schema=luna_pinyin variant=hant
```

## 配方與工作區的四種 TOML 檔案

| 檔案 | 用途 |
|------|------|
| `recipe.toml`、`<name>.recipe.toml` | 可分享的配方，描述依賴、安裝規則、參數與步驟 |
| `catalog.toml` | 可分享的名錄，用 `[recipes.<id>]` 登記套件或組合多項依賴的配方 |
| `<workspace>/config.toml` | 本機設定，保存擴充名錄、前端與路徑；預設工作區是 `~/.rime` |
| `<workspace>/installed.toml` | 工具維護的 SHA-256 指紋表，用來辨識未受管的檔案與安裝後的手動修改 |

### 撰寫配方

以下 `menu.recipe.toml` 可用 `rime install ./menu.recipe.toml schema=luna_pinyin` 執行。依賴先安裝，步驟再依宣告順序執行。`add` 將方案加入選單；要切換當前方案，可另加 `select` 步驟。`patch.value` 是表示 YAML 值的字串。

```toml
[recipe]
id = "menu"
dependencies = ["luna-pinyin"]

[params.schema]
default = "luna_pinyin"
values = ["luna_pinyin", "luna_pinyin_simp"]

[[steps]]
add = ["{schema}"]

[[steps]]
patch = { config = "{schema}", key = "menu/page_size", value = "7" }
```

要呼叫另一個帶參配方，可在 `[[steps]]` 中寫 `recipe = "emoji:customize"` 與 `params = { schema = "{schema}" }`。必填參數用 `required = true`；`rime list -l` 可查可用參數及預設值。

### 安裝檔案

預設規則將倉庫根目錄的方案、詞典 YAML 和編譯用文字資料（如 `essay.txt`）放入 `src/`，將 `rime.lua`、`*.gram`、`lua/` 與 `opencc/` 放入 `stage/`。預設略過 `*.custom.yaml` 與 `*.recipe.yaml`。

自訂 `[install]` 會取代整套預設規則，須列齊配方所需檔案。`source` 用於編譯，`assets` 用於執行期，`exclude` 優先排除匹配項。以下是包含巢狀詞典、Lua 與自訂短語的套件片段。若個人配方要分發手寫補丁，將對應的 `*.custom.yaml` 明列於 `source`。

```toml
[install]
source = ["*.schema.yaml", "*.dict.yaml", "dicts/*.dict.yaml"]
assets = ["rime.lua", "lua/**", "opencc/**", "custom_phrase.txt"]
```

### 名錄與依賴

內建名錄可透過工作區 `config.toml` 的頂層 `catalogs` 擴充；例如 `catalogs = ["rime/plum"]` 會載入官方倉庫的名錄。配方自身宣告的 `recipe.catalogs` 只在展開該配方的依賴與步驟時生效。

```toml
[recipes.writing]
dependencies = ["luna-pinyin", "stroke"]
```

在這份 `catalog.toml` 所在目錄執行 `rime list :writing`，即可檢視配方集的成員。第三方倉庫缺少配方說明書時，工具會掃描方案、詞典的 YAML 依賴，並用名錄的 `provides`（如 `schema:luna_pinyin`）與本地快取解析。自動化安裝遇到歧義時，依診斷補上明確依賴或修正名錄。`rime catalog add` 可收錄倉庫，`rime catalog sync` 可更新資產索引。[上游 TOML 欄位與校驗規則](https://github.com/lotem/rime-cli/blob/master/docs/formats.md)

### 本機前端與隔離部署

可在 `config.toml` 選配具名設定，例如用 `rime --profile desktop env` 確認下列設定解析出的路徑。

```toml
[profile.desktop]
frontend = "auto"
```

前端可指定 `squirrel`、`weasel`、`ibus-rime`、`fcitx-rime`、`fcitx5-rime` 或 `emacs-rime`。就地模式會把來源與執行期資源安裝到前端用戶目錄，由前端重新部署；倉庫快取仍在工作區。遇到覆寫警告時，比對本地檔案，確認願意捨棄變更後才用 `--force`。

隔離工作區預設依序使用 `pkg/`、`src/`、`stage/`、`target/`。可事先用 `rime download :preset` 填好快取，再用 `rime install --no-download :preset` 安裝。分步驗證可執行 `rime build`、`rime test luna_pinyin` 與 `rime deploy`。路徑以命令列選項優先，其次是環境變數、所選 profile、內建預設。

## 從第一代 plum 遷移

- 舊入口 `rime-install :preset` 仍可用，包裝腳本只安裝來源。要讓使用中的前端重新部署，改用 `rime install --frontend auto --deploy :preset`。
- 將 `emoji:customize:schema=luna_pinyin` 改為 `rime install emoji:customize schema=luna_pinyin`。將 `*-packages.conf` 的配方清單改寫成名錄或主配方的 `dependencies`。
- 將舊式 `recipe.yaml` 的檔案複製規則按用途拆入 TOML 的 `install.source`、`install.assets`，用 `add` 或 `patch` 步驟表達補丁。若仍需使用原有清單或 YAML 配方，可經舊版相容腳本執行。[官方相容入口與回退條件](https://github.com/rime/plum#updating-rime-cli--legacy-plum-v1-compatibility)
