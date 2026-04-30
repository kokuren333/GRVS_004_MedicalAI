---
title: "医療AI評価の全体像"
description: "医療AIを何で評価すべきかを、診断精度、予測性能、校正、閾値、外部検証、臨床有用性、報告・規制ガイドラインに分解して整理する。"
aliases:
  - "医療AI評価の全体像"
tags:
  - "vault/医療AI評価"
  - "種類/リサーチノート"
research_question: "医療AIを何で評価すべきか。"
source_policy: "TRIPOD+AI、PROBAST+AI、STARD-AI、CONSORT-AI、DECIDE-AI、FDA/IMDRF GMLP、WHO資料、PMDA・厚労省資料を中心に、報告指針・リスク評価・規制文書を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 医療AI評価の全体像

## このノートの問い

医療AIを評価するとき、「AUROC が高いか」だけを見ても、臨床で使えるかどうかは分からない。診断支援・予後予測・治療方針支援のいずれでも、評価は少なくとも sensitivity、specificity、PPV、NPV、AUROC、AUPRC、calibration、decision threshold、external validation、clinical utility に分解して考える必要がある。

このノートでは、医療AI評価を「統計的性能」「データと対象集団」「臨床判断への接続」「報告・規制・運用」の層に分け、どの指標が何を答え、何を答えないかを整理する。

## 先に要点

- 医療AIの性能評価は、混同行列ベースの sensitivity / specificity / PPV / NPV、閾値全体を見る AUROC / AUPRC、確率予測の calibration、実際の判断点での decision threshold、外部データでの external validation、患者アウトカムやワークフロー上の clinical utility を分けて読む必要がある。
- AUROC は「陽性例を陰性例より高く順位づける能力」の要約であり、特定の閾値での見逃し数・偽陽性数・陽性的中率を直接保証しない。
- PPV と NPV は有病率に強く依存するため、開発データと導入先で有病率が違うと、同じ sensitivity / specificity でも現場での意味が変わる。
- 確率を出すモデルでは calibration が必須である。リスク 20% と表示するなら、同様の患者群で実際に約20%がイベントを起こすかを確認しなければ、閾値判断に使いにくい。
- TRIPOD+AI は予測モデル研究の透明な報告、PROBAST+AI は予測モデルのバイアスと適用可能性評価、STARD-AI はAI診断精度研究の報告、CONSORT-AI はAI介入を含む臨床試験報告、DECIDE-AI は早期のライブ臨床評価報告に対応する[1][2][3][4][5]。
- FDA/IMDRF GMLP と WHO 資料は、モデル単体の正解率だけでなく、意図した使用、データ品質、ヒューマンAIチーム、ライフサイクル監視、安全性・有効性・倫理・ガバナンスを評価軸に含めることを求める[6][7][8]。

## 背景

医療AIは、画像診断、病理、内視鏡、心電図、検査値、電子カルテ、救急トリアージ、予後予測など、多様な場面で使われる。だが、「AIが当てたかどうか」は、医療判断の一部でしかない。診断AIなら見逃しと過剰検査のバランス、予測AIなら校正されたリスクと介入閾値、臨床意思決定支援なら医療者との相互作用、アラート疲れ、患者アウトカム、導入後の性能劣化まで見なければならない。

TRIPOD+AI は、回帰モデルと機械学習モデルを問わず、診断・予後の多変量予測モデル研究を透明に報告するための更新版指針である[1]。PROBAST+AI は、予測モデルの開発と評価を分け、参加者・データソース、予測因子、アウトカム、解析の4領域で品質、バイアス、適用可能性を評価する[2]。診断精度研究では STARD-AI、臨床試験では CONSORT-AI、早期ライブ臨床評価では DECIDE-AI が補完的に使われる[3][4][5]。

日本では、AIを用いたプログラム医療機器や SaMD の規制・評価に関して、PMDA が国内外の規制、安全規格、バイアス、市販後学習、評価データ再利用などを検討している[9]。厚労省資料も、医療機器プログラムの該当性は治療方針等への寄与と不具合時リスクを踏まえて判断すると整理している[10]。

## 基本概念

### 1. 混同行列から出る指標

二値診断の基本は、真陽性 TP、偽陽性 FP、真陰性 TN、偽陰性 FN の混同行列である。

$$
\mathrm{Sensitivity} = \frac{TP}{TP + FN}
$$

Sensitivity、感度は「本当に陽性の人を陽性と拾える割合」であり、見逃しを避けたい用途で重要になる。

$$
\mathrm{Specificity} = \frac{TN}{TN + FP}
$$

Specificity、特異度は「本当に陰性の人を陰性と判定できる割合」であり、過剰検査・過剰治療・不安・医療資源消費を避けたい用途で重要になる。

$$
\mathrm{PPV} = \frac{TP}{TP + FP}
$$

PPV、陽性的中率は「AIが陽性と言った人のうち、本当に陽性の割合」である。

$$
\mathrm{NPV} = \frac{TN}{TN + FN}
$$

NPV、陰性的中率は「AIが陰性と言った人のうち、本当に陰性の割合」である。

感度・特異度は検査特性として扱いやすいが、PPV・NPV は有病率に依存する。低有病率のスクリーニングでは、感度・特異度が高くても PPV が低くなり、陽性者の多くが偽陽性になることがある。したがって、研究論文の PPV / NPV は、対象集団の有病率と一緒に読む必要がある。

### 2. AUROC と AUPRC

AUROC は、全閾値にわたる感度と 1-specificity の関係を要約する。閾値を決める前の順位づけ性能を見るには便利だが、臨床で実際に使う閾値での FP / FN の数、PPV、NPV、作業負荷までは示さない。

AUPRC は precision、つまり PPV と recall、つまり sensitivity の関係を要約する。陽性が少ない不均衡データでは、AUROC より AUPRC のほうが陽性検出性能の変化を反映しやすい。ただし、AUPRC も有病率に依存するため、異なるデータセット間で単純比較しにくい。

### 3. Calibration

Calibration は、予測確率と実際の発生率の一致を見る。たとえば「敗血症リスク 30%」と出すAIがあるなら、同じように 30% と予測された患者群で、実際に約30%が敗血症になるかを確認する。calibration が悪いモデルは、順位づけがよくても、閾値判断や患者説明に使うと危険になる。

予測モデル評価では、discrimination、calibration、clinical utility を分けて見るのが基本である。AUROC が高いモデルでも、絶対リスクが過大評価されていれば治療過多につながる。

### 4. Decision threshold

Decision threshold は、AI出力を「陽性」「介入」「追加検査」「経過観察」などの行動に変換する閾値である。閾値は統計的に最適な点ではなく、見逃しの害、偽陽性の害、介入の費用、患者の価値観、医療資源によって決まる。

たとえば、重篤疾患を拾うトリアージでは感度を優先して閾値を低くするかもしれない。一方、侵襲的検査につながるAIなら、特異度や PPV を重視して閾値を高くする必要がある。したがって、AI評価では「どの閾値で、何をするために使うのか」を明示しなければならない。

### 5. External validation

External validation は、開発データとは異なる施設、時期、装置、患者集団、医療者、ワークフローで性能を検証することを指す。医療AIは、データ分布の変化、ラベル付け方法、疾患有病率、撮像条件、診療プロセスの違いに弱い。内部テストやランダム分割だけで十分と考えるべきではない。

PROBAST+AI は、モデル開発とモデル評価を分けて、参加者・データソース、予測因子、アウトカム、解析の観点からバイアスと適用可能性を評価する[2]。これは external validation を「別データで試したか」だけでなく、「導入先の患者・測定・アウトカム・解析に合っているか」と読むための枠組みである。

### 6. Clinical utility

Clinical utility は、AIを使うことで患者や医療システムに実際の利益があるかを問う。これには、診断精度だけでなく、診療時間、検査数、治療開始までの時間、医療者の判断、患者アウトカム、有害事象、費用、説明可能性、責任分担、導入後監視が含まれる。

Decision curve analysis は、閾値確率ごとに、AIを使う戦略が treat-all や treat-none と比べて純便益を持つかを見る方法である[11]。AUROC が同じでも、臨床的に意味のある閾値範囲で純便益がなければ、そのAIは現場に導入する価値が乏しい。

## 主要論点

### 指標は「何をしたいAIか」から選ぶ

診断AI、予後予測AI、治療推奨AI、ワークフロー支援AIでは、必要な評価が違う。診断AIでは STARD-AI のように、index test、reference standard、対象者選択、閾値、データセット、バイアス、一般化可能性を明示する必要がある[3]。予測AIでは TRIPOD+AI と PROBAST+AI に従い、モデルの目的、対象集団、予測因子、アウトカム、欠測、過学習、外部検証、校正、適用可能性を確認する[1][2]。

AIを含む介入の臨床試験では CONSORT-AI が、AI介入の説明、入力データ、出力、ヒューマンAI相互作用、エラー解析など、通常の CONSORT だけでは不足しがちな項目を補う[4]。早期のライブ臨床評価では DECIDE-AI が、AI支援意思決定システムの小規模実装、ヒューマンファクター、安全性、臨床ワークフローの報告を重視する[5]。

### 「高いAUROC」は導入根拠の一部でしかない

AUROC は閾値非依存の要約指標として便利だが、臨床導入は閾値依存である。たとえば AUROC 0.90 のモデルでも、導入先の有病率が低ければ PPV が低くなり、陽性アラートの多くが偽陽性になる可能性がある。逆に AUROC が中程度でも、特定の閾値範囲で高い感度と許容可能な偽陽性率を示し、臨床ワークフローに合えば有用な場合がある。

したがって、論文や製品資料では、AUROC だけでなく、予定された decision threshold での sensitivity、specificity、PPV、NPV、陽性件数、偽陽性件数、偽陰性件数を確認する。

### Calibration はリスク予測AIの中核である

リスク予測AIは、「高リスク順に並べる」だけでなく「どの程度の絶対リスクか」を伝える。絶対リスクを使って介入を決めるなら calibration が悪いモデルは危険である。過大評価は過剰介入を招き、過小評価は見逃しを招く。

TRIPOD+AI 系の予測モデル報告では、モデル性能を discrimination だけでなく calibration も含めて報告する必要がある[1]。external validation では、AUROC が保たれているかだけでなく、導入先でリスクがずれていないかを確認する。

### External validation は「別施設で同じ数字が出たか」以上の問いである

外部検証は、開発時とは違う現実にモデルが耐えるかを見る。施設が違う、撮像装置が違う、患者層が違う、医師の検査依頼パターンが違う、ラベルの定義が違う、時期が違う、疾患流行が違う。こうした違いは、AIの入力分布とアウトカム分布を変える。

FDA/IMDRF GMLP は、AI/ML 医療機器を安全・有効・高品質に開発するため、全製品ライフサイクルを考慮する原則を示している[6]。これは、承認前の固定データセット評価だけでなく、導入後の性能監視、モデル更新、データドリフト、ヒューマンAIチームの性能まで評価対象に含める発想である。

### Clinical utility は患者アウトカムと業務設計の問いである

clinical utility は「精度がよいか」ではなく、「使うと何がよくなるか」である。検出が増えても患者予後が改善しなければ意味が薄い。アラートが増えすぎて医療者が無視するなら、モデル性能は現場性能に変換されない。説明不能な出力が責任分担を曖昧にするなら、安全性の問題になる。

WHO は医療AIについて、設計・導入・使用の中心に倫理と人権を置く必要があり、関係者への説明責任とガバナンスが重要だと整理している[7]。また、医療AI規制では、安全性・有効性の確立、必要な人への適切な提供、開発者・規制当局・製造業者・医療者・患者を含む対話が重視される[8]。

## 信頼できるソースの読み方

この分野では、単一論文よりも、用途別の報告指針・リスク評価ツール・規制文書を優先して読む。

- 予測モデル研究: TRIPOD+AI を使い、研究が十分に透明に報告されているかを見る[1]。
- 予測モデルのバイアスと適用可能性: PROBAST+AI を使い、参加者、データソース、予測因子、アウトカム、解析の問題を確認する[2]。
- 診断精度研究: STARD-AI を使い、診断AIの index test、reference standard、閾値、データセット、バイアス、一般化可能性を確認する[3]。
- 臨床試験: CONSORT-AI を使い、AI介入の実体、入力、出力、失敗、ヒューマンAI相互作用が報告されているかを見る[4]。
- 早期ライブ臨床評価: DECIDE-AI を使い、小規模実装、安全性、ユーザー、ワークフロー、ヒューマンファクターを読む[5]。
- 規制・運用: FDA/IMDRF GMLP と WHO 資料を使い、意図した使用、データ品質、ライフサイクル監視、倫理、説明責任、ガバナンスを見る[6][7][8]。
- 日本の規制文脈: PMDA・厚労省資料を使い、プログラム医療機器としての該当性、治療方針への寄与、不具合時リスク、市販後評価を確認する[9][10]。

## 日本語ソースで確認した点

PMDA の「AIを活用したプログラム医療機器に関する専門部会」は、AI/ML により市販後性能が変化する性質を持つ医療機器の実用化を背景に、国内外の規制、安全規格、ML のバイアス、市販後学習における評価データ再利用、医用画像・心電図等の生体計測情報解析を検討対象としている[9]。

厚労省資料では、プログラム医療機器の該当性判断において、治療方針等の決定への寄与と、不具合が生じたときに人の生命・健康へ与えるリスクを考慮することが示されている[10]。また、コンピュータ診断支援装置の評価では、基本事項、性能評価、安全性・品質、臨床試験、有効性・安全性、使用医師の習熟度などが論点になる[10]。

日本語の専門解説として、PMDA関係者による総説は、消化器内視鏡領域を中心に、AIを用いたプログラム医療機器が PMDA 審査を経て薬事承認を取得している状況と、薬事承認審査の現状を説明している[12]。これは国際ガイドラインの評価語彙を、日本の SaMD・薬機法・承認審査の文脈に接続するための補助線になる。

## 限界と未解決問題

- 多くの医療AI研究は retrospective validation に偏りやすく、ライブ臨床環境での prospective evaluation、患者アウトカム、医療者行動、費用対効果まで評価した研究は相対的に少ない。
- STARD-AI は 2025年公開の新しい指針であり、今後の論文・審査・レビューでどの程度定着するかは継続確認が必要である[3]。
- AUPRC、decision curve、calibration 指標は、対象集団の有病率、閾値、アウトカム定義に強く依存するため、単純なランキング指標として使うと誤解を招く。
- 外部検証と市販後監視は、医療機関間のデータ共有、プライバシー、ラベル品質、更新モデルの評価データ再利用の問題と結びつく。
- LLM や生成AIを含む医療AIでは、従来の二値分類指標だけでなく、事実性、引用可能性、説明の安全性、指示追従、幻覚、ワークフロー上の責任分担を別途評価する必要がある。

## 次に学ぶべき概念

- 混同行列
- ROC曲線
- Precision-Recall曲線
- calibration plot
- Brier score
- calibration-in-the-large
- calibration slope
- decision curve analysis
- net benefit
- threshold probability
- dataset shift
- spectrum bias
- reference standard bias
- external validation
- prospective validation
- clinical impact study
- post-market surveillance
- human factors evaluation
- SaMD
- GMLP
- model drift

## 関連ノート

- [[AI支援とAI単独の評価差]]
- [[WHO医療AI倫理と評価]]
- [[fairnessとbiasの評価]]
- [[トリアージAI評価]]
- [[予後予測AI評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` に「総論」または「評価指標の地図」セクションを作り、本ノートを追加する。
- MOC の主要テーマ「診断性能と予測性能」「閾値設定と臨床意思決定」「外部検証と一般化可能性」「臨床有用性と患者アウトカム」「報告ガイドラインと規制」に、本ノートから各候補ノートを派生させる。
- 既存 MOC の文字化けが見えるため、別工程で UTF-8 と表示内容を確認する。

## 参考文献

[1] Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[2] Moons KGM, Damen JAA, Kaul T, Hooft L, Andaur Navarro C, Dhiman P, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. https://doi.org/10.1136/bmj-2024-082505

[3] Sounderajah V, Guni A, Liu X, Collins GS, Karthikesalingam A, Markar SR, et al. The STARD-AI reporting guideline for diagnostic accuracy studies using artificial intelligence. Nature Medicine. 2025;31:3283-3289. https://doi.org/10.1038/s41591-025-03953-8

[4] Liu X, Cruz Rivera S, Moher D, Calvert MJ, Denniston AK, SPIRIT-AI and CONSORT-AI Working Group. Reporting guidelines for clinical trial reports for interventions involving artificial intelligence: the CONSORT-AI extension. Nature Medicine. 2020;26:1364-1374. https://doi.org/10.1038/s41591-020-1034-x

[5] Vasey B, Nagendran M, Campbell B, Clifton DA, Collins GS, Denaxas S, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Nature Medicine. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[6] U.S. Food and Drug Administration. Good Machine Learning Practice for Medical Device Development: Guiding Principles. FDA. https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles

[7] World Health Organization. Ethics and governance of artificial intelligence for health: WHO guidance. 2021. https://www.who.int/publications/i/item/9789240029200

[8] World Health Organization. WHO outlines considerations for regulation of artificial intelligence for health. 2023. https://www.who.int/news/item/19-10-2023-who-outlines-considerations-for-regulation-of-artificial-intelligence-for-health

[9] 独立行政法人 医薬品医療機器総合機構. AIを活用したプログラム医療機器に関する専門部会. PMDA. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[10] 厚生労働省. AI技術を利用した医療機器の医薬品医療機器法上の取扱にかかる対応について. https://www.mhlw.go.jp/content/10601000/000361102.pdf

[11] Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. Medical Decision Making. 2006;26(6):565-574. https://doi.org/10.1177/0272989X06295361

[12] 内田大輔, 河原﨑秀一, 伊熊睦博. 人工知能（artificial intelligence；AI）を用いたプログラム医療機器：独立行政法人医薬品医療機器総合機構（Pharmaceuticals and Medical Devices Agency；PMDA）の視点から. Gastroenterological Endoscopy. 2021;63(11):2297-2307. https://doi.org/10.11280/gee.63.2297

## 更新ログ

- 2026-04-30: 初版作成。TRIPOD+AI、PROBAST+AI、STARD-AI、CONSORT-AI、DECIDE-AI、FDA/IMDRF GMLP、WHO、PMDA、厚労省資料を確認し、評価指標の全体像として整理した。
