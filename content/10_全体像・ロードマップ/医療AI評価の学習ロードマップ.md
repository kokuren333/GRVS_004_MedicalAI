---
title: "医療AI評価の学習ロードマップ"
description: "疫学、診断精度、予測モデル、臨床試験、医療安全、規制、実装科学を、医療AI評価の観点からどう順番に学ぶかを整理する。"
aliases:
  - "医療AI評価の学習ロードマップ"
tags:
  - "vault/医療AI評価"
  - "種類/リサーチノート"
research_question: "医療AI評価を学ぶとき、疫学、診断精度、予測モデル、臨床試験、医療安全、規制、実装科学をどの順番で学ぶと全体像を崩さず理解できるか。"
source_policy: "疫学・臨床疫学・予測モデルの主要教科書、STARD/TRIPOD+AI/CONSORT-AI/SPIRIT-AI/DECIDE-AIなどの報告ガイドライン、IMDRF/FDA/WHOの公的資料、PMDA/厚労省/文科省・厚労省・経産省の日本語公式資料を優先して確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 医療AI評価の学習ロードマップ

## このノートの問い

医療AI評価を学ぶとき、疫学、診断精度、予測モデル、臨床試験、医療安全、規制、実装科学をどう順番に学べばよいか。特に、主要教科書で基礎概念を押さえ、報告ガイドラインで研究の読み方を学び、日本語の公的資料で国内制度に接続するための学習順を整理する。

## 先に要点

医療AI評価は「モデル性能」から始めるより、疫学と臨床疫学で、対象集団、アウトカム、バイアス、偶然誤差、研究デザインを先に学ぶほうが崩れにくい。Gordis Epidemiology や Clinical Epidemiology: The Essentials は、頻度、リスク、診断、予後、治療効果、因果推論を医療AI評価の土台として読む教材になる[1]。

次に、診断AIでは感度・特異度・PPV・NPV・参照標準・スペクトラムバイアスを学び、診断精度研究の報告は STARD 2015 で確認する。AI画像診断や検査支援AIでも、まず「何を index test とし、何を reference standard としたか」を読む必要がある[2]。

予測AIでは、AUROC だけでなく calibration、Brier score、decision threshold、external validation、clinical utility を順に学ぶ。Steyerberg の Clinical Prediction Models と TRIPOD+AI は、予測モデルを「開発する」「検証する」「報告を読む」ための中心教材になる[3][4]。

臨床試験・実地評価では、AIを単独のアルゴリズムではなく、医療者・患者・ワークフローに介入する複合介入として扱う。CONSORT-AI、SPIRIT-AI、DECIDE-AI は、入力データ、出力、ヒューマンAI相互作用、エラー解析、実装環境を報告対象に含める[5][6]。

規制・安全・運用では、SaMD の臨床評価、ライフサイクル管理、リスク管理、市販後監視、データドリフト、サイバーセキュリティ、倫理・ガバナンスを学ぶ。IMDRF/FDA/WHO と PMDA/厚労省の資料は、研究評価を実装・承認・運用の言葉へ翻訳するための確認先である[7][8][10][11]。

最後に実装科学を学ぶ。性能が高いAIでも、採用されない、誤用される、警告疲れを起こす、格差を広げる、責任分界を曖昧にするなら臨床的価値は限定される。実装科学では、何が導入を妨げ、どのアウトカムで実装成功を測るかを理論・モデル・フレームワークとして整理する[9]。

## 背景

医療AI評価は、機械学習モデルのスコア比較だけでは完結しない。医療AIは、疾病の検出、リスク予測、治療選択、業務支援、患者説明、モニタリング、施設運営など、多様な診療行為に接続される。したがって、同じ「AI」でも、診断AI、予後予測AI、治療意思決定支援AI、ワークフロー支援AIでは、評価すべき問いが異なる。

学習順を誤ると、AUROC や accuracy のような単一指標を過大評価しやすい。たとえば、低有病率のスクリーニングでは、感度・特異度が高くても PPV が低く、陽性アラートの多くが偽陽性になることがある。予測AIでは discrimination が良くても calibration が悪ければ、個別患者の絶対リスクを使った意思決定に使いにくい。臨床試験では、AIの性能だけでなく、医療者がどう使ったか、患者アウトカムが変わったか、有害なワークフロー変化が起きたかを確認する必要がある[5][6]。

そのため、このロードマップでは、統計指標の暗記ではなく「研究の問いを読む力」を先に置く。どの患者集団に、どのデータから、どの時点で、どの判断を助けるAIなのかを定義し、その後に診断精度、予測モデル、臨床試験、安全性、規制、実装科学を積み上げる。

## 基本概念

### 1. 疫学・臨床疫学

最初に学ぶべきなのは、疾病頻度、有病率、発生率、リスク、オッズ、相対リスク、絶対リスク、バイアス、交絡、偶然誤差、信頼区間、研究デザインである。医療AIの性能は、対象集団の疾病頻度、症例定義、測定方法、追跡期間、選択バイアスに強く依存する。Gordis Epidemiology は公衆衛生寄りの疫学基礎を、Clinical Epidemiology: The Essentials は診断・予後・治療・予防を臨床判断の文脈で学ぶ入口として使える[1]。

### 2. 診断精度

診断AIでは、混同行列、感度、特異度、PPV、NPV、尤度比、ROC曲線、AUPRC、参照標準を学ぶ。感度・特異度は検査特性として読みやすいが、PPV・NPVは有病率に依存するため、開発データと導入先の患者集団が違うと臨床的意味が変わる。STARD 2015 は、診断精度研究で、対象者選択、index test、reference standard、盲検化、欠測、閾値、推定精度をどう報告すべきかを示す[2]。

### 3. 予測モデル

予測AIでは、診断精度の二値分類指標だけでなく、予測確率の意味を学ぶ。重要なのは、discrimination、calibration、overall performance、decision threshold、external validation、model updating である。Steyerberg の Clinical Prediction Models は、予測モデルの開発、内部検証、外部検証、更新、欠測、過学習、サンプルサイズを体系的に扱う[3]。

### 4. 報告ガイドライン

報告ガイドラインは、論文を機械的に採点する表ではなく、研究が再現可能で、バイアスを評価でき、臨床で解釈できるようにするための読解地図である。予測モデル研究には TRIPOD+AI、AI臨床試験には CONSORT-AI と SPIRIT-AI、早期臨床評価には DECIDE-AI を使う[4][5][6]。

### 5. 医療安全・規制・実装

医療AIは、導入後に入力データ分布、患者構成、機器、検査プロトコル、診療ワークフローが変化しうる。したがって、承認前性能だけでなく、ライフサイクル全体で安全性・有効性・品質を管理する考え方が必要になる。IMDRF の SaMD 臨床評価、FDA のAI/ML SaMD関連資料、WHO のAI倫理・ガバナンス資料、PMDA/厚労省のプログラム医療機器資料を接続して読む[7][8][10][11]。

## 主要論点

### 推奨学習順

1. 疫学・臨床疫学  
   まず、対象集団、疾病頻度、アウトカム、研究デザイン、バイアス、交絡、信頼区間を学ぶ。ここを飛ばすと、AI指標をデータセット固有の数字としてしか読めなくなる。

2. 診断精度研究  
   次に、感度・特異度・PPV・NPV・尤度比・ROC・AUPRC・参照標準を学ぶ。診断AIは、index test と reference standard の関係を読めないと評価できない[2]。

3. 予測モデル  
   その後、risk prediction、calibration、Brier score、decision threshold、external validation、model updating を学ぶ。予測AIの評価では、AUROC よりも、導入先で予測確率が使えるかが重要になる[3][4]。

4. 臨床試験・前向き評価  
   モデル単体評価の次に、silent trial、shadow mode、prospective validation、randomized trial、stepped-wedge trial などを学ぶ。AIが医療者の判断とワークフローにどう作用したかを評価する段階である[5][6]。

5. 医療安全・ヒューマンファクター  
   automation bias、alert fatigue、説明責任、ユーザー訓練、エラー時の復旧、責任分界、サブグループ安全性を学ぶ。AIの誤りだけでなく、人間がAIをどう誤用するかを評価する。

6. 規制・SaMD・市販後監視  
   SaMD の臨床評価、変更管理、ライフサイクル管理、サイバーセキュリティ、個人情報保護、市販後性能監視を学ぶ。国内では PMDA のプログラム医療機器資料、厚労省の該当性・安全管理資料を確認する[10][11]。

7. 実装科学  
   最後に、導入の障壁、促進因子、採用、忠実度、到達範囲、持続可能性、医療経済、組織学習を学ぶ。実装科学は、研究で良い結果が出たAIを、実際の医療現場で価値に変えるための評価枠組みを与える[9]。

### 教科書とガイドラインの使い分け

教科書は、概念の定義と背景を学ぶために読む。Gordis と Fletcher は、疫学・臨床疫学の入口として、疾患頻度、診断、予後、治療効果、因果の基本語彙を作る[1]。Steyerberg は、予測モデルの開発と検証を、統計モデリングと臨床疫学の橋渡しとして読む[3]。

報告ガイドラインは、論文を読む時に使う。診断精度なら STARD、予測モデルなら TRIPOD+AI、臨床試験なら CONSORT-AI/SPIRIT-AI、早期実地評価なら DECIDE-AI を横に置く。これにより、研究の主張だけでなく、何が未報告か、何がバイアス評価に必要かを確認できる[2][4][5][6]。

規制資料は、研究評価を製品・運用評価へ接続するために読む。IMDRF/FDA は SaMD の臨床評価とAI/ML医療機器のライフサイクル管理を、WHO は倫理・ガバナンスを、PMDA/厚労省は日本の薬機法・プログラム医療機器・医療情報安全管理を確認する入口になる[7][8][10][11]。

### 学習上の落とし穴

accuracy から学び始めると、不均衡データや低有病率環境で評価を誤りやすい。医療では、偽陽性と偽陰性の害が非対称であり、単純な正解率は臨床判断の価値を表しにくい。

AUROC だけで評価すると、閾値での実運用性能を見落とす。実際の導入では、どの閾値でアラートを出すか、何件の偽陽性を許容するか、何件の偽陰性を避けたいかが問題になる。

外部検証を「別データで試した」だけと考えると不十分である。時間、施設、地域、測定装置、診療プロセス、患者背景が違う環境で、同じ目的に使えるかを確認する必要がある。

規制を最後の事務手続きと考えると危険である。医療AIでは、意図した使用目的、リスク分類、臨床評価、変更管理、市販後監視、サイバーセキュリティ、ユーザーへの情報提供が、研究計画の段階から評価設計に影響する[7][10][11]。

## 信頼できるソースの読み方

このテーマでは、ソースを用途別に読む。

- 基礎概念: 疫学・臨床疫学・予測モデルの教科書を優先する。単一のAI論文よりも、研究デザインと評価指標の意味を安定して学べる[1][3]。
- 診断精度: STARD 2015 を使い、対象者選択、index test、reference standard、閾値、盲検化、欠測、信頼区間を確認する[2]。
- 予測モデル: TRIPOD+AI を使い、データソース、参加者、予測因子、アウトカム、欠測、モデル仕様、検証、性能、解釈可能性、利用目的を確認する[4]。
- 臨床試験: CONSORT-AI/SPIRIT-AI を使い、AI介入の詳細、入力データ、出力、ヒューマンAI相互作用、エラー解析、プロトコル変更を確認する[5]。
- 早期実地評価: DECIDE-AI を使い、小規模導入、ユーザー、ワークフロー、安全性、人間要因を確認する[6]。
- 規制・安全: IMDRF/FDA/PMDA/厚労省の公的資料を使い、SaMD、意図した使用目的、臨床評価、変更管理、サイバーセキュリティ、医療情報安全管理を確認する[7][10][11]。
- 倫理・ガバナンス: WHO資料を使い、説明責任、透明性、公平性、人権、データガバナンスを確認する[8]。
- 実装: Nilsen の実装科学フレームワーク整理を使い、プロセスモデル、決定要因フレームワーク、評価フレームワークを区別する[9]。

## 日本語ソースで確認した点

PMDA のプログラム医療機器ページでは、疾病の診断・治療等を目的とする単体プログラムが薬機法上の医療機器規制対象になり得ること、承認審査、信頼性調査、QMS、審査ポイント、AIを活用したプログラム医療機器に関する科学委員会報告書、DASH for SaMD、優先的審査等の情報が整理されている[10]。

厚労省の医療情報システムの安全管理に関するガイドライン第6.0版は、医療情報を扱うシステムのガバナンス、管理、運用、安全管理、サイバーセキュリティを確認する国内資料である。医療AIを臨床現場に導入する場合、モデル性能だけでなく、医療情報システムとしての安全管理を学ぶ必要がある[11]。

人を対象とする生命科学・医学系研究に関する倫理指針は、研究の科学的合理性、研究対象者の負担・不利益、インフォームド・コンセント、個人情報保護、倫理審査の前提を確認するための国内資料である。既存診療情報を用いたAI開発・検証でも、研究として行う場合は倫理・個人情報・オプトアウト等の扱いを別途確認する必要がある[11]。

日本語資料は、国際ガイドラインの翻訳代替ではなく、国内での研究・承認・導入・運用の制約を確認するために読む。論文評価は STARD/TRIPOD+AI/CONSORT-AI/DECIDE-AI で行い、国内実装は PMDA/厚労省資料で接続する、という分担が実務的である。

## 限界と未解決問題

このロードマップは、医療AI評価の入門から実務読解までを広く扱うため、各論の数学的詳細は浅い。たとえば、calibration の再補正、欠測データの多重代入、外部検証のサンプルサイズ設計、cluster randomized trial、stepped-wedge design、医療経済評価、因果推論、フェアネス指標は、別ノートで深掘りする必要がある。

生成AI・LLMを用いた医療AIでは、従来の二値分類やリスク予測だけでは評価しにくい。事実性、引用可能性、説明の安全性、指示追従、幻覚、患者向け表現、専門家レビュー、責任分界、ログ監査など、追加の評価軸が必要になる。

報告ガイドラインは、報告の透明性を高めるが、研究品質そのものを自動的に保証しない。チェックリストを満たしていても、対象集団が偏っている、アウトカムが臨床的に弱い、外部検証が不十分、導入先のワークフローに合わない場合は、医療AIとしての価値は限定される。

## 次に学ぶべき概念

- 有病率
- 感度・特異度
- PPV・NPV
- 尤度比
- 参照標準
- spectrum bias
- AUROC
- AUPRC
- calibration
- Brier score
- decision threshold
- decision curve analysis
- internal validation
- external validation
- prospective validation
- randomized trial
- silent trial / shadow mode
- human factors
- alert fatigue
- automation bias
- SaMD
- GMLP
- post-market surveillance
- implementation outcome
- sustainability

## 関連ノート

- [[AI支援とAI単独の評価差]]
- [[WHO医療AI倫理と評価]]
- [[fairnessとbiasの評価]]
- [[トリアージAI評価]]
- [[予後予測AI評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の主要テーマに「学習ロードマップ」または「評価学習順」を追加する候補。
- 「医療AI評価の全体像」の近くに本ノートを配置し、下位ノートとして診断精度、予測モデル、臨床試験、安全性、市販後監視、実装科学へ分岐させる候補。
- MOC の既存テーマ「報告ガイドラインと規制」に、STARD、TRIPOD+AI、CONSORT-AI/SPIRIT-AI、DECIDE-AI、SaMD、PMDA資料の読解ノート候補を追加する候補。

## 参考文献

[1] Celentano DD, Szklo M, Farag Y. Gordis Epidemiology. 7th ed. Elsevier; 2023. https://shop.elsevier.com/books/gordis-epidemiology/celentano/978-0-323-87775-6 ; Fletcher GS. Clinical Epidemiology: The Essentials. 6th ed. Wolters Kluwer; 2020. https://www.wolterskluwer.com/en/know/clinical-epidemiology-the-essentials

[2] Cohen JF, Korevaar DA, Altman DG, Bruns DE, Gatsonis CA, Hooft L, et al. STARD 2015 guidelines for reporting diagnostic accuracy studies: explanation and elaboration. BMJ Open. 2016;6(11):e012799. https://doi.org/10.1136/bmjopen-2016-012799

[3] Steyerberg EW. Clinical Prediction Models: A Practical Approach to Development, Validation, and Updating. 2nd ed. Springer; 2019. https://doi.org/10.1007/978-3-030-16399-0

[4] Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[5] Liu X, Cruz Rivera S, Moher D, Calvert MJ, Denniston AK, SPIRIT-AI and CONSORT-AI Working Group. Reporting guidelines for clinical trial reports for interventions involving artificial intelligence: the CONSORT-AI extension. Nature Medicine. 2020;26:1364-1374. https://doi.org/10.1038/s41591-020-1034-x ; Cruz Rivera S, Liu X, Chan AW, et al. Guidelines for clinical trial protocols for interventions involving artificial intelligence: the SPIRIT-AI extension. Nature Medicine. 2020;26:1351-1363. https://doi.org/10.1038/s41591-020-1037-7

[6] Vasey B, Nagendran M, Campbell B, Clifton DA, Collins GS, Denaxas S, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Nature Medicine. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[7] International Medical Device Regulators Forum. Software as a Medical Device (SaMD): Clinical Evaluation. IMDRF/SaMD WG/N41FINAL:2017. https://www.imdrf.org/documents/software-medical-device-samd-clinical-evaluation ; U.S. Food and Drug Administration. Artificial Intelligence in Software as a Medical Device. https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-software-medical-device

[8] World Health Organization. Ethics and governance of artificial intelligence for health: WHO guidance. 2021. https://www.who.int/publications/i/item/9789240029200

[9] Nilsen P. Making sense of implementation theories, models and frameworks. Implementation Science. 2015;10:53. https://doi.org/10.1186/s13012-015-0242-0

[10] 独立行政法人医薬品医療機器総合機構. プログラム医療機器. PMDA. https://www.pmda.go.jp/review-services/drug-reviews/about-reviews/devices/0048.html

[11] 厚生労働省. 医療情報システムの安全管理に関するガイドライン 第6.0版. https://www.mhlw.go.jp/stf/shingi/0000516275_00006.html ; 厚生労働省. 人を対象とする生命科学・医学系研究に関する倫理指針. https://www.mhlw.go.jp/web/t_doc?dataId=00012250

## 更新ログ

- 2026-04-30: 初版作成。主要教科書、STARD 2015、TRIPOD+AI、CONSORT-AI、SPIRIT-AI、DECIDE-AI、IMDRF/FDA、WHO、PMDA、厚労省資料を確認し、学習順と関連ノート候補を整理した。
