# Rime Lua Full Reference

## 本地核對基準

本次僅依本地原始碼核對（2026-11-30），未抓取遠端版本：

- librime core：本地 `master`，`ecc42fd551a640ec4c82d0eb2d7ec60d542a87d6`。
- `plugins/lua`：獨立的 librime-lua 插件倉庫；本地 `master`，提交 `40a921789af817afbd8691a2f2a08b63812f1cc0`。

Lua 名稱、參數、回傳值與可寫欄位須以該插件的綁定為準；core 的 C++ 宣告本身不能證明 Lua 已匯出同名介面。例如本地 core 的 `AbortComposition`、`abort_notifier` 並未出現在此插件的 Context 匯出表中。這不是所有插件版本、前端發行版或完整 stub 的相容性保證。

## 資源：librime.lua

[librime.lua](../assets/librime.lua) 是供 [lua-language-server](https://github.com/LuaLS/lua-language-server) 使用的類型標注檔（`---@meta`），輔助補全與型別檢查；它不是可執行的實作，也不保證涵蓋所有介面或表達所有生命週期、可寫性限制。

一般屬性名稱與方法簽名可參照 librime.lua；下文另說明容易被標注掩蓋的限制。遇到差異時，請核對實際安裝版本的插件匯出表與 core 實作。

### 設定 lua-language-server

在專案根目錄的 `.luarc.json` 中加入：

```json
{
  "workspace.library": ["/path/to/skills/rime-lua/assets"]
}
```

或在 Neovim / VSCode 的 lua-language-server 設定中指定 `workspace.library`，指向 `assets/librime.lua` 所在目錄。

---

## 組件在 schema.yaml 中的引用語法

詳見 **rime-gears** skill 的 Lua 組件引用語法總覽，摘要如下：

```yaml
engine:
  processors:
    - lua_processor@func_name          # rime.lua 中的全域函數
    - lua_processor@*module_name       # lua/module_name.lua 模組
    - lua_processor@*module_name@ns    # 指定命名空間（可建立多個實例）
    - lua_processor@*pkg.module*subtable*processor@ns
  translators:
    - lua_translator@*date_translator
  filters:
    - lua_filter@*my_filter
  segmentors:
    - lua_segmentor@*my_segmentor
```

引用分兩層解析：core 的 `Ticket` 先拆出組件類別，插件再將其餘部分解析為 Lua 識別式與可選的 `@ns`。前導 `*` 表示 `require("module_name")`；後續 `*` 才是逐層 table 欄位存取。例如 `*pkg.module*subtable*processor@ns` 取 `require("pkg.module").subtable.processor`，`env.name_space` 為 `ns`。沒有前導 `*` 時，首段是 `rime.lua` 設定的全域值，也可再用 `*` 取子欄位。

沒有尾端 `@ns` 時，命名空間預設是整個 Lua 識別式，例如 `func_name`、`*module_name` 或 `*pkg.module*subtable*processor`，不會自動變成 `processor` 或模組檔名。命名空間決定配置路徑，和模組子表路徑是兩回事。

插件依序在使用者與共用資料目錄的 `lua/?.lua`、`lua/?/init.lua` 搜尋，再沿用原有 `package.path`；`pkg.module` 可對應 `lua/pkg/module.lua` 或 `lua/pkg/module/init.lua`。`rime.lua` 則優先載入使用者版本，僅在檔案不存在時載入共用版本，不會將兩者都載入。

---

## 組件函數規範

### 模組結構

模組可回傳**函數**（僅 func）或**帶生命週期的 table**（含 init/fini/func）：

```lua
-- 方式一：直接回傳函數（無初始化需求時）
local function translator(input, segment, env)
  -- ...
end
return translator
```

```lua
-- 方式二：回傳 table（需要 init/fini 時）
local M = {}

function M.init(env)
  -- 在 env 上儲存跨呼叫的狀態
  env.config = env.engine.schema.config
  env.my_option = env.config:get_string("my_ns/option") or "default"
end

function M.fini(env)
  -- 清理（斷開 notifier 連線等）
  if env.conn then env.conn:disconnect() end
end

function M.func(...)
  -- 主邏輯
end

return M
```

- table 的 `func` 必須是函數，`init(env)` 與 `fini(env)` 均可選；皆以普通函數呼叫，不會傳入 table 的 `self`，不要用冒號定義
- `env` 在載入函數或模組前建立，即使直接回傳函數也可儲存實例狀態；`init` 的回傳值不作為實例使用
- `fini` 在組件析構時呼叫，不是每次按鍵、查詢或協程結束時呼叫；初始化失敗（含 `init` 拋錯或 `func` 無效）時不保證執行，須自行清理已取得的資源
- 狀態請儲存於 `env` 上，不要用模組級別的全域變數（多命名空間時各實例共用模組但各有自己的 `env`）
- `env.name_space` 是解析後的命名空間，預設值見上節；它不會自動將 YAML 內容複製到 `env`

---

### Processor

```lua
-- function(key_event: KeyEvent, env: Env) -> ProcessResult
function M.func(key_event, env)
  if key_event:repr() == "Return" and env.engine.context:is_composing() then
    env.engine.context:commit()
    return 1  -- kAccepted：消費此按鍵
  end
  return 2    -- kNoop：不處理，傳給下一個 processor
  -- return 0 -- kRejected：停止此 processor 鏈，之後仍可能執行 post-processors
end
```

回傳值語意：

| 值 | 常量 | 說明 |
|----|------|------|
| `0` | `kRejected` | 停止此 processor 鏈；本地 core 仍會進入 post-processors，若仍未接受才回報未處理 |
| `1` | `kAccepted` | 接受並消費此鍵，後續 processor 不再收到 |
| `2` | `kNoop` | 忽略，傳給下一個 processor |

插件要求整數回傳值；除 `0`、`1` 外的整數也映射為 `kNoop`。缺少有效函數或 Lua 呼叫出錯時亦為 `kNoop`。

---

### Translator

```lua
-- function(input: string, segment: Segment, env: Env)
-- 透過 yield() 產生候選，無需回傳值
function M.func(input, segment, env)
  if input ~= "date" then return end

  local date = os.date("%Y-%m-%d")
  yield(Candidate("date", segment.start, segment._end, date, "今日日期"))
end
```

- `yield(cand)` 每次呼叫輸出一個候選，可呼叫多次
- `segment.start` 和 `segment._end` 是從 0 起算的 UTF-8 位元組範圍 `[start, _end)`，不是字元序號（`_end` 因 `end` 是 Lua 關鍵字而加底線）
- `return cand` 不會輸出候選；translator/filter 的協程只有 `yield(cand)` 會被取出
- core 會查詢所有啟用的翻譯器並合併非空結果；不是只有本翻譯器沒結果才詢問下一個

---

### Filter

```lua
-- function(input: Translation, env: Env)
-- 完整簽名：function(input: Translation, env: Env, candidates: CandidateList)
-- 透過 yield() 輸出處理後的候選
function M.func(input, env)
  for cand in input:iter() do
    if should_keep(cand) then
      -- 可直接傳遞、修改後傳遞，或跳過
      yield(cand)
    end
  end
  -- 也可在迭代完後 yield 額外候選
end
```

- `input:iter()` 回傳消耗式惰性迭代器，取出當前候選後會推進上游，可能預先觸發下一個候選的生成
- 不 yield 某個候選即等於過濾掉它
- 第三參數是選單持有的 `CandidateList*` userdata，不是 Lua table；不用時可省略函數形參，也不要跨呼叫保存它
- 修改候選須遵守下節的動態類型可寫性限制；不能假設 `cand.comment = ...` 對每種候選都有效
- table 可另提供 `tags_match(segment, env) -> boolean`；否則依 `<env.name_space>/tags` 配置匹配，未配置 tags 時適用所有分段

---

### Segmentor

```lua
-- function(segmentation: Segmentation, env: Env) -> boolean
function M.func(segmentation, env)
  -- true 嘗試同一位置的下一個 segmentor；false 停止這一輪的 segmentor 鏈
  local start = segmentation:get_current_start_position()
  local input = segmentation.input
  local seg_input = input:sub(start + 1)  -- Lua 字串從 1 開始，Rime 位置從 0 開始

  if #seg_input == 0 then return true end

  local seg = Segment(start, start + #seg_input)
  seg.tags = Set({"my_tag"})              -- 新分段設定自定義 tag
  segmentation:add_segment(seg)
  return false                            -- core 仍可前進至下一個位置繼續分段
end
```

請回傳真正的 boolean（Lua 的 `0` 也是真值）。`seg.tags` 讀取時會轉成集合副本；修改既有 tags 時，先取出、修改，再指派回 `seg.tags`，沒有 `__set` 方法。

---

## env 物件

`env` 由 Lua 插件在組件初始化時建立，早於可選的 `init`，生命週期與組件實例一致：

| 欄位 | 說明 |
|------|------|
| `env.engine` | `Engine` 物件，可訪問 `schema`、`context` 等 |
| `env.name_space` | 此組件實例解析後的命名空間（有 `@ns` 時為 `ns`，預設值見引用語法） |

自訂欄位可直接掛在 `env` 上（如 `env.cache = {}`），各實例互不干擾。

---

## Context：回傳值與更新

- `ctx:commit()` 回傳 boolean；未組字時為 `false`，否則先發出 `commit_notifier` 再清空 context 並回傳 `true`。若需取得本次上屏文字，應在 commit 回呼內讀取，不能等 `commit()` 返回後才讀。
- `ctx:get_selected_candidate()` 可能為 `nil`；選單、候選索引從 0 起算，`input`、`caret_pos` 及候選範圍使用位元組位置。
- 指派 `ctx.input` 會將 caret 移到輸入尾端並發出 `update_notifier`；指派 `caret_pos` 也會通知更新。回呼中再次修改 context 可能重入，應避免無條件自我觸發。
- `clear_non_confirmed_composition()` 移除尾端狀態低於 `kSelected` 的分段並回傳是否改動，但不通知更新；`refresh_non_confirmed_composition()` 僅在確有清除時再發出更新。它們不是無條件重建整份 composition。
- `delete_current_selection()` 的 `true` 只表示已發出刪除通知，不保證詞庫中的條目實際刪除。
- `composition`、`composition:back()` 等是引擎內部物件的借用介面；不要將分段引用跨越會重建 composition 的操作保存。`engine:apply_schema(Schema(id))` 會轉移新 schema 的所有權，舊 schema/context 相關借用值也不能當成永久快照。

Lua 匯出使用 `WRAPMEM` 時，不會自動保留 C++ 的預設參數；例如 `ctx:pop_input(1)`、`ctx:delete_input(1)` 應明確傳入長度。

---

## 讀取 Schema 配置

```lua
function M.init(env)
  local config = env.engine.schema.config
  -- 讀取 schema.yaml 中的值
  local page_size = config:get_int("menu/page_size") or 5
  local my_str    = config:get_string("my_translator/option") or ""
  local flag      = config:get_bool("my_translator/enabled")  -- 可能為 nil

  -- 讀取列表
  local rules = config:get_list("speller/algebra")
  if rules then
    local proj = Projection(rules)
    env.proj = proj
  end
end
```

`config` 路徑使用 `/` 分隔，對應 yaml 的層級結構。

---

## Notifier 訂閱

Notifier 用於監聽引擎事件，需在 `fini` 中斷開連線以避免懸空引用。

```lua
function M.init(env)
  local ctx = env.engine.context

  -- 訂閱輸入更新事件
  env.conn = ctx.update_notifier:connect(function(ctx)
    -- ctx.input 已更新
    handle_update(ctx, env)
  end)

  -- 訂閱選項切換事件（option_update_notifier 回呼多一個 name 參數）
  env.opt_conn = ctx.option_update_notifier:connect(function(ctx, name)
    if name == "ascii_mode" then
      env.is_ascii = ctx:get_option("ascii_mode")
    end
  end)
end

function M.fini(env)
  env.conn:disconnect()
  env.opt_conn:disconnect()
end
```

可用的 notifier：

| 屬性 | 觸發時機 | 回呼簽名 |
|------|----------|----------|
| `commit_notifier` | `Context::Commit` 清空組字前 | `fun(ctx)` |
| `select_notifier` | 選擇或確認目前候選時 | `fun(ctx)` |
| `update_notifier` | 輸入、caret 或其他組字狀態通知更新時 | `fun(ctx)` |
| `delete_notifier` | 請求刪除候選時（不保證刪除成功） | `fun(ctx)` |
| `option_update_notifier` | 呼叫 `set_option` 時（即使值相同） | `fun(ctx, name)` |
| `property_update_notifier` | 呼叫 `set_property` 時（即使值相同） | `fun(ctx, name)` |
| `unhandled_key_notifier` | 未處理按鍵時 | `fun(ctx, key)` |

`connect(callback, group?)` 的 `group`（整數）是 Boost.Signals2 的呼叫排序分組，不是互斥鎖，也不會取代同組的其他連線。一般可省略。保留 Connection 並明確 `disconnect()`；只將 Lua 變數設為 `nil` 不等於斷連。回呼的回傳值被忽略，不能用 `return false` 阻止其他訂閱者執行。

---

## Candidate 類型選擇

| 類型 | 建構方式 | 適用場景 |
|------|----------|----------|
| `Candidate` | `Candidate(type, start, _end, text, comment)` | 通用簡單候選 |
| `ShadowCandidate` | `ShadowCandidate(cand, type, text?, comment?, inherit_comment?)` | 保留來源候選，覆寫顯示文字或注釋 |
| `UniquifiedCandidate` | `UniquifiedCandidate(cand, type, text?, comment?)` | 聚合候選；須自行 `append`，建構子不會自行掃描或去重 |
| `Phrase` | `Phrase(memory, type, start, _end, entry)` | 帶語言與詞條資訊；輸出時用 `yield(phrase:toCandidate())` |

經 `Candidate` 介面賦值時：

| 欄位 | 有效的動態類型 |
|------|----------------|
| `type`、`start` / `_start`、`_end`、`quality` | 所有候選 |
| `text` | 僅 SimpleCandidate（即 `Candidate(...)` 產生的候選） |
| `comment`、`preedit` | SimpleCandidate、Phrase 及其子類 Sentence |

其餘類型的這些 `text` / `comment` / `preedit` 賦值會被靜默忽略；Shadow/Uniquified 並非所有欄位都唯讀。若要為包裝候選改 text/comment，請再建構 ShadowCandidate。`type` 必填；省略或空的 text 沿用原文，預設 `inherit_comment=true` 且 comment 為空時沿用原注釋。要清空注釋，使用 `ShadowCandidate(cand, cand.type, "", "", false)`。Shadow 的 preedit 總是取自來源，沒有獨立的 preedit setter。

`cand:get_dynamic_type()` 回傳 `"Sentence"` / `"Phrase"` / `"Simple"` / `"Shadow"` / `"Uniquified"` / `"Other"`，可用來判斷候選來源。

`cand:get_genuine()` 在最外層為 Uniquified 時取第一個來源，再遞迴去除 Shadow 包裝；`get_genuines()` 對最外層 Uniquified 的所有來源執行去除 Shadow。這不是任意順序、任意層次的全包裝展開；例如 Shadow 包住 Uniquified 時仍會得到內層 Uniquified。

`to_phrase()` / `to_sentence()` 是動態轉型，失敗回傳 `nil`，不會替你拆包；必要時先按包裝結構取出來源。`Phrase` / `Sentence` 的 Lua userdata 和 Candidate 不同，傳給需要 Candidate 的介面時先 `toCandidate()`。Phrase 借用 Memory 的 language，不能讓它或其包裝候選活得比所屬 Memory/詞庫資源更久。

---

## Component 動態建立組件

在 Lua 中可動態建立內建 C++ 組件實例：

```lua
function M.init(env)
  -- 在當前引擎下建立一個 script_translator 實例
  env.translator = Component.ScriptTranslator(
    env.engine, env.name_space, "script_translator"
  )
end

function M.func(input, segment, env)
  local translation = env.translator:query(input, segment)
  if not translation then return end
  for cand in translation:iter() do
    yield(cand)
  end
end
```

`Component.Processor` / `Component.Segmentor` / `Component.Translator` / `Component.Filter` 亦可用於包裝任意已註冊的組件類別。

以上建構子支援 `(engine, namespace, klass)` 與 `(engine, schema, namespace, klass)`；通用工廠找不到類別時可回傳 `nil`，使用前須檢查。持有的 ScriptTranslator/TableTranslator 與 Memory 類似，`disconnect()` 只是清除詞庫/語言資源，並非斷開 core Memory 的內部通知連線；在 `fini` 釋放持有的引用，也不要繼續使用依賴該資源的候選。

---

## Memory：詞庫查詢與使用者詞庫

```lua
function M.init(env)
  -- 使用當前 schema 的詞庫
  env.mem = Memory(env.engine, env.engine.schema)
  -- 註冊同語言 Phrase/Sentence 的記憶回呼，明確執行詞庫更新
  env.mem:memorize(function(commit_entry)
    for _, entry in ipairs(commit_entry:get()) do
      log.info("committed: " .. entry.text .. " " .. entry.custom_code)
    end
    return commit_entry:update(1)
  end)
end

function M.func(input, segment, env)
  -- 查詢詞庫（predictive=false, limit=100）
  if env.mem:dict_lookup(input, false, 100) then
    for entry in env.mem:iter_dict() do
      local cand = Phrase(env.mem, "word", segment.start, segment._end,
                          entry):toCandidate()
      cand.quality = entry.weight
      yield(cand)
    end
  end
end

function M.fini(env)
  env.mem:disconnect()
  env.mem = nil
end
```

`Memory(engine, schema, namespace?)` 的 namespace 預設為 `translator`，不是 `env.name_space`；只有將詞庫配置放在自訂命名空間時才傳入該字串。`dict_lookup` / `user_lookup` 回傳是否找到條目，先查詢才可用對應的 `iter_dict` / `iter_user`；新的查詢會換掉 Memory 內保存的迭代器。`dict_lookup` 的 `limit=0` 表示不限制展開搜尋。

`memorize(callback)` 只註冊回呼，沒有回傳值；回呼則須回傳 boolean。回傳 `true` 不會自動寫入詞庫，須明確呼叫 `commit_entry:update(...)` / `update_entry(...)` 或其他更新方法。core 僅對可寫 user_dict 與同語言、可識別的 Phrase/Sentence 產生這類 CommitEntry；任意 SimpleCandidate 不會自動學習。CommitEntry 及 `get()` 回傳的詞條是回呼期間借用的資料，不要保留到之後使用。

此插件的 `Memory:disconnect()` 只 reset `dict_`、`user_dict_`、`language_`，沒有斷開 core 的 commit/delete/unhandled-key 連線；真正斷連在 core `Memory::~Memory()`。在 `fini` 清除自有 notifier 與 Memory 引用，並確保依賴其 language 的 Phrase 不再被使用；不能將 `disconnect()` 當作可繼續使用 Memory 的「取消訂閱」。

---

## CommitHistory

`env.engine.context.commit_history` 最多保留 **20 條** CommitRecord，包含組字提交及未處理的可列印 ASCII 按鍵（`thru`），不是單純的「20 次上屏」。未帶修飾鍵的 BackSpace/Return 會清空它；一次組字也可能拆成多條記錄。

```lua
local history = env.engine.context.commit_history
local last = history:back()          -- CommitRecord | nil
if last then
  log.info(last.text .. " / " .. last.type)
end

-- 遍歷（由新到舊）
for _, record in history:iter() do
  log.info(record.text)
end
```

`iter()` 第一個值是內部迭代器 userdata，並非數字序號；遍歷期間不要修改 history。`to_table()` 則回傳由舊到新的記錄副本陣列，可用 `ipairs` 取得數字索引。

---

## Projection：拼寫運算

```lua
function M.init(env)
  local rules = env.engine.schema.config:get_list("translator/preedit_format")
  env.proj = Projection()
  if rules then
    assert(env.proj:load(rules), "invalid preedit_format rules")
  end
end

function M.func(input, segment, env)
  local display = env.proj:apply(input, true)  -- 無變換時保留原字串
  -- ...
end
```

也可用 `Projection(rules)`，其中 rules 為 `ConfigList` 或字串陣列；但建構子不回傳 load 成敗，需檢查時應像上例使用 `load` 的 boolean。字串陣列也可直接載入：
```lua
local proj = Projection()
assert(proj:load({"xform/^a$/b/"}))
```

`apply(str, ret_org_str?)` 總是回傳字串。省略第二參數時，底層 `Apply` 回傳 false（例如無規則命中、空規則或套用失敗）會得到 `""`；傳 `true` 才保留原輸入。這不是單純的「找不到規則時自動返回原文」，也不是用 boolean 回報成敗。

---

## 全局工具

| 物件/函數 | 說明 |
|-----------|------|
| `yield(cand)` | 在 translator/filter 中輸出一個候選 |
| `log.info(msg)` | 寫入 INFO 日誌（可用 `rime.INFO` 查看） |
| `log.warning(msg)` | 寫入 WARNING 日誌 |
| `log.error(msg)` | 寫入 ERROR 日誌 |
| `rime_api` | 取得版本、目錄、regex 工具等（見 librime.lua） |

---

## 常見範例

### 動態日期翻譯器

```lua
local function translator(input, segment, env)
  local map = {
    date = os.date("%Y-%m-%d"),
    time = os.date("%H:%M"),
    week = ({"日","一","二","三","四","五","六"})[tonumber(os.date("%w")) + 1],
  }
  local result = map[input]
  if result then
    yield(Candidate(input, segment.start, segment._end, result, ""))
  end
end

return translator
```

### 修改候選注釋的 Filter

```lua
local function filter(input, env)
  for cand in input:iter() do
    if cand.comment == "" then
      -- 包裝候選的 comment setter 可能無效，建立新的顯示包裝
      yield(ShadowCandidate(cand, cand.type, cand.text, "[" .. cand.preedit .. "]"))
    else
      yield(cand)
    end
  end
end

return filter
```

### 讀取開關狀態的 Processor

```lua
local M = {}

function M.init(env)
  local ctx = env.engine.context
  env.ascii = ctx:get_option("ascii_mode")
  env.conn = ctx.option_update_notifier:connect(function(ctx, name)
    if name == "ascii_mode" then
      env.ascii = ctx:get_option("ascii_mode")
    end
  end)
end

function M.fini(env)
  env.conn:disconnect()
end

function M.func(key_event, env)
  if env.ascii then return 2 end  -- 英文模式下不處理
  -- 其他邏輯...
  return 2
end

return M
```

### 使用 LevelDb 持久化自訂資料

```lua
function M.init(env)
  local db = LevelDb("my_plugin_data")
  if db and db:open() then env.db = db end
end

function M.fini(env)
  if env.db then env.db:close() end
end

function M.func(input, segment, env)
  if not env.db then return end
  local value = env.db:fetch("key:" .. input)
  if value then
    yield(Candidate("db", segment.start, segment._end, value, ""))
  end
end
```

---

## 本地原始碼證據

以下路徑相對於此次核對的 librime 工作目錄；插件路徑屬於上述獨立版本，不能只用 core master 證明：

| 範圍 | 主要證據 |
|------|----------|
| 引用、namespace、巢狀模組、生命週期 | core `src/rime/ticket.cc`；插件 `src/lua_gears.h` 的 `LuaComponent::Create`、`src/lua_gears.cc` 的 `raw_init`、`src/modules.cc` 的 `lua_init` |
| 回傳值、filter 參數、yield、tags_match | 插件 `src/lua_gears.cc`、`src/lua_gears.h`、`src/lib/lua_templates.h` 的 `Lua::resume`；core `src/rime/engine.cc` |
| Candidate 可寫性與轉型、Phrase 轉換 | 插件 `src/types.cc` 的 `CandidateReg`、`PhraseReg`、`SentenceReg`；core `src/rime/candidate.{h,cc}`、`src/rime/gear/translator_commons.h` |
| tags 集合副本 | 插件 `src/types.cc` 的 `SegmentReg`、`src/lib/lua_templates.h` 的 `LuaType<std::set<T>>`、`src/lib/lua.cc` 的 `SetReg` |
| Context、notifier、CommitHistory | 插件 `src/types.cc` 的對應 Reg 與 `raw_connect`；core `src/rime/context.{h,cc}`、`src/rime/commit_history.{h,cc}`；本機 Boost.Signals2 的 `detail/signal_template.hpp` |
| Memory/Component 資源與記憶回呼 | 插件 `src/types.cc` 的 `MemoryReg`、`CommitEntryReg`、`src/types_ext.cc`、`src/{script,table}_translator.cc`；core `src/rime/gear/memory.{h,cc}`、`src/rime/language.h` |
| Projection | 插件 `src/types.cc` 的 `ProjectionReg`；core `src/rime/algo/algebra.cc` |
