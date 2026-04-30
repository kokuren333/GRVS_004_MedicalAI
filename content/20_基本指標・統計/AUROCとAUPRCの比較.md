---
title: "AUROCとAUPRCの比較"
description: "同じ医療AIモデルでAUROCは高いのにAUPRCが低い状況を、クラス不均衡、安全性、実用性の観点から整理する。"
aliases:
  - "AUROCとAUPRC"
  - "ROC-AUCとPR-AUC"
  - "クラス不均衡評価"
tags:
  - vault/医療AI評価
  - 種類/リサーチノート
  - 指標/評価指標
  - 医療AI/安全性
research_question: "同じモデルでもAUROCは高くAUPRCは低い状況を、医療AIの安全性と実用性に接続してどう解釈するか。"
source_policy: "PR/ROCの方法論論文、医療AI・診断精度の報告ガイドライン、臨床有用性評価論文、日本のPMDA・厚労省・AMED資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# AUROCとAUPRCの比較

## このノートの問い

同じ医療AIモデルについて、論文やプレスリリースでは「AUROC 0.90以上」と高く見える一方、AUPRCやprecision/PPVを見ると低く、現場では誤警報が多すぎて使いにくい、という状況がある。このノートでは、AUROCとAUPRCが何を見ている指標なのか、なぜクラス不均衡で見え方が乖離するのか、その乖離を医療AIの安全性・実用性・規制評価にどう接続するかを整理する。

## 先に要点

- AUROCは、陽性例が陰性例より高いスコアを与えられる「順位付け能力」を広く見る指標で、ROC曲線は感度と偽陽性率の関係を描く。クラス比そのものには直接は依存しないため、まれな疾患やイベントでも高い値になりうる[1][2]。
- AUPRCはprecision、すなわち「陽性と判定した中で本当に陽性だった割合」とrecallの関係を見る。PR曲線の基準線は陽性率に近いため、低有病率・低発生率のタスクでは、同じ偽陽性率でもprecisionが大きく下がる[2][3]。
- 医療AIでは、AUROCが高いことは「スコアの並び順がよい」根拠にはなるが、「その閾値で安全に運用できる」「アラートが臨床業務に耐える」「患者アウトカムが改善する」ことまでは示さない[4][5][6]。
- ただし、「不均衡なら常にAUPRCを優先すべき」と単純化するのも危険である。近年の理論・実証研究は、AUPRCが高スコア領域や陽性率の高いサブ集団の改善を過度に重視し、公平性上の偏りを増幅しうると指摘している[7]。
- 医療AI評価では、AUROC/AUPRCのどちらか一つを勝者にするより、目的疾患の有病率、予定される使用場面、閾値、偽陽性・偽陰性の害、サブグループ、校正、decision curve analysisなどを合わせて見るほうが実用的である[5][6]。

## 背景

医療AIの分類タスクでは、陽性が少ない状況が多い。例として、健診でのまれな疾患検出、救急外来での重篤イベント予測、入院患者の急変予測、画像検査でのまれな所見検出がある。このとき、陰性例が圧倒的に多いため、偽陽性率が数パーセントでも、現場に流れる偽陽性件数は大きくなる。

AUROCは医療AI研究でよく使われる。AMEDの日本語プレスリリースでも、AIによる筋病理判読アルゴリズムについて「AUC 0.996」という形で性能が強調されている[8]。これは研究成果を短く伝えるには便利だが、運用時の陽性的中率、閾値ごとの誤警報、患者への害、臨床ワークフローへの負荷は別途確認が必要である。

日本の規制文脈でも、PMDAはAIを活用したSaMDについて、機械学習による市販後性能変化、バイアス、評価データの再利用、臨床情報データベースなどを検討課題として挙げている[9]。厚労省のプログラム医療機器ガイダンスも、評価指標は製品特性に応じて考えるもので、指標に示された項目以外の評価が必要になりうると説明している[10]。したがって、AUROCだけで安全性・有効性・実用性を判断するのは過小評価でも過大評価でもなく、評価範囲の取り違えである。

## 基本概念

二値分類で、真陽性をTP、偽陽性をFP、真陰性をTN、偽陰性をFNとする。

- 感度 / recall / TPR: $\mathrm{TPR} = \frac{TP}{TP+FN}$
- 偽陽性率 / FPR: $\mathrm{FPR} = \frac{FP}{FP+TN} = 1-\mathrm{specificity}$
- precision / PPV: $\mathrm{PPV} = \frac{TP}{TP+FP}$

ROC曲線は、閾値を動かしたときのTPRとFPRの関係を描く。AUROCはその曲線下面積であり、ランダムに選んだ陽性例がランダムに選んだ陰性例より高いスコアを持つ確率としても解釈できる[1]。

PR曲線は、閾値を動かしたときのprecisionとrecallの関係を描く。AUPRC、または実装上よく使われるaverage precisionは、recallの増分でprecisionを重み付けして要約する指標である。scikit-learnの公式文書も、average precisionを $\mathrm{AP}=\sum_n(R_n-R_{n-1})P_n$ と定義し、台形補間のAUCとは異なることを明記している[3]。

重要なのは、precisionが有病率に強く影響される点である。ベイズ則の形で書くと、感度を $Se$、特異度を $Sp$、有病率を $\pi$ として、

$$
PPV = \frac{Se \cdot \pi}{Se \cdot \pi + (1-Sp)(1-\pi)}
$$

となる。たとえば、感度90%、特異度95%は一見よい。しかし有病率1%なら、$PPV \approx 15.4\%$ にすぎない。つまり「陽性アラートの約6件に5件が偽陽性」という運用になりうる。

## 主要論点

### 1. AUROCが高くAUPRCが低いとは何を意味するか

AUROCが高いモデルは、陽性例を陰性例より高く並べる能力を持っている可能性が高い。しかし、クラス不均衡下では、FPRが低く見えても、母数としての陰性例が多いためFP件数が膨らむ。PR曲線は、このFPが「陽性判定の信頼性」をどれだけ損なうかを直接反映する[2]。

したがって「AUROCは高いがAUPRCは低い」は、しばしば次のように読める。

- スコア順位は悪くない。
- しかし、実際に陽性として拾う候補には偽陽性が多い。
- 現場で陽性アラートをそのまま次工程に流すと、検査追加、読影負荷、患者不安、不要介入が増える可能性がある。
- 実用化には、閾値設定、対象集団の絞り込み、二段階検査、ヒューマンレビュー、アラート頻度制御が必要である。

### 2. 医療AIの安全性では「見逃し」と「誤警報」を分けて考える

医療AIでは偽陰性の害と偽陽性の害が対称ではない。敗血症予測や肺塞栓検出のように見逃しが重大なタスクではrecallを重視したくなる。一方、スクリーニングや画像トリアージで偽陽性が多すぎると、追加検査の害、医療資源の浪費、アラート疲労、最終的な見逃し増加につながりうる。

DECIDE-AIは、ライブ臨床環境での早期評価において、数学的性能だけでなく、安全性、人間要因、臨床有用性、より大規模な試験への準備を報告対象にすることを求めている[5]。つまり、AUROC/AUPRCは必要な証拠の一部であって、臨床実装の安全性評価そのものではない。

### 3. 実用性では「運用閾値」の指標が必要

AUROCとAUPRCは閾値全体を要約する。だが実際の医療AIは、ある閾値でアラートを出す、読影優先順位を上げる、追加検査を提案する、という使い方をする。そのため実用性評価では、予定閾値での感度、特異度、PPV、NPV、アラート件数、検査追加件数、患者アウトカムへの影響を併記する必要がある。

VickersとElkinのdecision curve analysisは、単なる精度指標では臨床上の帰結を扱えないという問題意識から、閾値確率に応じたnet benefitで予測モデルを評価する方法を提案した[6]。AUPRCが低いモデルでも、特定の高リスク層に限定すればnet benefitがあるかもしれない。逆にAUROCが高いモデルでも、現場の閾値範囲でnet benefitがなければ実用性は乏しい。

### 4. AUPRC万能論への注意

Saito and Rehmsmeierは、不均衡データではROC曲線の視覚的解釈が過度に楽観的になりうる一方、PR曲線は陽性予測の信頼性を直接見るため将来の分類性能を理解しやすいと論じた[2]。これは医療AIでも重要である。

ただし、McDermottらのNeurIPS 2024論文は、「不均衡ならAUPRCがAUROCより一般に優れる」という主張を批判している。AUPRCは、モデルの誤りが高スコア領域にあるかどうか、また陽性率が高いサブ集団に属するかどうかによって、改善の評価を偏らせる可能性がある[7]。医療AIでは、疾患有病率が性別、年齢、人種、施設、受診経路で異なるため、この点は公平性評価にも直結する。

実務上の結論は、「AUROCかAUPRCか」ではなく、「どの臨床用途で、どの対象集団に、どの閾値で、どの害を避けたいか」を先に決めることである。

## 信頼できるソースの読み方

このテーマでは、ソースの役割を分けて読む。

- 方法論の基礎: Davis and Goadrich、Saito and Rehmsmeier、McDermottらのようなROC/PRそのものを扱う論文を優先する[1][2][7]。
- 医療AI評価: TRIPOD+AI、DECIDE-AIのような報告ガイドラインを、性能指標をどう透明に報告すべきかの基準として読む[4][5]。
- 臨床有用性: decision curve analysisなど、患者アウトカム・意思決定・閾値確率に接続する方法論を確認する[6]。
- 日本の制度文脈: PMDA・厚労省資料を、AI/SaMDの安全性、性能変化、バイアス、承認審査、実用化促進の文脈として読む[9][10]。

注意点として、AUPRCとaverage precisionは実装により値が異なることがある。論文比較では、曲線下面積の補間方法、陽性クラスの定義、マイクロ/マクロ平均、外部検証データの有病率を確認する必要がある[3]。

## 日本語ソースで確認した点

日本語の公的資料では、AUROC/AUPRCの細かな使い分けそのものを体系的に説明する資料は多く見つからなかった。一方で、医療AIやプログラム医療機器を評価するときに、性能指標だけでなく、安全性、性能変化、バイアス、製品特性に応じた評価が必要であることはPMDA・厚労省資料で確認できる[9][10]。

AMEDの研究成果発表では、AUCが研究成果を示す代表指標として使われている例を確認した[8]。このことは、AUCが日本語の医療AIコミュニケーションでも広く理解されやすい一方、実運用のPPV、アラート件数、閾値別性能を補わないと誤解を招きやすいことを示す。

## 限界と未解決問題

- AUPRCは有病率に依存するため、外部施設や実運用集団で陽性率が変わると値も変わる。開発データのAUPRCをそのまま別施設の実用性に移すことはできない。
- AUROCは閾値全体の順位性能を要約するため、臨床的に使わない閾値領域の性能も含む。高AUROCでも、実際に使いたい低FPR領域や高PPV領域で性能が悪い可能性がある。
- AUPRCは陽性予測の信頼性に敏感だが、サブグループ間で陽性率が異なると、公平性評価を歪める可能性がある[7]。
- 医療AIの安全性は、モデル単体ではなく、人間がどう読むか、ワークフローにどう入るか、アラート後に何が起きるかで変わる。DECIDE-AIが強調するように、ライブ臨床環境での人間要因評価が必要である[5]。
- 低AUPRCは必ずしも「使えない」ではない。高リスク層への限定、二段階スクリーニング、読影補助、除外目的の高NPV運用など、使用目的によって許容可能性は変わる。

## 次に学ぶべき概念

- 感度・特異度・PPV・NPV
- 有病率とベイズ則
- ROC曲線とpartial AUC
- Precision-recall curveとaverage precision
- Calibration / calibration curve / Brier score
- Decision curve analysisとnet benefit
- 閾値設定とclinical utility
- 外部検証とdataset shift
- サブグループ解析と公平性評価
- TRIPOD+AI、STARD-AI、DECIDE-AI

## 関連ノート

- [[AUPRCの意味と使い所]]
- [[AUROCの意味と限界]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「主要テーマ」に「AUROC/AUPRCとクラス不均衡評価」を追加候補。
- 「指標別」セクションを作る場合、本ノートを「AUROC・AUPRC・PPV/NPV・Calibration・Decision threshold」の近くに配置候補。
- 「実装フェーズ別」セクションを作る場合、本ノートは「開発時のモデル比較」と「導入前の臨床有用性評価」の橋渡しとして配置候補。

## 参考文献

[1] Davis, J., & Goadrich, M. (2006). The Relationship Between Precision-Recall and ROC Curves. ICML '06. https://doi.org/10.1145/1143844.1143874

[2] Saito, T., & Rehmsmeier, M. (2015). The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets. PLOS ONE, 10(3), e0118432. https://doi.org/10.1371/journal.pone.0118432

[3] scikit-learn developers. average_precision_score. scikit-learn documentation. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.average_precision_score.html

[4] Collins, G. S., Moons, K. G. M., Dhiman, P., et al. (2024). TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ, 385, e078378. https://doi.org/10.1136/bmj-2023-078378

[5] Vasey, B., Nagendran, M., Campbell, B., et al. (2022). Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Nature Medicine, 28, 924-933. https://doi.org/10.1038/s41591-022-01772-9

[6] Vickers, A. J., & Elkin, E. B. (2006). Decision Curve Analysis: A Novel Method for Evaluating Prediction Models. Medical Decision Making, 26(6), 565-574. https://doi.org/10.1177/0272989X06295361

[7] McDermott, M. B. A., Zhang, H., Hansen, L. H., Angelotti, G., & Gallifant, J. (2024). A Closer Look at AUROC and AUPRC under Class Imbalance. Advances in Neural Information Processing Systems 37. https://doi.org/10.52202/079017-1400

[8] 日本医療研究開発機構（AMED）. 「AIによる筋病理判読アルゴリズム」の開発―深層学習を用いてAUC 0.996の判別精度を達成―. 2021-10-04. https://www.amed.go.jp/news/release_20211004.html

[9] 医薬品医療機器総合機構（PMDA）. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[10] 厚生労働省. プログラム医療機器の特性を踏まえた適切かつ迅速な承認及び開発のためのガイダンスの公表について. 2023-05-29. https://www.mhlw.go.jp/web/t_doc?dataId=00tc7714&dataType=1&pageNo=1

## 更新ログ

- 2026-04-30: 初版作成。
