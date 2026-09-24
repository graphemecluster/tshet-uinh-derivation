# 實作、迭代、評估與推導文檔

## Repository 與方案格式

遵循 [tshet-uinh-examples](https://github.com/nk2028/tshet-uinh-examples) 的 scheme contract。現代方言可參考 `putonghua.js`、`gwongzau.js` 的結構與風格，但不可照抄其語言特有規則。

典型骨架：

```js
/** @type { 音韻地位['屬於'] } */
const is = (...x) => 音韻地位.屬於(...x);
/** @type { 音韻地位['判斷'] } */
const when = (...x) => 音韻地位.判斷(...x);

if (!音韻地位) return [
  // options
];

function 聲母規則() { /* nested when rules */ }
function 韻母規則() { /* nested when rules */ }
function 聲調規則() { /* nested when rules */ }
function 推導() { /* combine, then phonotactics */ }
```

保持 functional、compact、可讀。相同概念集中處理，不把同一歷史條件散落在多段 `if`。可將聲母、韻母、聲調分 function；後處理只修改已推導 component。

## 規則排序與 nesting

- 第一個匹配 branch 勝出：先窄後廣。
- Parent 表達共同 domain，child 只寫新增條件。例如先 `山攝`，再分等、呼、組，不在每個 child 重複 `山攝`。
- 若兩個相鄰 branch 輸出相同，嘗試以 `或` 或共同 parent regroup；但不要把有理論差異、將來需獨立說明的類別硬合併。
- 同一層 rules 需涵蓋 parent 中全部合法地位；用 `iter音韻地位()` 驗證，而非憑直覺。若該層規則並非同質或互補，最後可用 `''` 表示剩餘地位，毋須寫冗長補集。

## 聲母規則

先以中古母或組建立 baseline，再按等、類、韻、攝、呼、清濁、聲調分化。常見順序：

1. 有廣泛歷史條件的分化，如濁音清化、顎化、輕脣化；
2. 特定母×韻／攝的小類；
3. 母或組的一般輸出；
4. 現代聲韻組合造成的音值調整放後處理。

不要因多個字同讀某聲母就建立字串。先查它們是否共享 `母×攝`、`母×等`、`組×呼`、`清濁×聲` 或現代介音環境；再用同條件下的非例外字測 false positives。

## 韻母規則

### 現代方言

預設建樹次序：

```text
攝 → 等 → 必要時韻／呼／類／聲母組 → 目標韻母
```

- 多等韻如東、歌、麻、庚，必須保留等的區分。
- 同攝同等有多韻，而目標輸出不同時才用韻名，例如某些蟹、臻、山攝分化。
- 某攝只有一個合法等時，parent 內毋須重複無資訊的等層。
- 脣音沒有開合值。若後世輸出跟開口或合口相同，寫 `脣音 或 開口`／`脣音 或 合口`；若仍有分化，用韻或類判斷。
- 陽聲韻可先返回鼻尾形式，入聲在後處理集中把 `m/n/ng` 轉 `p/t/k`，前提是目標音系確有此規律且沒有例外韻尾。

### 非現代方言或重建音系

通常直接以韻為主要 branch，按母、呼、等、類補充；用 `// X攝` 註釋分區即可。不要因現代方案慣例而強加攝 parent。若目標正是攝層重建或 source 以攝描述，依其分析。

## 聲調規則

先確認 source 的數字代表調類還是調值。常見 feature 是中古聲×清濁，再加文白、新老、地域或入聲韻尾；不要假定所有現代方言都遵循「平分陰陽、濁上歸去」。

變調若依賴詞組、句法、連讀位置，通常不屬單字推導。可以另設 option 或明確的 post-lexical module，但不可用字頭模擬。

## Phonotactic 後處理

後處理適合處理「聲母與韻母組合後才可判定，而且在目標音系中 productive」的規則，例如：

- 特定聲母後介音必然消失；
- 音節鼻音形成；
- 入聲鼻尾對應塞尾；
- 相鄰 segment 的同化、合併或合法化；
- 拼音正字法避免重複介音。

順序要反映 derivation：先取得 underlying onset／final／tone，再做入聲韻尾、介音、音節結構和拼寫轉換。每條後處理列明 input、environment、output，並以反例確認不是某幾個字的 disguise。

如果規則只在個別詞出現、依賴詞義／配詞、或同一音韻地位內分裂，寫入推導文檔的例外欄，不進程式。

## 拼音與 IPA

規則內使用 source 的主要拼音，集中格式化：

1. 推導聲母、韻母、聲調；
2. 套用 phonotactics；
3. 若用戶選 IPA，透過 mapping tables／ordered replacements 轉換；
4. 最後標調。

IPA mapping 要測試多字元 grapheme 的替換順序、音節鼻音、零聲母、長短元音、送氣、聲調及 combining marks。不要用一連串可能互相重複命中的無序 `replace`。

## 測試與 ablation

建立三層測試：

1. **規則單元測試**：每個 branch 至少一個正例、一個鄰近反例、boundary cases。
2. **全音韻地位測試**：枚舉 `iter音韻地位()`，確保不拋錯、輸出符合目標 phonotactics、規則真正涵蓋預期 domain。
3. **資料 evaluation**：按 character cluster 分 discovery／validation／test，報 [資料分析文件](data-analysis.md) 所列指標。

對每條 branch 做 mutation／ablation：暫時停用條件，檢查哪些輸出改變。結果分類：

- active：確實控制輸出；
- semantically redundant：與 fallback 同值，但可能為文檔結構而保留；
- unreachable：沒有合法音韻地位可到達，通常刪除；
- untestable：API 或資料沒有實例，不能宣稱 redundant。

逐字條件若經用戶要求而存在，要逐字 ablate，避免一長串中大部分字其實無作用。

## Iteration 與版本比較

每次改動保存：規則動機、受影響條件、受影響字、validation difference、新增 false positives、修復 false negatives、複雜度變化。優先小批次改動；一輪集中處理 2–3 個相鄰類別，完成 residual review 才進下一批。

接受新 branch 的典型條件：

- source 明載，且轉換到 API 後條件正確；或
- 多個獨立字／小韻支持，在 held-out data 穩定；
- 有歷史音韻或共時 phonotactic 解釋；
- 改善不只來自一兩個高頻字；
- 沒有產生更大的系統性 false-positive cluster；
- 相對於新增複雜度有實質收益。

撤回或只文檔化：同一 API 地位正反例混雜、只在一個來源出現、分支對 split 極敏感、validation 無改善、或必須列字才能成立。

## 推導規則文檔

文檔面向懂基本音韻學但不讀 source code 的讀者，以 Markdown 寫。至少包括：

1. 目標方言點、年代、資料來源、轉寫方式；
2. 目標音系概述，包括文白、新老、地域等 context（如有 option）；
3. 聲母對應表；
4. 韻母對應表；
5. 聲調對應表；
6. phonotactic／拼寫後處理；
7. 未處理例外與限制。

對應表建議欄位：

| 中古來源 | 優勢聲母／韻母／聲調 | 代表字 | 反例／未處理例外 | 證據 |
|---|---|---|---|---|

中古來源應按實際條件分成多欄，如攝、等。如條件有按 option 分化，亦應加入作欄。

優勢聲母／韻母／聲調即方案推導輸出結果。

若需要 rowspan／colspan，使用 HTML `<table>`。例外要放回相關聲母、韻母或聲調行；只有同時跨 component、依賴詞義／構詞、或無法對應單一規則者，才另開末表。少量列代表字、反例即可，但用戶要求完整清單時要完整列出。

清楚區分：

- **productive rule**：可對未見字類推；
- **documented tendency**：有 pattern 但證據或 conditioning 未完整；
- **lexical exception**：不進程式；
- **data/API issue**：不能當音變；
- **unresolved**：需要更多資料。

每條規則最好能回答：「這個條件為何在音韻上合理？套到同條件其他字會發生甚麼？有哪些已知反例？」

## 交付摘要

最後向用戶報告：

- 實作了哪些主要規則及 options；
- 哪些資料矛盾或例外沒有寫入程式；
- 加規則實際影響的其他字／類別；
- evaluation 的 coverage、分項指標、不確定性與限制；
- 測試、lint、build、全地位檢查是否通過；
- 產出文件的完整路徑。

不要只說「accuracy 提升」。說明提升來自更好的 productive generalization，還是來自更窄 branch；後者若沒有 held-out 支持，不能視為真正改善。
