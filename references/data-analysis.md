# 資料研究與規則發現

## 先建立可追溯資料層

無論來源是詞典、CSV、附讀音文章、OCR、網頁或人工例字，先正規化成至少包含以下欄位的 records：

- `character`：原字形及正規化字形；
- `reading`：原始讀音及正規化讀音；
- `source`、頁碼／URL、表格或段落；
- 詞義、配詞、語體、文白、新老派、地域等 context；
- 資料品質或人工確認狀態；
- `TshetUinh positions[]`，不可預設一字只有一個地位。

先寫 parser diagnostics：無法解析行、非法音節、重複項、矛盾讀音、無 API 字、異體字候選、多音地位數量。保留原資料，所有正規化步驟可重現。

## 多音字與多音韻地位

按資料能力選策略並記錄：

1. **有配詞／詞義**：把讀音綁定到 sense 或 collocation；只有 API 或文獻足以判定時才綁定某一音韻地位。
2. **只有單字多讀音**：保留 reading set。Evaluation 可用「任一候選命中」衡量 scheme coverage，但另報候選數，避免多候選虛增分數。
3. **一字多個中古地位、只有一個現代音**：探索時可保留所有 pairing，使用每字權重 `1 / pairing 數`，或把字視為 cluster；不可事後只挑會命中的地位再報 accuracy。
4. **文白或新老層可辨**：分成明確 option／layer，各自建模和評估。
5. **無法辨別**：標成 ambiguous，不用它決定窄 branch；可放入 sensitivity analysis。

## 從字音資料探索規則

### 1. 分拆預測目標

先把目標讀音解析成：

- onset／聲母；
- medial、nucleus、coda 或完整韻母；
- tone category／tone value；
- 音節是否合法及 phonotactic constraints。

聲、韻、調分開探索，再檢查交互作用。若直接預測完整音節，常會得到支援很低、無法解釋的葉節點。

### 2. 建 frequency tables

對每個目標 component 建列聯表，至少逐步檢查：

- 單一 feature：母、組、音、清濁、攝、韻、等、呼、類、聲、韻別；
- 二維：母×攝、組×等、攝×等、攝×呼、韻×聲、清濁×聲；
- 三維或以上：只在二維 residual 顯示交互作用時加入，例如攝×等×組、韻×母×聲。

表內同時列 support、目標分佈、majority rate、entropy、missing／ambiguous 數及代表字。使用 conditional frequency，而非只看原始計數；高頻字不可淹沒類別結構。

### 3. 用受約束的 decision tree／CHAID 找候選 split

可用以下方法互相驗證：

- CART：Gini impurity 或 entropy／information gain；
- CHAID：類別變量的 chi-square 合併與 split；
- conditional inference tree：先檢驗 feature 與目標是否相關，再選 split，減少高 cardinality feature 偏差；
- multinomial／binary logistic regression：檢查主效應與少量預先指定 interaction；
- MDL、AIC 或 BIC：比較增加 branch 的 fit 是否值得複雜度。

約束 candidate features 只能來自合法 `屬於` expression 或可獨立證明的現代 phonotactics。不要讓模型直接使用字頭、Unicode、字頻排名或任意 character embedding 來產生推導規則。

Tree 只提供問題：「這批錯誤能否由 X 攝 Y 等 Z 組區分？」之後要：

1. 用 API 列出該條件下全部可用字，而不只訓練表內字；
2. 比較特例字與非特例字的 feature distribution；
3. 回查文獻、音系和目標 phonotactics；
4. 在 held-out characters／來源上驗證；
5. 將 split 改寫成最簡、可讀的 phonological rule。

### 4. 統計量的正確用途

- **Support**：分支須由多個獨立字／小韻支持；同一字在文章重複十次仍主要算一個 cluster。
- **Effect size**：分類列聯表可報 Cramér's V；二元比例可報 risk difference、odds ratio 或 Cohen's h。
- **Uncertainty**：比例用 Wilson interval；macro 指標及複雜資料用按漢字／詞項 cluster bootstrap。
- **Significance**：同一 evaluation set 比較兩版規則用 McNemar test、paired permutation 或 cluster bootstrap difference；不要把兩組 row 當獨立樣本。大量探索 split 時用 Holm 或 Benjamini–Hochberg 控制 multiple testing。
- **Predictive value**：用 grouped cross-validation，按漢字、小韻、來源或文本分組，避免同一字洩漏到 train 和 test。

p-value 只表示在模型假設下資料是否反常，不證明音變真實或因果。樣本大時微小差異也會顯著；樣本小時重要規則可能不顯著。必須連同 effect size、confidence interval、support、可解釋性與外部證據判斷。

門檻只能作探索參考，不是固定法律。一般可要求葉節點至少有數個獨立小韻／約 5–10 個字，並在 held-out data 有穩定改善；稀有但文獻明載的類別可低於此數，純資料發現的窄 branch 則應要求更強證據。

## 避免 overfit

- 不為提高 training accuracy 加逐字清單。
- 不因某個韻只有兩三個觀察恰好同音便宣稱整韻規則。
- 不把文白、詞義破音、借音、訛讀、語法詞弱化混成一條歷史規則。
- 不以完整音節 tree 產生大量低支援葉；先建 component rules。
- 不只看 false negatives。每加一條籠統規則，同時列出所有新增 false positives。
- 不把 API 無資料、字形未對齊或 source 調號誤讀算成規則錯誤。
- 若正反例在所有可用 feature 上完全相同，承認 lexical split；不要創造偽 feature。

## Iteration loop

每輪只處理一個聲母、韻母、調類或 2–3 個相鄰類別：

1. 產生 baseline 與 residual confusion table；
2. 將錯誤分成 parsing、coverage、字形、音韻地位、多音、聲母、韻母、聲調、phonotactics、真正例外；
3. 對最大的同質 residual cluster 建候選 feature tables；
4. 選一條最簡而有音韻意義的改動；
5. 列出受影響的全部已知字及 API 同類字；
6. 比較新舊版 held-out metrics、effect size、interval 和複雜度；
7. 保留、收窄或撤回；記錄理由；
8. 做 regression tests，再處理下一類。

以下情況應繼續 iterate：大型 residual 仍有單一 feature pattern；文獻 branch 尚未實作；新規則在另一來源崩潰；特定攝／等 coverage 顯著落後；phonotactic illegal outputs 仍存在。

以下情況可停止：剩餘錯誤主要為不可由 API 區分的 lexical split、資料矛盾、無 API 字或低支援雜訊；validation improvement 已 plateau；再加 branch 只改善 training data 或令規則不穩定；重要來源和類別均已有明確結論。

## Evaluation 報告

至少報：

- source coverage、API coverage、可解析率；
- exact micro accuracy；
- character-macro accuracy，必要時 source-macro／category-macro；
- onset、final、tone 分項 accuracy；
- segmental accuracy 與 tone-only errors；
- 多音候選策略下的 top-1／any-candidate 指標；
- Wilson 或 cluster-bootstrap confidence intervals；
- major confusion pairs 及 residual clusters；
- 規則數、葉節點數、例外數、uncovered branches；
- 與 baseline／舊版的 paired difference、effect size 和穩定性。

若比較不同語言、不同詞表或不同年代，只可作 calibration，不能用極小 p-value 宣稱方案本質較優。

## yitizi

只有在 source 字形與 API／詞表字形疑似不同、查無字或需要建立異體候選時使用：

```js
import Yitizi from 'yitizi';
Yitizi.get('和');
```

限制：結果是「有關聯字」，不是全等異體字集合。例如 `閒`、`閑`、`間` 可能互相關聯，但古今音義均不保證相同。正確流程是：

1. 把結果當候選，不自動合併；
2. 逐一查 source 語境、字義、讀音及 TshetUinh 地位；
3. 保存原字形與採用的正規化字形；
4. evaluation 分開報直接命中與經人工確認的異體命中。

不要用 yitizi 為缺失讀音補值，也不要把關聯字的音韻地位轉移到原字。
