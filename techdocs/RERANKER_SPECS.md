---
parent: 技術文書
sort: 9
has_toc: true
permalink: /techdocs/RERANKER_SPECS.html
---

# 唯音輸入法：DOTF 候選字重排模型與 Manifest 準備指南

本文說明如何為唯音輸入法（vChewing）準備候選字重排（DOTF）模型與 `vchewing-rerank-v1` manifest，以及唯音目前對模型檔案、政策參數與部署方式的要求。讀者包含自行訓練 DOTF 模型的開發者、善解輸入法（BopoMola）與靈犀注音（Lingxi）的模型開發者，以及其他想提供模型或語料的第三方。

唯音目前不隨 App 內建 DOTF 模型；預設輸入仍以 n-gram 統計模型為主。模型與 manifest 由使用者自行匯入或部署，唯音不為第三方模型品質背書。舊版本文曾描述「外部候選字重排衛星應用」與其 `entrypoint` 執行檔；現行架構已改為內建的 Swift `reranker` helper：宿主不執行第三方提供的可執行檔，模型以資料檔形式由 helper 解析。既有 manifest 中的 `entrypoint` 欄位已廢棄；本文附錄保留宿主與內建 helper 的 MCP 協定說明，僅用於解釋運作機理，並非第三方 companion app 的整合規範。

## 支援的模型格式

目前內建 helper 支援下列資料檔格式。模型只會被當作資料解析，不會被當成程式執行。

| 格式 | 判定方式 | 需要的檔案 | 說明 |
|:--|:--|:--|:--|
| DOTF0001 | 檔案開頭為 `DOTF0001` | 單一模型檔 | 字元階層的 pre-LN causal transformer；以文字候選與前文評分，不使用 `readingChain`。 |
| SJTL0001–0006 | 檔案開頭為 `SJTL` 加版本號 | 單一模型檔 | 善解輸入法（BopoMola）的 TinyLM 格式；支援 f32／int8 與 v1–v6 header。 |
| Lingxi select package | 副檔名為 `.onnx` | `model.onnx`、`manifest.json`、`vocab.json`（同目錄） | 靈犀注音「0c-sequence-d512」select package；使用宿主傳入的 `readingChain`。 |

目前的 helper **不支援任意 ONNX 檔案**；只有符合上述 Lingxi select package 結構的 `.onnx` 會被載入。

善解輸入法與靈犀注音各自的 DOTF 支援，均是各專案獨立發展的成果。本文並列介紹這些格式，只是因為唯音的 helper 支援載入它們，並不表示任一方的模型、準備流程或實作依賴另一方。`readingChain` 是唯音宿主與內建 helper 之間的請求欄位，也不是任何一方的專有格式。

## 宿主如何使用模型

1. 唯音的統計引擎產生候選路徑後，依 manifest 的 `max_candidates` 取出最多 N 條候選；連同游標前文 `context`，以及由統計首選候選的 `readingKeys` 攤平取得的 `readingChain`，一起交給 helper。
2. 若使用者沒有開啟外部重排、該客體 App 被停用，或候選的統計差距已達 manifest 的 `tau` 門檻，宿主不呼叫模型，直接維持統計首選。
3. helper 載入 manifest 與模型，透過管道向模型取得每條候選的模型分數。模型只評分，**不新增候選、不改寫候選文字、不自行選定最終結果**。
4. 宿主驗證分數的長度、順序與 `generation`，再依 manifest 的 `weight`、`margin`、`score_base` 與自身統計分數融合。只有在融合後的最佳候選嚴格超過統計首選達 `margin` 時，才會改選。
5. 逾時、模型失敗、分數格式錯誤、manifest／模型驗證失敗時，宿主一律 fail-open，維持原本的組字，不改動客體文字。

`max_candidates` 的硬上限是 16。宿主會把 manifest 的 `max_candidates` 當成候選請求上限；若你希望模型看到較完整的候選池，請在延遲可接受的前提下把此值設為 16。`max_candidates` 設得過小，可能使候選池缺少需要的路徑。

## readingChain 格式

`readingChain` 是唯音宿主傳給內建 helper 的讀音序列。宿主會從統計首選候選（`candidates[0]`）的 `readingKeys` 取得讀音鍵後攤平，每個音節一個字串，依候選的讀音順序排列。它是宿主與 helper 之間的共用欄位；不同模型格式是否使用它，由各自的評分器決定。

- 型別為字串陣列（`[String]`）。一個元素代表一個注音符號音節；不要將多個音節合併成一個元素，也不要在元素內加入空白、連字號或聲調數字。
- 每個音節由注音符號與可選的聲調符號組成，聲調寫在音節尾端：
  - 一聲：不標聲調符號，例如 `ㄓ`、`ㄢ`。
  - 二聲：`ˊ`，例如 `ㄕㄣˊ`。
  - 三聲：`ˇ`，例如 `ㄋㄧˇ`。
  - 四聲：`ˋ`，例如 `ㄕˋ`。
  - 輕聲：`˙`，例如 `ㄉㄜ˙`、`ㄌㄜ˙`。
- 注音教材可能把輕聲符號放在音節前（例如 `˙ㄉㄜ`）。唯音的讀音鍵與宿主送出的 `readingChain` 使用尾端形式 `ㄉㄜ˙`；模型若也接受前置形式，請自行正規化。
- `readingChain` 的長度是音節數，不是候選字數；遇到多音節詞段或有多個注音符號時，它的元素數可能多於候選的字元數。長度會受 manifest 的 `min_syllables`／`max_syllables` 檢查。

例如「這支箭也擊碎了」的 `readingChain`：

```json
["ㄓㄜˋ", "ㄓ", "ㄐㄧㄢˋ", "ㄧㄝˇ", "ㄐㄧˊ", "ㄙㄨㄟˋ", "ㄌㄜ˙"]
```

例如「神之心與被改寫的歷史的編年史」的 `readingChain`：

```json
["ㄕㄣˊ", "ㄓ", "ㄒㄧㄣ", "ㄩˇ", "ㄅㄟˋ", "ㄍㄞˇ", "ㄒㄧㄝˇ", "ㄉㄜ˙", "ㄌㄧˋ", "ㄕˇ", "ㄉㄜ˙", "ㄅㄧㄢ", "ㄋㄧㄢˊ", "ㄕˇ"]
```

## 準備流程

### 1. 準備模型檔

一般模型（DOTF0001、SJTL0001–0006）只需要一個模型檔。Lingxi 模型則需要完整的 select package；詳見「[靈犀注音（Lingxi）的開發者](#靈犀注音lingxi的開發者)」。

### 2. 產生 draft manifest

helper 可以依模型檔或 Lingxi 套件產生一份保守的 draft manifest。可以使用唯音 App 內建的 helper，或自行建置 `vChewing-SimpleReRankerDOTFModel` 倉庫的 `reranker`：

```sh
reranker --write-draft-manifest <model-file-or-package-dir> [--output <path>]
```

- 省略 `--output` 時輸出到標準輸出。
- 支援 DOTF0001 模型檔、SJTL0001–0006 模型檔、Lingxi select package 目錄或其 `model.onnx`。
- draft 的預設政策值（`weight: 1.0`、`margin: 0.0`、`tau: 0.0`、`max_candidates: 8` 等）只是安全起點，不是通用設定。
- Lingxi 套件的 draft 會沿用套件自身的 `weight`、`margin`、`context_runes`、`max_candidates` 與 `max_syllables`；`tau` 仍需由宿主端另行調校。

### 3. 校對 manifest

用文字編輯器打開 draft，至少確認：

- `identifier` 換成你自己的反向網域識別碼，不要與其他模型共用。
- `model_version` 依你的版本策略填寫。
- `model` 是**相對於 manifest 所在資料夾**的路徑。
- `model_crc32` 與實際模型檔一致；若之後重新訓練或替換模型，請重新計算。
- `weight`、`margin`、`tau`、`context_runes`、`max_candidates`、`min_syllables`、`max_syllables` 與 `score_base` 符合你的模型行為；可參考「[政策參數的調校](#政策參數的調校)」。
- 不需要、也不要再依賴 `entrypoint`。舊 manifest 若留有此欄位會被忽略。

### 4. 匯入或手動部署

見「[匯入與部署](#匯入與部署)」。

### 5. 驗證

- 在唯音的辭典設定頁匯入後，確認狀態顯示你的 `identifier` 與候選上限，而不是 manifest 無效的訊息。
- 直接以 helper 測試 manifest 是否可以完整載入模型；詳見「[測試清單](#測試清單)」。
- 實際輸入確認改選行為。若模型檔案、Lingxi 套件附屬檔或 CRC 有問題，宿主會靜默維持統計首選；設定頁的 manifest 狀態可能只驗證到外層 manifest，未必能發現所有執行期錯誤。

## Manifest 欄位

以下範例是一份功能性 manifest；數值僅供示範，請依你的模型與實測結果調整。

```json
{
  "schema": "vchewing-rerank-v1",
  "weight": 2.5,
  "margin": 3.0,
  "tau": 1.5,
  "context_runes": 64,
  "max_candidates": 16,
  "min_syllables": 1,
  "max_syllables": 64,
  "score_base": "log10",
  "identifier": "org.example.rerank.dotf",
  "model": "model/dotf.bin",
  "model_crc32": "68f00060",
  "model_version": "1"
}
```

| 欄位 | 型別 | 規則與意義 |
|:--|:--|:--|
| `schema` | 字串 | 必須是 `vchewing-rerank-v1`。 |
| `weight` | 數值 | 必須有限且大於 0。模型分數的宿主端加權係數；宿主依 `score_base` 換算等效權重後再加總。 |
| `margin` | 數值 | 必須有限且不小於 0。僅當最佳融合分數比統計首選高出**嚴格大於** `margin` 時才改選。 |
| `tau` | 數值 | 必須有限且不小於 0。當 `tau > 0`、候選至少 2 條且統計首選與第二名的整句分數差 `>= tau` 時，宿主不呼叫模型。 |
| `context_runes` | 整數 | 1 至 256。宿主以 Swift Character 為單位限制送出的前文長度。 |
| `max_candidates` | 整數 | 1 至 16。單次重排的候選上限；宿主亦以此作為候選請求上限。 |
| `min_syllables` | 整數 | 不小於 1。宿主以 `readingChain` 的長度檢查；過大的下限會使重排失敗。 |
| `max_syllables` | 整數 | 不小於 `min_syllables` 且不大於 64。Lingxi 套件的內層上限可能更低（目前為 32），請以外層 manifest 與套件都允許的範圍為準。 |
| `score_base` | 字串 | 不分大小寫接受 `log10`、`e`、`ln`、`log2`。這是模型回傳分數的底數；宿主會換算成與 Homa 相同的 log10 尺度。 |
| `identifier` | 字串 | 去除空白後不可為空；建議使用反向網域命名。 |
| `model` | 字串 | 相對於 manifest 所在資料夾的模型檔路徑；必須存在。Lingxi 套件可將此路徑指向子資料夾中的 `model.onnx`。 |
| `model_crc32` | 字串 | 模型檔的標準 IEEE CRC-32；為 8 位十六進位字串，比對時不分大小寫。Lingxi 請對 `model.onnx` 計算。 |
| `model_version` | 字串 | 去除空白後不可為空。 |

manifest 的所有上述欄位都是必填；缺少欄位、型別錯誤或 JSON 無法解析時，宿主會視為無效 manifest。未知欄位目前會被忽略，但請不要依賴這項行為；**`entrypoint` 已不再使用**。

CRC32 使用 IEEE CRC-32（多項式 `0xEDB88320`、初始值 `0xFFFFFFFF`、輸出前 XOR `0xFFFFFFFF`），不是防竄改簽章。可用 Python 計算：

```sh
python3 -c 'import sys,zlib; print("%08x" % (zlib.crc32(open(sys.argv[1],"rb").read()) & 0xffffffff))' path/to/model
```

## 匯入與部署

唯音的設定頁提供「匯入 manifest…」與「匯入模型檔…」兩個動作，也可以把檔案拖到按鈕上。匯入的檔案會被複製到唯音 App 容器內的固定資料夾：

```text
~/Library/Containers/org.atelierInmu.inputmethod.vChewing/Data/Library/Application Support/vChewingImportedDOTFData/
```

- 匯入 manifest 後會存成 `manifest.json`；只驗證 manifest 的純量欄位與基本格式。模型檔可能尚未匯入，因此此時狀態顯示模型不存在是正常的。
- 匯入模型檔後會更新 manifest 的 `model` 與 `model_crc32`，再進行完整驗證。非 `.onnx` 的模型會存成 `model.bin`；`.onnx` 會保留為 `model.onnx`，以確保 Lingxi 模型仍能被正確辨識。
- 若要手動部署，把外層 `manifest.json` 與模型檔放進上述固定資料夾，重新啟動唯音即可；若設定頁顯示的路徑仍指向舊檔，請重新按一次「匯入 manifest…」更新設定。手動部署時，manifest 的 `model` 路徑仍以 manifest 所在資料夾為基準。

目前設定頁一次管理一組 manifest 與模型檔；切換模型時重新匯入即可。匯入會覆寫固定資料夾中的同名檔案。

## 自己訓練 DOTF 模型

`vChewing-SimpleReRankerDOTFModel` 倉庫提供 DOTF0001 的訓練腳本與範例模型。DOTF 是字元階層的 causal transformer，模型收到前文 `context` 與候選字串後，對每條候選給出分數；它不使用 `readingChain`，也不會產生新的候選字。範例模型只是功能示範，不保證對任何語料或領域都有足夠品質。

### 語料格式與訓練

訓練腳本位於 `train/train_dotf.py`（`train/dotf_numpy.py` 提供 NumPy 參考實作）。它接受單一文字檔或資料夾：

- 資料夾會遞迴讀取所有 `*.txt`。
- 以 UTF-8 讀取，一行一個訓練樣本。
- 空白行與以 `//` 開頭的行會被忽略。
- 預設以字元頻率 `--min-freq 2` 建立詞彙表；`--max-chars 0` 表示不限制字元數。
- 預設模型為 `dim=96`、`layers=2`、`heads=4`、`ffn=384`、`ctx=64`、`epochs=20`；這些只是範例設定。
- 詞彙表外的字元會對應到 UNK；請確認語料涵蓋你預期要重排的字形與符號，並注意繁簡、異體字與罕用字的覆蓋。
- 範例語料位於 `RawTexts/`；其著作權屬各作者所有，請只使用你有權使用的語料。

基本用法：

```sh
python3 train/train_dotf.py --corpus /path/to/corpus --out-dir /path/to/output
```

若輸出目錄中已有 `manifest.json`，訓練腳本只會更新該 manifest 的 `model` 與 `model_crc32`，不會改寫 `weight`、`margin`、`tau`、`max_candidates` 等宿主政策欄位。若輸出目錄沒有既有 manifest，請在訓練完成後執行：

```sh
reranker --write-draft-manifest /path/to/output/model/dotf.bin --output /path/to/output/manifest.json
```

然後依你的驗證結果校對 manifest 的政策值。重新訓練或更換模型後，記得更新 `model_crc32` 與 `model_version`。

DOTF 的 `--ctx`（預設 64）決定模型看多長的前文；`context_runes` 則決定宿主願意送出多長的前文。請避免變更 `score_base` 來掩蓋模型輸出尺度錯誤：模型輸出的對數底數必須與 manifest 宣告一致。

## 善解輸入法（BopoMola）的開發者

善解輸入法的 TinyLM 模型以 SJTL0001–0006 格式儲存。helper 會依檔案開頭的 `SJTL` magic 與版本號辨識，支援 f32／int8 與 v1–v6 header；模型檔的副檔名不影響辨識，但慣例上可使用 `.sjtl`。

- 善解模型沒有被讀取的獨立 manifest。請準備一份外層 `vchewing-rerank-v1` manifest，並以它控制唯音端的政策欄位。
- 以 `reranker --write-draft-manifest your-model.sjtl --output manifest.json` 產生 draft 後，替換 `identifier`、設定 `model_version`，並依輸入長度設定 `min_syllables` 與 `max_syllables`。
- 將 `model` 設為模型檔相對 manifest 的路徑，並以模型檔計算 IEEE CRC-32 填入 `model_crc32`。
- `score_base` 要與模型輸出的分數尺度一致；helper 內建的 SJTL 評分器使用 log10 對數機率。
- 目前 helper 的 SJTL 評分器使用前文與候選文字評分；`readingChain` 是宿主統一送出的請求欄位，是否使用由各模型格式的評分器自行決定，本 helper 的 SJTL 評分器目前不使用它。這項限制屬於本 helper 對 SJTL 格式的載入與評分實作，不是善解輸入法模型格式的定義。
- 外層 manifest 是單一模型檔，因此可直接使用設定頁的「匯入 manifest…」與「匯入模型檔…」。匯入後模型檔案會改名為 `model.bin`；manifest 的 `model` 與 CRC 會由匯入流程更新。

模型品質與政策值應在你的語料與實際輸入環境中驗證；不要把範例 manifest 的數值直接視為通用建議。

## 靈犀注音（Lingxi）的開發者

### 套件結構與內層 manifest

唯音目前只支援靈犀注音的「0c-sequence-d512」select package，且會檢查 `.onnx` 檔案與它同目錄的 `manifest.json` 與 `vocab.json`。不支援任意 ONNX 圖或僅有單一 `.onnx` 的檔案。

一個可使用的套件至少需要：

```text
0c-sequence-d512/
├── model.onnx
├── manifest.json      # 靈犀原生套件 manifest（zuin-sequence-runtime-v2）
└── vocab.json
```

內層 `manifest.json` 目前必須符合下列條件：

- `schema` 為 `zuin-sequence-runtime-v2`。
- `context_policy` 為 `confirmed_left_64`。
- `tone_policy.schema` 為 `zuin-tone-mask-v1`，且 `unknown_tone_id` 為 `0`。
- `spec.kind` 為 `decoder`，且 `hidden`、`layers`、`heads`、`intermediate` 為正整數、`hidden` 可被 `heads` 整除。
- `limits.min_syllables >= 1`，`min_syllables <= max_syllables <= 32`，`max_candidates` 為 1–16，`context_runes` 為 1–256。
- `limits.correction` 與 `limits.unknown_candidate_character` 均為 `whole_case_fallback`；`limits.text_mode` 為 `single_syllable_with_confirmed_context`。
- `weight`、`margin`、`hint_gap`、`text_weight`、`text_margin`、`neutral_expand_penalty` 等數值皆為有限值；其中 `weight > 0`，其餘不可為負。
- `files` 必須包含模型檔（以模型的檔名為鍵）與 `vocab.json` 的 SHA-256 雜湊；`dictionary_sha256` 不可為空，且必須與 `vocab.json` 的 `dictionary_sha256` 相符。
- `vocab.json` 的 `schema` 為 `zuin-phonetic-v1`。

模型使用宿主傳入的 `readingChain`（格式見〈readingChain 格式〉）。一般模式需要 2–32 個音節；單音節會走 text mode，需要非空的 `context`。

### 外層 manifest 與部署

內層 manifest 與外層 `vchewing-rerank-v1` manifest 是**兩份不同的檔案**，且都名為 `manifest.json`。請不要把兩者放在同一個資料夾；保留套件於獨立子資料夾即可：

```text
vChewingImportedDOTFData/
├── manifest.json                    # 外層 vchewing-rerank-v1
└── 0c-sequence-d512/
    ├── model.onnx
    ├── manifest.json                # 內層 Lingxi manifest
    └── vocab.json
```

在套件所在的父資料夾執行：

```sh
reranker --write-draft-manifest /path/to/0c-sequence-d512 \
  --output /path/to/vChewingImportedDOTFData/manifest.json
```

這會產生一份外層 draft，其 `model` 應指向 `0c-sequence-d512/model.onnx`；`model_crc32` 要對 `model.onnx` 計算。draft 會沿用套件的 `weight`、`margin`、`context_runes`、`max_candidates` 與 `max_syllables`，並把 `min_syllables` 設為 1、`tau` 設為 0；請再依實際使用情形調校外層政策。外層的 `max_syllables` 不要超過套件允許的上限。

**設定頁的模型匯入目前一次只複製一個模型檔**，不會複製 Lingxi 套件的 `vocab.json` 與內層 `manifest.json`。因此完整的 Lingxi 套件請用手動部署：把內層套件資料夾放進固定資料夾，再把外層 manifest 匯入或放到固定資料夾根目錄。若要使用設定頁的「匯入 manifest…」，可以先手動放好套件資料夾，再匯入外層 manifest。

另外，設定頁的 manifest 驗證只檢查外層 manifest 的欄位與模型檔 CRC，不檢查 Lingxi 套件的內層 manifest、詞彙檔或 SHA-256。因此它可能顯示 manifest 有效，但執行期 helper 仍因套件不完整而 silent fallback。請用完整套件測試，或以 helper 直接驗證。

## 政策參數的調校

宿主端的選字行為由 manifest 的下列數值決定，與模型內部的評分邏輯分開：

- `weight`：模型分數的權重。越高越相信模型；過高會讓模型壓過統計首選。
- `margin`：改選門檻。最佳融合分數必須嚴格高於統計首選的融合分數達 `margin`，宿主才改選。
- `tau`：統計首選與第二名差距已達 `tau` 時，宿主跳過模型。值越高越常呼叫模型；值越低越保守。`tau` 不是模型信心分數，而是宿主端的整句分數差門檻。
- `score_base`：模型分數的對數底數，不是可用來任意放大分數的旋鈕。它必須與模型實際回傳的單位一致。
- `max_candidates`：模型一次看到的候選數；上限 16。提高此值可增加模型看到正確候選的機會，但會增加延遲與變異。
- `context_runes`：模型可見的前文長度（Character 數）；範圍 1–256。
- `min_syllables`／`max_syllables`：宿主依 `readingChain` 檢查的長度範圍；太窄會使部分輸入直接失敗，無法進入模型。

建議的調校方式是準備三組輸入：

1. 你認為模型應能修正的句子。
2. 統計引擎本來正確、模型可能誤改的句子。
3. 含標點、數字、混合文字與不同前文長度的句子。

先從 draft 開始，逐項調整 `weight`、`margin` 與 `tau`，並同時觀察「改選正確率」與「誤改正常句子」的比率。內附 DOTF 範例目前採用的數值（例如 `weight: 2.5`、`margin: 3.0`、`tau: 1.5`）是針對該範例與其語料的校準結果，不是所有模型的通用建議。善解與靈犀的模型應使用各自語料重新驗證，不要直接沿用。

## 第三方語料與模型提供者的注意事項

- **資料權利與同意**：只使用你擁有訓練權利的語料，並遵守各語料的授權與著作權。`RawTexts/` 中的文字權利屬原各作者所有。不要使用未經同意的使用者私密輸入內容訓練模型。
- **隱私與上下文**：`context` 可能包含標點、其他 App 的文字，甚至敏感內容。模型與開發流程不得將 `context` 永久記錄、傳送到遠端、用於訓練或加入遙測；理想上模型檔案本身也不應嵌入使用者資料。唯音的 helper 在本機以 stdio 與模型資料互動；不要把網路存取帶入模型流程。
- **不要提供可執行檔或 companion app**：目前的唯音不執行第三方提供的 reranker 可執行檔，也不要求或推薦使用者安裝 companion app。提供模型檔案與 manifest 即可；模型的授權應與唯音本身的授權分開說明。
- **Unicode 與文字範圍**：候選與前文可能是繁體、簡體、混合文字或任意 Unicode。請不要假設輸入只包含特定字形或單一斷詞方式；`readingChain` 與 `readingKeys` 的長度也未必等於字數。模型遇到未知字元時應能正常評分或回傳等值分數。
- **模型完整性與版本**：如實填寫 `model_crc32`、`model_version` 與 `identifier`。模型更新後要更新 CRC；Lingxi 套件還必須同步更新內層的 SHA-256 與 `dictionary_sha256`。
- **效能**：helper 對每次重排有內部 80 ms 截止，宿主對 `tools/call` 的逾時為 0.1 秒，握手的每個請求逾時為 2 秒。模型載入應在握手期間完成，單次推論與資料載入也必須遠低於上述時間；在較慢的機器上仍要能使用。
- **品質宣告**：唯音不隨 App 內建模型，也不為第三方模型品質、偏誤或內容背書。若要對外釋出模型，請自行附上適用範圍、評測結果、授權與已知限制。
- **安全**：`context`、候選文字與 manifest 內容都應視為不可信輸入，不應當作指令執行。模型檔案只應包含預期的資料格式，不可要求使用者執行額外下載或安裝步驟。

## 測試清單

- manifest：確認 schema、所有必填欄位、數值範圍與 `model_crc32` 正確；舊的 `entrypoint` 已移除。
- 模型可直接由 helper 載入：以唯音內建的 helper 或模型倉庫建置的 `reranker` 執行，並在啟動後送回一個合法的 `tools/call`；若模型無法載入，helper 會快速以非零狀態退出。
- Lingxi 套件：確認 `model.onnx`、內層 `manifest.json`、`vocab.json` 同目錄，且所有 SHA-256 與 `dictionary_sha256` 相符；只用外層 manifest 不足以驗證。
- 候選數為 1、多條候選、候選超過 `max_candidates`、`readingChain` 超出 `min_syllables`～`max_syllables` 時的行為。
- 統計引擎原本正確的句子、模型應修正的句子、含標點與英文／數字的句子，以及不同前文長度的情境。
- 模型輸出為全零、分數長度不符、非有限值或 generation 不符時，宿主應維持統計首選。
- 在低效能或首次啟動時，模型載入是否符合握手時限；單次重排是否在 80 ms 內完成。
- 部署：設定頁匯入 manifest 與模型、重新啟動、手動放入固定資料夾；切換模型後是否恢復正常載入。

## 附錄：宿主與內建 helper 的 MCP 協定（內部）

以下描述宿主與**內建** `reranker` helper 之間的 stdio MCP JSON-RPC 行為，僅用於解釋運作機理。模型提供者不需要實作此協定，唯音也不把此協定作為第三方 companion app 的擴充介面。舊版文件所列的外部可執行檔、跨語言 satellite 實作與 `vChewing_MockRerankerSputnik` 已不再屬於現行架構。

### 傳輸與框架

- 透過子行程的 `stdin`／`stdout` 傳輸，一行一則 UTF-8 JSON-RPC 2.0 物件，以 LF 結束；`stdout` 不可包含非 JSON 的除錯訊息。`stderr` 內容不會顯示在唯音介面。
- 支援的請求方法為 `initialize`、`ping`、`tools/list`、`tools/call`；工具名稱為 `rerank`。`notifications/initialized` 是通知，不應有回應。
- 宿主依序完成 `initialize` → `notifications/initialized` → `tools/list`，之後才送出 `tools/call`。
- 宿主以 manifest 所在資料夾為工作目錄，透過環境變數 `DOTF_MANIFEST` 指定 manifest，啟動內建 helper 時不傳命令列參數。`reranker` 執行檔另有 `--write-draft-manifest` 的離線工具模式，詳見前述準備流程。

### `rerank` 請求

`tools/call` 的參數包含：

| 欄位 | 意義 |
|:--|:--|
| `generation` | 宿主組字世代的整數；回應必須原樣帶回。 |
| `context` | 游標前文，長度受 manifest 的 `context_runes` 限制。 |
| `readingChain` | 讀音序列：一個注音音節一個字串，聲調置於音節尾端（輕聲為 `˙`）。格式見〈readingChain 格式〉；長度受 manifest 的 `min_syllables`／`max_syllables` 檢查。 |
| `candidates` | 候選陣列；每項含 `text`、宿主統計分數 `score`，以及可選的 `readingKeys`。 |

`candidates[0]` 是宿主目前的統計首選；整個陣列順序即是傳給模型的順序。模型必須回傳與候選等長且同序的分數，不得新增、刪除或改寫候選。

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "rerank",
    "arguments": {
      "generation": 7,
      "context": "測試前文",
      "readingChain": ["ㄐㄧㄚˇ"],
      "candidates": [
        {"text": "甲", "score": -1, "readingKeys": [["ㄐㄧㄚˇ"]]},
        {"text": "乙", "score": -2, "readingKeys": [["ㄧˇ"]]}
      ]
    }
  }
}
```

### `rerank` 回應

成功結果包含 `content`（文字 JSON）與 `structuredContent`；宿主優先讀取 `structuredContent`。實際資料為：

```json
{
  "generation": 7,
  "scores": [-1.0, 0.0]
}
```

- `generation` 必須與請求相同。
- `scores` 必須與 `candidates` 等長、原序對位，且全為有限數值。
- 模型無法判斷、計算失敗或將超過內部 80 ms 期限時，回傳與候選等長的等值分數（通常全零），讓宿主 fail-open，維持統計首選。
- 若請求參數錯誤，可在工具結果中以 `isError: true` 回報；JSON-RPC 框架錯誤（解析失敗、未知方法等）才使用 JSON-RPC `error`。

### 宿主端的驗證與逾時

- 模型分數由模型依 `score_base` 宣告的對數底數輸出；宿主換算後與統計分數融合，使用 `weight`、`margin` 與 `tau` 決定是否改選。
- `initialize`、`notifications/initialized` 與 `tools/list` 的逾時各為 2 秒；`tools/call` 的逾時為 0.1 秒。
- 宿主一次只允許一個請求在途。失敗或逾時時會終止 helper，下次需要時重新啟動；同一 backend 連續失敗 3 次後停用，需重新載入或重建 backend。
- 任何模型或協定錯誤都不應改動使用者的組字結果；fail-open 是預設行為。

### 檔名與歷史沿革

本文件原檔名為 `RERANKER_SPUTNIK_APP_SPECS.md`（舊 permalink 為 `/RERANKER_SPUTNIK_APP_SPECS.html`），現改名為 `RERANKER_SPECS.md`，permalink 為 `/RERANKER_SPECS.md`。現行版本已不再支援或建議第三方衛星應用；模型與 manifest 的準備方式以本文為準。
