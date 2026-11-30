# Rime Gears Full Reference

本文內建組件行為核對於本地 librime `ecc42fd5`；預設值指程式內建值，部署後的方案、`default` 或 preset 可改寫。本文不據此推定上游最低發行版本。Lua 引用語法另據本地 `plugins/lua`，不代表其他插件版本。

Rime 引擎的各類組件在 `schema.yaml` 中以列表方式配置：

```yaml
engine:
  processors:
    - ascii_composer
    - speller
    # ...
  segmentors:
    - ascii_segmentor
    - abc_segmentor
    # ...
  translators:
    - table_translator
    # ...
  filters:
    - simplifier
    # ...
```

---

## 組件名稱、命名空間與候選流程

`component@namespace` 在第一個 `@` 處分開：前者是註冊類別，後者是傳給實例的配置命名空間，不是另一個 class。是否使用它由組件決定；例如 `table_translator@foo` 讀 `foo`，但 `speller` 固定讀 `speller`，兩種 editor 均讀 `editor`。不能假設每個內建組件加上 `@foo` 後都改讀 `foo`。

`tag` 是 segment 的分類，並非候選的 `type`，也不會因命名空間相同而自動產生。分段器在同一起點優先採用較長段；起訖相同才合併 tags，較長段會取代較短段及其 tags。`Proceed()` 回傳 `false` 會結束本輪分段。

翻譯器依配置順序被查詢，但輸出不是逐個串接。`Menu` 先以 `MergedTranslation` 惰性合併，再按配置順序套用適用於該 segment 的 filters。預設 `Translation::Compare` 比較候選的 `start`（較小優先）、`end`（同起點時較長優先）、`quality`（較高優先）；相鄰流比較平手時先列出的流勝出。`MergedTranslation::Elect` 是依序比較相鄰流、選出第一個不輸下一流者，並非將全部候選作全域排序。`echo_translator`、`reverse_lookup_translator` 等還會覆寫比較規則；調高 `initial_quality` 不保證跨越這些規則或長度優先級。

依據：`src/rime/ticket.cc`（`Ticket::Ticket`）、`src/rime/segmentation.cc`（`AddSegment`）、`src/rime/engine.cc`（`TranslateSegments`）、`src/rime/menu.cc`、`src/rime/translation.cc`（`MergedTranslation::Elect`）與 `src/rime/candidate.cc`（`Candidate::compare`）；基本合併例見 `test/menu_test.cc`。

---

## 處理器（Processors）

處理器依序接收鍵盤事件（KeyEvent）：`kAccepted` 消耗事件，`kRejected` 結束一般 processor 鏈，`kNoop` 繼續交給下一個。未被接受的事件仍會經過 post-processors（如全形字元處理），最後才傳給應用程式（`ConcreteEngine::ProcessKey`）。

### `ascii_composer`

管理 ASCII 模式（西文模式）的切換。

**配置節點：** `ascii_composer`

| 選項 | 說明 |
|------|------|
| `good_old_caps_lock` | 預設 `false`；`true` 時允許 CapsLock 事件傳給系統以保留大寫鎖定，但仍可能同步切換 `ascii_mode`，並非停用模式切換 |
| `switch_key` | 切換鍵與行為的 map；事件處理支援 `Caps_Lock`、`Shift_L/R`、`Control_L/R`、`Alt_L/R`、`Super_L/R`、`Eisu_toggle` |
| `inline_uppercase` | 預設 `false`；中文模式遇大寫字母，且已記錄的原始按鍵串為空或以字母開頭時，進入臨時西文模式 |
| `inline_keypad` | 預設 `false`；組字中接受小鍵盤數字與小數點，必要時進入臨時西文模式 |
| `bindings` | 鍵名到動作的 map，支援 `commit_raw_input`、`commit_raw_input_with_space`、`noop`；提交記錄的原始按鍵串（空時用當前輸入），後者另加空格，並復位至中文模式 |

`switch_key` 的值（切換行為）：

| 值 | 說明 |
|----|------|
| `inline_ascii` | 組字中切入臨時西文，以此組件記錄的原始按鍵串回顯；結束組字後恢復中文。無組字時只切換模式 |
| `commit_text` | 確認當前候選後切換；是否立即上屏取決於 `_auto_commit` 與組字位置 |
| `commit_code` | 提交記錄的原始按鍵串（空時用當前輸入）後切換 |
| `clear` | 清空輸入串後切換 |
| `set_ascii_mode` | 切到西文模式，並清空尚未上屏的內容；若已在西文模式，則不做任何事 |
| `unset_ascii_mode` | 切到中文模式，並清空尚未上屏的內容；若已在中文模式，則不做任何事 |

**範例：**
```yaml
ascii_composer:
  good_old_caps_lock: true
  switch_key:
    Caps_Lock: clear
    Shift_L: inline_ascii
    Shift_R: commit_text
    Alt_L: set_ascii_mode
    Super_L: unset_ascii_mode
```

Shift、Control、Alt、Super 是單獨短按後釋放觸發（500 ms 內），不是 `Alt+x` 一類組合快捷鍵；前端與桌面環境須將按下、釋放事件傳給 Rime。`Caps_Lock` 不支援 `inline_ascii`、`set_ascii_mode`、`unset_ascii_mode`，這些值會退回 `clear`。方案提供 `switch_key` 時會取代預設的整張切換鍵表，不會逐鍵補入預設值。

上述布林值逐項回退讀取 `default`；`bindings` 也以方案整張 map 優先，沒有才用 `default`。組字中的西文模式下，無修飾空白鍵提交輸入並補一個空格，Return／KP_Enter 提交輸入，兩者均復位至中文；沒有組字時的西文按鍵則直接放行。依據：`src/rime/gear/ascii_composer.cc`（`LoadConfig`、`ProcessKeyEvent`、`SwitchAsciiMode`）。

---

### `chord_composer`

和絃輸入處理器，支援多鍵同時按下後作為一組輸入（如注音鍵盤）。

**配置節點：** 經典實作為 `chord_composer`。本地工廠在方案存在 `streaming_chord` 節點時改建 `StreamingChordProcessor`，讀取 `streaming_chord` 配置；以下表格不適用於該分支（`src/rime/gear/chord_composer.cc`，`ChordComposerComponent::Create`）。

| 選項 | 說明 |
|------|------|
| `alphabet` | 參與和絃的 KeySequence 字串；順序同時決定和絃序列化的鍵序，可用 `{鍵名}` 表示命名按鍵 |
| `algebra` | 拼寫運算規則，將和絃按鍵組合轉換為輸入串 |
| `output_format` | 輸出格式運算規則 |
| `prompt_format` | 輸入提示格式運算規則 |
| `use_control` | 是否允許 Ctrl 參與和絃，預設 `false` |
| `use_alt` | 是否允許 Alt 參與和絃，預設 `false` |
| `use_shift` | 是否允許 Shift 參與和絃，預設 `false` |
| `use_super` | 是否允許 Super 參與和絃，預設 `false` |
| `use_caps` | 是否允許 CapsLock 參與和絃，預設 `false` |
| `finish_chord_on_first_key_release` | 第一個鍵釋放時即完成和絃，預設 `false` |
| `bindings` | 鍵名到動作的 map，支援 `commit_raw_input`、`noop`；不是 `key_binder` 的規則列表 |

---

### `express_editor`

簡易編輯器，設定 `_auto_commit = true`：候選確認並到達輸入結尾時自動上屏。空白鍵確認當前候選（無可確認段時嘗試提交），Return 提交保留已選段的原始輸入；Backspace 優先撤回前次選擇，否則刪除光標前一字元並嘗試重開前段，並非一律刪字。未被前序處理器處理的可列印非空白 ASCII 字元預設先提交組字，再放行該字元。

兩種 editor 都透過 `editor/bindings` 的「鍵名 → 動作」map 自訂，不讀 `express_editor/bindings` 或 `fluid_editor/bindings`。`editor/char_handler` 可設 `direct_commit`、`add_to_input` 或 `noop`，覆寫未綁定可列印字元的處理。支援以下動作：

- `confirm`：確認當前候選；是否上屏由 `_auto_commit` 及組字位置決定
- `toggle_selection`：先嘗試重開前一段，否則確認當前候選
- `commit_comment`：提交候選的注釋
- `commit_raw_input`：清除未選部分的翻譯，保留已選段並提交其餘原始輸入碼
- `commit_script_text`：提交組字的 script/preedit 文字，不限定為拼音
- `commit_composition`：先確認當前段；無法確認或確認後沒有候選選單時提交組字
- `revert`：撤回上一次編輯
- `back`：依序嘗試重開前段、撤回前次選擇、刪除前一輸入字元
- `back_syllable`：先嘗試撤回前次選擇，否則依 Phrase 的 spans 刪除前一音節（無切分點時刪一字元）並嘗試重開前段
- `delete_candidate`：發送刪詞通知；可寫且語言匹配的用戶詞典會標記刪除，不保證任意候選都能刪除
- `delete`：刪除一個字元
- `cancel`：截去最後一段起點之後的輸入，無可清除段時清空組字
- `noop`：移除該鍵在 editor 中的動作綁定

依據：`src/rime/gear/editor.cc` 與 `src/rime/engine.cc`（`OnSelect`）。

---

### `fluid_editor`（別名：`fluency_editor`）

流式編輯器，設定 `_auto_commit = false`。空白鍵同樣確認候選，並不自行插入分隔符；到輸入結尾時保留組字，下一次空白鍵可提交。Return 執行 `commit_composition`，尚有候選段時可只確認該段；Control+Return 執行 `commit_raw_input`。Backspace 執行 `back`。未綁定的可列印非空白 ASCII 字元預設加入輸入串並呼叫 `BeginEditing()`。

支援的動作與 `express_editor` 相同，可透過 `editor/bindings` 自訂。

---

### `key_binder`

按鍵重綁定處理器。可在特定條件下，將某個按鍵重新映射為另一個按鍵或動作。

**配置節點：** `key_binder`

| 選項 | 說明 |
|------|------|
| `import_preset` | 導入預設按鍵配置（如 `default`），再在 `bindings` 中覆蓋或補充 |
| `bindings` | 綁定規則列表 |

每條綁定規則：
```yaml
- { when: <條件>, accept: <輸入鍵>, send: <目標鍵> }
# 或發送按鍵序列：
- { when: <條件>, accept: <輸入鍵>, send_sequence: "<序列>" }
# 或切換開關（一般開關反轉，radio 群組循環）：
- { when: <條件>, accept: <輸入鍵>, toggle: <選項名> }
# 或強制設為 true：
- { when: <條件>, accept: <輸入鍵>, set_option: <選項名> }
# 或設為 false（radio 群組中已選項會恢復群組預設）：
- { when: <條件>, accept: <輸入鍵>, unset_option: <選項名> }
# 或切換方案（.next 表示下一個方案）：
- { when: <條件>, accept: <輸入鍵>, select: <schema_id> }
```

`when` 條件：

| 值 | 說明 |
|----|------|
| `always` | 始終生效 |
| `composing` | `Context::IsComposing()` 為真（輸入串或 composition 非空） |
| `has_menu` | 有候選且不在 `ascii_mode` |
| `paging` | 最後一段帶 `paging` tag；選擇上下候選也會設置，不只翻頁 |
| `predicting` | 最後一段帶 `prediction` tag；並非本組件自行產生預測 |

同一 `accept` 同時滿足多項條件時，依 `predicting`、`paging`、`has_menu`、`composing`、`always` 優先；同條件後載入的規則優先。`import_preset` 在部署時先導入 preset 並附加方案 bindings，故不是所有條件下都以最後一條 YAML 規則為準。radio 群組可用 `set_option` 選定指定項。依據：`src/rime/gear/key_binder.cc`（`KeyBindings::Bind`、`PerformKeyBinding`）與 `src/rime/config/legacy_preset_config_plugin.cc`。

---

### `navigator`

光標移動處理器，處理在輸入串中移動光標的按鍵（方向鍵、Home、End 等）。

**配置節點：** `navigator`。`bindings` 是「鍵名 → 動作」的 map，與 `key_binder/bindings` 的規則列表不同。

| 選項 | 說明 |
|------|------|
| `bindings` | 橫排導航按鍵；未覆寫的鍵保留內建綁定 |
| `vertical/bindings` | `_vertical` 為真時的直排導航按鍵 |
| `syllable_jump_position` | 按音節跳轉的光標落點：預設 `after_delimiter` 保留 span 邊界（通常在尾隨分隔符之後），`before_delimiter` 向前略過分隔符；分隔符取自 `speller/delimiter` |

| 動作 | 說明 |
|------|------|
| `rewind`、`forward` | 未選定部分有多個 span 且光標恰在 span 頂點時按音節跳轉，否則逐輸入字元移動 |
| `left_by_char`、`right_by_char` | 逐輸入字元移動，到邊界可迴轉 |
| `left_by_syllable`、`right_by_syllable` | 按 spans 跳轉，可迴轉；spans 包含 segment 端點與候選的音節切分點，並考慮已選部分與尚未翻譯的輸入 |
| `left_by_char_no_loop`、`right_by_char_no_loop` | 逐字元移動且不迴轉 |
| `left_by_syllable_no_loop`、`right_by_syllable_no_loop` | 按 spans 跳轉且不迴轉；向左仍以 `GetConfirmedPosition()` 為下限 |
| `home` | 先到未選定部分起點，再到整個輸入開頭 |
| `end` | 到整個輸入結尾 |
| `noop` | 移除該精確按鍵綁定；navigator 仍可能按 Shift 回退規則處理，否則交給後續處理器 |

預設 `Left/Right` 對應 `rewind/forward`，`Control+Left/Right` 按音節跳轉；直排改用 `Up/Down`。`rewind/forward` 的音節分支可迴轉，逐字元分支不迴轉。只在組字中處理未被前序處理器消耗的按鍵。

精確按鍵未接受時，navigator 與 editor 先嘗試把 Shift 當 Control，再嘗試忽略 Shift；已有 Control 或 Alt 時不作此回退。selector 不作此回退。因此僅對 `Shift+Left` 配 `noop`，仍可能命中 `Control+Left` 或 `Left`。移動前 navigator 會呼叫 `BeginEditing()`。依據：`src/rime/gear/navigator.cc`、`src/rime/gear/key_binding_processor_impl.h`。

```yaml
# <schema_id>.custom.yaml
patch:
  navigator/syllable_jump_position: before_delimiter
  navigator/bindings:
    Left: left_by_char_no_loop
    Right: right_by_char_no_loop
    Control+Left: left_by_syllable_no_loop
    Control+Right: right_by_syllable_no_loop
```

例如 `ni'hao` 的音節邊界，預設停在 `ni'|hao`，`before_delimiter` 停在 `ni|'hao`；此選項不改變逐字元動作。

#### 預設配置與方案覆寫

本地 `DefaultConfigPlugin` 會在部署時自動引用可選的 `default:/menu`、`default:/navigator`、`default:/selector`，再遞迴合併方案配置，同名項目以方案為準（`src/rime/config/default_config_plugin.cc`）。全域設定寫在 `default.custom.yaml`，方案例外寫在 `<schema_id>.custom.yaml`：

```yaml
patch:
  navigator/bindings/Left: left_by_char_no_loop
  selector/bindings/Control+p: previous_candidate
```

空的 `bindings: {}` 不會清除繼承或內建綁定；停用某鍵用 `noop`。修改後重新部署。

---

### `punctuator`

標點符號處理器，將單個按鍵映射到標點符號或文字。

**配置節點：** `punctuator`

| 選項 | 說明 |
|------|------|
| `import_preset` | 導入預設標點配置（如 `default`），再在本節點覆蓋 |
| `half_shape` | 半形標點映射表（map） |
| `full_shape` | 全形標點映射表（map） |
| `symbols` | `punct_translator` 的額外映射表，當目前形狀表沒有該鍵時查詢；processor 與 segmentor 不靠它接收或標記輸入，通常配合 recognizer/matcher 的 `punct` pattern 輸入多鍵符號碼 |
| `use_space` | 組字中是否把空白鍵當標點處理，預設 `false`；沒有組字時仍可查詢空白鍵映射 |
| `digit_separators` | 數字分隔符字元集，預設 `.:`；緊接 `thru` 或 `raw` 類型的數字上屏記錄時，保留該符號而不轉成一般標點 |
| `digit_separator_action` | 僅 `commit` 表示立即提交；預設不立即提交，可再接數字／空格，或重按同一符號改回一般標點 |

映射值可以是：
- 字串：確認唯一標點候選，是否立即上屏取決於 `_auto_commit`
- 列表：循環切換（每次輸入同一鍵輸出不同值）
- `{pair: [開, 閉]}`：交替輸出開/閉括號
- `{commit: 文字}`：立即提交整個組字（包含該標點）

**範例：**
```yaml
punctuator:
  half_shape:
    ",": "，"
    ".": "。"
    "?": "？"
    "!": "！"
    "'": {pair: ["'", "'"]}
    '"': {pair: ['“', '”']}
```

依據：`src/rime/gear/punctuator.cc`／`.h`（`PunctConfig`、`ProcessKeyEvent`、`TranslateAutoCommitPunct`）。

---

### `recognizer`

識別器，嘗試用「當前完整輸入串 + 新字元」匹配正則；成功時 `PushInput()` 並接受按鍵。它本身不設置 tag；tag 由另行配置的 `matcher` 在分段階段產生。

**配置節點：** `recognizer`，或 `recognizer@foo` 對應的 `foo`

| 選項 | 說明 |
|------|------|
| `import_preset` | 部署時導入預設模式（如 `default`）；legacy 插件只處理固定的 `recognizer/import_preset`，自訂命名空間不會自動套用這項語法 |
| `patterns` | 模式名稱到正則表達式的映射，模式名稱即 tag 名稱 |
| `use_space` | 是否允許空白鍵參與識別，預設 `false` |

**範例：**
```yaml
recognizer:
  patterns:
    email: "^[a-z][-_.0-9a-z]*@.*$"
    url: "^(www[.]|https?:|ftp[.:|]|mailto:|file:).*$"
    reverse_lookup: "`[a-z]*'?$"
```

匹配只處理無 Control／Alt／Super 的按下事件：字元範圍 `0x21`–`0x7f`，以及 `use_space: true` 時的空格；不匹配 Backspace、Delete、Return 或釋放事件。當它排在 speller/editor 前且接受字元時，後者不再收到該字元。

`RecognizerPatterns::GetMatch` 對最近已選定位置之後的輸入作 `boost::regex_search`，要求匹配結尾等於輸入結尾，起點等於目前分段終點或既有 segment 起點。依 pattern 名稱的 `std::map` 順序回傳第一個有效匹配，並非將全部匹配打上 tags，也非依 YAML 書寫順序。

寬泛 pattern 會間接影響後續退格：recognizer 只 `PushInput()` 而不 `BeginEditing()`，可能繞過 speller、fluid editor 或 navigator 對先前選段添加 `selected_before_editing` 的時機。這不是 pattern 匹配了退格。只有附加 tag 的需求宜採下方獨立 matcher。

依據：`src/rime/gear/recognizer.cc`／`.h`、`src/rime/context.cc`（`BeginEditing`、`ReopenPreviousSelection`）。

---

### `selector`

候選選擇器，處理數字選擇鍵和候選翻頁按鍵。

**配置節點：** `selector`（可透過 `bindings` 自訂按鍵）

`bindings` 同樣是鍵名到動作的 map；預設配置繼承與方案覆寫見上方 `navigator`。

依 `_vertical` 與 `_linear` 選用 `selector/bindings`、`selector/linear/bindings`、`selector/vertical/bindings` 或 `selector/vertical/linear/bindings`；各 map 分別覆寫各自內建鍵表，並非逐層繼承。預設橫排文字、堆疊選單用 Up/Down 選候選及 Page_Up/Page_Down 翻頁；線性選單用 Left/Right 選候選、Up/Down 翻頁。`raw` 段、沒有 menu、Alt／Super 或釋放事件不處理。

支援的動作：
- `previous_candidate`：選擇上一個候選
- `next_candidate`：選擇下一個候選
- `previous_page`：向前翻頁
- `next_page`：向後翻頁
- `home`：高亮首個候選；已在首個時交給後續處理器
- `end`：光標在輸入結尾時回到首個候選，否則交由後續導航處理（並非跳至末頁）
- `noop`：移除 selector 對該鍵的動作綁定；之後仍可能進入選字鍵判斷

依據：`src/rime/gear/selector.cc`（建構子、`ProcessKeyEvent`、`Home`、`End`）。

---

### `speller`

拼寫處理器，接受字母按鍵並加入輸入串，支援自動上屏、自動清空等功能。

**配置節點：** `speller`

| 選項 | 說明 |
|------|------|
| `alphabet` | 參與拼寫的字元集，預設為 `zyxwvutsrqponmlkjihgfedcba` |
| `initials` | 可作為音節首字的字元集，預設與 `alphabet` 相同 |
| `finals` | 音節末鍵字元集，預設空；前一字元屬於此集合或不在 alphabet 時，下一字元須能作 initials |
| `delimiter` | 音節分隔符字元集，預設空，如 `" '"`；空格仍須啓用 `use_space` 才由 speller 接受 |
| `max_code_length` | 預設 `0`；正值時，已有候選覆蓋至輸入結尾、碼長達標且沒有分隔符，下一個 initials 鍵可先確認它；不是無條件在達長瞬間上屏 |
| `auto_select` | 預設 `false`；啓用時可確認唯一且覆蓋完整輸入、無分隔符的 table/user_table 或 SimpleCandidate 候選；是否上屏仍受 `_auto_commit` 控制 |
| `auto_select_pattern` | 唯一候選自動確認的輸入碼正則，需 `auto_select: true`；在此分支優先於 `max_code_length` |
| `use_space` | 空白鍵是否加入輸入串，預設 `false` |
| `auto_clear` | 預設不清空；`auto` 在加入字元後無候選時清空；`manual` 在下一個被 speller 接受的字元加入前無候選時清空（不限定 initials）；`max_length` 同樣在加入前檢查，且舊輸入長度須達 `max_code_length`（為 `0` 時不限制長度） |

僅處理無 Control／Alt／Super 的可列印 ASCII 按下事件；Shift+space 一律放行，字元也必須屬於 alphabet 或 delimiter。`auto_select_pattern` 僅替代唯一候選自動確認時的碼長條件，不停用另一路 `AutoSelectAtMaxCodeLength`。依據：`src/rime/gear/speller.cc`／`.h`。

---

### `shape_processor`

全形字元處理器；`full_shape` 為真時，將未處理的可列印 ASCII 按下事件轉成全形並提交，不負責切換 `full_shape`。引擎會自動建立為 post-processor，通常不必另列入 `engine/processors`。無額外配置選項（`src/rime/gear/shape.cc`、`ConcreteEngine::InitializeComponents`）。

---

### `lua_processor`

Lua 自訂處理器，由 librime-lua 插件提供。在 `engine/processors` 中以 `lua_processor@` 語法引用 Lua 函數或模組。

```yaml
engine:
  processors:
    - lua_processor@my_processor          # 引用 rime.lua 中的 my_processor 函數
    - lua_processor@*my_processor         # 引用 lua/my_processor.lua 模組
    - lua_processor@*my_processor@ns      # 同上，並指定命名空間為 ns
```

---

## 分段器（Segmentors）

分段器將輸入串劃分為若干 segment，並為每個 segment 打上 tag，供翻譯器識別。

### `abc_segmentor`

標準分段器，從目前分段起點接受符合 `speller/alphabet`、`delimiter`、`initials`、`finals` 的連續部分並打上 `abc` tag，不會替任意尚未分段的字元標記（見 `src/rime/gear/abc_segmentor.cc` 與 `test/segmentor_test.cc`）。

**配置節點：** `abc_segmentor`

| 選項 | 說明 |
|------|------|
| `extra_tags` | 在 `abc` tag 之外額外附加的 tag 列表 |

---

### `affix_segmentor`

前後綴分段器，拆開**已帶指定 tag** 的前綴輸入段；不會自行用 prefix 識別未標記的輸入。通常先由 matcher 產生該 tag，再分成 `<tag>_prefix`、保留原 tag 的碼段，以及可選的 `<tag>_suffix`。實際拆出碼段時，前後綴段標為 `phony` 以避免提交；僅輸入前綴時則只改 tag 與提示，不加 `phony`。適用於反查、副翻譯等場景（`src/rime/gear/affix_segmentor.cc`）。

**配置節點：** 使用者自訂（通常與對應翻譯器同名，如 `reverse_lookup`）

| 選項 | 說明 |
|------|------|
| `tag` | 要處理且由碼段保留的 tag 名稱（預設 `abc`）；須先由其他分段器產生 |
| `prefix` | 前綴字串（如 `` ` ``） |
| `suffix` | 後綴字串（如 `'`），可選 |
| `tips` | 輸入提示文字（顯示於前綴段） |
| `closing_tips` | 後綴段的提示文字，預設與 `tips` 相同 |
| `extra_tags` | 額外附加於碼段的 tag 列表 |

**範例：**
```yaml
engine:
  segmentors:
    - matcher
    - affix_segmentor@reverse_lookup
    - abc_segmentor
    - fallback_segmentor
recognizer:
  patterns:
    reverse_lookup: "^`[a-z]*'?$"
reverse_lookup:
  tag: reverse_lookup
  prefix: "`"
  suffix: "'"
  tips: 〔反查〕
  closing_tips: 〔反查完畢〕
  extra_tags: [abc]
```

---

### `ascii_segmentor`

西文分段器，在 `ascii_mode` 下把目前分段起點至輸入結尾標為 `raw` 並結束本輪分段；本身不提交文字（`src/rime/gear/ascii_segmentor.cc`）。

無額外配置選項。

---

### `matcher`

模式匹配分段器，與 recognizer 共用匹配實作，但不依賴 recognizer processor 存在。裸 `matcher` 讀 `recognizer/patterns`；`matcher@aux_tags` 讀 `aux_tags/patterns`。`use_space` 是 processor 的選項，不限制 matcher 對已進入輸入串的空格作匹配。

每個實例每次最多產生一個匹配 tag；若要同時附加不同輔助 tags，須分別配置 matcher 實例（單純固定附加也可用 `abc_segmentor/extra_tags`）。不同實例匹配到相同起訖才會疊加，較長段取代較短段；其他 segmentor 提前結束本輪也會使後面的 matcher 沒有機會執行。matcher 可以回退移除較後的 segments 以加入匹配段，不能視為只作無副作用的 tag 註記。

```yaml
engine:
  segmentors:
    - ascii_segmentor
    - matcher                    # 讀 recognizer/patterns
    - matcher@aux_tags           # 僅在分段階段使用，不新增 processor
    - abc_segmentor
    - punct_segmentor
    - fallback_segmentor
aux_tags:
  patterns:
    has_emoji: "^[a-z]+$"        # 範例：與 abc 段同長時疊加
```

依據：`src/rime/gear/matcher.cc`、`RecognizerPatterns::GetMatch` 與 `Segmentation::AddSegment`。僅將輔助 patterns 放在 `aux_tags`，可避免主 recognizer 為這些 patterns 接受按鍵。

---

### `punct_segmentor`

標點分段器，查詢 `punctuator` 目前形狀的映射表，為目前起點的一個字元打上 `punct`（數字分隔符情形為 `punct_number`）並結束本輪；不要求該鍵先經 punctuator processor。`symbols` 不由此分段器載入。

無額外配置選項。

---

### `fallback_segmentor`

後備分段器，將所有尚未分段的輸入打上 `raw` tag，通常放在分段器列表的最後。

無額外配置選項。

---

### `lua_segmentor`

Lua 自訂分段器，由 librime-lua 插件提供。

```yaml
engine:
  segmentors:
    - lua_segmentor@my_segmentor          # 引用 rime.lua 中的 my_segmentor 函數
    - lua_segmentor@*my_segmentor         # 引用 lua/my_segmentor.lua 模組
    - lua_segmentor@*my_segmentor@ns      # 同上，並指定命名空間為 ns
```

---

## 翻譯器（Translators）

翻譯器接收帶 tag 的輸入段，回傳候選列表（Translation）。

### `echo_translator`

回聲翻譯器，對任何非空輸入產生 `raw` 類型、quality 為 `-100` 的原碼候選，不檢查 segment tag，也不讀 `tag` 配置。其 `EchoTranslation::Compare` 在已有候選或還有其他未耗盡的流可比較時會自行耗盡，作為候選合併階段的後備。無配置選項（`src/rime/gear/echo_translator.cc`）。

---

### `punct_translator`

標點翻譯器，將 `punct` tag 的輸入段翻譯為標點候選，也接受 `punct_number` 並保留數字分隔符。標點及 symbols 映射在 `punctuator` 節點配置。

無額外配置選項。

---

### `table_translator`

碼表翻譯器，用於形碼（倉頡、五筆等）等查表式輸入法。讀取預編譯詞典（`.table.bin`）和用戶詞典。

**配置節點：** `translator`（或自訂命名空間）

**碼表／音節翻譯器常用選項：** 分別由 `TranslatorOptions`、`DictionaryComponent`、`UserDictionaryComponent` 讀取；共享讀取選項不等於每種翻譯器都使用所有選項。

| 選項 | 說明 |
|------|------|
| `tag`、`tags` | segment 含任一指定 tag 即響應。有可讀的 `tag` 時先用該值，再附加 `tags` 列表；未設 `tag` 時由 `tags` 取代預設值；最終列表為空才回退 `abc` |
| `dictionary` | 詞典名稱（對應 `dict.yaml` 的 `name`） |
| `prism` | 棱鏡（拼寫索引）名稱，預設與 `dictionary` 相同。多個方案共用同一詞庫但有各自拼寫規則時，可指定不同的 prism |
| `user_dict` | 用戶詞典名稱；未指定時從 `dictionary` 推導（去掉第一個點及其後綴）。停用請用 `enable_user_dict`，不要用 `user_dict: false` |
| `enable_user_dict` | 是否載入用戶詞典，預設 `true`；設為 `false` 同時停用其查詢與學習 |
| `db_class` | 用戶詞典數據庫類別，預設 `userdb`；本地另註冊 `tabledb`、`stabledb`、`plain_userdb`，檔案格式及可寫性取決於實作 |
| `enable_completion` | 啓用補全候選，預設 `true` |
| `strict_spelling` | 預設 `false`；音節圖中若單一拼寫覆蓋整段輸入，要求其類型為 normal，排除該位置的模糊拼寫或簡拼；不等同停用補全，也不作用於 table 的直接查碼 |
| `contextual_suggestions` | 啓用上下文權重排序，預設 `false`；有無註冊 `grammar` 會影響權重計算，並非啓用即具備語言模型 |
| `initial_quality` | 一般查詞候選的 quality 加成，預設 `0`；不保證壓過較長候選或特殊 Compare 規則，本地造句產生的 `Sentence` 也沒有套用此加成 |
| `max_sentences` | `script_translator` 的最大整句候選數，預設 `1`，夾限至 `1`–`100`（含 `0`、負值均修正為 `1`）。多句時可配合增大 `max_homophones`（如 `8`） |
| `sentence_cutoff_threshold` | 多整句候選的相鄰權重相對差距截斷門檻，預設 `0.1`；較小時更早停止，且門檻隨候選數收緊 |
| `delimiter` | 分隔符字元集，先讀本命名空間，再讀 `speller/delimiter`；結果為空時用一個空格 |
| `preedit_format` | 輸入框中顯示的文字格式（拼寫運算列表） |
| `comment_format` | 候選注釋的格式（拼寫運算列表） |
| `disable_user_dict_for_patterns` | 對完整輸入碼作 `boost::regex_match`，符合時停用該次一般查詞的用戶詞典；不禁止學習，本地 table 造句分支另有例外，見下文 |
| `dictionary_exclude` | 排除系統詞典詞條的文字列表，逐項精確比對，並非正則；作用範圍見下文 |
| `packs` | 附加詞庫包名稱列表（字串列表），在主詞典之外載入對應 `.table.bin`；主 table 與 prism 必須可載入，pack 在執行時可缺省，但部署缺少 pack 原始檔和預編譯檔仍會記錄錯誤 |

`max_sentences`、`sentence_cutoff_threshold` 只用於 `script_translator`，不適用於 `table_translator`。至少兩個音節且沒有可靠的完整匹配詞時才造句，候選數可能少於上限。

依據：`src/rime/gear/translator_commons.cc`／`.h`、`src/rime/gear/table_translator.cc`（`Query`、`TableTranslation::Peek`）、`src/rime/gear/script_translator.cc`（`Evaluate`、`PrepareCandidate`）、`src/rime/algo/syllabifier.cc` 與 `src/rime/gear/poet.cc`；多句的取捨及平手測例見 `test/poet_test.cc`。

#### 詞條黑名單

```yaml
# <schema_id>.custom.yaml
patch:
  translator/dictionary_exclude:
    - "不想要的詞"
    - "另一個詞"
```

`table_translator`、`script_translator` 均支援；自訂實例如 `script_translator@foo` 改用 `foo/dictionary_exclude`。填入詞典原文，精確比對發生在 `simplifier` 轉換之前，涵蓋系統詞典及 `packs` 的查詞、補全和造句用詞。

不影響用戶詞典、不禁止學習，也不過濾其他翻譯器；未排除的短詞仍可能組成相同文字。`disable_user_dict_for_patterns` 則按**輸入碼正則**停用用戶詞典查詢，兩者不可互代。

本地 `TableTranslator::MakeSentence` 直接使用已載入的 `user_dict_`／encoder，沒有再次套用 `disable_user_dict_for_patterns`；故此選項不保證停用 table 造句分支的用戶詞典查詢。要完全不建立用戶詞典，使用 `enable_user_dict: false`。

**`packs` 注意事項：** 本地 `DictCompiler::Compile` 以主詞典的固定 syllabary 編譯各 pack，執行時也共用主 prism；pack 不能新增主詞典未知的音節，預編譯 pack 的音節 ID 亦須相容。每個 pack 使用獨立的 EntryCollector，**不繼承主詞典的單字→編碼表**：已明寫完整音節編碼的詞條不必重複提供單字；省略編碼而要自動編碼的詞條，才需在該 pack 的來源表中提供足夠的單字編碼／stems。這是編譯期的編碼依賴，不是執行時整句候選切分失敗。

詞典依據：`src/rime/dict/dictionary.cc`（`Lookup`、`LookupWords`、`Load`）、`src/rime/dict/dict_compiler.cc`（`Compile`）、`src/rime/dict/entry_collector.cc`（`CreateEntryImpl`、`TranslateWord`）與 `src/rime/dict/user_dictionary.cc`（`UserDictionaryComponent::Create`）。黑名單及 pack 查詢測例見 `test/dictionary_test.cc`，省略編碼後自動編碼的測例見 `test/entry_collector_test.cc`。

**`table_translator` 特有選項：**

| 選項 | 說明 |
|------|------|
| `enable_charset_filter` | 預設 `false`；啓用且 `extended_charset` 為假時套用內建字集過濾 |
| `enable_sentence` | 預設 `true`；直接查詞沒有有效候選時嘗試造句 |
| `sentence_over_completion` | 預設 `false`；直接查詞以補全開頭時，嘗試把整句放在補全前。此分支不要求 `enable_sentence: true` |
| `enable_encoder` | 啓用自動造詞編碼，預設 `false` |
| `encode_commit_history` | 根據上屏歷史自動造詞，預設 `true`（需 `enable_encoder`） |
| `max_phrase_length` | 根據 commit history 串接造詞的最大 Unicode 字元數，預設 `5`；不是所有學習詞條的長度上限 |
| `max_homographs` | 造句詞圖每組相同起訖位置保留的詞條數上限，預設 `1`；不限制一般候選總數 |

---

### `script_translator`（別名：`r10n_translator`）

音節翻譯器，用於拼音、粵拼等拼讀式輸入法。支援音節拆分、整句翻譯。

**配置節點：** `translator`（或自訂命名空間）

使用上方共享選項，並額外支援：

| 選項 | 說明 |
|------|------|
| `spelling_hints` | 以候選 `code().size()` 計算的拼寫提示音節數上限，預設 `0`；原注釋為空時才嘗試產生，不限定拼音或文字字數 |
| `always_show_comments` | 預設 `false`；為真時，拼寫提示即使與 preedit 相同也顯示。仍受 `spelling_hints` 與原注釋是否為空限制，與候選數量無關 |
| `max_homophones` | 造句詞圖中，每組相同起訖位置保留的候選詞數上限，預設 `1`；不限於單音節字。多整句候選可配合調大（如 `8`） |
| `enable_correction` | 預設 `false`；啓用已註冊的 corrector。此版本預設工廠返回 `NearSearchCorrector`；`.correction.bin` 的編譯與載入程式均在 `#if 0` 中，不會因啓用而生成額外 corrector 檔案 |
| `enable_word_completion` | 啓用詞語補全（輸入不完整時補全詞語），預設同 `enable_completion` |
| `max_word_length` | 整條學入用戶詞典的最大音節數，預設 `0`（不限制）；不是輸入碼字元數或可輸入詞長上限 |
| `core_word_length` | 跨相鄰分段組合學習的滑動窗口音節上限，預設 `0`（沿用整段串接）；正值且 `max_word_length` 為正時，實際取兩者較小值 |
| `canonicalize` | 音節匹配時對輸入子串套用的 Projection 規則列表；可處理並擊碼鍵序，與編譯 prism 的 `speller/algebra` 分別生效 |

依據：`src/rime/gear/script_translator.cc`（建構子、`ScriptTranslation::Peek`、`GetOriginalSpelling`）、`src/rime/dict/corrector.cc`（`CorrectorComponent::Create`）及 `src/rime/dict/dict_compiler.cc`（`BuildPrism`）；canonicalize 測例見 `test/syllabifier_test.cc`。

#### 自動學習與長句分段

上屏時學習，需要可寫的用戶詞典。相鄰分段在已確認分段或其他語言分段處結算，不跨越這些邊界組合。

- `core_word_length: 0`：串接整組分段；正值則用滑動窗口學習相鄰完整分段的組合。例如同組「今天／天氣／好」、窗口 `4`，可學「今天天氣」「天氣好」及各分段，不學五音節整串。
- 窗口不拆開單一候選。單一分段超過窗口，仍按 `max_word_length` 判斷是否保存。
- 超過 `max_word_length` 不整條保存；若含多個組成詞且至少一個為多音節詞，仍更新組成詞的使用資訊。

```yaml
# <schema_id>.custom.yaml：啓用最多四音節的相鄰分段組合學習
patch:
  translator/enable_user_dict: true
  translator/max_word_length: 8
  translator/core_word_length: 4
```

這兩項只用於 `script_translator`；碼表造詞使用 `table_translator/max_phrase_length` 等選項。

依據：`src/rime/gear/script_translator.cc`（`ProcessSegmentOnCommit`、`ConcatenatePhrases`、`SaveCommitEntry`、`UpdateElements`）與 `src/rime/gear/memory.cc`（`OnCommit`）。

---

### `history_translator`

歷史翻譯器，將最近上屏的詞語作為候選輸出（重複上一次輸入）。

**配置節點：** `history`（或自訂命名空間）

| 選項 | 說明 |
|------|------|
| `tag` | 響應的 tag，預設 `abc` |
| `input` | 觸發歷史候選的特定輸入串（如 `z`），必須設定，否則不輸出候選 |
| `size` | 最多輸出的歷史候選數，預設 `1`；非正值不限制數量，遍歷現有歷史記錄 |
| `initial_quality` | 候選的初始質量分，預設 `1000` |

**範例：**
```yaml
history:
  input: z
  size: 3
  initial_quality: 1000
```

從最新記錄往前輸出，略過直接穿透的 `thru` 記錄（`src/rime/gear/history_translator.cc`，`Query`）。

---

### `reverse_lookup_translator`

反查翻譯器，將帶有反查 tag 的輸入段，以另一個方案的字音來查詢漢字。

**配置節點：** 裸組件名預設讀 `reverse_lookup`，`reverse_lookup_translator@foo` 讀 `foo`；不會自動回退到 `translator` 配置

| 選項 | 說明 |
|------|------|
| `tag` | 響應的單一 tag，預設 `reverse_lookup` |
| `dictionary`、`prism`、`packs` | 輸入另一套編碼以查字所使用的詞典；prism 預設同 dictionary |
| `target` | 產生反查注釋所用的**配置命名空間**，預設 `translator`，讀取該節點的 `dictionary` 所對應 `.reverse.bin`；不是直接填詞典名 |
| `prefix`、`suffix`、`tips` | 查詞前移除匹配的前後綴，含前綴時設置 segment 提示；也可改用 affix_segmentor 先拆段 |
| `enable_completion` | 預設 `false`；為真時直接查碼補全，否則用音節圖查多音節詞（該音節圖仍允許音節補全） |
| `delimiter`、`strict_spelling` | 音節圖分支使用的分隔符及嚴格拼寫；delimiter 同共享選項回退規則 |
| `comment_format` | 對 target 詞典產生的反查注釋套用格式；無反查結果時保留查詞詞條的原注釋 |
| `preedit_format` | 對保留前後綴的輸入顯示文字套用格式 |

不讀 `overwrite_comment`，不使用用戶詞典，也未把 `dictionary_exclude` 傳入查詞。候選類型固定為 `reverse_lookup`，未套用一般 `initial_quality` 加成。其自訂 `Compare` 在對方為 `sentence`，或自身查詞品質旗標為真且對方為 `completion` 時優先；其他非空對手通常先出。依據：`src/rime/gear/reverse_lookup_translator.cc`（`Initialize`、`Query`、`ReverseLookupTranslation`）；分隔符回歸測例見 `test/reverse_lookup_delimiter_test.cc`。

---

### `schema_list_translator`

方案列表翻譯器，在方案切換介面中輸出可切換的方案候選。通常在 switcher 中使用。

無專屬同名配置節點；只在 Switcher 引擎中輸出。使用方案列表及 `switcher/fix_schema_list_order`（預設 `false`）；目前方案先列出，其餘預設按存取時間排序（`src/rime/gear/schema_list_translator.cc`）。

---

### `switch_translator`

開關翻譯器，輸出當前可切換的選項（如繁/簡、全形/半形等）作為候選，允許用戶透過選擇候選來切換選項。通常與 switcher 搭配使用。

無專屬同名配置節點；只在 Switcher 引擎中輸出，讀取目前方案的 `switches`，折疊選項標籤另受 `switcher/option_list_prefix`、`option_list_suffix`、`option_list_separator`、`abbreviate_options` 等影響（`src/rime/gear/switch_translator.cc`）。

---

### `lua_translator`

Lua 自訂翻譯器，由 librime-lua 插件提供。常用於輸出動態內容（日期、時間、計算結果等）。

```yaml
engine:
  translators:
    - lua_translator@my_translator        # 引用 rime.lua 中的 my_translator 函數
    - lua_translator@*date_translator     # 引用 lua/date_translator.lua 模組
    - lua_translator@*date_translator@dt  # 同上，並指定命名空間為 dt
    - lua_translator@*date/translator     # 引用 lua/date/translator.lua（子目錄）
    - lua_translator@*mod*subtable@ns     # 引用模組內 Lua table 中的子元素
```

---

## 過濾器（Filters）

過濾器接收翻譯器的輸出（Translation），對候選進行篩選、重排或加工。

### `simplifier`

字形轉換過濾器，使用 OpenCC 將候選文字轉換字形（如繁→簡、簡→繁、臺灣用字等）。

**配置節點：** `simplifier`（或自訂命名空間）

| 選項 | 說明 |
|------|------|
| `opencc_config` | OpenCC 配置文件名，預設 `t2s.json`；相對路徑先找用戶 `opencc/`，再找共享 `opencc/`，最後交給 OpenCC 解析；不支援舊 `.ini` 配置 |
| `option_name` | 控制此過濾器開關的選項名稱，預設 `simplification` |
| `tips` | 預設 `none`；`char` 僅在原文為一個 Unicode 字元時產生提示，`all` 全部產生。通常提示原字；`show_in_comment` 為真時改提示轉換結果。兼容舊名 `tip` |
| `show_in_comment` | 預設 `false`；為真時保留主文字，轉換結果須由 `tips: char/all` 才顯示於注釋 |
| `inherit_comment` | 預設 `true`；新提示為空時才沿用原注釋，並非把新舊注釋串接；已有提示時由新提示取代 |
| `comment_format` | 注釋格式的拼寫運算列表 |
| `excluded_types` | 不轉換的當前候選 `type` 列表，預設空（不會自動排除 `punct`）；不是 segment tags |
| `random` | 從多個轉換結果中隨機選擇，預設 `false` |
| `tags` | segment 含任一指定 tag 時才套用此過濾器；空列表或未配置時匹配所有 segment。裸名稱的讀取位置有下述例外 |

**命名空間注意：** `TagMatching(ticket)` 先讀原始 `ticket.name_space + "/tags"`，之後 Simplifier 才把預設 `filter` 改成 `simplifier`。因此裸 `simplifier` 的其他選項讀 `simplifier/*`，tags 卻讀 `filter/tags`；只寫 `simplifier/tags` 不會限制它。需要限制 tags 時，明確用 `simplifier@conversion` 並把所有選項放在 `conversion`（或 `simplifier@simplifier` 配 `simplifier/tags`）。下方反查過濾器有同樣情形。

開關選項須為真才轉換，單是列入 `engine/filters` 不代表已啓用。非 random 模式先嘗試整詞轉換，可展開多個結果；未命中再按整段文字轉換，失敗則保留原候選。展開結果與原文相同時保留原候選，改字時建立 `simplified` 類型的 ShadowCandidate。

依據：`src/rime/gear/simplifier.cc`／`.h`（建構子、`SimplifierComponent::Create`、`PushBack`、`Convert`）、`src/rime/gear/filter_commons.cc`（`TagMatching`）及 `src/rime/candidate.h`（`ShadowCandidate::comment`）；整詞、多結果、鏈式轉換及失敗回退見 `test/simplifier_test.cc`。

常用的 OpenCC 配置文件：

| 文件 | 轉換方向 |
|------|------|
| `t2s.json` | 繁體→簡體 |
| `s2t.json` | 簡體→繁體 |
| `t2tw.json` | 繁體→臺灣正體 |
| `t2hk.json` | 繁體→香港繁體 |
| `s2tw.json` | 簡體→臺灣正體 |
| `s2hk.json` | 簡體→香港繁體 |

**範例：**
```yaml
simplifier:
  opencc_config: t2s.json
  option_name: simplification
  tips: char
```

---

### `uniquifier`

去重過濾器，按輸出文字合併重複候選，保留第一個的位置及顯示文字／注釋，將重複來源收進 `UniquifiedCandidate`，quality 取來源的最大值。並非直接丟棄後續來源；通常放在變字、重排等過濾器之後（`src/rime/gear/uniquifier.cc`、`src/rime/candidate.h`）。

無配置選項。

---

### `charset_filter`（別名：`cjk_minifier`）

內建基本字集過濾器，`extended_charset` 為假時移除包含 CJK 擴展區 A–J、相容漢字及其補充區字元的候選；並非 U+4E00–U+9FFF 白名單，ASCII、假名及其他未排除字元仍可通過。

不支援以自訂命名空間指定字集；例如 `charset_filter@foo` 會記錄不支援並放行，不能當作一般獨立配置實例。裸名稱的 TagMatching 可讀 `filter/tags`。

`cjk_minifier` 註冊為此基本實作；`charset_filter` 只有尚未註冊時才由 gears 提供，可能被其他插件的進階實作替代，屆時需另核對該插件。依據：`src/rime/gear/charset_filter.cc`（`is_extended_cjk`、`Apply`）及 `src/rime/gear/gears_module.cc`。

---

### `reverse_lookup_filter`

反查注釋過濾器，對可解包為 `Phrase` 的候選，使用其原詞條文字查 `.reverse.bin` 並更新原 Phrase 的注釋；不是任意 SimpleCandidate 都會生效，ShadowCandidate 自有注釋也可能遮住更新結果。

**配置節點：** `reverse_lookup`（或自訂命名空間）

| 選項 | 說明 |
|------|------|
| `dictionary` | 用於反查的詞典名稱 |
| `overwrite_comment` | 以反查結果覆寫原注釋，預設 `false` |
| `append_comment` | 預設 `false`；為真且未啓用 overwrite 時，以一個空格把反查結果接在原注釋後。兩者均為假時保留已有注釋，只填空注釋；並無預設前置行為 |
| `comment_format` | 注釋格式的拼寫運算列表 |
| `tags` | 按 segment tags 限制適用範圍，空列表匹配所有；裸組件讀 `filter/tags`，不是 `reverse_lookup/tags`，與 simplifier 的命名空間注意事項相同 |

需要專屬 tags 時使用 `reverse_lookup_filter@reverse_lookup` 或其他明確命名空間；`overwrite_comment` 同時為真時優先於 `append_comment`。依據：`src/rime/gear/reverse_lookup_filter.cc`（`Process`）與 `src/rime/gear/filter_commons.cc`。

---

### `single_char_filter`

單字優先過濾器，只重排輸入流**開頭連續可解包為 `table`／`user_table` Phrase** 的候選，穩定地把單字放到詞語前；遇到第一個其他類型便停止重排，其後順序不改。不是掃描整個選單（`src/rime/gear/single_char_filter.cc`，`SingleCharFirstTranslation::Rearrange`）。

無配置選項。

---

### `lua_filter`

Lua 自訂過濾器，由 librime-lua 插件提供。

```yaml
engine:
  filters:
    - lua_filter@my_filter                # 引用 rime.lua 中的 my_filter 函數
    - lua_filter@*my_filter               # 引用 lua/my_filter.lua 模組
    - lua_filter@*my_filter@ns            # 同上，並指定命名空間為 ns
```

---

## 選單（Menu）

選單選項配置於方案頂層的 `menu` 節點，影響候選頁面的行為。

| 選項 | 說明 |
|------|------|
| `page_size` | 每頁候選數，預設 `5`；小於 `1` 時回退為 `5`，不是夾限為 `1` |
| `alternative_select_keys` | 自訂選字鍵（按 ASCII 字元位置對應頁內索引）；不強制長度等於 page_size，過短時部分候選沒有這類鍵，過長時超出頁大小的索引不能選字 |
| `page_down_cycle` | 翻到最後一頁後再按翻頁是否循環回第一頁，預設 `false` |

未設替代鍵時，數字 `1`–`9`、`0` 依序選第 1–10 項（小鍵盤亦可）；設有替代鍵時，一般無 Control 的可列印鍵改按該字串查找，不再自動兼用數字鍵。以上按鍵須先到達 selector。依據：`src/rime/schema.cc`（`FetchUsefulConfigItems`）與 `src/rime/gear/selector.cc`（`ProcessKeyEvent`、`SelectCandidateAt`）。

---

## 格式化器（Formatters）

### `shape_formatter`

字形格式化器，`full_shape` 為真時把提交文字中的 ASCII 空格及可列印 ASCII 轉為全形；為假時原樣保留，不會把全形反轉成半形。引擎自動建立並在提交時套用，無須 `engine/formatters` 配置（`src/rime/gear/shape.cc`、`ConcreteEngine::InitializeComponents`）。

無需用戶配置。

---

## Lua 組件引用語法總覽

由 librime-lua 插件提供，適用於所有四類 Lua 組件（`lua_processor`、`lua_segmentor`、`lua_translator`、`lua_filter`）。

### 引用方式

| 語法 | 說明 |
|------|------|
| `lua_xxx@func_name` | 引用 `rime.lua` 中定義的全域函數 `func_name` |
| `lua_xxx@*module_name` | 透過 `require` 載入 `lua/module_name.lua` 或 `lua/module_name/init.lua`，回傳組件函數或含 `func` 的組件 table |
| `lua_xxx@*module_name@ns` | 同上，並以 `ns` 作為命名空間（可建立多個實例） |
| `lua_xxx@*dir/module` | 引用子目錄下的模組 `lua/dir/module.lua` |
| `lua_xxx@*mod*table*func@ns` | 引用模組回傳的 Lua table 中的子元素 `table.func` |

Lua 插件會再解析核心傳入的 namespace，因此此處第二個 `@ns` 是插件語法；沒有明確 `@ns` 時，`env.name_space` 保留第一個 `@` 後的整段引用字串（含 `*` 及子欄位）。組件 table 可提供 `init`、`fini`，filter 另可提供 `tags_match`；僅 `return { translator = ..., filter = ... }` 必須再用 `*module*translator` 等選取欄位。搜尋路徑先用戶、再共享資料目錄，然後沿用 Lua 原有 package.path。

核對依據為本地獨立 librime-lua `40a9217` 的 `plugins/lua/src/lua_gears.h`（`LuaComponent::Create`）、`lua_gears.cc`（`raw_init`）及 `modules.cc`（`lua_init`）；其他 Lua 插件版本、使用者模組內容及取代內建組件的外部插件不在此核心核對保證內。

### 模組檔案結構

```
用戶資料目錄/
├── rime.lua            # 全域函數定義（舊式寫法）
└── lua/
    ├── date_translator.lua   # 模組寫法，須 return 組件
    └── mylib/
        └── helper.lua
```

模組寫法範例（`lua/date_translator.lua`）：

```lua
local function translator(input, seg)
  -- 實作內容
end
return translator
```

若模組匯出多個組件，可回傳 table：

```lua
return { translator = ..., filter = ... }
```

在 yaml 中以 `*module*translator` 引用 table 中的 `translator` 欄位。
