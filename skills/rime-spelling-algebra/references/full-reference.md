# Rime Spelling Algebra Full Reference

以下行為已對照本地 librime `master`（`ecc42fd5`）；不據此推定其他發行版本已支援相同運算符或配置。

拼寫運算是 Rime 的字符串變換系統，以規則列表依序對拼寫串進行處理。常用於：

| 配置節點 | 用途 |
|----------|------|
| `speller/algebra` | 定義輸入法接受的拼寫集合（從音節表推導） |
| `translator/canonicalize` | `script_translator` 查音節時逐前綴正規化輸入；需與已編譯 prism 的拼寫一致 |
| `translator/preedit_format` | 輸入框中顯示的文字格式 |
| `translator/comment_format` | 候選注釋的格式 |
| `chord_composer/algebra` | 和絃輸入的按鍵到拼寫的轉換 |
| `chord_composer/output_format` | 和絃輸入的輸出格式 |
| `chord_composer/prompt_format` | 和絃輸入的提示格式 |

---

## 拼寫集合與單字串的差別

`speller/algebra` 在部署時對 `Script` 拼寫集合運算，才會依運算符決定保留原拼寫、增加別名或刪除條目。`preedit_format`、`comment_format`、和絃格式及 `canonicalize` 則對單一字串依序運算；其中 `derive`、`fuzz`、`abbrev` 也只改寫這一個字串，不會同時輸出原文與別名。單字串的型別／可信度標記不會作為格式化結果輸出。

任何規則無法解析時，`Projection::Load` 會清空本次載入的整份規則並回傳失敗；不能假設只是略過該條。

---

## 分隔符

每條規則的格式為 `操作符<sep>參數1<sep>參數2<sep>`，其中分隔符 `<sep>` 是**第一個不在小寫 ASCII `a`–`z` 內的字元**，且用來切分整條規則。因此下列寫法等價：

```yaml
- xform/^([nl])ue$/$1ve/
- xform|^([nl])ue$|$1ve|
- "xform ^([nl])ue$ $1ve "
```

分隔符不能出現在參數中，反斜線不會為它提供轉義；正則或替換字串需要 `/` 時改用 `|` 等分隔符。尾端分隔符通常可省略。YAML 中含 `\u`、`\1` 等反斜線時，使用單引號或未加引號的字串，避免被 YAML 雙引號轉義處理。

---

## 運算符

### `xlit`　逐字替換

將左側字元集中的每個字元，按位置對應替換為右側字元集中的字元。左右字元集長度必須相等，支援 UTF-8 字元（含漢字）。

```
xlit/<左側字元集>/<右側字元集>/
```

**範例：**

```yaml
# 倉頡：將字母替換為對應倉頡字根名稱
- xlit|abcdefghijklmnopqrstuvwxyz|日月金木水火土竹戈十大中一弓人心手口尸廿山女田難卜符|

# 注音：將按鍵映射為注音符號
- xlit|1qaz2wsxedcrfv5tgbyhnujm8ik,9ol.0p;/-6347 |ㄅㄆㄇㄈㄉㄊㄋㄌㄍㄎㄏㄐㄑㄒㄓㄔㄕㄖㄗㄘㄙㄧㄨㄩㄚㄛㄜㄝㄞㄟㄠㄡㄢㄣㄤㄥㄦˊˇˋ˙ |
```

---

### `xform`　正則取代（不保留原拼寫）

以正則表達式匹配並替換，若發生替換則**移除原拼寫**，只保留替換結果。用於強制改寫拼寫。

```
xform/<正則模式>/<替換字串>/
```

**範例：**

```yaml
# 將 nue/lue 統一為 nve/lve（改寫，不保留 nue）
- xform/^([nl])ue$/$1ve/

# preedit_format：還原顯示，把 v 改回 ü
- xform/([nl])v/$1ü/

# 去除聲調數字（1–5），只保留音節本體
- xform/[12345]$//

# 大寫首字母（搭配 \u，見下文）
- xform/^([a-z])(.*)$/\u$1$2/
```

---

### `erase`　刪除

刪除完整匹配指定模式的拼寫，使其從有效拼寫集合中消失。

```
erase/<正則模式>/
```

**範例：**

```yaml
# 刪除所有帶聲調數字的拼寫（無調版本必須由其他規則先產生）
- erase/^.*\d$/

# 刪除以 v 結尾的拼寫（不需要此別名時）
- erase/^.*v$/
```

`erase/^$/` 不會清除空字串：`Erasion::Apply` 對空輸入直接略過；集合投影本身也不會加入運算產生的空拼寫。

---

### `derive`　派生（保留原拼寫）

以正則表達式產生**額外**的替代拼寫，原拼寫同時保留。用於容錯、異體輸入等。

```
derive/<正則模式>/<替換字串>/
```

**範例：**

```yaml
# 允許 nue 與 nve 互通（兩者皆可輸入）
- derive/^([nl])ve$/$1ue/

# 允許 gui 與 guei 互通
- derive/ui$/uei/

# 允許省略 zh/ch/sh 的 h（模糊音容錯）
- derive/^zh/z/
- derive/^ch/c/
- derive/^sh/s/

# 允許 ing 與 in 混淆
- derive/ing$/in/
```

#### 第四參數

按分隔後欄位計算（含運算符），`derive` 支援可選的第四欄：`fuzz`、`abbrev` 分別選用對應的派生類型，`correction` 則選用糾錯派生：

```yaml
- derive/^([a-z]).+$/$1/correction   # 設 is_correction，並非 abbrev 類型
- derive/^([a-z]).+$/$1/abbrev       # 等同 abbrev/
- derive/^([nl])ve$/$1ue/fuzz        # 等同 fuzz/
```

`correction` 附加 `log(0.01)` 懲罰，並保留原有拼寫類型；不會自動標為 `kAbbreviation`，也不依賴 `enable_correction` 才將這個標記寫入 prism。未知的第四欄回退為普通 `derive`。

---

### `fuzz`　模糊派生

與 `derive` 相同（在拼寫集合中保留原拼寫），但派生拼寫被標記為 `kFuzzySpelling`，並附加 `log(0.5) ≈ -0.693` 的可信度懲罰。它並非只能出現在多音節詞的中間位置：`script_translator` 的 `strict_spelling` 預設為 `false`，此時模糊拼寫也可獨立匹配；設定為 `true` 時，只排除「單一非正常拼寫涵蓋整個輸入」的邊，不排除多音節詞首／詞尾的模糊拼寫，也不等於關閉補全。

```
fuzz/<正則模式>/<替換字串>/
```

**範例：**

```yaml
# 模糊音：z/zh 不分；獨立輸入的限制另由 strict_spelling 決定
- fuzz/^zh/z/
- fuzz/^ch/c/
- fuzz/^sh/s/

# n/l 不分（模糊）
- fuzz/^n/l/
- fuzz/^l/n/
```

---

### `abbrev`　縮寫派生

與 `derive` 相同（在拼寫集合中保留原拼寫），但產生的派生拼寫被標記為 `kAbbreviation`，附加 `log(0.5) ≈ -0.693` 的可信度懲罰。音節圖有更優拼寫路徑時可剔除縮寫邊；模糊拼寫不會同樣因正常拼寫而被剔除。縮寫也受上述 `strict_spelling` 的整段單音節限制，適合聲母簡拼。

```
abbrev/<正則模式>/<替換字串>/
```

**範例：**

```yaml
# 聲母簡拼：只保留首字母
- abbrev/^([a-z]).+$/$1/

# zh/ch/sh 雙字母簡拼
- abbrev/^([zcs]h).+$/$1/

# 零聲母的整音節縮寫
- abbrev/^([aeiouv]).+$/$1/
```

---

### `reorder`　依指定鍵序重排

依給定的 UTF-8 字元順序，重排每一段完全由這些字元組成的連續片段；不在鍵序中的字元保持原位，並分隔各片段。預設保留重複字元，第三欄為 `dedup` 時在每個片段內去重。

```yaml
- reorder/zyx/          # xzyaxzy → zyxazyx
- reorder/zyx/dedup/    # xzxyaxzy → zyxazyx
```

此運算符可同時用於部署期拼寫集合和執行期 `script_translator` 的 `canonicalize`。例如主詞庫碼節含 `xzy`，以下把編譯後拼寫與執行期查詢均正規化為 `zyx`：

```yaml
speller:
  algebra:
    - reorder/zyx/
translator:
  canonicalize:
    - reorder/zyx/
```

`canonicalize` 不是 preedit 格式，也不直接改寫 `context.input` 或重新編譯 prism。此版本在一般音節匹配路徑逐個輸入前綴套用它並精確查詢，檢查的原始前綴長度最多為 prism 的最長鍵長（位元組）；使用 `dedup` 等會縮短字串的規則時，不保證超過此上限的原始輸入仍可匹配。補全路徑仍以原始剩餘輸入作 `ExpandSearch`，不要假設補全也套用相同正規化。

---

## 各運算符行為對照

下表描述拼寫集合投影；「正常」指規則不新增特殊標記，既有模糊／縮寫／糾錯屬性仍會隨來源組合，可信度懲罰也會累加。

| 運算符 | 保留原拼寫 | 新增派生 | 拼寫類型標記 | 可信度懲罰 |
|--------|-----------|---------|------------|-----------|
| `xlit` | 否（改寫） | 是 | 正常 | 無 |
| `xform` | 否（改寫） | 是 | 正常 | 無 |
| `reorder` | 否（改寫） | 是 | 正常 | 無 |
| `erase` | 否（刪除） | 否 | — | — |
| `derive` | 是 | 是 | 正常 | 無 |
| `fuzz` | 是 | 是 | `kFuzzySpelling` | `log(0.5)` |
| `abbrev` | 是 | 是 | `kAbbreviation` | `log(0.5)` |
| `derive/.../correction` | 是 | 是 | 保留類型，另設 `is_correction` | `log(0.01)` |

---

## 替換字串中的 Boost Regex 特殊序列

`xform`、`derive`、`fuzz`、`abbrev` 的替換字串使用 Boost.Regex Perl 格式，支援以下特殊序列：

### 反向引用

| 序列 | 說明 |
|------|------|
| `$1`、`$2`…（或 `\1`、`\2`…） | 第 n 個捕獲組的匹配內容 |
| `$&` | 整個匹配的字串 |
| `` $` `` | 匹配之前的字串（前綴） |
| `$'` | 匹配之後的字串（後綴） |

### 大小寫轉換（`\u`、`\l`、`\U`、`\L`、`\E`）

| 序列 | 說明 |
|------|------|
| `\u` | 將**緊接其後的一個字元**轉為大寫 |
| `\l` | 將**緊接其後的一個字元**轉為小寫 |
| `\U` | 將其後所有字元轉為大寫，直到遇到 `\E` 或字串結尾 |
| `\L` | 將其後所有字元轉為小寫，直到遇到 `\E` 或字串結尾 |
| `\E` | 結束 `\U` 或 `\L` 的大小寫轉換範圍 |

**範例：**

```yaml
# \u：首字母大寫（用於 preedit_format 顯示）
- xform/^([a-z])(.*)$/\u$1$2/
# "pinyin" → "Pinyin"

# \U：全部大寫
- xform/^(.*)$/\U$1/
# "abc" → "ABC"

# \L：全部小寫
- xform/^(.*)$/\L$1/
# "ABC" → "abc"

# \U...\E：只大寫部分字串
- xform/^([a-z]+)(_[a-z]+)$/\U$1\E$2/
# "foo_bar" → "FOO_bar"

# \u 結合捕獲組：聲母大寫、韻母保持
- xform/^([a-z])([a-z]*)$/\u$1$2/
# "zhong" → "Zhong"
```

---

## 完整範例

### 朙月拼音（luna_pinyin）典型配置

```yaml
speller:
  algebra:
    - erase/^xx$/                     # 刪除無效音節
    - abbrev/^([a-z]).+$/$1/          # 聲母簡拼
    - abbrev/^([zcs]h).+$/$1/         # zh/ch/sh 雙字母簡拼
    - derive/^([nl])ve$/$1ue/         # nve ↔ nue
    - derive/^([nl])ue$/$1ve/
    - derive/ui$/uei/                 # gui ↔ guei
    - derive/iu$/iou/                 # liu ↔ liou
    - derive/([aeiou])ng$/$1gn/       # 韻尾容錯
    - derive/^(.)uai$/$1uia/          # 韻母調換容錯
    - derive/^zh/j/                   # zh ↔ j 容錯（非標準）

translator:
  preedit_format:
    - xform/([nl])v/$1ü/              # v → ü 顯示
    - xform/([nl])ue/$1üe/
    - xform/([jqxy])v/$1u/
```

### 倉頡字根 preedit_format

```yaml
preedit_format:
  - xlit|abcdefghijklmnopqrstuvwxyz|日月金木水火土竹戈十大中一弓人心手口尸廿山女田難卜符|
```

## Core Source Checkpoints

| 核對項目 | 源碼文件／函數 |
|----------|---------------|
| 運算符註冊、分隔與規則語義 | `src/rime/algo/calculus.cc`: `Calculus::Parse`, `Derivation::Parse`, `Fuzzing::Apply`, `Abbreviation::Apply`, `Correction::Apply`, `Reorder::Apply`; `src/rime/dict/prism.cc`: `Prism::Build` |
| 集合與單字串投影、載入失敗 | `src/rime/algo/algebra.cc`: `Projection::Load`, `Projection::Apply`, `Script::Merge`; `src/rime/algo/spelling.cc`: `Compose`, `Update` |
| 正規化、模糊／縮寫與補全 | `src/rime/gear/script_translator.cc`: `ScriptTranslator::ScriptTranslator`, `ScriptSyllabifier`; `src/rime/gear/translator_commons.cc`: `TranslatorOptions`; `src/rime/algo/syllabifier.cc`: `BuildSyllableGraph` |
| 基本與重排測試 | `test/calculus_test.cc`: `RimeCalculusTest`; `test/algebra_test.cc`: `RimeAlgebraTest` |
