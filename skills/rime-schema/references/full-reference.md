# Rime Schema Full Reference

以下 core 行為已對照本地 librime `master`（`ecc42fd5`）；源碼路徑均相對於 librime 倉庫。獨立前端與外掛的預設值需另行核實。

## 文件命名與位置

自訂方案源文件通常放在**用戶資料目錄**；core 查找源文件時優先用戶目錄，再回退至共享資料目錄。採用靜態詞庫時，可以由源文件編譯，也可以重用相容的預編譯產物：

| 文件 | 命名規則 | 說明 |
|------|----------|------|
| `<schema_id>.schema.yaml` | 方案 ID + `.schema.yaml` | 方案定義文件（必需） |
| `<dict_name>.dict.yaml` | 詞庫名 + `.dict.yaml` | 從源碼編譯靜態詞庫時使用；`echo_translator` 等不需要 |

- 建議方案 ID 使用小寫字母、數字、下劃線；core 沒有此字元集的正則校驗。`SchemaUpdate::Run` 要求 `schema/schema_id` 可讀且非空，並據此重新定位方案文件，沒有直接比較傳入文件的 basename 與 ID
- 保持 `schema/schema_id`、方案文件名及 `schema_list` 中的 ID 一致。保持 `translator/dictionary`、詞庫文件 basename 與 header `name` 一致；core 不直接校驗三者相等，但前者決定要載入的資源，header `name` 亦決定要收集的詞條源文件。方案 ID 與詞庫名可以不同
- 啟用方案需在實際部署的 `default.yaml` 的 `schema_list` 中添加 `{schema: <schema_id>}`，通常透過 `default.custom.yaml` 的 `patch` 修改
- 修改後需**重新部署**（Re-deploy）才能生效

編譯後配置和詞庫寫入 `staging_dir`，`SetupDeployer` 的預設為 `<user_data_dir>/build`；部署資源優先從該目錄載入，再回退至 `prebuilt_data_dir`（預設 `<shared_data_dir>/build`）。前端可透過 `RimeTraits` 覆寫這兩個位置。

主要產物為 `<schema_id>.schema.yaml`、`<dict_name>.table.bin`、`<dict_name>.reverse.bin`、`<prism_name>.prism.bin`。`translator/prism` 未設定時使用詞庫名；`packs` 另有各自的 `.table.bin`。這些是產物，持久修改應作用於源文件或 custom patch。

---

## schema.yaml 頂層結構

```yaml
schema:          # 方案元數據
  schema_id: ...
  name: ...
  # ...

switches:        # 可切換選項列表
  - ...

engine:          # 引擎組件配置
  processors:
    - ...
  segmentors:
    - ...
  translators:
    - ...
  filters:
    - ...

speller:         # 拼寫器設定（音節式與形碼方案均可使用）
  ...

translator:      # 翻譯器設定
  ...

punctuator:      # 標點符號映射
  ...

key_binder:      # 按鍵重綁定
  ...

recognizer:      # 輸入模式識別（URL、反查等）
  ...

menu:            # 候選選單設定
  ...
```

---

## schema 元數據

```yaml
schema:
  schema_id: my_schema          # 方案資源 ID；建議使用小寫字母、數字、下劃線
  name: 我的方案                 # 顯示名稱（方案選單中顯示）
  version: "0.1"                # 版本號（字串）
  author:
    - 作者名 <email@example.com>
  description: |
    方案說明文字。
  dependencies:                 # 可選，依賴的其他方案（用於反查等）
    - luna_pinyin
```

---

## switches 開關

`switches` 定義可切換的狀態選項。二態開關對應一個 context option；radio 開關則對應一組 option names。開關只有在組件讀取相應 option 時才產生作用。

```yaml
switches:
  - name: ascii_mode            # 中英文切換，0=中文，1=英文
    reset: 0                    # 引擎初始化／套用方案時重設為 0；不是僅部署時執行
    states: [中文, 西文]

  - name: full_shape            # 全形/半形，0=半形，1=全形
    states: [半形, 全形]

  - name: simplification        # 繁簡轉換，配合 simplifier 使用
    states: [漢字, 汉字]

  - name: extended_charset      # 配合 charset_filter 或 table 的 enable_charset_filter
    states: [通用, 增廣]

  - name: ascii_punct           # 標點符號，0=中文標點，1=西文標點
    states: [。，, ．，]
```

`reset` 未設定時，初始化不改寫該 option，並不保證跨程序記憶；新 context 中未設定的 option 為 false。跨 session 恢復由 `default.yaml` 的 `switcher/save_options` 和 `user.yaml` 的 `var/option/<name>` 配合：core 的方案選單操作只會保存列入 `save_options` 的選項，建立引擎時恢復一次，之後方案的 `reset` 仍可覆蓋它。`key_binder` 或 API 設定 option 不會因此自動寫入該保存節點。

`extended_charset: false` 本身不會啟用過濾；需有相應 filter 或 `translator/enable_charset_filter: true`。core 過濾的是 `is_extended_cjk` 列出的擴展／相容漢字區段，不是按詞頻判定「生僻字」。

### Radio 開關（多選一）

```yaml
switches:
  - options: [trad_general, trad_tw, trad_hk]
    states: [通用繁體, 臺灣正體, 香港繁體]
    reset: 0
```

radio 的 `reset` 是從 0 起算的選項索引；上述例子只定義互斥狀態，具體字形轉換仍需配置讀取各 option 的組件。

---

## engine 引擎組件

引擎由四類組件構成，詳細說明見 **rime-gears** skill。

### 拼音類方案（script_translator）典型配置

```yaml
engine:
  processors:
    - ascii_composer     # 中英切換（Caps/Shift）
    - recognizer         # 識別特殊輸入模式（URL、反查）
    - key_binder         # 按鍵重綁定
    - speller            # 接受字母加入輸入串
    - punctuator         # 標點符號
    - selector           # 候選選擇、翻頁
    - navigator          # 光標移動
    - express_editor     # 空白上屏、Enter 提交原碼
  segmentors:
    - ascii_segmentor    # 西文模式將餘下輸入標為 raw 段
    - matcher            # 配合 recognizer 的模式分段
    - abc_segmentor      # 標準輸入段（打上 abc tag）
    - punct_segmentor    # 標點分段
    - fallback_segmentor # 兜底（打上 raw tag）
  translators:
    - punct_translator   # 標點翻譯
    - script_translator  # 拼音翻譯（音節拆分 + 整句）
  filters:
    - simplifier         # 繁簡轉換（預設讀取 simplification option）
    - uniquifier         # 去重
```

### 形碼類方案（table_translator）典型配置

```yaml
engine:
  processors:
    - ascii_composer
    - recognizer
    - key_binder
    - speller
    - punctuator
    - selector
    - navigator
    - express_editor
  segmentors:
    - ascii_segmentor
    - matcher
    - abc_segmentor
    - punct_segmentor
    - fallback_segmentor
  translators:
    - punct_translator
    - table_translator   # 碼表翻譯（查表式）
  filters:
    - simplifier
    - uniquifier
```

---

## speller 拼寫器

用於拼音、注音及形碼方案；形碼可依需求設定 `alphabet`、`max_code_length` 與自動選字行為，並非所有形碼都必須設定最大碼長。

```yaml
speller:
  alphabet: zyxwvutsrqponmlkjihgfedcba   # 參與拼寫的字元集
  delimiter: " '"                         # 音節分隔符（空格或撇號）
  algebra:                                # 拼寫運算規則（見 rime-spelling-algebra）
    - erase/^xx$/
    - abbrev/^([a-z]).+$/$1/
    - derive/^([nl])ve$/$1ue/
  # 形碼常用選項：
  # max_code_length: 4                   # 已滿碼且候選可自動選定時，下次輸入首碼字元先確認候選
  # auto_select: true                    # 唯一候選符合碼長／模式等條件時自動選定
  # auto_select_pattern: ^[a-z]{4}$      # 與 auto_select 配合，取代唯一候選的碼長判斷
```

自動選定是否立即上屏還取決於 editor 的 `_auto_commit` 等行為；`max_code_length` 與 `auto_select` 屬於 `speller`，不屬於 `translator`。

---

## translator 翻譯器

### script_translator（拼音類）

```yaml
translator:
  dictionary: my_dict           # 選用 my_dict.table.bin 等資源；從源碼編譯時先讀 my_dict.dict.yaml
  prism: my_schema              # 預設與 dictionary 同名；共用詞庫但 algebra 不同時需區分，常用 schema_id
  max_sentences: 1              # 自動組句的候選數上限（此版本限制為 1–100）
  enable_user_dict: true        # 啟用用戶詞庫（記錄上屏習慣）
  spelling_hints: 5             # 顯示原始編碼提示的最大碼節數（0=不顯示）
  preedit_format:               # 輸入框顯示格式
    - xform/([nl])v/$1ü/
  comment_format:               # 候選注釋格式
    - xform/([nl])v/$1ü/
  initial_quality: 1            # 候選優先級偏移
```

此版本的 `script_translator` 不讀取 `enable_sentence`；缺少可靠完整詞候選等條件下會自動組句。不要用 `enable_sentence: false` 聲稱可停用其組句，也不能用 `max_sentences: 0` 停用（會限制為 1）。

### table_translator（形碼類）

```yaml
speller:
  max_code_length: 4            # 拼寫器的最大碼長策略
  auto_select: true             # 拼寫器的唯一候選自動選定策略

translator:
  dictionary: my_dict
  enable_sentence: false        # 形碼通常不需整句
  enable_encoder: true          # 自動造詞
  encode_commit_history: true   # 根據上屏歷史造詞
  max_phrase_length: 4          # 從上屏歷史拼接造詞時的字數上限
  enable_charset_filter: true   # extended_charset 為 false 時過濾指定擴展／相容漢字區段
```

`enable_encoder` 仍需可用的用戶詞庫、主詞庫 `.reverse.bin` 中保存的 `encoder/rules` 及單字編碼／構詞碼；只在 schema 中開啟此選項不會產生編碼規則。

### 多翻譯器（命名空間）

當方案中有多個翻譯器時，非默認翻譯器使用自定義命名空間：

```yaml
engine:
  translators:
    - script_translator          # 使用 translator: 節點
    - script_translator@luna     # 使用 luna: 節點（副翻譯器）

luna:
  tag: luna                      # 響應 luna tag 的輸入段
  dictionary: luna_pinyin
  enable_user_dict: false         # 副翻譯器是否學習可獨立設定
```

命名空間只選擇讀取哪個配置節點，並不自動編譯該節點的詞庫。部署編譯入口讀取主 `translator/dictionary`；副詞庫需要已有產物，或以 `schema/dependencies` 引入主 translator 使用該詞庫的方案。

---

## punctuator 標點符號

```yaml
punctuator:
  import_preset: default        # 導入預設標點（default.yaml 中定義）
  half_shape:                   # 覆蓋或補充半形標點
    ",": "，"
    ".": "。"
    "?": "？"
    "!": "！"
    "'": {pair: ["'", "'"]}
    '"': {pair: ['"', '"']}
    "/": ["／", "÷"]            # 列表：循環切換
```

---

## key_binder 按鍵綁定

```yaml
key_binder:
  import_preset: default        # 導入預設綁定
  bindings:
    - {when: has_menu, accept: minus, send: Page_Up}    # - 翻上頁
    - {when: has_menu, accept: equal, send: Page_Down}  # = 翻下頁
    - {when: always, accept: "Control+period", toggle: ascii_punct}
    - {when: always, accept: "Control+Shift+4", toggle: simplification}
```

`when` 條件：`always`、`composing`（有輸入串）、`has_menu`（有候選）、`paging`（已翻頁）、`predicting`（顯示預測候選）。`import_preset` 的本地 `bindings` 會追加在預設綁定之後；一般 patch 直接替換 `key_binder/bindings` 則會替換整份列表。

---

## recognizer 識別器

與 `matcher` 分段器配合，識別特殊輸入模式：

```yaml
recognizer:
  import_preset: default
  patterns:
    reverse_lookup: "^`[a-z]*'?$"    # 反查模式：以 ` 開頭
    punct: "^/([0-9]0?|[A-Za-z]+)$"  # 符號模式
```

---

## 反查（Reverse Lookup）配置

反查可用另一套詞庫（如拼音）查字，並在候選注釋顯示目標詞庫的編碼。以下片段需合併進既有方案的相應節點，保留其他必要組件：

```yaml
# 1. 此方案須已安裝；部署其主 translator 的詞庫產物
schema:
  dependencies:
    - luna_pinyin

# 2. recognizer 中定義觸發模式
recognizer:
  patterns:
    reverse_lookup: "^`[a-z]*'?$"

# 3. 保留 recognizer processor 與 matcher segmentor
engine:
  processors:
    - recognizer
  segmentors:
    - matcher

# 4. 專用反查翻譯器已會附上目標詞庫的編碼
  translators:
    - reverse_lookup_translator

# 5. 配置節點
reverse_lookup:
  tag: reverse_lookup
  prefix: "`"
  suffix: "'"
  tips: 〔反查〕
  dictionary: luna_pinyin         # 輸入碼所查的詞庫
  target: translator             # 注釋查 translator/dictionary 的 .reverse.bin；填命名空間，不是詞庫名
  preedit_format:
    - xform/([nl])v/$1ü/
  comment_format:
    - xform/^/〔/
    - xform/$/〕/
```

`matcher` 產生 `reverse_lookup` tag，專用翻譯器自行處理 `prefix`／`suffix`；不要求再加入 `affix_segmentor` 或 `reverse_lookup_filter`。`comment_format` 在這裡格式化的是目標編碼，不是輸入詞庫的拼音。

另一種用法是 `affix_segmentor@lookup`（置於 `matcher` 之後）配合 `script_translator@lookup`／`table_translator@lookup`：affix 分離前後綴，普通翻譯器處理中間的碼段，再用獨立節點的 `reverse_lookup_filter@lookup_codes` 補注釋。例如主詞庫為 `my_table` 時：

```yaml
lookup_codes:
  tags: [lookup]
  dictionary: my_table           # 要顯示編碼的詞庫，不是輸入用的反查詞庫
  overwrite_comment: true
```

此 filter 處理具備 `Phrase` 的候選；專用 `reverse_lookup_translator` 產生的是 `SimpleCandidate`，不應把這個 filter 當成專用翻譯器的必要搭配。

---

## menu 選單

```yaml
menu:
  page_size: 5                         # 每頁候選數；未設定或小於 1 時回退為 5
  alternative_select_keys: asdfg      # 選字鍵按字元位置對應頁內索引；建議覆蓋每頁候選
```

core 不校驗選字鍵字串長度必須等於 `page_size`；鍵數不足會缺少相應頁內索引的直接選字鍵。

---

## dict.yaml 格式

### 元數據

```yaml
---
name: my_dict                          # 詞庫名稱，與 translator/dictionary 一致
version: "2024.01.01"
sort: by_weight                        # 排序：original（保持原序）或 by_weight（按權重）
use_preset_vocabulary: true            # 明確啟用預設詞彙資料；省略時預設 false
# vocabulary: essay                   # 可另指定資料名；設定此欄位亦會啟用預設詞彙資料
# columns:                            # 自定義列順序，默認如下：
#   - text                            #   詞條文字
#   - code                            #   編碼
#   - weight                          #   權重
# import_tables:                      # 導入其他詞庫
#   - other_dict
...
```

header 必須含 `name` 與 `version`。預設只有 `text`、`code`、`weight` 三列；若使用構詞碼，需明確設定 `columns: [text, code, weight, stem]`。`use_preset_vocabulary` 啟用且未指定 `vocabulary` 時使用 `essay`，需已安裝來源 `essay.txt`。編譯器不按文字繁簡限制該資料。

`import_tables` 將本詞庫（由 header `name` 定位）及直接列出的 `<name>.dict.yaml` 詞條一起收集到主 table，不會遞迴展開被匯入文件自己的 `import_tables`。因此不要把 header `name` 與檔名不符僅解釋成「校驗失敗」。

### 詞條格式

詞條以 **Tab 分隔**（注意不是空格）：

```
字	zi	1000
詞語	ci yu	100
瓩	qian wa
# 這是注釋
```

- 拼音類：多音節詞各音節間用**空格**分隔（`ci yu`）
- 形碼類：編碼視作整體，不用空格
- 權重可省略
- 精確的 `# no comment` 行出現後，本文件後續以 `#` 開頭的行不再視為注釋（不是 `# nocomment`）

### 形碼詞庫的 encoder

```yaml
encoder:
  exclude_patterns:
    - ^x.*$                   # 以 x 開頭的單字編碼不參與自動造詞
  rules:
    - length_equal: 2         # 二字詞：取每字前兩碼
      formula: "AaAbBaBb"
    - length_equal: 3         # 三字詞：取前兩字首碼 + 末字前兩碼
      formula: "AaBaCaCb"
    - length_in_range: [4, 10] # 四至十字詞：取前三字首碼 + 末字首碼
      formula: "AaBaCaZa"
```

`formula` 每兩個字母是一組座標：大寫 `A`–`T` 從首字起算（`A` 是第一字），`U`–`Z` 從尾字倒數（`Z` 是末字，`Y` 是倒數第二字）；小寫 `a`–`t` 從編碼開頭起算，`u`–`z` 倒數（`z` 是末碼）。重複 `Aa` 會重複取首字首碼，不會自動前進到下一碼。越界座標可被略過，不保證每次都產生公式所列的碼數。

例：單字碼為 `abc def` 時，`AaAbBaBb` 產生 `abde`；`abc def ghi` 套用 `AaBaCaCb` 產生 `adgh`；`abc def ghi jkl mno` 套用 `AaBaCaZa` 產生 `adgm`。這些公式放在 `.dict.yaml` 的 header；運行時 `UnityTableEncoder::Load` 從主詞庫 `.reverse.bin` 讀取保存的規則。

### packs 與編碼來源

schema 的 `translator/packs: [extra]` 載入獨立 `extra.table.bin`，與詞庫 header 的 `import_tables` 不同。編譯 pack 時，`DictCompiler::Compile` 建立新的 `EntryCollector`，只承接主詞庫的固定 syllabary，不承接主詞庫的文字到編碼映射或 stems。

- pack 詞條已有完整編碼時，不必為此重複放入單字表；但每個空格分隔的碼節都必須已在主詞庫 syllabary 中，否則會以 `dropping entry ... invalid syllable` 丟棄
- 詞條省略編碼、需要自動編碼時，所需文字的編碼／構詞碼必須在該 pack 自身及其直接 `import_tables` 中可用；主詞庫的單字表不會自動成為這份映射
- pack 不另建自己的 prism 或 reverse db；運行時共用主詞庫的 prism。檢查 pack 的逐項編譯日誌，不能只憑整體部署返回成功判定每個 pack 都成功

---

## 完整範例

下列 `import_preset: default` 範例依賴已安裝的 `default.yaml` 具有相應節點；core 不保證獨立前端一定附帶這些資料。

### 最簡方案（echo 翻譯器）

驗證引擎基本流程，回顯拼寫器接受的字母輸入：

```yaml
schema:
  schema_id: minimal
  name: 最簡方案
  version: "0.1"

engine:
  processors:
    - speller
    - selector
    - express_editor
  segmentors:
    - fallback_segmentor
  translators:
    - echo_translator
```

### 拼音方案（script_translator）

```yaml
schema:
  schema_id: my_pinyin
  name: 我的拼音
  version: "0.1"
  author:
    - 作者名

switches:
  - name: ascii_mode
    reset: 0
    states: [中文, 西文]
  - name: full_shape
    states: [半形, 全形]
  - name: simplification
    states: [漢字, 汉字]

engine:
  processors:
    - ascii_composer
    - recognizer
    - key_binder
    - speller
    - punctuator
    - selector
    - navigator
    - express_editor
  segmentors:
    - ascii_segmentor
    - matcher
    - abc_segmentor
    - punct_segmentor
    - fallback_segmentor
  translators:
    - punct_translator
    - script_translator
  filters:
    - simplifier
    - uniquifier

speller:
  alphabet: zyxwvutsrqponmlkjihgfedcba
  delimiter: " '"
  algebra:
    - erase/^xx$/
    - abbrev/^([a-z]).+$/$1/
    - abbrev/^([zcs]h).+$/$1/
    - derive/^([nl])ve$/$1ue/
    - derive/ui$/uei/
    - derive/iu$/iou/

translator:
  dictionary: my_pinyin
  max_sentences: 1
  enable_user_dict: true
  preedit_format:
    - xform/([nl])v/$1ü/
    - xform/([jqxy])v/$1u/

simplifier:
  option_name: simplification

punctuator:
  import_preset: default

key_binder:
  import_preset: default

recognizer:
  import_preset: default

menu:
  page_size: 5
```

對應詞庫 `my_pinyin.dict.yaml`：

```yaml
---
name: my_pinyin
version: "2024.01.01"
use_preset_vocabulary: true
...
你	ni
我	wo
他	ta
中文	zhong wen
```

### 形碼方案（table_translator）

```yaml
schema:
  schema_id: my_table
  name: 我的形碼
  version: "0.1"

switches:
  - name: ascii_mode
    reset: 0
    states: [中文, 西文]
  - name: full_shape
    states: [半形, 全形]

engine:
  processors:
    - ascii_composer
    - key_binder
    - speller
    - punctuator
    - selector
    - navigator
    - express_editor
  segmentors:
    - ascii_segmentor
    - abc_segmentor
    - punct_segmentor
    - fallback_segmentor
  translators:
    - punct_translator
    - table_translator
  filters:
    - uniquifier

speller:
  alphabet: zyxwvutsrqponmlkjihgfedcba
  max_code_length: 4
  auto_select: true

translator:
  dictionary: my_table
  enable_sentence: false
  enable_encoder: true
  encode_commit_history: true
  max_phrase_length: 4

punctuator:
  import_preset: default

key_binder:
  import_preset: default

menu:
  page_size: 5
```

---

## 常見錯誤

| 現象 | 原因 |
|------|------|
| 部署後方案不在列表中 | 檢查實際部署的 `default.yaml` 的 `schema_list`、方案文件及解析日誌 |
| 候選為空 | 檢查詞庫資源名、源文件／header、部署產物、拼寫規則及 segment tags；並非只有名稱不符一種原因 |
| 用戶 `build/` 中無 `.table.bin` | 先確認實際 staging/prebuilt 目錄及是否重用預編譯產物，再檢查部署日誌 |
| YAML 解析錯誤 | 縮進使用了 Tab、冒號後缺少空格、字串未加引號 |
| 自定義 Lua 不生效 | 先確認已載入相應外掛，再依外掛檢查文件位置、載入方式及 YAML 引用；core 不定義 Lua 的具體規則 |
| packs 中詞語無法輸入 | 區分已有編碼的碼節是否屬於主詞庫 syllabary，與省碼詞條是否缺少 pack 本地編碼來源；查逐項編譯日誌 |

## Core Source Checkpoints

| 核對項目 | 源碼文件／函數 |
|----------|---------------|
| 方案命名與詞庫來源 | `src/rime/lever/deployment_tasks.cc`: `SchemaUpdate::Run`, `WorkspaceUpdate::Run`; `src/rime/dict/dict_compiler.cc`: `DictCompiler::Compile`, `get_dict_files_from_settings` |
| 產物目錄、詞庫與 prism 命名 | `src/rime/setup.cc`: `SetupDeployer`; `src/rime/service.cc`: `CreateResourceResolver`, `CreateDeployedResourceResolver`; `src/rime/dict/dictionary.cc`: `DictionaryComponent::Create` |
| 開關重設與記憶 | `src/rime/engine.cc`: `ConcreteEngine::InitializeOptions`, `ApplySchema`; `src/rime/switcher.cc`: `RestoreSavedOptions`, `LoadSettings`; `src/rime/gear/switch_translator.cc`: `Switch::Apply`, `RadioGroup::SelectOption` |
| 選項歸屬與組句 | `src/rime/gear/speller.cc`: `Speller::Speller`, `AutoSelectAtMaxCodeLength`, `AutoSelectUniqueCandidate`; `src/rime/gear/table_translator.cc`: `TableTranslator::TableTranslator`, `Memorize`; `src/rime/gear/script_translator.cc`: `ScriptTranslation::Evaluate`; `src/rime/gear/translator_commons.cc`: `TranslatorOptions::TranslatorOptions` |
| 字符集、選字鍵與預設匯入 | `src/rime/gear/charset_filter.cc`: `is_extended_cjk`; `src/rime/schema.cc`: `Schema::FetchUsefulConfigItems`; `src/rime/gear/selector.cc`: `Selector::ProcessKeyEvent`; `src/rime/config/legacy_preset_config_plugin.cc`: `ReviewLinkOutput` |
| raw 分段與上屏策略 | `src/rime/gear/ascii_segmentor.cc`: `AsciiSegmentor::Proceed`; `src/rime/gear/editor.cc`: `Editor::Editor`, `ExpressEditor::ExpressEditor`; `src/rime/context.cc`: `Context::get_option` |
| 反查與副詞庫編譯 | `src/rime/gear/reverse_lookup_translator.cc`: `Initialize`, `Query`, `ReverseLookupTranslation::Peek`; `src/rime/gear/reverse_lookup_filter.cc`: `Process`; `src/rime/gear/affix_segmentor.cc`: `Proceed`; `src/rime/lever/compile_unit.cc`: `CreateDictionaryCompileUnit` |
| header、列定義與注釋 | `src/rime/dict/dict_settings.cc`: `LoadDictHeader`, `GetColumnIndex`, `use_preset_vocabulary`, `GetTables`; `src/rime/dict/entry_collector.cc`: `Collect` |
| encoder 與 packs | `src/rime/algo/encoder.cc`: `TableEncoder::ParseFormula`, `Encode`; `src/rime/gear/unity_table_encoder.cc`: `Load`; `src/rime/dict/dict_compiler.cc`: `Compile`, `BuildTable`; `src/rime/dict/entry_collector.cc`: `CreateEntryImpl`, `TranslateWord`; `test/encoder_test.cc`: `RimeEncoderTest.Encode` |
