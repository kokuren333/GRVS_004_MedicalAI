---
title: "STARD-AIの使い方"
description: "AI診断精度研究で、対象者、参照標準、AI index test、閾値、読影者、性能、不確実性、バイアスとfairnessをどう報告するかをSTARD-AIに沿って整理する。"
aliases:
  - "STARD-AIの使い方"
  - "STARD-AI"
tags:
  - vault/医療AI評価
  - 種類/リサーチノート
  - 医療AI評価/報告ガイドライン
research_question: "AI診断精度研究で、対象者、参照標準、テスト方法、閾値、読影者、性能をどう報告するか。STARD-AIでは何を追加で確認するべきか。"
source_policy: "STARD-AI原著、補足チェックリスト、EQUATOR、STARD 2015、STARD解説、関連AI報告ガイドラインを優先し、日本語ではSTARD/診断精度研究を扱う学会・文献データベース資料を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# STARD-AIの使い方

## このノートの問い

AI診断精度研究では、単に「AIの感度・特異度・AUCが高い」と報告しても、読者はその結果を臨床に持ち込めるか判断できない。対象者が誰か、参照標準が何か、AI index testがどの入力・閾値・ユーザー・ワークフローで使われたか、読影者や参照標準判定者が何を知っていたか、性能推定の不確実性とバイアスがどこにあるかを、STARD-AIに沿って整理する。

## 先に要点

- STARD-AIは、AIを用いた診断精度研究の報告を透明にするため、STARD 2015にAI特有の項目を加えた報告ガイドラインである。Nature Medicine版では、STARD 2015項目に加えて18の新規または修正項目があると説明されている[1]。
- まず研究の型を明示する。タイトルまたは抄録で「AI中心の診断精度研究」であること、少なくとも1つの精度指標を報告していることを示す[2]。
- 対象者は「参加者」と「データ」の両方で選択基準・除外基準を書く。AIでは画像、波形、検体、EHRレコードなどデータ単位で除外が起きるため、参加者レベルだけでは選択バイアスを判断できない[2][3]。
- 参照標準は、定義・根拠・陽性閾値・AI index testからの独立性を報告する。ここは[[参照標準の選び方]]と併読する。
- AI index testは、入力データ、取得装置、前処理、モデル開発、学習・検証・テスト・外部評価、使用者、必要な専門性、出力、閾値を再現可能な粒度で書く[2]。
- 閾値は「後から一番よく見える点」ではなく、事前指定か探索的かを区別して、根拠と臨床上の役割を説明する[2]。詳細は[[decision thresholdの決め方]]と[[閾値を後から動かす危険]]で読む。
- 読影者・判定者については、AI出力、臨床情報、参照標準結果を誰がいつ見ていたかを分けて書く。盲検化が曖昧だと、AI性能ではなく情報漏れや組み込みバイアスを測っている可能性がある[4]。
- 性能は2×2表またはスコア分布、推定値、95%信頼区間、未確定・欠測の扱い、サブグループ差、エラー分析、fairness評価をセットで報告する[2]。関連して[[信頼区間と不確実性]]、[[サブグループ評価]]、[[fairnessとbiasの評価]]を参照する。

## 背景

STARD 2015は、診断精度研究で研究デザイン、対象者、index test、参照標準、解析、結果を完全かつ透明に報告するための標準である[4]。しかしAI診断研究では、データセットの由来、アノテーション、装置・ソフトウェア、前処理、学習・検証・外部評価、アルゴリズム更新、fairnessなど、従来の診断検査より報告しないと解釈できない要素が増える。

STARD-AIはこの不足を埋めるための拡張で、AI中心の診断精度研究における最小限の報告項目を提示する[1]。これは研究の質そのものを保証する道具ではなく、読者・査読者・編集者・実装担当者が、バイアス、適用可能性、一般化可能性を評価できるようにする「報告の型」である。

## 基本概念

**Index test**  
評価対象の検査。STARD-AIでは、AIモデルそのものだけでなく、入力データ、前処理、ソフトウェア、バージョン、閾値、ユーザー、ワークフローまで含めて実質的なindex testとして扱う。

**Reference standard**  
対象状態の有無を判定する基準。病理、専門医合議、追跡、複合基準などがありうるが、なぜその基準を選んだか、代替がある場合に何を捨てたかを説明する必要がある[2][4]。

**Target condition**  
AIが検出・分類・判定しようとする状態。疾患名だけでなく、重症度、時点、検査条件、臨床判断の単位を決めないと、性能指標の意味がずれる。

**閾値**  
AIスコアを陽性・陰性・カテゴリに変換する境界。STARD-AIでは、index testと参照標準の両方について、陽性カットオフまたは結果カテゴリの定義と根拠を、事前指定か探索的かを区別して報告する[2]。

**読影者・判定者の情報条件**  
AI出力、臨床情報、参照標準結果が、index testの実施者・読影者、参照標準の評価者に見えていたかどうか。ここが曖昧だと、性能が過大評価されやすい[4][5]。

## 主要論点

### 1. 対象者は「誰が入ったか」だけでなく「どのデータが残ったか」を書く

STARD-AIでは、参加者レベルとデータレベルの両方で、組入基準と除外基準を適用順に書くことが求められる[2]。たとえば画像AIでは、患者は連続登録でも、低画質画像、非標準プロトコル画像、他装置画像、ラベル不一致例を除外していることがある。この除外は実装先で遭遇する症例分布を変え、[[データセットシフト]]や選択バイアスの原因になる。

報告では、少なくとも次を明示する。

- 対象者を症状、既往検査、レジストリ、検診、救急受診など、何に基づいて同定したか。
- どこで、いつ、どの施設・国・診療環境で同定したか。
- 連続例、ランダム抽出、便宜抽出のどれか。
- 学習、検証、テスト、外部評価の各データセットで、人口統計、臨床特性、技術的特性がどう違うか。

### 2. 参照標準は「正解ラベル」ではなく、限界つきの比較基準として書く

STARD-AIチェックリストは、参照標準を再現可能な詳細で書き、代替がある場合は選択理由を示し、参照標準側の陽性カットオフや結果カテゴリも事前指定か探索的かを区別するよう求めている[2]。さらに、参照標準評価者がindex test結果や臨床情報を知っていたかを報告する必要がある[2]。

実務上は次の形で整理するとよい。

| 報告する項目 | 書く内容 |
|---|---|
| 対象状態 | 疾患名、重症度、判定時点、臨床的な意味 |
| 参照標準 | 病理、専門医合議、追跡、複合基準など |
| 根拠 | なぜそれが今回のintended useに最も近いか |
| 閾値 | 陽性/陰性/カテゴリの境界、事前指定か探索的か |
| 独立性 | AI出力やindex test情報を参照標準判定に使ったか |
| 限界 | 不完全参照標準、追跡脱落、判定者間差、検証バイアス |

### 3. AI index testは、モデル名だけでは足りない

STARD-AIは、index testを再現可能な粒度で報告するだけでなく、モデル開発の経路、学習・検証・テスト・外部評価のサンプルサイズ、入力装置、ソフトウェア、前処理、アノテーション担当者を報告対象にしている[2][3]。これはAI性能が、モデル構造だけでなく、データ取得条件、前処理、装置、読影環境、ラベル品質に依存するためである。

特に次を落とさない。

- データ源: routine data、研究目的で収集したデータ、公開リポジトリのどれか。
- アノテーション: 誰が、どの専門性で、同じ臨床文脈か後付けか、合議や再判定の手順。
- 装置とソフトウェア: メーカー、モデル、バージョン、AI実装の意図した使用。
- 前処理: 画像再構成、染色、正規化、除外、リサイズ、欠測処理。
- モデル開発: 学習、検証、テスト、外部評価の分離とサンプルサイズ。
- 使用者: 誰が使う想定か、必要な専門性、AI単独かAI支援か。

この点は[[ラベル品質の評価]]、[[AI支援とAI単独の評価差]]、[[外部検証とは何か]]とつながる。

### 4. 閾値は性能表の脚注ではなく、主要な方法として扱う

AI診断モデルは連続スコアや確率を出すことが多い。STARD-AIでは、index testの陽性カットオフまたは結果カテゴリを定義し、その根拠を説明し、事前指定か探索的かを区別する必要がある[2]。同じモデルでも閾値を動かせば[[sensitivityの読み方|感度]]、[[specificityの読み方|特異度]]、[[PPVの読み方|PPV]]、[[NPVの読み方|NPV]]が変わるため、閾値は結果ではなく設計の一部である。

報告では、次のように書くと読みやすい。

- 主解析の閾値: 事前に決めた値、または臨床上の行動閾値。
- 探索的閾値: Youden index、ROC上の最適点、感度固定、特異度固定など。
- 閾値変更の理由: 偽陰性を避ける、偽陽性を抑える、追加検査容量に合わせるなど。
- 解析上の扱い: 連続スコア、カテゴリ、二値化結果のどれを主解析にしたか。
- 外部評価時の扱い: 開発データで決めた閾値を固定したか、外部データで再調整したか。

### 5. 読影者・使用者は、AI研究の「介入条件」として報告する

AI支援診断では、性能はAI単独ではなく、ユーザー、表示方法、説明、確認手順、最終判断者によって変わる。STARD-AIは、index testの指定エンドユーザーと必要な専門性を報告するよう求める[2]。CONSORT-AIやSPIRIT-AIも、AI介入の使用者、入力、出力、出力が意思決定にどう統合されるかを明示する重要性を強調している[7][8]。

診断精度研究でも、次を分けて書く。

- AI単独性能: 固定入力に対するAI出力と参照標準の比較。
- 医師単独性能: AIなしの読影・診断。
- 医師+AI性能: AI出力を見た後の診断。
- 盲検化: 読影者が参照標準、臨床情報、AI出力、他読影者結果を知っていたか。
- 読影者背景: 専門科、経験年数、人数、訓練、合議・多数決・最終判定ルール。

### 6. 性能は「点推定」ではなく、不確実性、欠測、未確定、エラーと一緒に出す

STARD-AIは、index test結果と参照標準結果のクロス集計、診断精度推定値と精度、たとえば95%信頼区間を報告するよう求める[2]。未確定結果、欠測、サブグループ差、エラー分析、algorithmic biasとfairness評価の扱いも明示する[2]。

最小限の性能報告は次の組み合わせにする。

- 2×2表、またはスコア分布と参照標準の対応。
- 感度、特異度、PPV、NPV、AUROC、AUPRCなど、研究目的に合う指標。
- 95%信頼区間または同等の不確実性。
- 未確定、判定不能、欠測、除外例の件数と処理方法。
- 事前指定されたサブグループ解析と探索的解析の区別。
- エラー分析: どの症例、どの装置、どの疾患亜型、どの集団で失敗したか。
- fairness評価: 性別、年齢、人種・民族、施設、装置、疾患重症度など、臨床的に意味のある層での性能差。

### 7. STARD-AIと他のAI報告ガイドラインを混同しない

STARD-AIは、AI診断精度研究の報告ガイドラインである。予測モデルの開発・検証ならTRIPOD+AI、ランダム化試験ならCONSORT-AI、試験プロトコルならSPIRIT-AI、医用画像AIの詳細報告ならCLAIM、早期ライブ臨床評価ならDECIDE-AIが補助線になる[6][7][8][9]。

使い分けは次のように考える。

| 研究の主目的 | 主に見るガイドライン |
|---|---|
| AI診断検査の感度・特異度・AUCを参照標準と比べる | STARD-AI |
| 個人の将来リスクや診断確率を予測するモデルを開発・検証する | TRIPOD+AI |
| AI支援を導入した臨床試験の結果を報告する | CONSORT-AI |
| AI介入を含む臨床試験プロトコルを書く | SPIRIT-AI |
| 医用画像AI研究のデータ・モデル・評価を詳細に報告する | CLAIM |
| 小規模なライブ臨床環境でAI意思決定支援を評価する | DECIDE-AI |

## 信頼できるソースの読み方

このテーマでは、一次資料としてSTARD-AI原著と補足チェックリストを最優先する[1][2]。補足表3は、AIでなぜデータ源、アノテーション、装置、前処理、外部評価、fairness、商業的利益、データ・コード公開、監査可能性が追加・修正されたかを説明しており、実際に論文を書く時の根拠になる[3]。

STARD 2015とその解説論文は、AI以前からの診断精度研究の基本を確認するために読む[4][5]。対象者、index test、参照標準、盲検化、欠測、信頼区間、フロー図の考え方は、AIでも変わらない。

関連ガイドラインは「STARD-AIに不足しているから足す」というより、研究デザインが違う時の補助線として読む。たとえば、AIを臨床ワークフローに入れた試験ならCONSORT-AI、予測モデルならTRIPOD+AI、画像AIの細かい報告ならCLAIMが重要になる[6][7][9]。

## 日本語ソースで確認した点

日本語では、2026年4月30日時点でSTARD-AIそのものの公式日本語訳は確認できなかった。J-GLOBALには「人工知能を用いた診断精度研究のためのSTARD-AI報告ガイドライン」として書誌・機械翻訳由来の概要が登録されており、日本語で文献同定する入口にはなるが、チェックリストの実務確認は原著と補足表を見る必要がある[10]。

STARD一般については、日本理学療法学会連合のEBPT用語集が、STARDを診断研究報告の標準化を目的とする声明として説明し、STARD 2015でチェックリストが30項目になったことを紹介している[11]。日本語で診断精度研究の全体像を確認する場合は有用だが、AI特有のデータセット、アノテーション、fairness、監査可能性まではSTARD-AI原著で補う必要がある。

## 限界と未解決問題

- STARD-AIは報告ガイドラインであり、研究デザインの質を自動的に保証しない。チェックリストを満たしていても、参照標準が弱い、外部評価がない、対象者が実装先と違う、閾値を後付けしている研究はありうる。
- AI研究では、データとモデルの商業的制約により、コード・データ・出力ログを完全に公開できない場合がある。STARD-AIは制限の詳細を報告することを求めるが、非公開でも妥当かどうかは別途判断が必要である[2][3]。
- fairness評価は、どの集団を比較するか、何を有害な差とみなすかが臨床文脈に依存する。単にサブグループ別AUCを並べるだけでは、過小診断や過剰介入の害を十分に評価できない。
- AI支援診断では、読影者の学習効果、自動化バイアス、アラート疲れ、ワークフロー遅延が性能に影響する。STARD-AIは診断精度研究の報告には有用だが、ライブ実装後の安全性や人間工学評価にはDECIDE-AIなども併用する。

## 次に学ぶべき概念

- 診断精度研究のPIRD/PICO
- Index testとreference standard
- [[参照標準の選び方]]
- [[decision thresholdの決め方]]
- [[信頼区間と不確実性]]
- [[外部検証とは何か]]
- [[データセットシフト]]
- [[fairnessとbiasの評価]]
- [[AI支援とAI単独の評価差]]
- TRIPOD+AI
- CONSORT-AI / SPIRIT-AI
- CLAIM
- DECIDE-AI

## 関連ノート

- [[CONSORT-AIの使い方]]
- [[DECIDE-AIの使い方]]
- [[PROBAST+AIの使い方]]
- [[SPIRIT-AIの使い方]]
- [[TRIPOD+AIの使い方]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「報告ガイドラインと規制」系の項目に、本ノート「STARD-AIの使い方」を追加候補。
- 既存の「参照標準」「閾値」「外部検証」「fairness」「AI支援」関連ノート群を、STARD-AIの主要報告項目からたどれるハブとして整理する候補。
- 保存先移動候補: `90_未分類・インボックス/` から、将来 `20_評価デザイン/報告ガイドライン/` のようなディレクトリが作られた場合に移動候補。ただし現時点ではユーザー指示がないため移動しない。

## 参考文献

[1] Sounderajah V, Guni A, Liu X, Collins GS, Karthikesalingam A, Markar SR, Golub RM, Denniston AK, Shetty S, Moher D, Bossuyt PM, Darzi A, Ashrafian H; STARD-AI Steering Committee. The STARD-AI reporting guideline for diagnostic accuracy studies using artificial intelligence. *Nature Medicine*. 2025;31:3283-3289. https://doi.org/10.1038/s41591-025-03953-8

[2] Sounderajah V, et al. Supplementary Table 2: Downloadable version of the STARD-AI checklist. 2025. https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-025-03953-8/MediaObjects/41591_2025_3953_MOESM3_ESM.pdf

[3] Sounderajah V, et al. Supplementary Table 3: Rationale for STARD-AI new or modified items. 2025. https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-025-03953-8/MediaObjects/41591_2025_3953_MOESM4_ESM.pdf

[4] Bossuyt PM, Reitsma JB, Bruns DE, et al.; STARD Group. STARD 2015: an updated list of essential items for reporting diagnostic accuracy studies. *BMJ*. 2015;351:h5527. https://doi.org/10.1136/bmj.h5527

[5] Cohen JF, Korevaar DA, Altman DG, et al. STARD 2015 guidelines for reporting diagnostic accuracy studies: explanation and elaboration. *BMJ Open*. 2016;6:e012799. https://doi.org/10.1136/bmjopen-2016-012799

[6] Collins GS, Moons KGM, Dhiman P, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ*. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[7] Liu X, Cruz Rivera S, Moher D, Calvert MJ, Denniston AK; SPIRIT-AI and CONSORT-AI Working Group. Reporting guidelines for clinical trial reports for interventions involving artificial intelligence: the CONSORT-AI extension. *Nature Medicine*. 2020;26:1364-1374. https://doi.org/10.1038/s41591-020-1034-x

[8] Cruz Rivera S, Liu X, Chan AW, Denniston AK, Calvert MJ; SPIRIT-AI and CONSORT-AI Working Group. Guidelines for clinical trial protocols for interventions involving artificial intelligence: the SPIRIT-AI extension. *Nature Medicine*. 2020;26:1351-1363. https://doi.org/10.1038/s41591-020-1037-7

[9] Tejani AS, Klontzas ME, Gatti AA, et al. Checklist for Artificial Intelligence in Medical Imaging (CLAIM): 2024 Update. *Radiology: Artificial Intelligence*. 2024;6(4):e240300. https://doi.org/10.1148/ryai.240300

[10] J-GLOBAL. 人工知能を用いた診断精度研究のためのSTARD-AI報告ガイドライン. 科学技術振興機構. https://jglobal.jst.go.jp/public/202602285341748708

[11] 一般社団法人 日本理学療法学会連合. STARD声明 Standards for Reporting of Diagnostic accuracy. https://www.jspt.or.jp/ebpt_glossary/standards-for-reporting-of-diagnostic-accuracy.html

## 更新ログ

- 2026-04-30: 初版作成。STARD-AI原著、補足チェックリスト、STARD 2015、関連AI報告ガイドライン、日本語ソースを確認。
