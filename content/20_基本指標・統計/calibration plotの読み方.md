---
title: "calibration plotの読み方"
description: "リスク予測モデルのcalibration plotを、予測確率と観察頻度のズレ、過大評価・過小評価、臨床判断への影響として読むためのノート。"
aliases:
  - "calibration plotの読み方"
  - "キャリブレーションプロットの読み方"
tags:
  - "vault/医療AI評価"
  - "種類/リサーチノート"
research_question: "リスク群ごとの予測確率と観察頻度のズレをどう読み、過大評価・過小評価が臨床判断に与える影響をどう整理するか。"
source_policy: "TRIPOD+AI、STRATOS系のcalibration論文、臨床予測モデル評価論文、PROBAST、PMDAのAI SaMD報告書、日本語の臨床予測モデル解説を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# calibration plotの読み方

## このノートの問い

calibration plotは、リスク予測モデルが出した「20%」「40%」のような予測確率が、実際の観察頻度とどれくらい合っているかを見る図である。リスク群ごとのズレを読み、モデルが過大評価しているのか、過小評価しているのか、そのズレが治療開始・追加検査・経過観察などの臨床判断にどう影響するのかを整理する。

## 先に要点

- calibrationは、予測確率と観察されたイベント頻度の一致を評価する概念であり、TRIPOD+AIでも予測モデル性能の主要要素としてdiscrimination、calibration、clinical utilityを報告することが求められる[1]。
- calibration plotでは、横軸を予測確率、縦軸を観察頻度として読む。理想線は45度線で、点または平滑化曲線がこの線に近いほど、予測確率と実際の頻度が一致している[2][3]。
- 曲線が45度線より下にある領域では、予測確率が観察頻度より高いので「過大評価」である。たとえば予測30%の群で観察頻度が15%なら、介入対象を広げすぎる可能性がある[2]。
- 曲線が45度線より上にある領域では、予測確率が観察頻度より低いので「過小評価」である。たとえば予測10%の群で観察頻度が20%なら、必要な検査・治療・フォローを逃す可能性がある[2]。
- 低リスク域、中リスク域、高リスク域のどこでズレているかが重要である。臨床閾値の近くでズレると、治療する・しないの分類が直接変わる[5]。
- AUROCやC-statisticが高くても、絶対リスクがずれていれば臨床判断には危険である。良い順位付けと、正しい確率提示は別の性能である[2][4]。
- calibration intercept、calibration slope、Brier scoreは補助的に読む。特にslopeだけを「calibration全体の良否」として単独解釈するのは避ける[2][7]。
- グループ化された点だけでなく、loessやsplineなどの平滑化曲線を見たほうが、どのリスク域でズレているかを読みやすい[2][8]。

## 背景

医療AIや臨床予測モデルは、患者を「陽性・陰性」に分けるだけでなく、将来の発症、死亡、再入院、合併症、治療反応などの確率を出すことが多い。確率を使うモデルでは、順位付け性能だけでは足りない。リスクが高い人を高く並べる能力はdiscriminationであり、予測された絶対確率が実際の頻度と合うかはcalibrationである[2][4]。

TRIPOD+AIは、回帰モデルと機械学習モデルのどちらにも使える臨床予測モデル報告ガイドラインであり、モデル評価ではdiscrimination、calibration、clinical utilityを明示することを重視している[1]。PMDAのAI SaMD報告書も、評価データが意図する使用対象の患者集団の統計的性質と同等であること、市販後のreal worldデータで性能が変わり得ることを指摘している[9]。これはcalibration driftや施設差による過大・過小評価の問題と直結する。

## 基本概念

calibration plotの基本形は次の通りである。

| 図の要素 | 読み方 |
|---|---|
| 横軸 | モデルが出した予測確率 |
| 縦軸 | その予測確率帯で実際にイベントが起きた割合 |
| 45度線 | 完全にcalibratedな状態 |
| 曲線・点が45度線より下 | 予測が実際より高い、つまり過大評価 |
| 曲線・点が45度線より上 | 予測が実際より低い、つまり過小評価 |

たとえば、ある群の平均予測確率が30%で、実際のイベント頻度が20%なら、その群では「30%と表示しているが、実際には20%程度」であり過大評価である。逆に、平均予測確率が10%で観察頻度が18%なら過小評価である。

calibrationには段階がある。calibration-in-the-largeは、全体の平均予測リスクと全体のイベント率が合っているかを見る。weak calibrationはinterceptとslopeで、全体的な過大・過小評価や、予測値が極端すぎるか控えめすぎるかを見る。moderate calibrationは、予測リスクごとの観察頻度が合っているかを見るもので、calibration plotが主に扱う読み方である[2][3]。

calibration slopeの目標値は1である。1未満なら高リスク者を高く見積もりすぎ、低リスク者を低く見積もりすぎる「予測が極端すぎる」傾向を示す。1を超える場合は、予測が全体に平均へ寄りすぎている可能性がある[2]。ただし、slopeが1に近いだけでは、全リスク域でよく合っているとは限らない[2][7]。

## 主要論点

### 1. まず臨床閾値の近くを見る

calibration plotを読むときは、全体の見た目より先に「このモデルで実際に判断を変える閾値」を確認する。たとえば、10%以上なら追加検査、20%以上なら予防治療、40%以上なら入院管理、というような使い方があるなら、その閾値周辺のcalibrationが最重要である。

予測20%を治療開始の閾値にしている状況で、20%付近の観察頻度が10%なら、治療対象を広げすぎる。逆に、20%付近の観察頻度が35%なら、本来介入すべき患者を低リスク扱いしている。Van CalsterとVickersは、miscalibrationがnet benefitを下げ、条件によってはモデルを臨床的に有害にし得ることを示している[5]。

### 2. 低リスク域・中リスク域・高リスク域で意味が違う

低リスク域での過小評価は、見逃しにつながることがある。たとえば「低リスクなので通常フォロー」と判断された患者群で実際のイベント頻度が予測より高ければ、フォロー間隔や説明が不十分になる可能性がある。

中リスク域のズレは、判断の分岐に最も影響しやすい。臨床閾値は低リスクと高リスクの境界ではなく、中間域に置かれることが多いためである。

高リスク域での過大評価は、過剰治療、侵襲的検査、入院、専門医紹介、患者不安の増加につながる。高リスク域での過小評価は、重症化リスクの見逃し、治療開始遅延、観察不足につながる。

### 3. 「点」が信頼できるかを見る

calibration plotでリスク群ごとの点を読むときは、各群の人数とイベント数を見る。高リスク域は患者数が少なくなりやすく、点が大きくぶれる。外部検証で平滑化曲線を安定して描くには十分なサンプルが必要で、Van Calsterらはイベントあり200例、イベントなし200例という目安にも触れている[2]。

グループ化された点は直感的だが、どこで区切るかに影響される。AustinとSteyerbergは、loess smootherを用いたグラフィカル評価が内的・外的calibrationのズレを検出する実用的手段になることを検討している[8]。したがって、点だけでなく、平滑化曲線と信頼区間、予測確率の分布ヒストグラムも併せて読む。

### 4. AUROCが高くても安心しない

AUROCは、イベントが起きた患者を起きなかった患者より高リスクに並べられるかを評価する。これは順位付けの性能であり、30%と表示された人たちで本当に30%がイベントを起こすかは別問題である[4]。

Van Calsterらは、良いdiscriminationがあっても推定リスクが信頼できないことがあり、calibrationが悪いと予測が誤解を招き得ると論じている[2]。臨床で絶対リスクを使って説明や治療選択を行う場合、calibrationは補助指標ではなく中核指標である。

### 5. 過大評価・過小評価を臨床上の害に翻訳する

calibration plotのズレは、次のように臨床上の害へ翻訳して読む。

| ズレ | 図での見え方 | 起こりやすい臨床上の影響 |
|---|---|---|
| 全体的な過大評価 | 曲線が広く45度線より下 | 過剰検査、過剰治療、患者不安、医療資源消費 |
| 全体的な過小評価 | 曲線が広く45度線より上 | 見逃し、治療開始遅延、フォロー不足 |
| 高リスク域だけ過大評価 | 右側で曲線が下 | 高リスク扱いの患者が増え、侵襲的介入が増える |
| 低リスク域だけ過小評価 | 左側で曲線が上 | 「安全」とされた群に実際のイベントが残る |
| S字型のズレ | 低リスクと高リスクで逆向き | モデルの非線形性不足、集団差、過学習、再校正不足を疑う |

### 6. 外部検証と再校正をセットで考える

開発データでよく合っていても、別施設、別時期、別患者集団ではcalibrationが崩れることがある。疾患頻度、紹介経路、測定機器、治療方針、ラベル付け、患者背景が変わるためである[2][9]。

外部検証でcalibration-in-the-largeがずれていれば、intercept更新で全体リスクを補正できる場合がある。slopeがずれている場合は、係数の縮小や再推定が必要になることがある[2]。ただし、再校正は「都合よく性能をよく見せる操作」ではなく、導入先の患者集団に合わせて絶対リスクを信頼できるものにする工程として扱う。

## 信頼できるソースの読み方

このテーマでは、個別モデルの論文よりも、予測モデル評価の方法論論文、報告ガイドライン、リスクオブバイアス評価ツールを優先して読む。

- TRIPOD+AI: 予測モデル研究が、対象集団、アウトカム、モデル仕様、検証、calibration、clinical utilityを十分に報告しているかを見る基準として使う[1]。
- Van Calsterらのcalibration論文: calibration plotの概念、calibration-in-the-large、slope、曲線、外部検証時のサンプルサイズ、再校正を理解するための中心資料として使う[2][3]。
- Steyerbergらの予測モデル性能評価論文: discrimination、calibration、overall performance、clinical usefulnessを分けて読む枠組みとして使う[4]。
- decision-analytic performanceの論文: calibrationのズレがnet benefitや臨床上の害へどうつながるかを読む[5]。
- PROBAST: 参加者、予測因子、アウトカム、解析のバイアスを点検し、calibration plotのズレが単なる統計的ゆらぎか、研究設計上の問題かを考える[6]。
- PMDA報告書: 日本国内でAI SaMDを考えるとき、評価データとreal worldデータの分布差、市販後性能変化、バイアスを読む補助線として使う[9]。

## 日本語ソースで確認した点

日本語では、calibration plotそのものを体系的に説明する公的資料は英語文献ほど見つけにくい。一方で、PMDAのAIを活用したプログラム医療機器に関する専門部会は、機械学習を用いるSaMDについて、国内外の規制、安全規格、バイアス、市販後学習、評価データ再利用などを検討対象としている[9]。同報告書は、学習・検証・評価データが意図する使用対象の患者集団の統計的性質と同等であることの重要性を述べており、これはcalibration plotで外部集団とのズレを見る理由と整合する[9]。

また、日本語の理学療法領域の臨床予測モデル解説では、単一検査ではなく複数所見を組み合わせたロジスティック回帰モデルにより予測確率を求めること、臨床予測モデル研究の評価にTRIPODの枠組みを参照することが説明されている[10]。ただし、この資料はcalibration plotの詳細な読み方を主題にしたものではないため、本ノートでは英語の方法論文で補った。

## 限界と未解決問題

- calibration plotは視覚的に有用だが、サンプルサイズ、イベント数、リスク群の作り方、平滑化方法に影響される。
- 小規模データでは、高リスク域や低リスク域の点が不安定になりやすい。
- calibration slopeやHosmer-Lemeshow検定だけでは、どのリスク域でどの方向にズレているかを十分に説明できない[2][7]。
- 臨床上の影響は、疾患の重篤度、介入の害、患者選好、医療資源、閾値設定に依存する。図だけでは「使ってよいモデル」かは決まらない。
- AIモデルでは、導入後のデータ分布変化、施設差、モデル更新、ラベル付けの変化によりcalibration driftが起こり得る。市販後監視や再校正の設計が必要になる[2][9]。

## 次に学ぶべき概念

- calibration-in-the-large
- calibration intercept
- calibration slope
- Brier score
- loess / splineによる平滑化calibration curve
- decision curve analysis
- net benefit
- threshold probability
- external validation
- model updating / recalibration
- dataset shift
- calibration drift
- PROBAST / PROBAST+AI
- TRIPOD+AI

## 関連ノート

- [[calibrationとは何か]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「予測モデル評価」または「リスク予測AI」相当の節に、本ノート `calibration plotの読み方` を追加する候補。
- 既存ノート `医療AI評価の全体像` から、calibration、Brier score、decision curve analysis、external validationへ派生する評価指標群の1項目として本ノートを位置づける候補。
- `診断AIと予測AIの評価の違い` の関連候補として、予測AIではAUROCだけでなくcalibration plotを読む必要がある、という導線を置く候補。

## 参考文献

[1] Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[2] Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW; Topic Group 'Evaluating diagnostic tests and prediction models' of the STRATOS initiative. Calibration: the Achilles heel of predictive analytics. BMC Medicine. 2019;17:230. https://doi.org/10.1186/s12916-019-1466-7

[3] Van Calster B, Nieboer D, Vergouwe Y, De Cock B, Pencina MJ, Steyerberg EW. A calibration hierarchy for risk models was defined: from utopia to empirical data. Journal of Clinical Epidemiology. 2016;74:167-176. https://doi.org/10.1016/j.jclinepi.2015.12.005

[4] Steyerberg EW, Vickers AJ, Cook NR, Gerds T, Gonen M, Obuchowski N, Pencina MJ, Kattan MW. Assessing the performance of prediction models: a framework for traditional and novel measures. Epidemiology. 2010;21(1):128-138. https://doi.org/10.1097/EDE.0b013e3181c30fb2

[5] Van Calster B, Vickers AJ. Calibration of risk prediction models: impact on decision-analytic performance. Medical Decision Making. 2015;35(2):162-169. https://doi.org/10.1177/0272989X14547233

[6] Wolff RF, Moons KGM, Riley RD, Whiting PF, Westwood M, Collins GS, et al.; PROBAST Group. PROBAST: A Tool to Assess the Risk of Bias and Applicability of Prediction Model Studies. Annals of Internal Medicine. 2019;170(1):51-58. https://doi.org/10.7326/M18-1376

[7] Stevens RJ, Poppe KK. Validation of clinical prediction models: what does the "calibration slope" really measure? Journal of Clinical Epidemiology. 2020;118:93-99. https://doi.org/10.1016/j.jclinepi.2019.09.016

[8] Austin PC, Steyerberg EW. Graphical assessment of internal and external calibration of logistic regression models by using loess smoothers. Statistics in Medicine. 2014;33(3):517-535. https://doi.org/10.1002/sim.5941

[9] 独立行政法人医薬品医療機器総合機構 科学委員会 AIを活用したプログラム医療機器に関する専門部会. AIを活用したプログラム医療機器に関する報告書. 2023年8月28日. https://www.pmda.go.jp/files/000263891.pdf

[10] 伊藤秀幸. 膝関節疾患における臨床予測モデルの適用. 理学療法学. 2025;52(3). https://www.jstage.jst.go.jp/article/rigaku/52/3/52_52-3kikaku_Ito_Hideyuki/_html/-char/ja

## 更新ログ

- 2026-04-30: 初版作成。TRIPOD+AI、calibration方法論、decision-analytic performance、PROBAST、PMDA AI SaMD報告書、日本語の臨床予測モデル解説を確認し、calibration plotの読み方として整理。
