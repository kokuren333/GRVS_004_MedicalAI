---
title: "PROBAST+AIの使い方"
description: "予測モデル研究のバイアスリスク、方法論的品質、適用可能性をPROBAST+AIで評価するための実務メモ。"
aliases:
  - "PROBAST+AI"
  - "Prediction model Risk Of Bias ASsessment Tool + AI"
tags:
  - vault/医療AI評価
  - 種類/リサーチノート
research_question: "予測モデル研究のバイアスリスクと適用可能性をどう評価するか。PROBAST+AI BMJ論文と公式資料を確認する。"
source_policy: "PROBAST+AIのBMJ原著、旧PROBAST原著、TRIPOD+AI公式・原著、予測モデル評価の方法論論文、PMDA等の日本語公的資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# PROBAST+AIの使い方

## このノートの問い

予測モデル研究、特に機械学習・AIを使った医療予測モデルについて、「性能が高そうに見える」ことと「信頼して使える」ことをどう分けて評価するかを整理する。中心に置くのは、2025年にBMJで公表されたPROBAST+AIである[1]。このノートでは、PROBAST+AIを、論文査読・系統的レビュー・自施設導入前評価で使うための読み方に寄せてまとめる。

## 先に要点

- PROBAST+AIは、予測モデルを「開発過程の品質」と「性能評価のバイアスリスク」に分けて評価する道具である[1]。旧PROBASTが主に予測モデル研究のバイアスリスクと適用可能性を扱ったのに対し、PROBAST+AIはAI・機械学習モデルを含め、開発と評価をより明確に分ける[1][2]。
- 対象は、診断、予後、スクリーニング、モニタリングなどの臨床予測モデルであり、ロジスティック回帰やCox回帰だけでなく、ランダムフォレスト、勾配ブースティング、深層学習なども含む[1][3]。
- 評価ドメインは、参加者・データソース、予測因子、アウトカム、解析の4つである[1][2]。適用可能性は主に、参加者・データソース、予測因子、アウトカムが自分の問いや導入先と合うかで判断する[1]。
- PROBAST+AIは、性能指標の大小を採点する道具ではない。[[AUROCの意味と限界]]、[[AUPRCの意味と使い所]]、[[calibrationとは何か]]、[[decision curve analysisの基礎]]などを読みつつ、その性能推定が歪んでいないかを評価する道具である[1][4]。
- AIモデルでは、[[データリークの検出]]、[[過学習と楽観バイアス]]、[[データセットシフト]]、[[サブグループ評価]]、[[fairnessとbiasの評価]]がPROBAST+AIの実務上の焦点になる[1][5]。
- 日本語資料では、PROBAST+AIそのものの日本語公式解説は見つけにくい。一方、PMDAはAIを活用したプログラム医療機器について、MLのバイアス、市販後学習、評価データの再利用、国内外規制・安全規格の動向を検討対象としており、PROBAST+AIで評価した「研究としての信頼性」と、薬事・導入判断上の「安全性・有効性評価」を接続して読む必要がある[8][9]。

## 背景

医療AIの論文では、AUROCやaccuracyが高いだけで、開発データへの過剰適合、施設間差、ラベル品質、アウトカム定義、評価データの独立性、欠測処理、閾値設定、臨床有用性が十分に確認されていないことがある。旧PROBASTは、予測モデル研究を参加者、予測因子、アウトカム、解析の4ドメインで評価し、研究設計・実施・解析の欠点が予測性能の推定を系統的に歪めるかを見るために作られた[2]。

PROBAST+AIは、この枠組みをAI・機械学習の普及後の状況に合わせて更新したものである。BMJ論文によれば、PROBAST+AIは「モデル開発」と「モデル評価」の2部構成で、開発では品質と適用可能性、評価ではバイアスリスクと適用可能性を扱う[1]。これは、良い開発プロセスで作られたモデルでも、性能評価が不適切なら導入判断を誤る、という分離を明確にするためである。

## 基本概念

**予測モデル**  
複数の予測因子を組み合わせ、個人について疾患の存在、将来イベント、悪化、治療反応などの確率または分類を出すモデルを指す[2][3]。診断AIと予後予測AIは近いが、アウトカム時点、対象集団、評価指標の読み方が異なるため、[[診断AIと予測AIの評価の違い]]も併読するとよい。

**バイアスリスク**  
ここでは、研究設計・データ収集・アウトカム測定・解析・性能評価の欠陥により、モデル性能の推定が系統的に歪むリスクを指す[2]。例として、開発データと評価データの混入、ハイパーパラメータ調整に使ったデータで最終性能を報告すること、アウトカム測定が予測因子を知った後に行われること、欠測を都合よく除外することがある。

**適用可能性**  
論文の対象者、医療環境、予測因子、アウトカムが、自分のレビュークエスチョンまたは導入先と合っているかを指す[1][2]。外部検証で成績が良くても、対象年齢、疾患スペクトラム、検査機器、ワークフロー、治療標準が違えば、[[外部検証とは何か]]だけでは十分ではなく、[[施設間差と医療AI性能]]や[[データセットシフト]]の観点が必要になる。

**品質とバイアスリスクの違い**  
PROBAST+AIでは、モデル開発の「品質」と、モデル評価から得た性能推定の「バイアスリスク」を区別する[1]。たとえば、開発時にデータ管理、特徴量設計、ラベル付け、モデル選択、透明性がよく整っていることは品質評価に関係する。一方、報告されたAUROCやcalibration slopeが真の臨床性能を過大評価していないかは、性能評価のバイアスリスクである。

## 主要論点

### 1. まず評価目的を固定する

PROBAST+AIを使う前に、評価者自身の問いを固定する。たとえば「救急外来で敗血症悪化を6時間以内に予測するモデルを導入してよいか」と、「論文中のモデル開発研究が方法論的に信頼できるか」は別の問いである。前者では適用可能性と臨床ワークフローが重く、後者では研究設計と解析の妥当性が重い[1]。

### 2. モデル開発とモデル評価を分ける

PROBAST+AIでは、モデル開発では16の標的化されたシグナリング質問を用いて品質と適用可能性を評価し、モデル評価では18のシグナリング質問を用いてバイアスリスクと適用可能性を評価する[1]。実務では、論文を読んだら次のように分けてメモする。

| 見る対象 | 主な問い | 典型的な赤信号 |
|---|---|---|
| 開発 | データ、予測因子、アウトカム、解析計画は妥当か | 事前計画なし、ラベル定義が曖昧、特徴量選択がアウトカム情報に依存、サンプルサイズ不足 |
| 評価 | 報告性能は過大評価されていないか | 評価データが独立していない、閾値を後付け最適化、校正未評価、信頼区間なし、サブグループ未確認 |
| 適用可能性 | 自分の対象・施設・用途に合うか | 対象集団が違う、予測因子が現場で取れない、アウトカムが臨床意思決定とずれる |

### 3. 性能評価は「内部」「外部」「見かけ」を区別する

PROBAST+AIは、見かけの性能、内部検証、外部検証を区別する[1]。開発に使った同じデータでの性能は楽観的になりやすい。交差検証やブートストラップは[[内部検証と外部検証の違い]]を埋めるものではなく、施設・時期・患者構成が違うデータでの[[prospective validationの必要性]]や[[地理的外部検証]]、[[時間的外部検証]]が必要になる場合が多い[4][6]。

### 4. AIらしい問題を「解析ドメイン」だけに押し込めない

AIモデルのリスクは解析だけでなく、全ドメインに分散する。参加者・データソースでは、代表性、施設差、収集過程、データセットシフトを見る。予測因子では、入力特徴量が臨床現場で同じ品質で得られるか、リークした変数が混ざっていないかを見る。アウトカムでは、参照標準、観察期間、ラベル付け者、医師の介入による循環を確認する。解析では、サンプルサイズ、チューニング、欠測、過学習、校正、閾値、臨床有用性、サブグループ性能を見る[1][5]。

### 5. 公平性・algorithmic biasは追加項目ではなく横断観点

PROBAST+AIは、fairnessとalgorithmic biasを強調し、4ドメインのシグナリング質問全体に埋め込む[1]。性別、年齢、人種・民族、社会経済状況、地域、施設、デバイス、言語、障害などで性能や害が偏る可能性を、評価データの構成とサブグループ性能から確認する。これは単に「サブグループAUROCを出す」だけではなく、誤分類の害、閾値、治療アクセス、アウトカム観測の偏りまで含む。

### 6. TRIPOD+AIは報告、PROBAST+AIは評価

TRIPOD+AIは、予測モデル研究を完全・正確・透明に報告するための27項目チェックリストであり、TRIPOD 2015を置き換えるものとされる[3][7]。一方、PROBAST+AIは報告が十分かどうかだけでなく、研究の品質、バイアスリスク、適用可能性を評価する。実務では、TRIPOD+AIで「報告されているか」を確認し、PROBAST+AIで「信じてよいか」を判断する。

## 信頼できるソースの読み方

このテーマでは、一次資料としてBMJのPROBAST+AI原著を最優先する[1]。旧PROBASTの概念を確認するにはAnnals of Internal Medicineの原著を読む[2]。報告ガイドラインとの違いを押さえるために、BMJのTRIPOD+AI原著とEQUATOR NetworkまたはTRIPOD公式サイトを併用する[3][7]。

方法論の補助資料としては、予測モデル性能の系統的レビュー・メタ分析のガイド、PROBAST利用経験をまとめたレビュー、外部検証や過学習に関する方法論論文が有用である[4][5][6]。ただし、PROBAST+AIの具体的な判定項目は更新されたBMJ論文と補足資料を優先し、古いPROBAST解説だけでAIモデルを評価し切ったつもりにならない。

国内導入・薬事の文脈では、PMDAのAIを活用したプログラム医療機器専門部会と関連通知を確認する[8][9]。これらはPROBAST+AIの代替ではなく、日本でAI医療機器やSaMDを評価・運用する際の制度的背景を補う資料である。

## 日本語ソースで確認した点

PMDAは、AIを活用した医療機器プログラムについて、国内外の規制や安全規格の動向、MLにおけるバイアス、市販後学習時の評価データ再利用、物理モデル・シミュレーションによる学習データ構築、臨床情報データベースなどを専門部会で検討している[8]。これは、PROBAST+AIが扱うバイアスリスク・適用可能性と、薬事・市販後管理の論点が接続することを示す。

PMDA関連の日本語総説では、AIを用いたプログラム医療機器がPMDA審査を経て薬事承認を取得している状況や、診断支援を中心とするAI医療機器の研究開発・審査の現状が整理されている[10]。ただし、これはPROBAST+AIの日本語解説ではないため、研究論文の批判的吟味にはBMJ原著を直接確認する必要がある。

PMDAのプログラム医療機器関連通知一覧には、AIを用いた診断・治療等支援プログラムと医師法第17条の関係、医療デジタルデータのAI研究開発等への利活用ガイドラインなどが掲載されている[9]。研究評価ノートとしては、これらを「日本での運用・制度的前提」として扱い、PROBAST+AIの方法論的判定と混同しない。

## 限界と未解決問題

PROBAST+AIは、モデルの臨床導入を自動的に許可・不許可にする道具ではない。たとえば低バイアスリスクの外部検証研究があっても、費用、ワークフロー、説明責任、患者受容性、医療安全、保険償還、法規制、市販後監視は別途評価が必要である。

また、PROBAST+AIは評価者の判断を構造化する道具であり、判断のばらつきを完全には消さない。旧PROBASTの利用研究では、多くの予測モデル研究が高いバイアスリスクと評価され、評価者間一致や合意形成の難しさも問題になっている[5]。したがって、単独評価よりも、少なくとも2名で独立評価し、根拠を表形式で残す方がよい。

AIモデルでは、モデル更新、継続学習、基盤モデル・大規模言語モデル、施設内カスタマイズ、ヒューマンAIチームとしての評価など、PROBAST+AIだけでは足りない論点も残る。特に、出力が診療行為にどう影響するかは、[[AI支援とAI単独の評価差]]や[[clinical utilityとは何か]]と接続して検討する必要がある。

## 次に学ぶべき概念

- TRIPOD+AI
- PROBAST 2019
- シグナリング質問
- バイアスリスク
- 適用可能性
- 外部検証
- calibration
- decision curve analysis
- algorithmic bias
- サブグループ性能
- データセットシフト
- SaMD

## 関連ノート

- [[CONSORT-AIの使い方]]
- [[DECIDE-AIの使い方]]
- [[SPIRIT-AIの使い方]]
- [[STARD-AIの使い方]]
- [[TRIPOD+AIの使い方]]

## MOC更新候補

- `MOC｜医療AI評価.md` の「報告ガイドラインと規制」または「バイアス・公平性・サブグループ評価」周辺に、本ノート「PROBAST+AIの使い方」を追加候補とする。
- 既存ノート群との接続では、`医療AI評価の全体像`、`外部検証とは何か`、`過学習と楽観バイアス`、`fairnessとbiasの評価`、`clinical utilityとは何か` の近くに置くと読み順が作りやすい。
- 共有MOCファイルはこのジョブでは編集しない。

## 参考文献

[1] Moons KGM, Damen JAA, Kaul T, Hooft L, Andaur Navarro C, Dhiman P, et al. PROBAST+AI: an updated quality, risk of bias, and applicability assessment tool for prediction models using regression or artificial intelligence methods. BMJ. 2025;388:e082505. https://doi.org/10.1136/bmj-2024-082505

[2] Wolff RF, Moons KGM, Riley RD, Whiting PF, Westwood M, Collins GS, et al. PROBAST: A Tool to Assess the Risk of Bias and Applicability of Prediction Model Studies. Ann Intern Med. 2019;170(1):51-58. https://doi.org/10.7326/M18-1376

[3] Collins GS, Moons KGM, Dhiman P, Riley RD, Beam AL, Van Calster B, et al. TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. BMJ. 2024;385:e078378. https://doi.org/10.1136/bmj-2023-078378

[4] Debray TPA, Damen JAAG, Snell KIE, Ensor J, Hooft L, Reitsma JB, et al. A guide to systematic review and meta-analysis of prediction model performance. BMJ. 2017;356:i6460. https://doi.org/10.1136/bmj.i6460

[5] Andaur Navarro CL, Damen JAA, Takada T, Nijman SWJ, Dhiman P, Ma J, et al. Appraising prediction research: a guide and meta-review on bias and applicability assessment using the Prediction model Risk Of Bias ASsessment Tool (PROBAST). Nephrology. 2021;26(12):939-947. https://doi.org/10.1111/nep.13913

[6] Steyerberg EW, Harrell FE Jr. Prediction models need appropriate internal, internal-external, and external validation. J Clin Epidemiol. 2016;69:245-247. https://doi.org/10.1016/j.jclinepi.2015.04.005

[7] EQUATOR Network. TRIPOD + AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. Record last updated January 10, 2025. https://www.equator-network.org/reporting-guidelines/tripod-statement/

[8] 独立行政法人医薬品医療機器総合機構（PMDA）. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[9] 独立行政法人医薬品医療機器総合機構（PMDA）. プログラム医療機器関連通知. https://www.pmda.go.jp/review-services/drug-reviews/about-reviews/devices/0053.html

[10] 内田大輔, 河原﨑秀一, 伊熊睦博. 人工知能（artificial intelligence；AI）を用いたプログラム医療機器：独立行政法人医薬品医療機器総合機構（Pharmaceuticals and Medical Devices Agency；PMDA）の視点から. Gastroenterological Endoscopy. 2021;63(11):2297-2307. https://doi.org/10.11280/gee.63.2297

## 更新ログ

- 2026-04-30: 初版作成。PROBAST+AI BMJ論文、旧PROBAST、TRIPOD+AI、PMDA資料を確認し、既存ノートへのリンク候補とMOC更新候補を整理した。
