---
title: "DECIDE-AIの使い方"
description: "早期臨床評価で、AI意思決定支援システムの実臨床ワークフロー、ユーザー、患者影響、実装課題をどう報告するかをDECIDE-AIに沿って整理する。"
aliases:
  - "DECIDE-AIの使い方"
  - "DECIDE-AI"
tags:
  - vault/医療AI評価
  - 種別/リサーチノート
  - 評価/報告ガイドライン
research_question: "早期臨床評価で、実臨床ワークフロー、ユーザー、患者影響、実装課題をどう報告するか。"
source_policy: "DECIDE-AI原著・EQUATOR・関連するAI臨床試験報告指針・複雑介入/IDEAL枠組み・日本のMHLW/PMDA/SaMD資料を優先して確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# DECIDE-AIの使い方

## このノートの問い

早期臨床評価で、医療AIの「性能がよい」だけではなく、実臨床ワークフローのどこで使われ、誰が使い、患者ケアに何が起き、どの実装課題が残ったのかをどう報告すればよいか。DECIDE-AIを、研究計画・論文執筆・査読時のチェックリストとして使う方法を整理する。

## 先に要点

- DECIDE-AIは、AIによる臨床意思決定支援システムの「早期・小規模・ライブな臨床評価」を報告するための段階特異的ガイドラインである。ここでいうライブ評価は、AI支援下の判断が実際の患者ケアに影響する評価を指す[1]。
- 対象は、AIが人間を置き換える自律システムというより、人間の判断を支援する decision support system である。したがって報告の中心は、モデル単体ではなく、AIシステム、ユーザー、患者、臨床ワークフロー、導入環境の相互作用になる[1]。
- DECIDE-AIチェックリストは、17のAI特異的報告項目と10の一般的報告項目からなる最小報告基準であり、EQUATOR Networkにも収載されている[1][2]。
- 早期評価で特に見るべき柱は、小規模での臨床有用性、安全性、human factors、より大規模な確認試験への準備である[1]。
- DECIDE-AIは研究実施の品質を保証する道具ではなく、報告の透明性を上げる道具である。研究デザインが観察研究、前向き介入研究、ランダム化試験などの場合は、STROBE、SPIRIT-AI、CONSORT-AI、TRIPOD+AIなどの研究デザイン別指針と併用する[1][5][6][7]。
- 日本でAI SaMDとして扱われ得るシステムでは、DECIDE-AIだけでなく、MHLW/PMDAのプログラム医療機器、AIを活用したプログラム医療機器、薬事承認・市販後性能変化に関する論点も併読する必要がある[8][9][10]。

## 背景

医療AIの評価では、後ろ向きデータや外部検証で高いAUROC、感度、特異度を示しても、現場で患者ケアを改善するとは限らない。臨床導入後には、入力データの欠損、測定タイミング、読影・診療導線、ユーザー教育、アラート疲れ、責任分界、モデル更新、施設間差、患者集団の違いが性能と安全性を変える。

DECIDE-AIはこのギャップを埋めるため、in silico評価の次、かつ大規模な有効性試験の前に行われる早期臨床評価の報告に焦点を当てる[1]。この発想は、複雑介入の評価では介入、文脈、実装、アウトカム生成過程を同時に見る必要があるというMRC枠組みや、外科的イノベーションを段階的に評価するIDEAL frameworkとも近い[3][4]。

## 基本概念

DECIDE-AIでの「AIシステム」は、アルゴリズムだけでなく、支援ソフトウェア、ハードウェア、ユーザーインターフェースを含む。報告ではモデル名だけでなく、バージョン、意図した使用、対象患者、対象ユーザー、使用環境、入力、出力、出力が臨床判断へ入る経路を記述する必要がある[1]。

「ライブ評価」は、AIが実際の患者ケアに影響する評価である。[[silent trialとshadow mode]]のようにAI出力を裏側で走らせる評価は、導入前の弱点発見には有用だが、医師がAIを信頼するか、無視するか、誤った助言に従うか、追加検査や治療がどう変わるかは直接測れない。

「早期臨床評価」は、最終的な有効性証明ではなく、実臨床での性能、安全性、human factors、実装可能性、次の大規模試験で固定すべき仕様を明らかにする段階である。ここで失敗を見つけることは、研究の失敗ではなく、危険な大規模導入を避けるための成果として扱う。

## 主要論点

### 1. まず「何のAIを、どこで、誰が、何の判断に使うか」を固定して報告する

DECIDE-AIで最初に明確化すべきなのは intended use である。対象疾患、患者集団、使用者、使用環境、AIの出力、出力を見た後に想定される行動を曖昧にすると、同じ性能指標でも臨床的意味が変わる[1]。

報告では少なくとも次を分ける。

| 観点 | 報告する内容 |
|---|---|
| 患者 | 対象疾患、重症度、除外基準、データ欠損、サブグループ |
| ユーザー | 医師、看護師、検査技師、患者、一般利用者など |
| ワークフロー | 受付、問診、検査、読影、トリアージ、治療決定、フォローアップのどこに入るか |
| AI出力 | 分類、確率、スコア、アラート、推奨行動、説明表示 |
| 行動 | 追加検査、専門医紹介、治療開始、経過観察、確認読影など |
| 責任 | 誰が最終判断し、誰がAI出力を確認し、誰が逸脱を記録するか |

この整理は[[clinical utilityとは何か]]と直結する。臨床有用性はモデル単体の正解率ではなく、AIを含む診療戦略が患者にとって意味のある利益と害のバランスを改善するかで判断する。

### 2. ワークフロー統合は「設置した」ではなく「どう判断が変わったか」を書く

DECIDE-AIでは、AIシステムを既存の臨床ワークフローへどう統合したかが重要になる[1]。報告すべきなのは、単にEHRに組み込んだ、読影画面に表示した、アラートを出した、という事実だけではない。

次を具体化する。

- AI出力が表示されるタイミング。
- 表示前にユーザーがどの情報を持っているか。
- AI出力を見た後に、通常診療と異なる行動を取れるか。
- AI出力を無視・保留・上書きできるか。
- 追加確認の担当者と締切。
- AIが止まった場合の代替手順。
- アラート件数、確認時間、記録負荷、問い合わせ負荷。

この記述がないと、[[prospective validationの必要性]]で問題になる「前向きに動かしたら何が変わったか」を後から解釈できない。

### 3. ユーザーを「医師」だけでまとめない

DECIDE-AIの対象はAIと人間のチームであるため、ユーザー集団の記述は性能評価と同じくらい重要である[1]。同じAIでも、専門医、研修医、看護師、放射線技師、救急外来スタッフ、患者本人では、理解、信頼、無視、過信、確認行動が違う。

報告では、ユーザーの職種、経験年数、専門領域、AI使用経験、訓練内容、使用頻度、参加・脱落、フィードバック、学習曲線を分けて書く。特に、AI導入後にユーザーの行動が時間とともに変わる場合、初日だけの評価は実装後の姿を代表しない。これは[[human factors評価]]の中心論点である。

### 4. 患者影響は「直接アウトカム」と「代理アウトカム」を分ける

早期評価では、死亡、合併症、QOL、再入院などの患者アウトカムまで十分な検出力で評価できない場合がある。その場合でも、DECIDE-AIに沿って、何を患者影響の代理として見たか、その代理がなぜ妥当かを報告する必要がある[1]。

例として、次を区別する。

| 種類 | 例 | 注意点 |
|---|---|---|
| 患者アウトカム | 死亡、合併症、重症化、QOL、待機時間、入院日数 | 早期評価では症例数不足になりやすい |
| 臨床行動 | 追加検査、専門医紹介、治療開始、経過観察 | 患者利益に結びつく経路を説明する |
| 安全性 | 偽陰性の見逃し、偽陽性による過剰介入、遅延、アラート疲れ | 単なる件数でなく害の重みを記述する |
| 実装指標 | 使用率、無視率、確認時間、障害、入力欠損 | 臨床効果の代替ではなく実装可能性の情報 |

したがって、早期評価の報告では「患者アウトカムを改善した」と言い切るより、「患者アウトカムに至るこの診療行動が、事前に定義した方向へ変化した」と限定して書く方が安全である。

### 5. 安全性はエラーケースを中心に読む

DECIDE-AIの読み方で重要なのは、平均性能よりもエラーケースである。AIが誤った時に誰が気づいたか、患者にどの程度の害が起こり得たか、誤りが特定の患者集団・施設・データ欠損・機器条件に偏っていたかを報告する[1]。

特に次を確認する。

- 偽陰性が重大な害を生むか。
- 偽陽性が過剰検査、過剰治療、患者不安、スタッフ負荷を生むか。
- アラートが多すぎて重要な警告が無視されるか。
- AI出力が正しい場合にユーザーが無視するか。
- AI出力が誤っている場合にユーザーが従うか。
- 特定の性別、年齢、疾患群、施設、撮像装置、言語、社会経済条件で性能が落ちるか。

この観点は[[偽陰性が危険な医療AI]]、[[偽陽性が危険な医療AI]]、[[サブグループ評価]]、[[fairnessとbiasの評価]]と合わせて読む。

### 6. 次の試験へ何を固定し、何を変更するかを報告する

DECIDE-AIの早期評価は、大規模な確認試験や広範な導入の前段階である。したがって、結果の最後に「次に何を変えるか」を書くことが重要になる[1]。

報告すべき変更候補は、モデル再学習だけではない。

- 対象患者の絞り込み。
- 閾値変更。
- 出力表示の変更。
- アラート頻度の制限。
- ユーザー訓練の追加。
- ワークフロー内の確認者変更。
- フェイルセーフ手順の追加。
- データ品質チェックの追加。
- サブグループ別の除外または追加検証。
- 次の試験デザインの変更。

ここで[[decision thresholdの決め方]]と[[データセットシフト]]が重要になる。早期評価で閾値やUIを変更した場合、変更前後のAIシステムバージョンを分けて報告しないと、どの介入を評価したのかが不明になる。

## 信頼できるソースの読み方

DECIDE-AI原著は、早期・小規模・ライブ臨床評価の報告項目を確認する一次資料として読む[1]。EQUATOR Networkのページは、DECIDE-AIが報告ガイドラインとして登録されていること、対象範囲が「AI-based decision support systemsのearly-stage live clinical evaluation」であることを確認する入口として使う[2]。

MRC complex interventions guidanceとIDEAL frameworkは、なぜモデル単体ではなく文脈、ユーザー、導入環境、学習曲線、反復的変更を見るのかを理解する背景資料として読む[3][4]。

CONSORT-AIとSPIRIT-AIは、AIを含む臨床試験の報告・プロトコル作成で、intended use、入力、出力、人間-AI相互作用、エラー解析をどう書くかを補う[5][6]。TRIPOD+AIは、予測モデルの開発・検証報告の最低限を確認するための別軸の指針であり、DECIDE-AIと代替関係ではない[7]。

日本で読むべき資料は、MHLW/PMDAのプログラム医療機器・AI SaMD関連資料である。これらはDECIDE-AIの日本語版ではないが、国内の薬事、SaMD、AI/MLによる市販後性能変化、バイアス、市販後学習、臨床情報データベースなどの論点を補う[8][9][10]。

## 日本語ソースで確認した点

日本語でDECIDE-AIそのものの公式日本語訳は確認できなかった。EQUATOR Networkでは追加言語としてスペイン語チェックリストが示されているが、日本語版への言及は見つからなかった[2]。

日本の公的資料では、PMDAの「AIを活用したプログラム医療機器に関する専門部会」が、AI/MLにより市販後性能が変化し得るSaMDを背景に、国内外の規制、安全規格、MLバイアス、市販後学習、評価データ再利用、臨床情報データベースなどを検討対象としている[8]。これはDECIDE-AIの「早期評価で見つけた実装課題を、次の評価・市販後管理へつなぐ」という読み方と相性がよい。

MHLWのプログラム医療機器ガイダンスは、SaMDの特性を踏まえた承認・開発の考え方を示す国内資料として使える[9]。また、PMDA関係者による日本語総説では、AIを用いたプログラム医療機器の薬事承認審査の現状が消化器内視鏡領域を中心に整理されており、DECIDE-AIを国内制度の文脈で読む際の補助線になる[10]。

## 限界と未解決問題

- DECIDE-AIは報告ガイドラインであり、研究デザインの妥当性、バイアスリスク、規制適合性を自動的に保証しない[1]。
- 早期評価は小規模になりやすく、患者アウトカムや希少な有害事象を十分に評価できない。
- ライブ評価では患者ケアに影響するため、倫理審査、同意、説明責任、停止基準、データ保護、院内ガバナンスを別途設計する必要がある。
- AIシステムの更新、閾値変更、UI変更、ワークフロー変更が入ると、同じ研究内でも介入の同一性が揺らぐ。
- 日本語資料は国内薬事・SaMD文脈の補助には有用だが、DECIDE-AIの各項目を日本語で逐条解説する一次資料は乏しい。
- 生成AIや汎用LLMを用いる医療AIでは、従来型の固定モデル型CDSよりも出力の再現性、プロンプト依存性、説明責任、ログ監査が難しく、DECIDE-AIだけでは報告項目が不足する可能性がある。

## 次に学ぶべき概念

- live clinical evaluation
- clinical workflow integration
- human factors evaluation
- intended use
- AI system versioning
- implementation science
- clinical utility
- clinical impact study
- silent trial / shadow mode
- CONSORT-AI
- SPIRIT-AI
- TRIPOD+AI
- STARD-AI
- SaMD
- post-market surveillance
- model drift
- dataset shift
- alert fatigue
- automation bias
- subgroup fairness

## 関連ノート

- [[CONSORT-AIの使い方]]
- [[PROBAST+AIの使い方]]
- [[SPIRIT-AIの使い方]]
- [[STARD-AIの使い方]]
- [[TRIPOD+AIの使い方]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「報告ガイドラインと規制」付近に、本ノート `DECIDE-AIの使い方` を追加する候補。
- `prospective validationの必要性`、`silent trialとshadow mode`、`human factors評価`、`clinical utilityとは何か` をつなぐ小見出しとして「早期ライブ臨床評価」を追加する候補。
- CONSORT-AI、SPIRIT-AI、TRIPOD+AI、STARD-AIを今後作成する場合、DECIDE-AIを「段階特異的ガイドライン」、他を「研究デザイン・モデル種別ごとの報告ガイドライン」として整理する候補。

## 参考文献

[1] Vasey B, Nagendran M, Campbell B, Clifton DA, Collins GS, Denaxas S, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. *Nature Medicine*. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[2] EQUATOR Network. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Record last updated February 11, 2025. https://www.equator-network.org/reporting-guidelines/reporting-guideline-for-the-early-stage-clinical-evaluation-of-decision-support-systems-driven-by-artificial-intelligence-decide-ai/

[3] Skivington K, Matthews L, Simpson SA, Craig P, Baird J, Blazeby JM, et al. A new framework for developing and evaluating complex interventions: update of Medical Research Council guidance. *BMJ*. 2021;374:n2061. https://doi.org/10.1136/bmj.n2061

[4] McCulloch P, Altman DG, Campbell WB, Flum DR, Glasziou P, Marshall JC, et al. No surgical innovation without evaluation: the IDEAL recommendations. *The Lancet*. 2009;374(9695):1105-1112. https://doi.org/10.1016/S0140-6736(09)61116-8

[5] Liu X, Cruz Rivera S, Moher D, Calvert MJ, Denniston AK, SPIRIT-AI and CONSORT-AI Working Group. Reporting guidelines for clinical trial reports for interventions involving artificial intelligence: the CONSORT-AI extension. *BMJ*. 2020;370:m3164. https://doi.org/10.1136/bmj.m3164

[6] Cruz Rivera S, Liu X, Chan A-W, Denniston AK, Calvert MJ, SPIRIT-AI and CONSORT-AI Working Group. Guidelines for clinical trial protocols for interventions involving artificial intelligence: the SPIRIT-AI Extension. *BMJ*. 2020;370:m3210. https://doi.org/10.1136/bmj.m3210

[7] Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ*. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[8] 独立行政法人医薬品医療機器総合機構. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[9] 厚生労働省. プログラム医療機器の特性を踏まえた適切かつ迅速な承認及び開発のためのガイダンスの公表について. 2023. https://www.mhlw.go.jp/hourei/doc/tsuchi/T230530I0080.pdf

[10] 内田大輔, 河原﨑秀一, 伊熊睦博. 人工知能（artificial intelligence；AI）を用いたプログラム医療機器：独立行政法人医薬品医療機器総合機構（Pharmaceuticals and Medical Devices Agency；PMDA）の視点から. *日本消化器内視鏡学会雑誌*. 2021;63(11):2297-2307. https://doi.org/10.11280/gee.63.2297

## 更新ログ

- 2026-04-30: DECIDE-AI原著、EQUATOR、MRC/IDEAL、CONSORT-AI/SPIRIT-AI/TRIPOD+AI、日本のMHLW/PMDA/SaMD資料を確認し、早期臨床評価で報告すべきワークフロー、ユーザー、患者影響、実装課題を整理した。
