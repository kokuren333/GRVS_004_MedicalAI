---
title: "不均衡データと医療AI"
description: "希少疾患や低頻度有害事象の医療AIで、sampling、class weight、AUPRC、閾値評価が必要になる理由を整理する。"
aliases:
  - "クラス不均衡と医療AI"
  - "不均衡学習と医療AI評価"
tags:
  - vault/医療AI評価
  - 種別/リサーチノート
  - 医療AI評価/不均衡データ
  - 医療AI評価/評価指標
research_question: "希少疾患、イベント率の低い有害事象で、sampling、class weight、AUPRC、閾値評価が必要な理由は何か。"
source_policy: "不均衡学習の方法論論文、PR/ROC評価論文、機械学習ライブラリ公式文書、医療予測モデル報告・バイアス評価指針、日本のPMDA/J-STAGE資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 不均衡データと医療AI

## このノートの問い

希少疾患、まれな有害事象、院内急変、画像上のまれな所見のように、陽性例が少ない医療AIタスクでは、なぜ単純なaccuracyやAUROCだけでは足りないのか。なぜsampling、class weight、AUPRC、そして運用閾値ごとの評価を明示する必要があるのかを整理する。

## 先に要点

- 不均衡データでは、多数派クラスを当てるだけで見かけのaccuracyが高くなる。希少疾患や低頻度有害事象では、少数派である「見つけたい症例」をどれだけ拾い、どれだけ誤警報を出すかを別に評価する必要がある[1]。
- samplingやclass weightは、学習時に少数派の損失を無視しにくくするための手段である。ただし、人工的に陽性率を変えた学習・検証データの結果は、実運用集団の陽性率にそのまま移せない[1][2][3]。
- AUPRCはprecision、つまり「陽性と判定した中で本当に陽性だった割合」を含むため、陽性率が低いタスクでAUROCより現場の誤警報問題を見やすい[4][5]。
- ただしAUPRCも閾値を決める指標ではない。医療AIは最終的に、ある閾値で何人を陽性扱いし、何人を見逃し、何人に追加検査や介入を発生させるかを評価しなければならない[6]。
- TRIPOD+AIやPROBASTは、医療予測モデルのデータ、対象者、アウトカム、解析、性能評価を透明に報告・評価する枠組みを与える。クラス不均衡は、単なる実装上の都合ではなく、バイアス、適用可能性、臨床有用性に直結する問題として読むべきである[7][8]。
- 日本語資料では、PMDAがAIを活用したSaMDについて、MLバイアス、市販後性能変化、評価データ再利用、臨床情報データベースなどを検討課題として掲げており、日本の医療AI評価でもデータ特性と評価設計を分けて確認する必要がある[9][10]。

## 背景

医療AIで扱う陽性クラスは、しばしば少ない。希少疾患スクリーニング、薬剤有害事象、術後合併症、ICU急変、救急搬送後の重篤転帰、画像上の微小病変などでは、陽性率が1%未満から数%になることも珍しくない。この状況で「全例陰性」と予測してもaccuracyは高く見える。たとえば陽性率1%なら、全例陰性モデルでもaccuracyは99%である。

しかし医療AIの目的は、多数派である陰性を楽に当てることではない。希少だが重要な陽性を拾う、または拾わないことによる害を管理することにある。したがって、不均衡データでは「モデルが全体としてよく当たるか」よりも、「陽性候補リストの中身は信頼できるか」「どの閾値でどれだけの見逃しと誤警報が起きるか」「その誤警報を現場が処理できるか」を問う必要がある。

## 基本概念

不均衡データとは、分類クラスの出現頻度が大きく偏ったデータである。不均衡学習の古典的な整理では、少数派クラスの識別が、多数派クラスの圧倒的なサンプル数に埋もれやすいことが問題になる[1]。

基本指標は次のように整理できる。

$$
\mathrm{Recall}=\frac{TP}{TP+FN}
$$

$$
\mathrm{Precision}=\frac{TP}{TP+FP}
$$

recallは医療用語ではsensitivityに近く、「陽性例をどれだけ拾ったか」を表す。precisionはPPVに近く、「陽性判定のうち本当に陽性だった割合」を表す。陽性率が低いと、少しの偽陽性でもprecisionは大きく下がる。

samplingは、学習データのクラス比を変える方法である。過少サンプリングは多数派を減らし、過剰サンプリングは少数派を増やす。SMOTEは少数派サンプルの近傍から合成サンプルを作る代表的な過剰サンプリング法である[2]。class weightは、損失関数上で少数派の誤分類を重く扱う方法で、scikit-learnの`class_weight="balanced"`はクラス頻度の逆数に比例する重みを使う[3]。

## 主要論点

### 1. samplingとclass weightは「評価の水増し」ではなく「学習の偏り対策」

不均衡データでは、モデルが多数派クラスを重視するだけで損失を下げられる。希少疾患なら「陰性」と言い続けるモデルが学習上は有利になりやすい。samplingやclass weightは、この偏りを弱め、少数派の判別境界を学習させるために使う[1][2][3]。

ただし、samplingで検証データまで人工的に陽性率を変えると、precision、PPV、AUPRC、陽性アラート件数の解釈が変わる。学習時の不均衡対策と、実運用に近い評価データでの性能評価は分ける必要がある。特に希少イベントでは、症例対照的に陽性を濃縮したデータでモデルを作ること自体は有効でも、実運用の陽性率に戻した性能推定や確率校正が必要になる[6][7][8]。

### 2. AUPRCが必要になる理由

AUROCは、陽性例が陰性例より高いスコアを持つかという順位性能を要約する。これは重要だが、陰性例が圧倒的に多いと、偽陽性率が小さく見えても偽陽性の絶対数は大きくなる。Saito and Rehmsmeierは、不均衡データではROCプロットが性能を楽観的に見せることがあり、PR曲線のほうが陽性予測の信頼性を直接見やすいと論じた[4]。

scikit-learn公式文書も、precision-recallはクラスが非常に不均衡なときに有用な評価であり、precisionとrecallを閾値ごとに計算するものだと説明している[5]。PR曲線のベースラインは0.5ではなく、おおむね陽性率である。したがって、陽性率1%のタスクでAUPRC 0.20ならランダムの約20倍の陽性濃縮を示すが、陽性率20%のタスクでAUPRC 0.20ならほぼベースラインである。

このため、AUPRCは必ず陽性率とセットで読む。医療AI論文でAUPRCだけが示され、評価データの陽性率、症例濃縮、外部検証集団の構成が不明なら、臨床現場での陽性アラートの意味は判断しにくい。

### 3. 閾値評価が必要になる理由

AUPRCやAUROCは、閾値全体を要約する指標である。しかし医療現場で動くAIは、どこかの閾値で「陽性」「要確認」「高リスク」などの行動に変換される。したがって、運用閾値での感度、特異度、PPV、NPV、陽性件数、偽陽性件数、偽陰性件数を出す必要がある。

たとえば陽性率1%、感度90%、特異度95%なら、10,000人中で真陽性は90人、偽陽性は495人であり、PPVは約15.4%になる。つまり「陽性アラート」の多くは偽陽性である。これが許容されるかは、追加検査の侵襲、医療者の確認負荷、患者不安、見逃しの重さによって変わる。

Decision curve analysisは、単なる識別性能ではなく、閾値確率に応じた臨床的帰結をnet benefitで評価する方法である[6]。希少疾患や低頻度有害事象では、AUPRCが高いかだけでなく、どの閾値範囲で「全員介入」「誰にも介入しない」より有用かを確認することが重要になる。

### 4. 医療AI研究では、クラス不均衡を報告・バイアス評価の問題として扱う

TRIPOD+AIは、回帰・機械学習を問わず臨床予測モデル研究の透明な報告を求める更新版ガイダンスである[7]。PROBASTは、参加者、予測因子、アウトカム、解析の4領域から予測モデル研究のバイアスと適用可能性を評価する[8]。不均衡データは、この「解析」だけでなく、「参加者・データソース」と「アウトカム」の問題でもある。

たとえば、学習データでは陽性例を増やすために専門施設や重症例を多く入れ、導入先では一般外来や地域病院の低リスク集団に使う場合、陽性率だけでなく症例の質も変わる。これによりAUPRC、PPV、閾値ごとのアラート件数、校正が変わりうる。希少イベントの医療AIでは、外部検証が「同じ陽性率を再現したか」だけでなく、「導入先の患者スペクトラムに合っているか」を見る必要がある。

## 信頼できるソースの読み方

このテーマでは、ソースを役割別に読むのがよい。

- 不均衡学習の方法論: He and Garcia、SMOTE、rare events logistic regressionは、なぜ多数派に偏るのか、samplingが何をしているのかを理解するための基礎資料として読む[1][2]。
- 評価指標: Saito and Rehmsmeier、scikit-learn公式文書は、AUPRC/PR曲線の読み方、陽性率との関係、閾値ごとのprecision/recallを確認するために使う[4][5]。
- 医療予測モデル: TRIPOD+AIとPROBASTは、医療AI研究の報告・バイアス評価の上位枠組みとして読む[7][8]。
- 臨床有用性: Decision curve analysisは、閾値と臨床帰結をつなぐ方法論として読む[6]。
- 日本の規制・実装文脈: PMDAとJ-STAGEの日本語資料は、AI SaMDで問題になる性能変化、バイアス、評価データ、臨床的位置づけを確認するために読む[9][10]。

避けるべき読み方は、「不均衡ならSMOTEすればよい」「AUROCが高ければ十分」「AUPRCが高ければ臨床導入できる」と単純化することである。samplingは学習上の対策、AUPRCは陽性濃縮の評価、閾値評価は運用設計、DCAは臨床価値の評価であり、役割が違う。

## 日本語ソースで確認した点

PMDAの「AIを活用したプログラム医療機器に関する専門部会」は、AI SaMDについて、機械学習による市販後性能変化への期待と課題、MLにおけるバイアス、市販後学習における評価データ再利用、臨床情報データベース開発などを検討対象としている[9]。これは、医療AIでデータ分布、評価データ、性能変化を分けて扱う必要があることと整合する。

また、PMDA関係者によるJ-STAGEの総説では、AIを用いたプログラム医療機器をSaMDとして捉え、薬事承認、診断支援、AI-CADなどの文脈で評価・規制上の論点を整理している[10]。不均衡データそのものを詳述する資料ではないが、日本の医療AI評価では「アルゴリズムの指標」だけでなく、使用目的、臨床的位置づけ、承認後の性能管理を含めて読む必要があることを確認できる。

日本語の一般向け・実装向け資料ではAUPRCやclass weightの細かな説明は限られるため、本ノートの主要な方法論根拠は英語の査読論文と公式文書に置いた。日本語ソースは、日本の医療AI規制・SaMD評価の文脈確認として使う。

## 限界と未解決問題

不均衡データ対策には万能解はない。過剰サンプリングは少数派を学習しやすくする一方、ノイズや境界の曖昧な症例を増幅することがある。過少サンプリングは多数派の情報を捨てる。class weightは少数派を重く扱うが、確率校正や閾値選択を自動的に解決しない。

AUPRCも、評価データの陽性率や症例濃縮に依存する。異なる施設、疾患定義、紹介経路、検査適応でAUPRCをそのまま比較するのは危険である。とくに希少疾患では陽性例数が少ないため、信頼区間が広くなりやすく、外部検証で数例の違いがAUPRCやPPVを大きく動かす。

未解決問題として、希少疾患AIで十分な外部検証例をどう集めるか、低頻度有害事象でラベルの真偽をどう確認するか、導入後に陽性率や患者スペクトラムが変わったとき閾値をどう更新するか、サブグループ間でAUPRCやPPVの差をどう公平性評価に組み込むかが残る。

## 次に学ぶべき概念

- precision-recall curve
- average precisionと台形PR-AUCの違い
- prevalence shift
- rare events logistic regression
- class weightとcost-sensitive learning
- SMOTEと過剰サンプリングの限界
- probability calibration
- threshold moving
- decision curve analysis
- external validation
- PROBAST / PROBAST+AI
- TRIPOD+AI

## 関連ノート

- [[AIと医師の比較で注意すること]]
- [[accuracyを医療AIで過信しない理由]]
- [[偽陰性が危険な医療AI]]
- [[偽陽性が危険な医療AI]]
- [[施設間差と医療AI性能]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「主要テーマ」に「不均衡データと希少イベント評価」を追加する候補。
- AUPRC、AUROC、PPV/NPV、decision threshold、clinical utilityをつなぐ中間ノートとして本ノートを配置する候補。
- 「報告ガイドラインと規制」系のまとまりに、TRIPOD+AI、PROBAST、PMDA AI SaMD資料と関連づける候補。

## 参考文献

[1] He, H., & Garcia, E. A. (2009). Learning from Imbalanced Data. *IEEE Transactions on Knowledge and Data Engineering*, 21(9), 1263-1284. https://doi.org/10.1109/TKDE.2008.239

[2] Chawla, N. V., Bowyer, K. W., Hall, L. O., & Kegelmeyer, W. P. (2002). SMOTE: Synthetic Minority Over-sampling Technique. *Journal of Artificial Intelligence Research*, 16, 321-357. https://doi.org/10.1613/jair.953

[3] scikit-learn developers. `class_weight` and precision-recall documentation. https://scikit-learn.org/stable/auto_examples/model_selection/plot_precision_recall.html ; https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_recall_curve.html

[4] Saito, T., & Rehmsmeier, M. (2015). The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets. *PLOS ONE*, 10(3), e0118432. https://doi.org/10.1371/journal.pone.0118432

[5] Davis, J., & Goadrich, M. (2006). The Relationship Between Precision-Recall and ROC Curves. *Proceedings of ICML 2006*, 233-240. https://doi.org/10.1145/1143844.1143874

[6] Vickers, A. J., & Elkin, E. B. (2006). Decision Curve Analysis: A Novel Method for Evaluating Prediction Models. *Medical Decision Making*, 26(6), 565-574. https://doi.org/10.1177/0272989X06295361

[7] Collins, G. S., Moons, K. G. M., Dhiman, P., et al. (2024). TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ*, 385, e078378. https://doi.org/10.1136/bmj-2023-078378

[8] Wolff, R. F., Moons, K. G. M., Riley, R. D., et al. (2019). PROBAST: A Tool to Assess the Risk of Bias and Applicability of Prediction Model Studies. *Annals of Internal Medicine*, 170(1), 51-58. https://doi.org/10.7326/M18-1376

[9] 独立行政法人医薬品医療機器総合機構（PMDA）. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[10] 内田大輔, 河原﨑秀一, 伊熊睦博. (2021). 人工知能（AI）を用いたプログラム医療機器：PMDAの視点から. *日本消化器内視鏡学会雑誌*, 63(11), 2297-2307. https://doi.org/10.11280/gee.63.2297

## 更新ログ

- 2026-04-30: 初版作成。英語・国際ソースと日本語PMDA/J-STAGE資料を確認し、既存ノートへの内部リンク候補を反映。
