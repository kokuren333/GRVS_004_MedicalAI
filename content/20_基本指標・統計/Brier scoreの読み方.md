---
title: "Brier scoreの読み方"
description: "確率予測の平均二乗誤差としてのBrier scoreを、識別能・校正・アウトカム頻度・臨床的有用性の観点から読むための整理。"
aliases:
  - "Brier score"
  - "ブライアスコア"
  - "Brierスコア"
tags:
  - "vault/医療AI評価"
  - "種類/リサーチノート"
  - "評価指標/予測モデル"
research_question: "確率予測の平均二乗誤差としてのBrier scoreを、識別能と校正の両面を含む指標としてどう読むべきか。"
source_policy: "原著論文、Brier score分解、医療予測モデル評価レビュー、校正レビュー、TRIPOD+AI、公式ドキュメント、日本語の計量生物学総説・JST系文献情報を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Brier scoreの読み方

## このノートの問い

Brier scoreは、二値アウトカムの確率予測に対する平均二乗誤差として定義できる。では、医療AIや臨床予測モデルを評価するとき、この値を「確率がよく当たっている指標」とだけ読んでよいのか。ここでは、Brier scoreを、校正だけでなく識別能、アウトカム頻度、データの不確実性も混ざる総合指標として整理する。

## 先に要点

- 二値アウトカムでのBrier scoreは、予測確率 $p_i$ と実測アウトカム $y_i \in \{0,1\}$ の平均二乗誤差として読める。値は小さいほどよく、通常の二値版では0が最良、1が最悪である[1][8]。
- Brier scoreはproper scoring ruleであり、真の確率を正直に出す予測を促す性質を持つ。ただし、1つの値には校正、識別能、アウトカム自体の不確実性が同時に入る[2][8]。
- Murphy分解で見ると、Brier scoreは概念的に「校正の悪さ」を表すreliability、「予測がリスク層を分けられる度合い」を表すresolution、「アウトカム頻度から来るuncertainty」に分けて読むのが安全である[2][8]。
- 医療予測モデル評価では、Brier scoreは「overall performance」や「prediction error」の指標として有用だが、AUROC/C-index、calibration plot、calibration-in-the-large、calibration slope、net benefitと置き換え可能な万能指標ではない[3][9]。
- Brier scoreは有病率・イベント率に依存する。希少だが見逃しが重い疾患では、臨床的には感度を重視したいのに、Brier scoreだけでは特異度寄りのモデルをよく見せることがある[5]。
- 「Brier scoreが低い」ことは、「校正がよい」ことを必ずしも意味しない。識別能が大きく改善したために総合誤差が下がった可能性もあるので、校正だけを見たいなら校正曲線や分解項を併用する[4][8]。

## 背景

Brier scoreは、もともと気象予報の確率予測を検証するためにBrierが1950年に提案した指標である[1]。その後、二値アウトカムのリスク予測、診断・予後予測モデル、機械学習分類器の確率出力評価にも広く使われるようになった[3][5]。

医療AI評価で問題になるのは、予測モデルがしばしば「陽性/陰性」ではなく「発症確率20%」「死亡リスク8%」のような確率を出す点である。確率を臨床判断に使うなら、陽性例を上位に並べる識別能だけでなく、その20%が実際に20%程度のイベント率に対応しているか、つまり校正が重要になる[4]。Brier scoreはこの両方に反応するため便利だが、その便利さが解釈の難しさでもある。

## 基本概念

二値アウトカムのBrier scoreは次のように書ける。

$$
\mathrm{BS}=\frac{1}{n}\sum_{i=1}^{n}(p_i-y_i)^2
$$

ここで、$p_i$ は個体 $i$ に対するイベント発生予測確率、$y_i$ は実際にイベントが起きたら1、起きなければ0である[5][8]。たとえばイベントが起きた患者に0.9を予測した誤差は $(0.9-1)^2=0.01$、イベントが起きなかった患者に0.9を予測した誤差は $(0.9-0)^2=0.81$ になる。つまり、Brier scoreは「確率としてどれだけ外したか」を二乗誤差で罰する。

ただし、平均値だけを見ても、どの失敗が原因かは分からない。Brier scoreは、校正が悪い場合にも悪化するし、イベントあり群となし群をうまく分けられない場合にも悪化する。scikit-learnの公式ドキュメントも、Brier lossやlog lossのような確率予測のスコアは、calibration、resolution、uncertaintyを同時に評価するため、校正だけの評価には限定的だと説明している[8]。

Murphyの分解は、この混ざり方を読むための基本である[2]。二値予測を予測確率のビンに分けて考えると、おおまかには次のように読める。

$$
\mathrm{Brier\ score} = \mathrm{Reliability} - \mathrm{Resolution} + \mathrm{Uncertainty}
$$

- Reliability: 予測確率と実測イベント率のずれ。小さいほど校正がよい。
- Resolution: 予測が平均イベント率から離れたリスク層を作れている度合い。大きいほど識別・層別化に役立つ。
- Uncertainty: データ全体のイベント率に由来する、モデルでは消せない不確実性。

この式から分かるように、Brier scoreが低いモデルは、校正がよいのかもしれないし、リスク層別化が強いのかもしれないし、評価対象のイベント率がそもそもスコアを下げやすい構造だったのかもしれない。

## 主要論点

### 1. 「平均二乗誤差」としては直感的だが、値の絶対解釈は難しい

Brier scoreは確率予測の平均二乗誤差なので、式自体は直感的である[1][5]。しかし、0.08なら良い、0.16なら悪い、といった絶対基準は作りにくい。イベント率が低い疾患では、全員に低い確率を出すだけでそこそこ低いBrier scoreになることがあるためである[5][6]。

比較するなら、同じ検証データ、同じアウトカム定義、同じ予測時点、同じ追跡期間で比較する必要がある。基準モデル、たとえば全員にイベント率だけを予測するモデルとの比較としてBrier skill scoreを使う方法もあるが、それでも臨床的価値の判断には別の評価が必要になる。

### 2. 校正指標として使うなら「単独」では弱い

Brier scoreは校正に反応するが、校正だけを測る指標ではない[2][8]。たとえば、モデルAはよく校正されているが全員にほぼ同じリスクを出す。モデルBは少し過大予測するが、高リスク群と低リスク群をはっきり分ける。この場合、Brier scoreはBを高く評価することがありうる。これは誤りではなく、Brier scoreが総合的な確率予測誤差を測っているためである。

したがって、医療AIで「このリスク20%は本当に20%程度なのか」を知りたいときは、Brier scoreだけでなく、calibration plot、calibration-in-the-large、calibration slopeを併用する[4][9]。特に外部検証では、開発データと導入先でイベント率や患者構成が変わり、校正が崩れやすい[4]。

### 3. 識別能も入るので、AUROCの代替ではなく補完指標として読む

予測モデル評価の古典的整理では、Brier scoreはoverall performance、C-statistic/AUROCはdiscrimination、calibration plotやcalibration slopeはcalibrationを表す指標として扱われる[3]。日本語の計量生物学総説でも、イベント予測モデルの評価指標を、Brier score、感度・特異度・C-index、calibration-in-the-large・calibration slope、再分類指標、net benefitのように複数観点へ分けている[9]。

これは、Brier scoreをAUROCの代わりに置くという意味ではない。AUROCは主に「イベントありの人をイベントなしの人より高く順位付けできるか」を見る。Brier scoreは「出した確率が実測アウトカムに近いか」を見る。両者は重なるが、問いが違う。確率を患者説明や治療閾値に使うなら、AUROCが高いだけでは足りず、Brier scoreや校正評価が必要になる[3][4]。

### 4. 臨床的有用性はBrier scoreだけでは決められない

Asselらは、Brier scoreが識別能と校正の両方に影響されるproper scoring ruleであることを認めつつ、臨床的有用性を評価する指標としては不十分だと論じている[5]。理由は、Brier scoreがイベント率に依存し、見逃しと過剰介入の重みを臨床文脈に応じて変えられないためである[5]。

たとえば、希少だが見逃すと致命的で、治療負担が小さい疾患では、多少の偽陽性を許しても高感度モデルを選びたい。しかしBrier scoreは、低イベント率の状況で多数派である非イベント例の誤差に強く影響され、高特異度モデルをよく見せる場合がある[5]。このような判断には、decision curve analysisやnet benefitのように、閾値確率と臨床的損益を明示する評価が必要になる[5]。

### 5. AI・機械学習モデルでは、校正崩れと再校正を前提に読む

柔軟な機械学習モデルは、開発データでは高い識別能を示しても、外部データでは校正が崩れることがある。Van Calsterらは、リスク予測モデルの校正評価が軽視されがちで、校正不良は患者や医療者の判断を誤らせうると強調している[4]。TRIPOD+AIも、回帰・機械学習を用いた臨床予測モデル研究で、モデル性能や検証の報告を透明化する必要を示している[7]。

Brier scoreは、再校正やモデル更新の前後比較には有用である。ただし、Brier scoreが改善したときも、校正曲線が改善したのか、識別能が変わったのか、イベント率の違いで見かけが変わったのかを分けて確認する必要がある[4][8]。

## 信頼できるソースの読み方

このテーマでは、Brier scoreの原著だけでは足りない。読む順番は次のようにする。

1. 原著論文で、Brier scoreが確率予測の検証指標として提案された文脈を確認する[1]。
2. Murphy分解で、Brier scoreがreliability、resolution、uncertaintyを含むことを確認する[2]。
3. 医療予測モデル評価レビューで、Brier scoreがoverall performanceの一部として位置づけられていることを確認する[3]。
4. 校正レビューで、確率予測を臨床判断に使うとき校正がなぜ重要かを確認する[4]。
5. Brier scoreの臨床的有用性に関する批判的論文で、net benefitと置き換えられない理由を確認する[5]。
6. 公式ドキュメントや実装資料では、式と実装だけでなく「校正単独指標ではない」という注意書きを確認する[8]。

## 日本語ソースで確認した点

日本語では、日本計量生物学会の総説「イベント予測モデルの評価指標」が有用だった。この総説は、医療文献でよく報告される予測モデル評価を、Brier score、識別能、校正、再分類、臨床的有用性の5観点で整理しており、本ノートの構成と整合する[9]。

J-GLOBALでは、Asselらの「Brier score does not evaluate the clinical utility of diagnostic tests or prediction models」の日本語文献情報を確認した。そこでも、Brier scoreは識別と較正の両方に影響されるproper scoring ruleとして推奨されてきた一方、有病率依存性により臨床的に望ましくない順位付けを起こしうる、という要旨が確認できる[10]。ただし、J-GLOBALの機械翻訳は一次情報ではないため、本文の主張は原論文[5]を優先した。

## 限界と未解決問題

- Brier scoreは、二値アウトカムでは分かりやすいが、生存時間アウトカムでは打ち切りを考慮したtime-dependent Brier scoreやintegrated Brier scoreが必要になる。これは別ノートで扱う。
- 分解項の推定はビン分けや平滑化の影響を受ける。分解を報告するときは、ビン数、推定方法、サンプルサイズを確認する必要がある[2][8]。
- Brier scoreは確率予測のスコアであり、治療方針や検査方針の損益を直接表さない。導入判断にはnet benefit、decision curve、費用、患者負担、業務負荷を別に評価する必要がある[5]。
- イベント率が異なる施設間でBrier scoreを単純比較すると、モデルの性能差ではなく対象集団の違いを読んでしまう可能性がある[5][6]。

## 次に学ぶべき概念

- calibration plot
- calibration-in-the-large
- calibration slope
- AUROC / C-index
- Brier score decomposition
- Brier skill score
- integrated Brier score
- proper scoring rule
- log loss
- decision curve analysis
- net benefit
- threshold probability
- external validation
- model updating / recalibration

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「評価指標」または「予測AIの評価」配下に、本ノート「Brier scoreの読み方」を追加する候補。
- 既存ノート「医療AI評価の全体像」「診断AIと予測AIの評価の違い」から、Brier score、calibration、clinical utilityの関連ノートとして相互参照する候補。
- 将来「calibration plotの読み方」「net benefitの読み方」が作成されたら、Brier scoreを中心に、校正評価と臨床的有用性評価を分ける小MOCを作る候補。

## 参考文献

[1] Brier GW. Verification of Forecasts Expressed in Terms of Probability. Monthly Weather Review. 1950;78(1):1-3. https://doi.org/10.1175/1520-0493(1950)078%3C0001:VOFEIT%3E2.0.CO;2

[2] Murphy AH. A New Vector Partition of the Probability Score. Journal of Applied Meteorology. 1973;12(4):595-600. https://doi.org/10.1175/1520-0450(1973)012%3C0595:ANVPOT%3E2.0.CO;2

[3] Steyerberg EW, Vickers AJ, Cook NR, Gerds T, Gonen M, Obuchowski N, Pencina MJ, Kattan MW. Assessing the Performance of Prediction Models: A Framework for Traditional and Novel Measures. Epidemiology. 2010;21(1):128-138. https://doi.org/10.1097/EDE.0b013e3181c30fb2

[4] Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW. Calibration: the Achilles heel of predictive analytics. BMC Medicine. 2019;17:230. https://doi.org/10.1186/s12916-019-1466-7

[5] Assel M, Sjoberg DD, Vickers AJ. The Brier score does not evaluate the clinical utility of diagnostic tests or prediction models. Diagnostic and Prognostic Research. 2017;1:19. https://doi.org/10.1186/s41512-017-0020-3

[6] Yang W, Jiang J, Schnellinger EM, Kimmel SE, Guo W. Modified Brier score for evaluating prediction accuracy for binary outcomes. Statistical Methods in Medical Research. 2022;31(12):2287-2296. https://doi.org/10.1177/09622802221122391

[7] Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[8] scikit-learn developers. Probability calibration. scikit-learn User Guide. https://scikit-learn.org/stable/modules/calibration.html

[9] 篠崎智大, 横田勲, 大庭幸治, 上妻佳代子, 坂巻顕太郎. イベント予測モデルの評価指標. 計量生物学. 2020;41(1):1-35. https://doi.org/10.5691/jjb.41.1

[10] 科学技術振興機構 J-GLOBAL. Brierスコアは診断テストまたは予測モデルの臨床的有用性を評価しない. https://jglobal.jst.go.jp/detail?JGLOBAL_ID=201802265578816858

## 更新ログ

- 2026-04-30: 初版作成。Brier原著、Murphy分解、医療予測モデル評価、校正レビュー、臨床的有用性批判、日本語総説・文献情報を確認して整理した。
