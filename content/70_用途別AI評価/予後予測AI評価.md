---
title: "予後予測AI評価"
description: "医療AIの予後・リスク予測モデルを、calibration、decision curve、時間依存AUROC、生存時間モデル評価、TRIPOD+AIの観点から整理する。"
aliases:
  - "予後予測AI評価"
  - "リスク予測AI評価"
  - "survival model評価"
tags:
  - vault/医療AI評価
  - 種別/リサーチノート
  - 評価指標/予測モデル
research_question: "リスク予測、calibration、decision curve、時間依存AUROC、survival model評価をどのように整理し、TRIPOD+AIや予測モデル文献に沿って読めばよいか。"
source_policy: "臨床予測モデルの報告ガイドライン、方法論レビュー、校正・decision curve・生存時間評価の原著論文、日本語の臨床予測モデル解説とPMDA公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 予後予測AI評価

## このノートの問い

予後予測AI、リスク予測AI、survival modelは、単に「当たるか」では評価できない。このノートでは、二値リスク予測と生存時間予測をまたいで、識別能、calibration、Brier score、decision curve analysis、時間依存AUROC、C-index、外部検証、TRIPOD+AIの読み方を整理する。

## 先に要点

- 予後予測AIは「将来イベントの確率」または「特定時点までのイベント発生確率」を出すモデルなので、accuracyやAUROCだけでは臨床利用の根拠として不足する[1][2]。
- 基本の評価軸は、識別能、calibration、全体性能、臨床的有用性、外部検証である。既存ノートでは [[AUROCの意味と限界]]、[[Brier scoreの読み方]]、[[calibrationとは何か]]、[[decision curve analysisの基礎]] を併読するとよい。
- Calibrationは、予測された10%や30%が実際のイベント率と対応するかを見る軸であり、予後予測では特に重要である。良いAUROCでも校正が悪いモデルは過剰治療や過小治療を招きうる[3]。
- Decision curve analysisは、予測モデルを使って介入対象を選ぶときのnet benefitを、臨床上ありえる閾値確率の範囲で比較する方法である[4]。
- 生存時間アウトカムでは、打ち切り、予測時点、競合リスク、追跡期間の違いがあるため、通常のAUROCやBrier scoreをそのまま読むのではなく、時間依存AUROC、C-index、時点別Brier score、calibration plotを時点ごとに確認する[5][6]。
- TRIPOD+AIは、回帰モデルか機械学習かを問わず、臨床予測モデルの開発・評価報告に必要な項目を示す。2024年版TRIPOD+AIは2015年TRIPODを置き換える位置づけで、AIモデルでも対象集団、アウトカム、予測時点、欠測、モデル仕様、検証、性能指標を透明に報告することを求める[1]。
- PROBAST+AIは、予測モデル研究のバイアスリスクと適用可能性を見る道具であり、論文の「性能が高い」という主張をそのまま採用せず、対象者選択、予測因子、アウトカム、解析の妥当性を点検するために使う[8]。

## 背景

医療AI評価では、診断AIのように「現時点で疾患があるか」を当てるモデルと、予後予測AIのように「将来、死亡・再入院・合併症・再発などが起きるか」を推定するモデルを分けて考える必要がある。予後予測では、患者のベースライン時点、予測因子の測定時点、予測対象期間、介入の有無、追跡打ち切りが性能評価に直接影響する。

TRIPOD+AIは、臨床予測モデル研究を、開発、性能評価、またはその両方として報告する枠組みを示す[1]。したがって「AIでC-index 0.82」だけでは不十分で、どの集団で、どの時点の何を予測し、どのような外部検証で、どの指標を、どの不確実性つきで評価したのかを確認する必要がある。これは [[診断AIと予測AIの評価の違い]]、[[外部検証とは何か]]、[[TRIPOD+AIの使い方]] の延長にある。

## 基本概念

### リスク予測

リスク予測モデルは、個人の予測因子 $X$ から、あるアウトカムが一定期間内に起きる確率 $\hat p = P(Y=1 \mid X)$ を出す。たとえば「30日以内再入院リスク」「5年再発リスク」「ICU入室後48時間以内死亡リスク」である。ここで重要なのは、出力がラベルではなく確率である点である。確率を出すモデルでは、順位づけだけでなく、確率値そのものが臨床判断に耐えるかを評価する必要がある[2][3]。

### 識別能

識別能は、イベントを起こす患者を、起こさない患者より高リスクに並べられるかを見る。二値アウトカムではAUROC、survival outcomeではC-indexや時間依存AUROCが使われる。AUROCは閾値を動かしたときの感度・特異度の関係を要約するが、予測確率が正しいか、どの閾値で使うべきか、臨床的に得かは示さない[2]。

### Calibration

Calibrationは、予測確率と観察されたイベント率の対応である。平均予測リスクと観察イベント率を見るcalibration-in-the-large、予測値の広がりを見るcalibration slope、予測確率ごとの観察イベント率を可視化するcalibration plotを組み合わせる。Van Calsterらは、校正が悪い予測モデルは臨床判断を誤らせ、外部検証時には校正曲線と必要に応じた更新を検討すべきだと述べる[3]。

### Brier score

Brier scoreは、予測確率と実際のアウトカムの二乗誤差であり、二値アウトカムでは次のように書ける。

$$
\mathrm{Brier} = \frac{1}{n}\sum_{i=1}^{n}(Y_i-\hat p_i)^2
$$

低いほどよいが、Brier scoreは識別能、calibration、イベント率の影響を同時に受けるため、「Brier scoreが良い=臨床的に使える」とは読めない[2]。生存時間モデルでは、時点 $t$ ごとの予測誤差として扱い、打ち切りに対する補正が必要になる[6]。

### Decision curve analysis

Decision curve analysisは、モデルを使うことで、全員介入・誰にも介入しない戦略より得かを比較する。代表的なnet benefitは次の形をとる。

$$
NB = \frac{TP}{N} - \frac{FP}{N}\times\frac{p_t}{1-p_t}
$$

ここで $p_t$ は介入する閾値確率であり、偽陽性の害を真陽性の利益に換算する重みになる。VickersとElkinは、DCAを、予測モデルの臨床的帰結を評価するための方法として提案した[4]。ただし、DCAは正しい閾値範囲、妥当なcalibration、介入の実行可能性を前提に読む必要がある。

### Survival model評価

Survival modelは、単に「イベントあり・なし」ではなく、イベントまでの時間と打ち切りを扱う。Coxモデル、ランダムサバイバルフォレスト、DeepSurv系モデルなどのAI/MLモデルでも、評価では「どの時点のリスクを予測するか」を明示する必要がある。時点 $t$ のリスク $\hat P(T \le t \mid X)$ を出すなら、評価も時点 $t$ ごとに行う。

## 主要論点

### 1. AUROCだけでは予後予測AIの品質を判断できない

AUROCやC-indexは、患者の順位づけには有用だが、確率の正確さを示さない。たとえば高リスク群を上位に並べる能力が高くても、5年死亡リスクを全体に2倍高く見積もるモデルは、治療開始や説明に使うと有害になりうる[3]。したがって予後予測AIでは、[[AUROCの意味と限界]] に加えて、[[calibrationとは何か]] と [[calibration plotの読み方]] を必ず確認する。

### 2. Calibrationは「確率として使う」モデルの中心指標である

リスク予測を臨床で使う場面では、予測値が閾値を超えたら検査、紹介、治療、フォローアップ強化を行うことが多い。予測確率が過大なら不要な介入が増え、過小なら必要な介入が遅れる。外部検証では、地域、施設、時期、診療方針の違いによってベースラインリスクが変わるため、calibration-in-the-largeとcalibration slopeが特に重要になる[3]。これは [[データセットシフト]]、[[時間的外部検証]]、[[地理的外部検証]] と直結する。

### 3. Decision curveは「使う価値」を見るが、万能ではない

DCAは、モデルの予測を行動に変換する場面で有用である。たとえば「30日死亡リスクが20%以上なら緩和ケア相談を追加する」「再入院リスクが15%以上なら退院支援を強化する」といった閾値が臨床的にありえるなら、net benefitを比較できる[4]。一方、臨床上ありえない閾値範囲で曲線が良くても意味は薄い。DCAは [[clinical utilityとは何か]] と [[decision thresholdの決め方]] の具体的な評価手段として読む。

### 4. 時間依存AUROCは「どの時点の識別か」を固定して読む

通常のROCは、観察期間中にイベントが起きたかどうかを単純に二値化しがちだが、survival dataでは観察時間と打ち切りがある。Heagertyらの時間依存ROCは、時点 $t$ における症例・対照の定義を置き、時間依存感度・特異度を評価する枠組みを示した[5]。したがって「1年AUROC」「5年AUROC」「退院後30日AUROC」は別の問いであり、混ぜて読まない。

### 5. Survival modelではC-index、時間依存AUROC、Brier score、calibrationを併用する

Survival model評価のレビューは、外部検証で使われる指標として、HarrellのC、UnoのC、Gonen-HellerのC、D statistic、calibration slope、Brier scoreなどを整理している[6]。HarrellのCは広く使われるが打ち切りの影響を受けうるため、Unoらは打ち切りを考慮したC統計量を提案している[7]。どの指標も単独では十分でなく、予測時点、打ち切り分布、外部検証データのイベント数を明記して読む。

### 6. TRIPOD+AIは性能指標そのものではなく、報告の透明性を保証する枠組みである

TRIPOD+AIは、モデル開発・評価研究で何を報告すべきかを定める。AIモデルでは、特徴量、前処理、欠測、ハイパーパラメータ、モデルの再現可能性、内部・外部検証、性能指標、不確実性、モデル利用可能性が曖昧になりやすい[1]。TRIPOD+AI準拠は「モデルが良い」ことの証明ではないが、批判的吟味に必要な情報が揃っているかを見る入口になる。詳細は [[TRIPOD+AIの使い方]] に接続できる。

### 7. PROBAST+AIは「バイアスリスク」を見る

PROBAST+AIは、回帰またはAI手法による予測モデル研究について、研究の質、バイアスリスク、適用可能性を評価するための道具である[8]。特に、対象者選択が臨床利用場面と合っているか、アウトカム測定が予測因子と独立か、解析で過学習・データリーク・不適切な欠測処理がないかを確認する。これは [[PROBAST+AIの使い方]]、[[過学習と楽観バイアス]]、[[データリークの検出]]、[[欠測データの評価]] と関係する。

## 信頼できるソースの読み方

この領域では、個別AI製品の宣伝資料よりも、臨床予測モデルの方法論文、報告ガイドライン、外部検証研究、システマティックレビューを優先する。性能指標の定義は、Steyerbergらの予測モデル性能評価フレームワーク、calibrationはVan Calsterら、DCAはVickersら、時間依存ROCはHeagertyら、生存時間モデル性能指標はRoyston、Uno、外部検証レビューの系譜を確認するのがよい[2][3][4][5][6][7]。

AIモデルの論文では、TRIPOD+AIで報告の抜けを確認し、PROBAST+AIでバイアスリスクを確認する[1][8]。特に医療AIでは、単一施設・後ろ向き・内部検証だけで高性能を示した研究を、臨床導入可能なモデルと見なさない。外部検証、prospective validation、silent trial、randomized trial、市販後監視などの段階を区別する必要がある。

## 日本語ソースで確認した点

日本語では、J-STAGE上の臨床予測モデル解説で、膝関節疾患を例に、識別能、AUC、calibration、calibration plotが臨床予測モデルの評価要素として説明されている[9]。この資料は、TRIPOD+AIそのものの公式日本語訳ではないが、日本語で「識別能だけでは不十分」「calibration plotで予測確率と観察イベント率の対応を見る」という読み方を確認する補助資料として有用である。

規制・実装面では、PMDAのプログラム医療機器ページが、SaMDの審査ポイントやAIを活用したプログラム医療機器に関する報告書への入口を提供している[10]。ただしPMDA資料は、予後予測AIの統計指標を詳細に解説する方法論資料ではない。国内で医療AIを実装・審査する文脈では有用だが、calibrationや時間依存AUROCの定義は英語の方法論文で補う必要がある。

## 限界と未解決問題

- 生存時間AIの評価は、競合リスク、反復イベント、動的予測、治療介入後のリスク更新を含むと急に複雑になる。
- 時間依存AUROC、C-index、Brier scoreは、打ち切りの扱いと予測時点に依存するため、異なる研究間で単純比較しにくい。
- DCAは、閾値確率の範囲が臨床的に妥当であることを必要とする。閾値が現場で定まらない場合、net benefitの解釈は弱くなる。
- TRIPOD+AI準拠やPROBAST+AIで低リスクと評価されても、実装後のワークフロー影響、automation bias、alert fatigue、患者アウトカム改善は別途評価が必要である。
- 国内日本語資料は、臨床予測モデル一般やSaMD規制の説明は確認できるが、survival model評価の細かな方法論は英語文献への依存が大きい。

## 次に学ぶべき概念

- 時間依存AUROC
- HarrellのC-index
- UnoのC統計量
- Integrated Brier Score
- Dynamic prediction
- Competing risks
- Landmarking
- Joint model
- Model updating / recalibration
- TRIPOD+AI checklist
- PROBAST+AI

## 関連ノート

- [[AI支援とAI単独の評価差]]
- [[WHO医療AI倫理と評価]]
- [[fairnessとbiasの評価]]
- [[トリアージAI評価]]
- [[医用画像AI評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「報告ガイドラインと規制」または「校正とリスク予測」に本ノートを追加する候補。
- 指標別クラスタに、[[AUROCの意味と限界]]、[[Brier scoreの読み方]]、[[calibrationとは何か]]、[[decision curve analysisの基礎]] と並べて「予後予測AI評価」を置く候補。
- 未作成候補として「時間依存AUROC」「survival model評価」「Integrated Brier Score」「competing risksと医療AI」をMOCの将来項目に残す候補。

## 参考文献

[1] Collins GS, Moons KGM, Dhiman P, et al. (2024). TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ, 385, e078378. https://doi.org/10.1136/bmj-2023-078378

[2] Steyerberg EW, Vickers AJ, Cook NR, et al. (2010). Assessing the performance of prediction models: a framework for traditional and novel measures. Epidemiology, 21(1), 128-138. https://doi.org/10.1097/EDE.0b013e3181c30fb2

[3] Van Calster B, McLernon DJ, van Smeden M, Wynants L, Steyerberg EW. (2019). Calibration: the Achilles heel of predictive analytics. BMC Medicine, 17, 230. https://doi.org/10.1186/s12916-019-1466-7

[4] Vickers AJ, Elkin EB. (2006). Decision curve analysis: a novel method for evaluating prediction models. Medical Decision Making, 26(6), 565-574. https://doi.org/10.1177/0272989X06295361

[5] Heagerty PJ, Lumley T, Pepe MS. (2000). Time-dependent ROC curves for censored survival data and a diagnostic marker. Biometrics, 56(2), 337-344. https://doi.org/10.1111/j.0006-341X.2000.00337.x

[6] Rahman MS, Ambler G, Choodari-Oskooei B, Omar RZ. (2017). Review and evaluation of performance measures for survival prediction models in external validation settings. BMC Medical Research Methodology, 17, 60. https://doi.org/10.1186/s12874-017-0336-2

[7] Uno H, Cai T, Pencina MJ, D'Agostino RB, Wei LJ. (2011). On the C-statistics for evaluating overall adequacy of risk prediction procedures with censored survival data. Statistics in Medicine, 30(10), 1105-1117. https://doi.org/10.1002/sim.4154

[8] Moons KGM, Damen JAA, Kaul T, et al. (2025). PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ, 388, e082505. https://doi.org/10.1136/bmj-2024-082505

[9] 伊藤秀幸. (2025). 膝関節疾患における臨床予測モデルの適用. 理学療法学, 52(3). https://www.jstage.jst.go.jp/article/rigaku/52/3/52_52-3kikaku_Ito_Hideyuki/_html/-char/ja

[10] 独立行政法人 医薬品医療機器総合機構. プログラム医療機器. https://www.pmda.go.jp/review-services/drug-reviews/about-reviews/devices/0048.html

## 更新ログ

- 2026-04-30: 初版作成。
