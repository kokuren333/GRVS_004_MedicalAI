---
title: "fairnessとbiasの評価"
description: "医療AIが特定集団で見逃しや過剰検出を起こす問題を、サブグループ別性能指標と臨床害の両面から整理する。"
aliases:
  - "fairnessとbiasの評価"
  - "医療AIの公平性とバイアス評価"
tags:
  - vault/医療AI評価
  - 種類/リサーチノート
research_question: "医療AIが特定集団で見逃しや過剰検出を起こす問題を、性能指標と臨床害の両方からどう評価するか。"
source_policy: "WHO医療AI倫理・規制資料、FDA AI/ML医療機器資料、PMDA報告書、医療AIバイアスの代表的実証研究とコンセンサス勧告を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# fairnessとbiasの評価

## このノートの問い

医療AIの fairness と bias を評価するとき、全体のAUROCや正解率だけでは、特定集団での見逃し、過剰検出、過小トリアージ、不要な検査誘導を十分に検出できない。問うべきことは「平均性能が高いか」ではなく、「誰に対して、どの種類の誤りが、どの臨床害として現れるか」である。

このノートでは、医療AIが特定集団で見逃しや過剰検出を起こす問題を、サブグループ別の性能指標と臨床害の両方から整理する。

## 先に要点

- fairness評価は、集団別に sensitivity、specificity、FNR、FPR、PPV、NPV、calibration、閾値別の混同行列を比較する作業である。全体性能が高くても、特定集団で偽陰性や偽陽性が偏れば、医療AIは公平とは言いにくい[1][2]。
- 医療AIの bias は、データ代表性の不足、医療アクセス差、ラベル付けの偏り、測定機器や施設差、疾患有病率差、代理変数の選び方、モデル更新後のドリフトから生じる[3][4][5]。
- 見逃しは、診断遅れ、治療機会の喪失、トリアージ順位の低下として害を生む。過剰検出は、不要な精査、侵襲的検査、心理的負担、医療資源の偏った消費として害を生む。
- WHOは、医療AIの設計・導入・使用において倫理、人権、公平性、説明責任、ガバナンスを中心に置く必要を強調している[6]。FDA/Health Canada/MHRAのGMLPは、意図した患者集団、データ品質、ヒューマンAIチーム、ライフサイクル監視を重視する[7]。
- PMDAの日本語報告書も、AIを活用したプログラム医療機器について、機械学習のバイアス、市販後学習、評価データ再利用、国内外規制動向を検討課題として扱っている[8]。
- 結論として、fairnessとbiasの評価は「統計指標の平等性」だけでなく、「どの集団で、どの誤りが、どの臨床行動を変え、どの害を増やすか」まで追う必要がある。

## 背景

医療AIは、画像診断、救急トリアージ、リスク予測、慢性疾患管理、検査優先順位付けなどで使われる。これらは平均的には有用でも、学習データや運用環境が偏ると、特定集団で性能が落ちる。問題は単なる「統計上の差」ではない。たとえば女性、少数人種、低所得層、高齢者、小児、妊産婦、希少疾患患者、特定施設の患者で見逃し率が高ければ、AIは既存の医療格差を拡大しうる[2][4]。

Obermeyerらの研究では、米国の医療管理アルゴリズムが「医療費」を健康ニーズの代理変数として使ったため、同じリスクスコアの黒人患者が白人患者より重症であるという偏りが示された[3]。これは、ラベルや目的変数が公平性を壊す典型例である。Seyyed-Kalantariらは胸部X線AIで、女性、黒人、ヒスパニック、低所得の代理指標を持つ患者など、歴史的に不利な集団で underdiagnosis が起こりうることを示した[4]。

## 基本概念

### bias

ここでの bias は、特定集団でAIの予測・分類・推奨が系統的にずれることを指す。原因はモデルだけではない。データ収集、疾患定義、ラベル付け、測定装置、施設、アクセス格差、欠測、アウトカム定義、閾値設定、導入後の使われ方まで含む。

### fairness

fairness は「すべての集団で同じ数字にすること」ではない。臨床文脈では、どの誤りを重く見るかが用途で変わる。スクリーニングでは偽陰性の害が重く、侵襲的検査への誘導では偽陽性の害が重くなる。したがって、fairness評価では、集団別の性能差を臨床害の重みと結びつける必要がある。

### サブグループ別混同行列

基本は、集団 $g$ ごとに混同行列を作ることである。

$$
\mathrm{Sensitivity}_g = \frac{TP_g}{TP_g + FN_g}
$$

$$
\mathrm{Specificity}_g = \frac{TN_g}{TN_g + FP_g}
$$

$$
\mathrm{FNR}_g = \frac{FN_g}{TP_g + FN_g}, \quad
\mathrm{FPR}_g = \frac{FP_g}{TN_g + FP_g}
$$

見逃しを見るなら FNR と sensitivity、過剰検出を見るなら FPR、specificity、PPVを見る。予測確率を使って介入するAIでは、calibrationを集団別に確認する。

## 主要論点

### 1. 全体性能は不公平を隠す

全体AUROCや全体accuracyは、患者数の多い集団に強く引っ張られる。少数集団の性能低下は平均に埋もれやすい。STANDING Together勧告は、医療AIデータセットについて、誰がデータに含まれ、どのように表現され、どの集団で評価されるかを透明化する必要を強調している[5]。

評価では、少なくとも年齢、性別、妊娠、障害、人種・民族、社会経済状態、地域、施設、装置、併存疾患、疾患重症度、言語、保険種別など、用途に応じた臨床的に意味のある集団を検討する。さらに「女性かつ高齢」「黒人かつ低所得」のような交差的集団も確認する。ただし小集団では信頼区間が広くなるため、点推定だけで断定しない。

### 2. 見逃し bias は、臨床的には過小介入になる

見逃し bias は、特定集団でAIが疾患ありを疾患なし、または高リスクを低リスクと判定しやすい状態である。胸部X線AIの underdiagnosis 研究では、特定の不利な集団で「異常なし」とされやすい偏りが問題化された[4]。これは単なるFNR上昇ではなく、受診優先度の低下、精査の遅れ、治療開始の遅れ、説明機会の喪失につながる。

特に、AIが「陰性なので帰宅」「読影後回し」「専門医紹介不要」「追加検査不要」のような行動を引き起こす場合、偽陰性の臨床害は大きい。既存ノートの [[偽陰性が危険な医療AI]] と合わせて読むと、見逃しの害を用途別に整理しやすい。

### 3. 過剰検出 bias は、過剰医療と不信を生む

過剰検出 bias は、特定集団でAIが疾患なしを疾患あり、または低リスクを高リスクと判定しやすい状態である。これは一見「安全側」に見えるが、不要な画像検査、侵襲的検査、薬剤投与、専門医紹介、入院、心理的負担、保険・雇用上の不利益を増やすことがある。

過剰検出は医療資源配分にも影響する。ある集団で偽陽性アラートが多いと、医療者はアラート疲れを起こし、別の集団で本当に必要な対応が遅れる可能性がある。したがって、FPRやPPVの集団差は臨床害の観点から読む必要がある。

### 4. 代理変数は公平性を壊しやすい

Obermeyerらの研究は、医療費を健康ニーズの代理変数にすると、アクセス格差や支払い構造がモデルに入り込み、実際の健康状態ではなく「医療をどれだけ受けられたか」を学習してしまうことを示した[3]。医療AIでは、検査実施、受診頻度、処方、入院、診断コード、医療費、フォローアップ有無などが、真の疾患状態ではなく医療アクセスを反映することがある。

このため、fairness評価では「モデルが何を予測しているか」だけでなく、「そのラベルは誰にとって観測されやすいか」を確認する。ラベルそのものが偏っていれば、モデルの性能指標が良くても公平とは限らない。

### 5. calibration の集団差はリスク予測AIで重要

同じ予測確率でも、集団によって実際の発生率が異なるなら、リスク予測AIは不公平な介入を生む。たとえば、ある集団で20%と表示されたリスクが実際には35%なら、その集団は過小介入される。逆に、20%表示が実際には5%なら過剰介入される。

したがって、集団別に calibration plot、calibration-in-the-large、calibration slope、Brier scoreを確認する。PPVとNPVは有病率に依存するため、[[有病率と予測値の関係]] と合わせて読む必要がある。

### 6. FDA/WHO/PMDAは、ライフサイクル評価を求めている

FDA/Health Canada/MHRAのGMLPは、意図した使用、代表性のあるデータ、独立したテスト、ヒューマンAIチーム、ユーザーへの情報提供、導入後の性能監視を重視する[7]。FDAのPCCP最終ガイダンスは、AI対応医療機器の計画された変更、変更方法、影響評価を申請時に説明する枠組みを示しており、モデル更新後の性能と安全性を継続的に扱う発想と結びつく[9]。

WHOは、医療AIの倫理・ガバナンスについて、透明性、説明可能性、責任、包摂性、公平性、持続可能性を含む原則を示している[6]。またWHOの医療AI規制に関する資料は、安全性、有効性、透明性、データ品質、プライバシー、リスク管理、規制当局・開発者・利用者の責任を論点化している[10]。PMDAの報告書も、国内外の規制動向、機械学習におけるバイアス、市販後学習、評価データ再利用を検討している[8]。

## 信頼できるソースの読み方

このテーマでは、次の順で読むとよい。

1. 規制・倫理の一次資料: WHO、FDA、PMDAの資料で、医療AIに何が求められているかを確認する[6][7][8][9][10]。
2. 実証研究: Obermeyerら、Seyyed-Kalantariらのように、特定の医療AIやアルゴリズムでバイアスがどのように生じたかを確認する[3][4]。
3. コンセンサス勧告: STANDING Togetherのように、データセットの透明性、代表性、集団別評価をどう設計するかを確認する[5]。
4. 臨床評価ガイドライン: DECIDE-AIは、早期臨床評価で安全性、実装、人間因子、ワークフローを報告する意義を示しており、性能指標だけでなく臨床害を読む助けになる[2]。

避けるべき読み方は、単一の公平性指標だけで「公平」と結論すること、保護属性を削除すれば公平になると考えること、全体性能だけで少数集団の害を見ないこと、後ろ向きデータだけで臨床導入後の害を推定し切ることである。

## 日本語ソースで確認した点

日本語では、PMDAの「AIを活用したプログラム医療機器に関する報告書」が重要である。この報告書は、AI/MLにより市販後性能が変化しうる医療機器を背景に、国内外規制動向、機械学習におけるバイアス、市販後学習、評価データの再利用、臨床情報データベースなどを検討している[8]。

また、PMDA関係者による総説は、AIを用いたプログラム医療機器が薬機法上の医療機器として扱われうること、診断や治療方針に影響するか、不具合時に生命・健康へ影響しうるかを踏まえて該当性や審査上の論点を考える必要があることを説明している[1]。日本語資料は、国際的なfairness文献の指標を、日本のSaMD審査・市販後管理・医療現場への説明に接続する補助線として有用である。

## 限界と未解決問題

- サブグループ別評価には十分な症例数が必要だが、少数集団ほどデータが少なく、推定の不確実性が大きい。
- 人種、民族、性別、社会経済状態などの属性は、収集しなければ評価できない一方で、プライバシー、同意、分類の粗さ、差別的利用のリスクを伴う。
- fairness指標同士は両立しないことがある。FNR差を縮める閾値設定が、FPR差やPPV差を広げる場合がある。
- 臨床害の重みは疾患、患者価値観、医療資源、施設体制で変わる。統計指標だけで最適な閾値は決まらない。
- 後ろ向き評価で公平に見えても、導入後に医療者の行動、患者構成、検査プロトコル、モデル更新で性能が変わる可能性がある。

## 次に学ぶべき概念

- subgroup performance
- intersectional fairness
- equal opportunity
- equalized odds
- calibration by group
- distribution shift
- dataset shift / data drift
- label bias
- proxy outcome
- spectrum bias
- reference standard bias
- threshold selection
- decision curve analysis
- alert fatigue
- human-AI teaming
- post-market surveillance
- model update governance

## 関連ノート

- [[AI支援とAI単独の評価差]]
- [[WHO医療AI倫理と評価]]
- [[トリアージAI評価]]
- [[予後予測AI評価]]
- [[医用画像AI評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「主要テーマ」にある「バイアス、公平性、サブグループ評価」の下へ、本ノート `fairnessとbiasの評価` を追加する候補。
- 「評価指標」系のノート群から、sensitivity、specificity、PPV、NPV、混同行列、有病率と予測値へのリンクをまとめる候補。
- 「規制・報告ガイドライン」系の候補として、WHO医療AI、FDA GMLP、PMDA AIプログラム医療機器報告書、STANDING Togetherを並べる候補。
- 共有MOCは本タスクでは直接編集しない。

## 参考文献

[1] 内田大輔, 河原﨑秀一, 伊熊睦博. 人工知能（artificial intelligence；AI）を用いたプログラム医療機器：独立行政法人医薬品医療機器総合機構（PMDA）の視点から. Gastroenterological Endoscopy. 2021;63(11):2297-2307. https://doi.org/10.11280/gee.63.2297

[2] Vasey B, Nagendran M, Campbell B, Clifton DA, Collins GS, Denaxas S, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Nature Medicine. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[3] Obermeyer Z, Powers B, Vogeli C, Mullainathan S. Dissecting racial bias in an algorithm used to manage the health of populations. Science. 2019;366(6464):447-453. https://doi.org/10.1126/science.aax2342

[4] Seyyed-Kalantari L, Zhang H, McDermott MBA, Chen IY, Ghassemi M. Underdiagnosis bias of artificial intelligence algorithms applied to chest radiographs in under-served patient populations. Nature Medicine. 2021;27:2176-2182. https://doi.org/10.1038/s41591-021-01595-0

[5] Alderman JE, Palmer J, Laws E, et al. Tackling algorithmic bias and promoting transparency in health datasets: the STANDING Together consensus recommendations. The Lancet Digital Health. 2025;7(1):e64-e88. https://doi.org/10.1016/S2589-7500(24)00224-3

[6] World Health Organization. Ethics and governance of artificial intelligence for health: WHO guidance. 2021. https://www.who.int/publications/i/item/9789240029200

[7] U.S. Food and Drug Administration. Good Machine Learning Practice for Medical Device Development: Guiding Principles. FDA. https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles

[8] 独立行政法人 医薬品医療機器総合機構. AIを活用したプログラム医療機器に関する報告書. 2023年8月28日. https://www.pmda.go.jp/files/000263891.pdf

[9] U.S. Food and Drug Administration. Marketing Submission Recommendations for a Predetermined Change Control Plan for Artificial Intelligence-Enabled Device Software Functions: Guidance for Industry and Food and Drug Administration Staff. 2025. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence

[10] World Health Organization. WHO outlines considerations for regulation of artificial intelligence for health. 2023. https://www.who.int/news/item/19-10-2023-who-outlines-considerations-for-regulation-of-artificial-intelligence-for-health

## 更新ログ

- 2026-04-30: 初稿作成。WHO、FDA、PMDA、医療AIバイアス実証研究、STANDING Together、DECIDE-AIを確認し、性能指標と臨床害の両面から整理した。
