---
title: "F1 scoreの位置づけ"
description: "precisionとrecallの調和平均としてのF1 scoreを、医療AI評価で使う利点、限界、確率校正を見ない問題から整理する。"
aliases:
  - "F1 score"
  - "F1スコア"
  - "F値"
tags:
  - "vault/医療AI評価"
  - "種別/リサーチノート"
  - "評価指標/分類"
research_question: "precisionとrecallの調和平均としてのF1を、医療AIで使う場合の利点と限界、確率校正を見ない問題としてどう位置づけるか。"
source_policy: "ML評価指標はscikit-learn公式ドキュメントと分類評価文献、医療AI評価はTRIPOD+AI、PROBAST+AI、DECIDE-AI、校正文献、PMDA資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# F1 scoreの位置づけ

## このノートの問い

precision と recall の調和平均としての F1 score は、医療AIの評価で何を要約でき、何を隠してしまうのか。特に、医療AIが確率やリスクを出す場合に、F1が calibration、つまり予測確率と実際の発生率の一致を見ない問題を整理する。

## 先に要点

- F1 score は precision（陽性と予測したもののうち真に陽性だった割合）と recall（真の陽性のうち陽性と検出できた割合）の調和平均で、式では $F_1=2PR/(P+R)=2TP/(2TP+FP+FN)$ と書ける [1]。
- F1は true negative を使わないため、「陰性を正しく陰性にできるか」「不要な安心をどれだけ避けられるか」「低リスク群をどれだけ正しく扱えるか」を直接評価しない [1][2]。
- 医療AIでF1が有用なのは、対象イベントが少なく、陽性検出の precision と recall の両方を一つの候補選別指標として見たい場面である。不均衡データではROCだけより precision-recall 系の見方が有用なことがある [2]。
- ただしF1は、閾値で二値化した後の指標である。リスク 5%、20%、60% の違いを保存せず、確率校正の良し悪しを評価しない [1][4]。
- 医療AI、とくに予測モデルや意思決定支援では、F1単独では足りない。TRIPOD+AIやPROBAST+AIの文脈では、discrimination、calibration、外部検証、適用可能性、バイアス、臨床的有用性を分けて報告・評価する必要がある [3][5]。
- 「F1が高い」は「その閾値で陽性検出の取りこぼしと空振りのバランスがよい」に近い主張であり、「確率が信頼できる」「患者アウトカムが改善する」「臨床導入してよい」とは別の主張である [4][6]。

## 背景

機械学習の分類モデルでは、accuracy、precision、recall、specificity、AUROC、AUPRC、F1 score などが並んで報告される。F1は accuracy が不均衡データで楽観的になりやすい場面で使われやすく、陽性検出に関係する precision と recall を一つにまとめるため、モデル比較表では便利である [1][2]。

医療AIでは、この便利さが誤読につながりやすい。たとえば希少疾患スクリーニング、画像診断支援、敗血症アラート、再入院リスク予測では、陽性検出の成功だけでなく、偽陽性による追加検査・不安・業務負荷、偽陰性による治療遅れ、陰性判定後の安全性、患者集団間の性能差、確率表示の信頼性が重要になる。F1はこれらを一つの数字に圧縮できない。

## 基本概念

二値分類の混同行列を次のように置く。

|  | 実際に陽性 | 実際に陰性 |
|---|---:|---:|
| 予測陽性 | TP | FP |
| 予測陰性 | FN | TN |

precision は次の式である。

$$
P=\frac{TP}{TP+FP}
$$

recall は sensitivity と同じ形で、次の式である。

$$
R=\frac{TP}{TP+FN}
$$

F1 score は precision と recall の調和平均である。

$$
F_1=\frac{2PR}{P+R}=\frac{2TP}{2TP+FP+FN}
$$

調和平均なので、precision と recall のどちらかが低いとF1も強く下がる。たとえば recall が高くても偽陽性が多く precision が低ければ、F1は高くなりにくい。逆に precision が高くても見逃しが多く recall が低ければ、同じくF1は伸びない [1]。

F beta score は precision と recall の重みを変える拡張である。$\beta>1$ では recall を重視し、$\beta<1$ では precision を重視する。医療AIで「見逃しを特に避けたい」なら、F1ではなくF2などを検討する余地があるが、それでも確率校正や臨床的有用性を評価する指標にはならない [1]。

## 主要論点

### 1. F1は陽性検出の候補選別指標として便利

F1は、陽性クラスに関心がある分類タスクで、precision と recall の片方だけを最大化したモデルを避けるための要約指標として使える。医療AIでは、病変候補検出、異常所見抽出、トリアージ候補抽出など、まず陽性候補を拾う性能を比較したい段階で有用である [1][2]。

ただし、F1は「陽性クラス中心」の指標である。陰性が多数を占める医療データでは、陽性検出の議論には向くが、陰性判定の安全性や全体の臨床運用を代表するとは限らない。

### 2. 不均衡データではPR系の指標がROCより実感に近いことがある

医療データでは、対象疾患や重大イベントが少数派であることが多い。Saito and Rehmsmeier は、不均衡な二値分類ではROCプロットが性能を楽観的に見せる場合があり、precision-recall plot が陽性予測の信頼性をより直接示すと論じている [2]。F1はPR平面上の一点、つまり特定閾値での precision と recall の折衷として理解できる。

この意味で、F1は AUROC の代替ではなく、AUPRC、precision-recall curve、閾値別の混同行列と一緒に読む指標である。F1だけを表に置くと、どの閾値で、どの有病率の集団で、その数字になったのかが見えにくくなる。

### 3. F1はtrue negativeを見ない

F1の式には TN が入らない。したがって、真陰性を大量に正しく処理できるモデルと、真陰性処理が不安定なモデルが、同じ TP、FP、FN を持つ限り同じF1になる [1]。これは情報検索では自然な設計でも、医療では問題になる。

医療AIでは、陰性判定が「追加検査しない」「帰宅させる」「低リスクとして経過観察する」といった行動につながる。F1はその陰性側の安全性を直接反映しないため、specificity、NPV、陰性尤度比、サブグループ別の偽陰性率などを別に確認する必要がある。これは既存ノートの [[sensitivityの読み方]] と [[specificityの読み方]] に接続する論点である。

### 4. F1は閾値依存であり、閾値の臨床的意味を説明しない

多くのAIモデルは連続スコアや確率を出し、それを閾値で陽性/陰性に変換する。F1はこの変換後の指標なので、閾値を変えると値が変わる。F1最大化で選んだ閾値が、医療上の害と便益のバランスに合うとは限らない。

たとえば、救急トリアージで見逃しの害が非常に大きいなら、F1最大点より recall を高める閾値が望ましいかもしれない。逆に侵襲的検査や高額検査につながるAIなら、precision や specificity を重視する閾値が妥当な場合がある。閾値は統計的最適化だけでなく、患者アウトカム、業務負荷、費用、倫理、説明可能性と結びつけて決める必要がある [6][8]。

### 5. F1は確率校正を見ない

医療AIが「この患者のイベントリスクは20%」のような確率を出す場合、重要なのは順位付けだけではない。同じ20%と予測された患者群で、実際に約20%がイベントを起こすかが calibration の問題である [4]。

F1は確率を閾値で二値化した後に計算されるため、リスク 0.51 と 0.99 を同じ陽性として扱い、リスク 0.49 と 0.01 を同じ陰性として扱う。したがって、F1が高くても、予測確率が過大評価・過小評価されていれば、患者説明、共有意思決定、治療閾値、フォローアップ設計を誤らせる可能性がある [4]。

Van Calster らは、リスクに基づく意思決定では予測リスクが信頼できる必要があり、校正不良なモデルは臨床的に無用または有害になりうると整理している [4]。TRIPOD+AIも、臨床予測モデル研究ではモデル性能を一つの分類指標に縮約せず、校正や検証方法を透明に報告する方向に更新されている [3]。

### 6. 医療AI評価では「F1 + calibration + utility」の分離が必要

F1は陽性検出の分類性能、calibration は確率の信頼性、clinical utility はそのモデルを使うことで臨床判断や患者アウトカムが改善するかを問う。これらは別の問いである。

DECIDE-AIは、AI意思決定支援システムの早期臨床評価では、実環境での臨床性能、安全性、人間要因、ワークフローとの相互作用を評価する必要があるとする [6]。つまりF1が高いモデルでも、アラート疲れ、説明不足、責任分界の曖昧さ、施設差、サブグループ差があれば、導入評価としては不十分である。

## 信頼できるソースの読み方

このテーマでは、F1の数式と実装仕様については scikit-learn 公式ドキュメントを一次的な実務資料として読むのがよい [1]。F1の由来や理論的限界だけを深掘りする場合は情報検索・分類評価の文献も必要だが、医療AI評価ノートとしては、F1を「医療で使うときに何を見落とすか」に接続することを優先する。

医療AI側では、TRIPOD+AI は予測モデル研究の報告、PROBAST+AI はリスクオブバイアスと適用可能性、DECIDE-AI は臨床現場での早期評価を読むための土台になる [3][5][6]。校正については Van Calster らの整理が実務的で、calibration curve、calibration intercept、calibration slope、モデル更新の必要性を考える入口になる [4]。

F1の数値を読むときは、最低限次を確認する。

- 陽性クラスは何か。
- 対象集団の有病率・イベント率は何か。
- 閾値は事前指定か、検証データで後付け最適化か。
- precision と recall の内訳はどうか。
- specificity、NPV、TN、サブグループ別性能はどうか。
- 確率モデルなら calibration plot、Brier score、calibration-in-the-large、calibration slope は報告されているか。
- その閾値での臨床行動と害・便益は定義されているか。

## 日本語ソースで確認した点

日本語のML評価解説では、F1を「適合率と再現率の調和平均」として説明する資料が確認できる [9]。ただし、一般向け・実務者向け解説では医療AIにおける校正、外部検証、臨床的有用性まで踏み込まないことが多いため、中心根拠には置かず、用語確認の補助として扱う。

国内の医療AI・SaMD文脈では、PMDAがプログラム医療機器の承認審査、相談、評価指標、AI活用プログラム医療機器に関する報告書や専門部会資料への入口を整理している [7][8]。PMDA資料は、F1そのものの解説ではなく、医療AIを単なる機械学習モデルではなく、意図した使用、リスク、臨床性能、安全性、市販後変化を含む医療機器として評価する必要があることを確認するために使う。

## 限界と未解決問題

- F1は単一閾値の分類性能なので、連続リスク予測モデルの全体性能を代表しない。
- F1最大化で得た閾値が、患者にとって最適な閾値とは限らない。
- F1はTNを使わないため、陰性判定の安全性や低リスク群の扱いを評価できない。
- F1は有病率・イベント率の影響を受けるため、開発データと導入先でイベント率が違うと意味が変わる。
- F1は確率校正を見ないため、リスク説明や治療閾値に使うAIでは校正評価が必須になる。
- 複数クラス・多ラベル医療AIでは、macro、micro、weighted average の違いでF1の意味が変わる。
- 医療AIで最終的に問うべきなのは分類表の美しさではなく、患者アウトカム、臨床ワークフロー、安全性、公平性である。

## 次に学ぶべき概念

- precision（適合率）
- recall / sensitivity（再現率・感度）
- specificity（特異度）
- positive predictive value（陽性的中率）
- negative predictive value（陰性的中率）
- ROC curve と AUROC
- precision-recall curve と AUPRC
- decision threshold（判定閾値）
- calibration curve
- Brier score
- calibration intercept / calibration slope
- decision curve analysis / net benefit
- external validation
- TRIPOD+AI
- PROBAST+AI
- DECIDE-AI

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` に「分類評価指標」または「機械学習評価指標」セクションを作る。
- 既存リンク候補として、このノート、`sensitivityの読み方`、`specificityの読み方` を同じ小見出しに置く。
- 将来 `precisionの読み方`、`AUPRCの読み方`、`calibration curveの読み方` が作成されたら、F1の限界を補うノート群として束ねる。

## 参考文献

[1] scikit-learn developers. "f1_score." scikit-learn 1.8.0 documentation. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html

[2] Saito T, Rehmsmeier M. "The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets." PLOS ONE. 2015;10(3):e0118432. https://doi.org/10.1371/journal.pone.0118432

[3] Collins GS, Moons KGM, Dhiman P, et al. "TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods." BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[4] Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW. "Calibration: the Achilles heel of predictive analytics." BMC Medicine. 2019;17:230. https://doi.org/10.1186/s12916-019-1466-7

[5] Moons KGM, Damen JAA, Kaul T, et al. "PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods." BMJ. 2025;388:e082505. https://doi.org/10.1136/bmj-2024-082505

[6] Vasey B, Nagendran M, Campbell B, et al. "Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI." Nature Medicine. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[7] 独立行政法人 医薬品医療機器総合機構. 「プログラム医療機器」. https://www.pmda.go.jp/review-services/drug-reviews/about-reviews/devices/0048.html

[8] 独立行政法人 医薬品医療機器総合機構. 「AIを活用したプログラム医療機器に関する専門部会」. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[9] ＠IT. 「［評価指標］F値（F-measure、F-score）／F1スコア（F1-score）とは？：AI・機械学習の用語辞典」. https://atmarkit.itmedia.co.jp/ait/spv/2210/24/news034.html

## 更新ログ

- 2026-04-30: 初版作成。F1の定義、医療AIでの利点と限界、確率校正を見ない問題、既存ノートリンク、MOC更新候補を整理。
