---
title: "calibrationとは何か"
description: "医療AI・臨床予測モデルで、予測確率が実際の発生率に合っているかを評価する校正の意味と、calibration plot、calibration-in-the-large、calibration slope、Brier scoreの読み方を整理する。"
aliases:
  - "calibrationとは何か"
  - "キャリブレーションとは何か"
  - "校正とは何か"
tags:
  - "vault/医療AI評価"
  - "種類/リサーチノート"
  - "評価指標/予測モデル"
research_question: "予測確率が実際の発生率に合っているかを評価する校正とは何か。calibration plot、calibration-in-the-large、slope、Brier scoreをどう読むか。"
source_policy: "臨床予測モデルの方法論論文、TRIPOD/TRIPOD+AI、Brier scoreの原典と分解、scikit-learn公式文書、日本語の臨床予測モデル解説と国内学位論文情報を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# calibrationとは何か

## このノートの問い

医療AIや臨床予測モデルが「この患者のイベント発生確率は20%」と出したとき、その20%は実際に20%くらいの発生率に対応しているのか。これを評価する概念が calibration、すなわち予測確率の校正である。このノートでは、calibration plot、calibration-in-the-large、calibration slope、Brier scoreを中心に、識別能とは別に校正を見る理由を整理する。

## 先に要点

- calibrationは、予測確率と観察された発生割合の一致をみる評価軸であり、AUROCのような「高リスク者を低リスク者より上に並べられるか」という識別能とは別物である[1]。
- よく校正されたモデルでは、予測確率0.20の患者群の実際のイベント発生率がおおむね20%になる。scikit-learnの公式文書も、確率0.8を出した標本の約80%が陽性である状態を well calibrated と説明している[8]。
- calibration-in-the-largeは、平均予測リスクと全体の観察イベント率が合っているかを見る。平均予測が観察率より高ければ全体として過大推定、低ければ過小推定である[1]。
- calibration slopeは、予測リスクの広がりが強すぎるか弱すぎるかを見る。目標値は1で、1未満なら高リスクを高く、低リスクを低く見積もりすぎる「過度に極端」な予測を示唆する[1][5]。
- calibration plotは、横軸に予測確率、縦軸に観察イベント割合を置く図で、45度線に近いほど確率として読みやすい。ただし、小標本や粗いビン分けでは不安定になる[1][8]。
- Brier scoreは二値アウトカムで $(y_i-\hat p_i)^2$ を平均する確率予測の損失で、低いほどよい。ただし、校正だけでなく識別能やアウトカムの不確実性も混ざるため、「Brierが低い=校正がよい」と単純化しない[7][8]。

## 背景

医療AI評価では、診断分類なら sensitivity や specificity、リスク予測なら AUROC/C-index がまず目につきやすい。しかし、患者説明、治療閾値、フォローアップ強度の決定に使う予測モデルでは、順位づけだけでなく「数値としての確率」が重要になる。Van Calsterらは、予測解析では校正が十分に評価されておらず、校正不良の予測は臨床意思決定を誤らせうると論じている[1]。

たとえば、心血管リスクモデルが全体にリスクを過大推定すると、同じ治療閾値でも本来より多くの患者が治療対象になり、過剰治療につながる。逆に過小推定すれば、治療が必要な患者を見逃す。これはAUROCが高いか低いかとは別の問題である[1]。

TRIPODは臨床予測モデル研究の透明な報告を求めるガイドラインで、モデル性能として識別能だけでなく calibration の報告を重視する[3]。AIや機械学習を含む予測モデルについても、TRIPOD+AIは対象者、アウトカム、モデル仕様、検証、性能指標を読者が評価できるように報告することを求める[4]。

## 基本概念

二値アウトカム $Y_i \in \{0,1\}$ に対して、モデルの予測確率を $\hat p_i$ とする。理想的には、$\hat p_i \approx 0.20$ の人を多数集めると、その集団で $Y=1$ になる割合が約0.20になる。この「予測確率の値が、観察された発生割合として読めるか」が calibration である[1][8]。

識別能は、イベントが起きる人にイベントが起きない人より高いスコアを付けられるかを見る。一方、calibrationは、スコアの絶対値が確率として正しいかを見る。したがって、よく順位づけできるが全体に2倍高く見積もるモデルや、平均は合っているが高リスク域だけ大きく外すモデルがありうる[1][2]。

calibration-in-the-largeは、平均予測リスク $\bar p$ と観察イベント率 $\bar y$ の一致を見る。単純には $\bar p > \bar y$ なら過大推定、$\bar p < \bar y$ なら過小推定と読む。ロジスティック再校正では、しばしば次の形で切片と傾きを見る[1]。

$$
\mathrm{logit}\{P(Y=1)\}=\alpha+\beta \,\mathrm{logit}(\hat p)
$$

ここで $\alpha$ が calibration intercept、$\beta$ が calibration slope である。理想は $\alpha=0, \beta=1$。ただし、傾きだけを校正の唯一の指標にするのは危険で、StevensとPoppeは calibration slope が何を測るかについて誤解が多く、単独指標としての利用は避けるべきだと指摘している[5]。

Brier scoreは、二値予測では次のように定義できる[6]。

$$
\mathrm{Brier}=\frac{1}{n}\sum_{i=1}^{n}(Y_i-\hat p_i)^2
$$

0に近いほど確率予測の二乗誤差は小さい。ただし、Murphyの分解が示すように、Brier scoreには reliability、resolution、uncertaintyの成分が関わる[7]。scikit-learn公式文書も、Brier lossやlog lossは校正だけでなく識別力やデータの不確実性も同時に評価するため、校正単独の評価としては限定的だと注意している[8]。

## 主要論点

### 1. calibration plotは「確率として読めるか」を直感的に示す

calibration plotでは、予測確率をいくつかの区間に分けるか、loessやsplineなどの平滑化を使い、横軸に予測確率、縦軸に観察イベント割合を置く。45度線に近ければ、予測確率が観察割合に対応している[1][8]。

ただし、ビン分けした図は、ビン数、標本数、イベント数に左右される。高リスク域の患者が少ない場合、見かけ上の曲線は大きく揺れる。Van Calsterらは、精密なcalibration curveには十分なイベント例と非イベント例が必要で、小標本ではinterceptとslopeによる弱い校正評価に留めることもありうると述べている[1]。

### 2. calibration-in-the-largeは「全体のベースラインがずれていないか」を見る

calibration-in-the-largeは、平均予測リスクと観察イベント率のずれを見る。たとえば、モデルの平均予測リスクが30%だが、実際のイベント率が20%なら、全体に過大推定している。これは、導出集団と検証集団でイベント発生率、紹介パターン、診療方針、測定方法が違うと起こりやすい[1]。

実務上は、外部検証で特に重要である。内部検証では、モデルの作り方によって平均予測とイベント率が合いやすいが、別施設・別時期・別地域ではベースラインリスクが変わる。切片の再校正だけで改善する場合もあるが、予測因子の効果までずれているなら傾きやモデル全体の更新が必要になる[1]。

### 3. calibration slopeは「予測の広がり」を見るが、単独では足りない

calibration slopeの理想値は1である。1未満なら、モデルが高リスク者を高く、低リスク者を低く見積もりすぎており、開発データへの過適合でよく見られる。1を超える場合は、予測が全体に中庸すぎて、高リスクと低リスクの差を十分に出せていない可能性がある[1]。

ただし、slopeが1に近くても、全体の切片がずれていれば過大・過小推定は残る。また、曲線が一部のリスク域だけで曲がっている場合、interceptとslopeだけでは見逃す。StevensとPoppeは、calibration slopeが「校正」そのものというより予測値のspreadに強く関わるため、calibration plotなどと併せて解釈すべきだと整理している[5]。

### 4. Brier scoreは便利だが、校正だけの指標ではない

Brier scoreは確率予測の平均二乗誤差なので、予測確率を出すモデル同士の総合的な比較には便利である[6]。一方で、イベントがまれなデータでは値のスケールが有病率に影響され、識別能の高いモデルが校正不良を抱えていても、Brier scoreだけでは読み分けにくいことがある[7][8]。

したがって、医療AI評価でBrier scoreを出すなら、calibration plot、calibration-in-the-large、slope、AUROC/C-index、臨床閾値ごとのnet benefitなどと並べて読む方がよい。Brier scoreは「確率予測の総合損失」であり、「校正の代替」ではない。

### 5. 医療AIでは「どの集団・時点・閾値で校正されているか」が問題になる

臨床予測モデルの校正は、対象集団、アウトカム定義、予測期間、データ取得方法、診療環境に依存する。救急外来、専門病院、地域クリニックではベースラインリスクが異なり、同じAIモデルでも校正が変わりうる[1]。日本語の臨床予測モデル解説でも、臨床予測モデルは診断・予後・治療反応などの意思決定支援に使われ、開発と評価の枠組みを理解して読む必要があると整理されている[9]。

日本語文献としては、臨床予測モデルにおけるcalibrationを最適化する解析手法・変数選択法を扱う国内学位論文情報も確認でき、国内でも「clinical prediction model」と「calibration」を結びつけた研究課題として扱われている[10]。ただし、校正指標の実務的な定義や推奨は、現時点では英語圏の方法論論文とTRIPOD系ガイドラインを主軸に読むのが安全である。

## 信頼できるソースの読み方

このテーマでは、個別AI製品の性能表よりも、臨床予測モデルの方法論論文、報告ガイドライン、統計指標の原典・分解論文を優先する。Van Calsterらの2019年論文は、医療予測解析における校正の定義、臨床的意義、intercept・slope・calibration curveの読み方を一つにまとめる中核文献である[1]。calibration hierarchyの原論文は、平均・弱・中等度・強校正という段階づけを理解するために使う[2]。

TRIPODとTRIPOD+AIは、校正を含む予測モデル研究の報告要件を確認するためのガイドラインとして読む[3][4]。Brier scoreは原典だけでなく、Murphy分解やscikit-learn公式文書の注意書きを併せて読み、校正単独指標として誤用しない[6][7][8]。

## 日本語ソースで確認した点

日本語では、膝関節疾患における臨床予測モデルの解説で、臨床予測モデルが診断・予後・機能予測などの意思決定に使われること、ロジスティック回帰や機械学習を含む予測確率の利用が説明されていることを確認した[9]。

また、中央大学学術リポジトリで「臨床予測モデルにおけるCalibrationを最適化する解析手法及び変数選択法の研究」という国内学位論文情報を確認し、日本語圏でもcalibrationが臨床予測モデルの方法論課題として扱われていることを確認した[10]。一方で、calibration-in-the-large、calibration slope、Brier scoreの医療AI向け実務解説は日本語だけでは不足しやすいため、英語の方法論・公式資料で補う必要がある。

## 限界と未解決問題

- calibration plotは見やすいが、標本数、ビン分け、平滑化手法に依存する。
- calibration slopeは予測の広がりを要約できるが、局所的なずれや全体の切片ずれを単独では十分に表さない。
- Brier scoreは確率予測の総合損失であり、校正、識別、アウトカム頻度の影響を分離しないと誤解しやすい。
- 医療AIの校正は時間とともに崩れることがある。施設差、患者集団の変化、検査方法の変更、診療方針の変化を考えると、導入後モニタリングと再校正の設計が必要である。
- 多クラス分類、時系列予測、生存時間予測、LLM型医療支援では、二値リスク予測と同じ校正指標をそのまま使えない場合がある。

## 次に学ぶべき概念

- discriminationとAUROC/C-index
- external validation
- model updating / recalibration
- calibration hierarchy
- decision curve analysis / net benefit
- prediction horizon
- threshold probability
- dataset shift / calibration drift
- subgroup calibration
- proper scoring rule
- log loss
- expected calibration error

## 関連ノート

- [[calibration plotの読み方]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「主要テーマ」にある「校正とリスク予測」配下へ、本ノート `calibrationとは何か` を追加する候補。
- 将来、AUROC、Brier score、decision curve analysis、external validationのノートが揃ったら、「リスク予測モデルの性能評価」という小見出しを作り、本ノートを中核ノートとして配置する候補。
- MOC本体は並列作業衝突を避けるため編集していない。

## 参考文献

[1] Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW. Calibration: the Achilles heel of predictive analytics. BMC Medicine. 2019;17:230. https://doi.org/10.1186/s12916-019-1466-7

[2] Van Calster B, Nieboer D, Vergouwe Y, De Cock B, Pencina MJ, Steyerberg EW. A calibration hierarchy for risk models was defined: from utopia to empirical data. Journal of Clinical Epidemiology. 2016;74:167-176. https://doi.org/10.1016/j.jclinepi.2015.12.005

[3] Collins GS, Reitsma JB, Altman DG, Moons KGM. Transparent reporting of a multivariable prediction model for individual prognosis or diagnosis (TRIPOD): the TRIPOD Statement. BMC Medicine. 2015;13:1. https://doi.org/10.1186/s12916-014-0241-z

[4] Collins GS, Moons KGM, Dhiman P, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[5] Stevens RJ, Poppe KK. Validation of clinical prediction models: what does the "calibration slope" really measure? Journal of Clinical Epidemiology. 2020;118:93-99. https://doi.org/10.1016/j.jclinepi.2019.09.016

[6] Brier GW. Verification of forecasts expressed in terms of probability. Monthly Weather Review. 1950;78(1):1-3. https://doi.org/10.1175/1520-0493(1950)078%3C0001:VOFEIT%3E2.0.CO;2

[7] Murphy AH. A new vector partition of the probability score. Journal of Applied Meteorology. 1973;12(4):595-600. https://doi.org/10.1175/1520-0450(1973)012%3C0595:ANVPOT%3E2.0.CO;2

[8] scikit-learn developers. Probability calibration; brier_score_loss. scikit-learn User Guide/API Reference. https://scikit-learn.org/stable/modules/calibration.html ; https://scikit-learn.org/stable/modules/generated/sklearn.metrics.brier_score_loss.html

[9] 伊藤秀幸. 膝関節疾患における臨床予測モデルの適用. 理学療法学. 2025;52(3):173-182. https://doi.org/10.15063/rigaku.52-3kikaku_Ito_Hideyuki

[10] 高田崇文. 臨床予測モデルにおけるCalibrationを最適化する解析手法及び変数選択法の研究. 中央大学学術リポジトリ. 2022. https://chuo-u.repo.nii.ac.jp/records/16979

## 更新ログ

- 2026-04-30: 初版作成。calibration plot、calibration-in-the-large、calibration slope、Brier scoreを中心に、英語方法論文献・ガイドライン・日本語ソースを確認して整理した。
