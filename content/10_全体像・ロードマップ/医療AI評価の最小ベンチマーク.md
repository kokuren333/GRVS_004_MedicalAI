---
title: "医療AI評価の最小ベンチマーク"
description: "医療AIを導入前に最低限確認すべき性能、校正、閾値、外部検証、臨床有用性を主要ガイドラインに沿って整理する。"
aliases:
  - "医療AI評価の最小ベンチマーク"
tags:
  - vault/医療AI評価
  - 種類/リサーチノート
research_question: "sensitivity、specificity、PPV、NPV、AUROC、AUPRC、calibration、decision threshold、external validation、clinical utilityを含む最小評価セットをどう設計するか。"
source_policy: "TRIPOD+AI、PROBAST+AI、STARD-AI、SPIRIT-AI、CONSORT-AI、DECIDE-AI、IMDRF、FDA/Health Canada/MHRA GMLP、日本の厚労省・PMDA資料を優先し、臨床有用性はdecision curve analysisの原典で補う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 医療AI評価の最小ベンチマーク

## このノートの問い

医療AIを「よさそうなモデル」から「臨床で評価可能な介入」に進めるとき、最低限どの評価項目をそろえるべきか。ここでは、診断AI・予後予測AI・臨床意思決定支援AIに共通する最小評価セットとして、sensitivity、specificity、PPV、NPV、AUROC、AUPRC、calibration、decision threshold、external validation、clinical utilityを統合する。

結論からいうと、最小ベンチマークは単一のスコアではなく、1. 対象患者と意図した使用、2. 閾値非依存の識別性能、3. 事前指定した閾値での混同行列指標、4. 校正、5. 外部検証、6. 臨床有用性、7. 安全性・運用監視を並べた評価パッケージでなければならない。TRIPOD+AI、STARD-AI、CONSORT-AI、DECIDE-AIはいずれも、AIの性能値だけでなく、データ、対象集団、閾値、使用文脈、臨床ワークフローを明示する方向に収束している[1][3][5][6]。

## 先に要点

- 医療AIの最小評価セットは、AUROCだけでは足りない。事前に決めたdecision thresholdで、sensitivity、specificity、PPV、NPV、TP/FP/TN/FN件数を示す必要がある[1][3]。
- PPVとNPVは有病率に強く依存するため、開発データの値をそのまま導入先に外挿しない。導入先の対象集団、疾患頻度、検査前確率を明示して読む。
- 不均衡データではAUROCだけだと陽性検出の実感とずれやすい。AUPRCは陽性クラスに注目した補助指標として置くが、同じ有病率・同じ評価データ上で比較する。
- 確率を出す予測AIではcalibrationが必須である。リスク30%と表示するなら、同程度の予測群で実測イベント率が約30%かを確認する。
- decision thresholdは「統計的に最もよい点」ではなく、偽陰性の害、偽陽性の害、追加検査・治療・説明・人員負荷を含む臨床判断で決める。
- external validationは、別施設・別時期・別装置・別患者集団・別ワークフローで性能が保たれるかを見る工程である。ランダム分割の内部検証だけでは代替できない[2]。
- clinical utilityは、精度指標がよいかではなく、AIを使った結果として患者アウトカム、医療者判断、検査数、治療開始、待ち時間、安全性、業務負荷が改善するかを問う[5][9]。
- 最小ベンチマークは、報告ガイドラインと規制・ライフサイクル文書を併用して設計する。研究報告にはTRIPOD+AI/STARD-AI/CONSORT-AI、早期臨床評価にはDECIDE-AI、バイアス評価にはPROBAST+AI、運用・監視にはIMDRFとGMLPが対応する[1][2][3][5][7][8]。

## 背景

医療AI評価で最も起きやすい誤りは、「モデルの識別性能」と「臨床で役に立つこと」を混同することである。たとえばAUROCが高いモデルでも、実際に使う閾値で偽陽性が多すぎればアラート疲れを生み、偽陰性が許容範囲を超えれば安全性の問題になる。確率の校正が悪ければ、治療開始や追加検査の閾値判断も歪む。

主要ガイドラインはこの問題を分担して扱っている。TRIPOD+AIは、回帰・機械学習を問わず臨床予測モデル研究の透明な報告を求める[1]。PROBAST+AIは、予測モデルの開発・評価について、参加者とデータソース、予測因子、アウトカム、解析の観点からバイアスと適用可能性を評価する[2]。STARD-AIはAIを使う診断精度研究の報告に対応し、診断AIのindex test、reference standard、対象者選択、閾値、データ分割、一般化可能性を明示させる[3]。SPIRIT-AIとCONSORT-AIは、AI介入を含む臨床試験のプロトコルと報告で、AI介入の内容、入力・出力、ヒューマンAI相互作用、エラー分析を通常の臨床試験報告に追加する[4][5]。DECIDE-AIは、ライブ臨床環境での早期・小規模評価に焦点を置き、安全性、ヒューマンファクター、ワークフロー統合を重視する[6]。

日本では、AIを用いたプログラムが医療機器に該当する場合、医薬品医療機器等法上の安全性・有効性確保の枠組みに入る。厚生労働省は医療機器プログラムの該当性を、治療方針等への寄与と、意図どおり機能しない場合の生命・健康へのリスクを踏まえて判断する考え方を示している[10]。PMDAの専門部会も、AI/MLにより市販後性能が変化しうるSaMDについて、バイアス、市販後学習、評価データ再利用、臨床情報データベースなどを検討対象にしている[11]。

## 基本概念

### 混同行列から出す4指標

二値分類の評価は、真陽性 TP、偽陽性 FP、真陰性 TN、偽陰性 FN から始める。

$$
\mathrm{Sensitivity} = \frac{TP}{TP + FN}
$$

Sensitivityは、真に陽性の患者を陽性として検出できる割合である。見逃しを避けたいスクリーニング、緊急トリアージ、重篤疾患検出で重視される。

$$
\mathrm{Specificity} = \frac{TN}{TN + FP}
$$

Specificityは、真に陰性の患者を陰性として除外できる割合である。過剰検査、侵襲的処置、不要な治療、不安や業務負荷を避けたい場面で重視される。

$$
\mathrm{PPV} = \frac{TP}{TP + FP}
$$

PPVは、AIが陽性とした人のうち真に陽性である割合である。陽性アラートの信頼感、追加検査の効率、現場の受容性に直結する。

$$
\mathrm{NPV} = \frac{TN}{TN + FN}
$$

NPVは、AIが陰性とした人のうち真に陰性である割合である。AIの陰性判定で検査・観察・紹介を減らす用途では特に重要になる。

### AUROCとAUPRC

AUROCは、全閾値にわたるsensitivityと1-specificityの関係を要約する。閾値を固定する前のランキング性能を見るには便利だが、実際に使う閾値での偽陽性数、偽陰性数、PPV、NPV、作業負荷を直接示さない。

AUPRCは、precision、つまりPPVとrecall、つまりsensitivityの関係を要約する。不均衡データ、とくに陽性例が少ない医療タスクでは、陽性検出性能の変化をAUROCより敏感に反映することがある。ただしAUPRCのベースラインは有病率に依存するため、異なる有病率のデータセット間で単純比較しない。

### Calibration

Calibrationは、予測確率と実測イベント率の一致である。医療AIが確率を返し、その確率をもとに治療、検査、紹介、説明を変えるなら、calibrationは識別性能と同じくらい重要である。予測確率が過大なら過剰介入を生み、過小なら見逃しを増やす。校正はcalibration plot、calibration-in-the-large、calibration slope、Brier scoreなどで確認する。

### Decision threshold

Decision thresholdは、AIスコアや予測確率を臨床行動に変換する境界である。閾値はYouden indexなどで機械的に選ぶだけでは不十分で、偽陰性と偽陽性の臨床的重み、追加検査の可用性、介入の害、患者選好、施設の運用能力を反映して事前に定める。

### External validation

External validationは、開発データとは異なる設定で性能を確認することである。別施設、別地域、別時期、別装置、別検査プロトコル、別患者集団、別ワークフローでの検証が含まれる。内部のランダム分割や交差検証は過学習の検出には役立つが、導入先での一般化可能性を保証しない[2]。

### Clinical utility

Clinical utilityは、AIを使うことで臨床上の意思決定や患者アウトカムが改善するかを問う。Decision curve analysisは、閾値確率ごとのnet benefitを用いて、モデルを使う戦略がtreat-allやtreat-noneより有用かを評価する方法である[9]。ただし最終的なclinical utilityには、患者アウトカム、医療者行動、ワークフロー、費用、安全性、説明可能性、責任分担も含まれる。

## 主要論点

### 最小ベンチマークの設計

医療AI評価の最小ベンチマークは、次の12項目を1セットとして設計する。

| 層 | 最小項目 | 何を確認するか | 主な対応ガイドライン |
|---|---|---|---|
| 1. 使用目的 | intended use、対象患者、臨床場面、AIの役割 | 診断、スクリーニング、予後予測、治療推奨、ワークフロー支援のどれか | TRIPOD+AI、STARD-AI、GMLP |
| 2. 評価データ | 施設、期間、組入基準、除外基準、reference standard、欠測 | 評価データが導入先を代表するか | STARD-AI、PROBAST+AI |
| 3. 閾値非依存性能 | AUROC、AUPRC、信頼区間 | スコア順位づけ性能と不均衡データでの陽性検出性能 | TRIPOD+AI、STARD-AI |
| 4. 閾値固定性能 | 事前指定閾値でのTP/FP/TN/FN、sensitivity、specificity、PPV、NPV | 実運用での見逃し、過検出、陽性アラートの信頼性 | STARD-AI、CONSORT-AI |
| 5. 校正 | calibration plot、calibration slope、calibration-in-the-large、Brier score | 予測確率を臨床判断に使えるか | TRIPOD+AI、PROBAST+AI |
| 6. 閾値根拠 | decision threshold、閾値選定理由、閾値の事前指定 | 偽陰性と偽陽性の害をどう重みづけたか | SPIRIT-AI、STARD-AI |
| 7. 外部検証 | 別施設・別時期・別装置・別集団での性能 | 開発環境外で性能が保たれるか | TRIPOD+AI、PROBAST+AI |
| 8. サブグループ | 年齢、性別、疾患重症度、人種・地域、装置、施設別性能 | バイアス、性能低下、不公平な害 | GMLP、PROBAST+AI |
| 9. 安全性 | 偽陰性・偽陽性の臨床的影響、有害事象、エラー分析 | AIの失敗が患者にどう影響するか | CONSORT-AI、DECIDE-AI |
| 10. 臨床有用性 | decision curve、医療者判断、患者アウトカム、検査数、時間、費用 | 使う価値があるか | DECIDE-AI、CONSORT-AI |
| 11. ヒューマンAI相互作用 | 表示形式、説明、ユーザー、override、automation bias | AI支援として現場で機能するか | DECIDE-AI、GMLP |
| 12. 運用監視 | drift監視、再学習、バージョン管理、市販後性能 | 導入後に性能が劣化しないか | IMDRF、GMLP、PMDA |

この表のポイントは、性能指標を「モデルだけの評価」に閉じないことである。最小ベンチマークは、開発時の統計評価、導入前の外部検証、導入中の臨床有用性評価、導入後の監視までを接続する。

### 指標は用途別に重みを変える

同じ医療AIでも、用途によって重視指標は変わる。見逃しが重大なスクリーニングではsensitivityとNPVを重視する。不要な侵襲的検査や治療が問題になる用途ではspecificityとPPVを重視する。リスク層別化や予後予測ではcalibrationを重視する。限られたリソースを高リスク患者に振り向ける用途では、PPV、AUPRC、decision curve、業務負荷が重要になる。

したがって、最小ベンチマークでは「主要評価指標」と「安全性上の下限」を分けて事前指定するのがよい。例として、敗血症早期警告なら主要指標をsensitivityとアラートあたりPPVにし、下限としてspecificity、アラート件数、医療者確認時間を置く。がん画像診断支援なら主要指標をsensitivityとspecificityにし、サブグループ別性能と読影医との相互作用を安全性評価に含める。

### 閾値を後から動かすと評価が壊れる

評価データを見てから都合のよいthresholdを選ぶと、性能は楽観的になる。SPIRIT-AIがプロトコル段階の明示を求め、CONSORT-AIがAI介入の入力・出力・使用方法の詳細報告を求めるのは、後付けの閾値調整やワークフロー変更が評価結果を変えるためである[4][5]。実務では、開発データで候補閾値を決め、外部検証データではその閾値を固定してTP/FP/TN/FNを出す。複数閾値を提示する場合も、主解析閾値と探索的閾値を分ける。

### Calibrationは「確率を返すAI」の導入条件になる

リスク予測AIでは、AUROCが高くてもcalibrationが悪ければ臨床判断に使いにくい。たとえば、治療開始閾値を20%に設定するなら、20%付近の予測が実測リスクと合っているかが問題になる。過大校正なら過剰治療、過小校正なら治療遅れが起きる。外部検証では、AUROCだけでなくcalibration plotとcalibration slopeを導入先ごとに確認する。

### Clinical utilityは早期評価と臨床試験に分ける

DECIDE-AIは、AI意思決定支援システムの早期ライブ臨床評価で、実際の患者ケアに影響する小規模導入、安全性、ヒューマンファクター、ワークフローを報告する枠組みを示す[6]。一方、患者アウトカムの改善を検証する段階では、CONSORT-AIに沿ったランダム化試験や準実験デザインが必要になる[5]。したがって、最小ベンチマークでは、まずdecision curveやsilent trialで導入価値の見込みを評価し、次に小規模ライブ評価、最後に患者アウトカムを含む臨床試験へ進める。

## 信頼できるソースの読み方

このテーマでは、単一論文の性能値よりも、報告ガイドライン、バイアス評価ツール、規制・ライフサイクル文書を上位ソースとして読む。

- 予測モデル研究はTRIPOD+AIで読む。モデルの目的、対象者、予測因子、アウトカム、欠測、サンプルサイズ、内部・外部検証、性能指標、校正が透明に報告されているかを見る[1]。
- 予測モデルの妥当性はPROBAST+AIで読む。参加者とデータソース、予測因子、アウトカム、解析の4領域で、バイアスと適用可能性の問題を確認する[2]。
- 診断AIはSTARD-AIで読む。index test、reference standard、閾値、対象者の流れ、診断精度、サブグループ、失敗例が報告されているかを見る[3]。
- 臨床試験はSPIRIT-AI/CONSORT-AIで読む。AI介入のバージョン、入力データ、出力、ユーザー、ヒューマンAI相互作用、エラー分析、プロトコル逸脱が明示されているかを見る[4][5]。
- 早期ライブ評価はDECIDE-AIで読む。性能だけでなく、安全性、ユーザー、ワークフロー、実装環境、小規模導入で見えた課題が報告されているかを見る[6]。
- 製品・運用はIMDRFとGMLPで読む。臨床評価、代表性のあるデータ、ヒューマンAIチーム性能、透明性、市販後監視、再学習リスク管理が含まれるかを見る[7][8]。

## 日本語ソースで確認した点

日本語では、厚生労働省の医療機器プログラム関連資料とPMDA資料を確認した。厚生労働省は、医療機器プログラムを「医療機器としての目的性」と「意図どおり機能しない場合に生命・健康へ影響するおそれ」から整理しており、診断・治療方針等への寄与とリスクが該当性判断の中心になる[10]。したがって、医療AIの最小ベンチマークも、単なる研究性能ではなく、意図した使用目的と不具合時の患者リスクに結びつけて設計する必要がある。

PMDAの「AIを活用したプログラム医療機器に関する専門部会」では、AI/MLにより市販後性能が変化する性質を持つSaMDを背景に、国内外規制、安全規格、バイアス、市販後学習における評価データ再利用、臨床情報データベースなどが検討課題として挙げられている[11]。これは、外部検証と導入後監視を最小ベンチマークから外してはいけない理由になる。

日本語の総説として、PMDA関係者によるAIを用いたプログラム医療機器の解説も確認した。消化器内視鏡領域を中心に、AIを用いたSaMDの薬事承認、審査上の論点、臨床的意義を踏まえた評価の必要性が説明されている[12]。国際ガイドラインの評価語彙を、日本の薬事・SaMD文脈に接続する補助線として有用である。

## 限界と未解決問題

- 最小ベンチマークは「すべての医療AIに同じ合格点を置く」ものではない。用途、疾患重症度、介入の可逆性、利用者、施設能力によって、許容される偽陽性・偽陰性は変わる。
- AUROC、AUPRC、PPV、NPV、calibration、decision curveはいずれも評価データに依存する。評価データの代表性が弱い場合、指標が整っていても導入判断の根拠は弱い。
- STARD-AIは2025年公開の新しい報告ガイドラインであり、今後の論文・査読・規制実務での定着状況は継続確認が必要である[3]。
- 生成AIやLLMを含む医療AIでは、二値分類指標だけでは足りない。事実性、引用可能性、説明の安全性、指示追従、責任分担、ユーザーの過信を別途評価する必要がある。
- clinical utilityの最終確認には、前向き評価、ライブ臨床評価、臨床試験、市販後監視が必要になる。後ろ向き外部検証だけでは患者アウトカム改善を示せない。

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
- Youden index
- dataset shift
- spectrum bias
- reference standard bias
- external validation
- prospective validation
- silent trial
- clinical impact study
- human factors evaluation
- post-market surveillance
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

- `00_MOC/MOC｜医療AI評価.md` の「主要テーマ」に、本ノートを「評価指標を統合する入口」として追加する。
- 「報告ガイドラインと規制」または「最小評価セット」という小見出しを作る場合、本ノートを起点に、TRIPOD+AI、STARD-AI、CONSORT-AI、DECIDE-AI、GMLP関連ノートへ派生させる。
- 既存ノート群のうち、sensitivity/specificity/PPV/NPV、AUROC/AUPRC、calibration、decision threshold、external validation、clinical utilityを、本ノートの下位概念として整理できる。

## 参考文献

[1] Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[2] Moons KGM, Damen JAA, Kaul T, Hooft L, Andaur Navarro C, Dhiman P, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. https://doi.org/10.1136/bmj-2024-082505

[3] Sounderajah V, Guni A, Liu X, Collins GS, Karthikesalingam A, Markar SR, et al. The STARD-AI reporting guideline for diagnostic accuracy studies using artificial intelligence. Nature Medicine. 2025;31:3283-3289. https://doi.org/10.1038/s41591-025-03953-8

[4] Cruz Rivera S, Liu X, Chan AW, Denniston AK, Calvert MJ, SPIRIT-AI and CONSORT-AI Working Group. Guidelines for clinical trial protocols for interventions involving artificial intelligence: the SPIRIT-AI extension. Nature Medicine. 2020;26:1351-1363. https://doi.org/10.1038/s41591-020-1037-7

[5] Liu X, Cruz Rivera S, Moher D, Calvert MJ, Denniston AK, SPIRIT-AI and CONSORT-AI Working Group. Reporting guidelines for clinical trial reports for interventions involving artificial intelligence: the CONSORT-AI extension. Nature Medicine. 2020;26:1364-1374. https://doi.org/10.1038/s41591-020-1034-x

[6] Vasey B, Nagendran M, Campbell B, Clifton DA, Collins GS, Denaxas S, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Nature Medicine. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[7] International Medical Device Regulators Forum. Software as a Medical Device (SaMD): Clinical Evaluation. IMDRF/SaMD WG/N41FINAL:2017. https://www.imdrf.org/documents/software-medical-device-samd-clinical-evaluation

[8] U.S. Food and Drug Administration, Health Canada, Medicines and Healthcare products Regulatory Agency. Good Machine Learning Practice for Medical Device Development: Guiding Principles. FDA. https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles

[9] Vickers AJ, Elkin EB. Decision curve analysis: a novel method for evaluating prediction models. Medical Decision Making. 2006;26(6):565-574. https://doi.org/10.1177/0272989X06295361

[10] 厚生労働省. 医療機器プログラムについて. https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/0000179749_00004.html

[11] 独立行政法人 医薬品医療機器総合機構. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[12] 内田大輔, 河原﨑秀一, 伊熊睦博. 人工知能（artificial intelligence；AI）を用いたプログラム医療機器：独立行政法人医薬品医療機器総合機構（Pharmaceuticals and Medical Devices Agency；PMDA）の視点から. Gastroenterological Endoscopy. 2021;63(11):2297-2307. https://doi.org/10.11280/gee.63.2297

## 更新ログ

- 2026-04-30: 初稿作成。TRIPOD+AI、PROBAST+AI、STARD-AI、SPIRIT-AI、CONSORT-AI、DECIDE-AI、IMDRF、GMLP、厚労省、PMDA資料を確認し、最小評価セットとして整理。
