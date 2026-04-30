---
title: "AUPRCの意味と使い所"
description: "陽性率が低い医療AIタスクでAUPRCをどう読み、baseline prevalenceと比較するかを整理する。"
aliases:
  - "PR-AUC"
  - "AUPRC"
  - "Average Precision"
tags:
  - vault/医療AI評価
  - 種類/リサーチノート
research_question: "希少疾患や陽性率が低いタスクでAUPRCがなぜ重要か、baseline prevalenceとの比較をどう整理するか。"
source_policy: "PR/ROCの基礎論文、機械学習ライブラリ公式文書、診断精度・医療AI報告ガイドライン、日本語の公式・技術解説を優先して確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# AUPRCの意味と使い所

## このノートの問い

希少疾患、まれな有害事象、救急トリアージ、スクリーニング後の精査対象抽出のように「陽性が少ない」医療AIタスクでは、AUROCだけを見ると性能がよく見えすぎることがある。AUPRC、またはPR-AUCは何を測っていて、なぜ陽性率（baseline prevalence）と一緒に読む必要があるのかを整理する。

## 先に要点

- AUPRCは、閾値を動かしたときのprecision（適合率、陽性的中率に近い量）とrecall（再現率、感度に近い量）の関係を要約する指標である[1][2]。
- 陽性率が低いタスクでは、偽陽性が少し増えるだけでprecisionが大きく下がるため、AUPRCは「陽性と判定された患者の中に本当に陽性がどれだけ残るか」をAUROCより直接に反映しやすい[2]。
- ランダムな順位付けのPR曲線は、概念的には陽性率 $\pi=P(Y=1)$ 付近をベースラインにする。したがってAUPRC 0.10は、陽性率1%のタスクでは強い改善かもしれないが、陽性率50%のタスクでは弱い改善である[1][2]。
- 医療文脈では、AUPRC単独ではなく、陽性率、感度、特異度、PPV/NPV、閾値別の混同行列、想定運用での偽陽性・偽陰性コストを併記する必要がある[4][5][6]。
- `average_precision_score` のAPと、台形則で計算したPR曲線下面積は同じとは限らない。scikit-learnのAPは再現率の増分で重み付けしたprecisionの和で、線形補間の台形AUCより楽観的になりにくい実装である[3]。

## 背景

医療AIの評価ではAUROCがよく使われる。AUROCは、陽性例と陰性例をランダムに1つずつ選んだときに、陽性例のスコアが陰性例より高い確率として解釈でき、閾値非依存の順位性能を要約しやすい。しかし、陰性が圧倒的に多いタスクでは、偽陽性率（FPR）が小さく見えても、実数としての偽陽性が大量に発生しうる。

たとえば陽性率1%の疾患で10,000人を評価すると、陽性は100人、陰性は9,900人である。感度90%、特異度95%なら、真陽性は90人、偽陽性は495人になる。このときPPVは $90/(90+495)=15.4\%$ にすぎない。陽性率が低いほど、同じ感度・特異度でもPPVは下がるという診断学上の性質がある[4]。AUPRCはこの「陽性と呼んだ集合の濃さ」を曲線全体で見るため、不均衡データの評価で重要になる。

## 基本概念

二値分類で、閾値を決めたときのprecisionとrecallは次のように定義される。

$$
\mathrm{Precision}=\frac{TP}{TP+FP}
$$

$$
\mathrm{Recall}=\frac{TP}{TP+FN}
$$

医療診断の言葉に寄せると、recallは感度に対応し、precisionは「モデルが陽性と出した人のうち本当に陽性だった割合」なのでPPVに近い。ただし、PR曲線では閾値を連続的に動かして、各閾値でのprecisionとrecallをプロットする。

AUPRCはこのPR曲線の下の面積である。高いAUPRCは、広いrecall範囲で高いprecisionを保てる、つまり「拾いに行っても陽性候補の質が崩れにくい」ことを意味する。scikit-learnでよく使われるAverage Precision（AP）は、次のように各ステップのrecall増分でprecisionを重み付けして計算される[3]。

$$
\mathrm{AP}=\sum_n (R_n-R_{n-1})P_n
$$

ここで $P_n$ は $n$ 番目の閾値でのprecision、$R_n$ はrecallである。文献やツールによって「AUPRC」「PR-AUC」「AP」が厳密には違う計算を指すことがあるため、論文では計算方法とライブラリを確認する。

## 主要論点

### 1. AUPRCのベースラインは0.5ではなく陽性率

AUROCではランダム分類器の基準が0.5と説明されることが多い。一方、PR空間ではランダムに陽性候補を並べたとき、任意の候補集合に含まれる陽性の期待割合は母集団の陽性率 $\pi$ になる。したがって、PR曲線の基準線は概念的にはprecision = prevalenceである[1][2]。

この性質により、AUPRCは異なる陽性率のデータセット間で単純比較しにくい。陽性率1%でAUPRC 0.20なら、ランダム基準の20倍の陽性濃縮を示す。一方、陽性率20%でAUPRC 0.20なら、ほぼベースラインである。報告時は、AUPRCの絶対値だけでなく、陽性率と $AUPRC/\pi$ のような濃縮倍率を補助的に見ると解釈しやすい。

### 2. 希少疾患では「高AUROC・低AUPRC」が起こりうる

不均衡データでは、ROC曲線が良好に見えてもPR曲線では性能差がはっきり出ることがある。Davis and Goadrichは、歪んだデータセットではPR曲線がアルゴリズム性能をより有益に示すと論じ、ROC空間とPR空間の関係を定式化した[1]。Saito and Rehmsmeierも、不均衡データではROCプロットの視覚的解釈が過度に楽観的になりうる一方、PR曲線は陽性予測の中の真陽性割合を直接見るため将来性能を読みやすいと示した[2]。

医療AIでは、希少疾患、重篤だが低頻度の転帰、スクリーニング陽性後の精査対象抽出などでこの問題が強く出る。臨床現場で重要なのは、単に「陰性を陰性と見分ける順位性能」だけでなく、「アラートを出した患者を何人診れば1人の真陽性に出会うか」だからである。

### 3. AUPRCは運用閾値を決める指標ではない

AUPRCは閾値全体の要約であり、実際の運用点そのものではない。医療AIを導入するときは、最終的に特定の閾値で、感度、特異度、PPV、NPV、陽性判定数、偽陽性数、偽陰性数を評価する必要がある。STARD 2015は診断精度研究で感度、特異度、予測値、AUCなどの精度指標を明示することを求める報告ガイドラインであり、AIでなくても「どの集団で、どの精度指標を、どう推定したか」が解釈の前提になる[5]。

AUPRCはモデル選択や開発段階の比較には有用だが、患者アウトカム、ワークフロー負荷、追加検査の害、見逃しの害までは直接表さない。DECIDE-AIは、医療AI評価で臨床環境、ヒューマンファクター、安全性、エラーケース分析を重視しており、AUPRCのような数理的性能だけで臨床有用性を判断しない姿勢と整合する[6]。

### 4. prevalenceが変わるとAUPRCも変わりうる

precisionは陽性率に依存する。診断学ではPPVが有病率に依存することが古くから整理されており、同じ感度・特異度でも対象集団の有病率が下がるとPPVは下がる[4]。PR曲線もprecisionを縦軸に含むため、症例対照研究のように人工的に陽性率を調整したテストセットで得たAUPRCは、実運用集団のAUPRCと一致しない可能性がある。

したがって、医療AI論文でAUPRCを見るときは、次を確認する。

- テストセットの陽性率が実運用集団に近いか。
- 症例対照サンプリング、ダウンサンプリング、 enriched cohort でないか。
- 外部検証コホートでAUPRCと陽性率が併記されているか。
- 閾値別のPPV/NPVや混同行列が実運用の患者数に換算されているか。
- 信頼区間、ブートストラップ、施設別・サブグループ別の不確実性が示されているか。

## 信頼できるソースの読み方

このテーマでは、機械学習の指標そのものについてはDavis and Goadrich、Saito and Rehmsmeier、scikit-learn公式文書を基礎資料として読むのがよい[1][2][3]。特に、論文の「AUPRC」が台形則なのか、APなのか、補間ありなのかを確認する。

医療AI評価として読む場合は、AUPRCを単独で信じず、診断精度報告のSTARD、臨床予測モデル報告のTRIPOD+AI、早期臨床評価のDECIDE-AIのような報告ガイドラインを合わせて見る[5][6][7]。これらはAUPRC専用の文献ではないが、対象集団、入力データ、評価環境、エラー分析、臨床導入時の文脈を確認するための上位の読み枠になる。

実装面では、scikit-learnの`average_precision_score`公式文書が、APの定義と二値分類での扱いを確認する一次資料として有用である[3]。

## 日本語ソースで確認した点

日本語では、TensorFlow公式チュートリアル日本語版が不均衡データの例でPR曲線、ROC、偽陽性・偽陰性コストを扱っており、医療ではなく不正検知の例だが、低頻度陽性タスクの評価感覚を確認するのに使える[8]。JMPの日本語公式ヘルプも、PR曲線を「さまざまな閾値での適合率と再現率をプロットしたもの」と説明しており、ツール利用者向けの定義確認に向く[9]。

日本語の技術解説では、＠ITがPR-AUC/APについて、PR-AUCのランダム基準が0.5固定ではなく陽性・陰性の割合に依存する点を明示している[10]。ただし、これらの日本語資料は実装・学習用の説明として使い、医療AI研究の根拠としては基礎論文、公式文書、診断精度・医療AI報告ガイドラインを優先する。

## 限界と未解決問題

AUPRCは陽性率が低いタスクで有用だが、万能ではない。第一に、データセットの陽性率に敏感なので、別コホート・別施設・別サンプリング設計のAUPRCをそのまま横比較できない。第二に、曲線下面積の要約値なので、臨床的に使う閾値付近の性能が隠れることがある。第三に、モデルの確率校正、意思決定曲線分析、患者アウトカムへの影響を直接評価しない。

特に希少疾患では、症例数が少ないためAUPRCの信頼区間が広くなりやすい。陽性数が数十例しかない外部検証でAUPRCが高く見えても、順位の数例の入れ替わりで大きく変わる可能性がある。AUPRCは「候補者リストを濃縮できているか」を見る指標であり、「診断AIとして安全に使えるか」を単独で保証する指標ではない。

## 次に学ぶべき概念

- AUROCとROC曲線
- Average Precisionと台形則PR-AUCの違い
- 感度・特異度・PPV・NPV
- prevalence shift
- calibration curve
- decision curve analysis
- net benefit
- 外部検証
- 症例対照研究とコホート研究の評価指標の違い
- TRIPOD+AI、STARD、CONSORT-AI、DECIDE-AI

## 関連ノート

- [[AUROCとAUPRCの比較]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「診断性能と予測性能」または「報告ガイドラインと規制」に本ノートを追加する候補。
- 将来「指標別」MOCを作る場合、AUROC、AUPRC、calibration、decision threshold、clinical utilityを並べて整理する候補。
- 保存先ディレクトリ候補: `10_評価指標/AUPRCの意味と使い所.md`。今回は指示通り `90_未分類・インボックス/` に保存した。

## 参考文献

[1] Davis, J., & Goadrich, M. (2006). The Relationship Between Precision-Recall and ROC Curves. *Proceedings of the 23rd International Conference on Machine Learning*, 233-240. https://doi.org/10.1145/1143844.1143874

[2] Saito, T., & Rehmsmeier, M. (2015). The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets. *PLOS ONE*, 10(3), e0118432. https://doi.org/10.1371/journal.pone.0118432

[3] scikit-learn developers. `sklearn.metrics.average_precision_score`. scikit-learn documentation. https://scikit-learn.org/stable/modules/generated/sklearn.metrics.average_precision_score.html

[4] Altman, D. G., & Bland, J. M. (1994). Diagnostic tests 2: predictive values. *BMJ*, 309, 102. https://doi.org/10.1136/bmj.309.6947.102

[5] Cohen, J. F., Korevaar, D. A., Altman, D. G., et al. (2016). STARD 2015 guidelines for reporting diagnostic accuracy studies: explanation and elaboration. *BMJ Open*, 6, e012799. https://doi.org/10.1136/bmjopen-2016-012799

[6] Vasey, B., Nagendran, M., Campbell, B., et al. (2022). Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. *Nature Medicine*, 28, 924-933. https://doi.org/10.1038/s41591-022-01772-9

[7] Collins, G. S., Moons, K. G. M., Dhiman, P., et al. (2024). TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ*, 385, e078378. https://doi.org/10.1136/bmj-2023-078378

[8] TensorFlow. 不均衡データの分類. TensorFlow Core チュートリアル日本語版. https://www.tensorflow.org/tutorials/structured_data/imbalanced_data?hl=ja

[9] JMP. PR曲線. JMP 18.2 ヘルプ. https://www.jmp.com/support/help/ja/18.2/jmp/precisionrecall-curve.shtml

[10] ＠IT. ［評価指標］PR-AUC（Area Under the Precision-Recall Curve：PR曲線の下の面積）／AP（Average Precision）とは？ https://atmarkit.itmedia.co.jp/ait/articles/2212/05/news018.html

## 更新ログ

- 2026-04-30: 初版作成。AUPRCの定義、baseline prevalenceとの比較、医療AI評価での使い所、日本語資料確認、MOC候補を整理した。
