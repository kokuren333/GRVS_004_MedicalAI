---
title: "workflow impactの評価"
description: "AIが診療時間、アラート負荷、検査数、紹介数、スタッフ作業に与える影響を、DECIDE-AI、臨床意思決定支援、医療経済評価の観点から整理する。"
aliases:
  - "workflow impact"
  - "ワークフロー影響評価"
  - "医療AIの業務影響評価"
tags:
  - vault/医療AI評価
  - 種別/リサーチノート
  - 医療AI評価/実装評価
research_question: "AIが診療時間、アラート負荷、検査数、紹介数、スタッフ作業に与える影響を、どの指標と研究設計で評価すべきか。"
source_policy: "DECIDE-AIとCONSORT-AIをAI臨床評価の中核資料、AHRQとCDSSレビューを臨床意思決定支援の実装・アラート負荷資料、NICE ESFとCHEERS 2022を経済・資源影響評価資料、日本語資料はPMDAと厚生労働省の公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# workflow impactの評価

## このノートの問い

AIを導入したとき、診療が「正確になるか」だけでなく、診療時間、アラート負荷、検査数、紹介数、スタッフ作業、説明負担、管理業務がどう変わるかをどう評価するか。ここでは、AIを臨床意思決定支援として扱い、DECIDE-AI、CONSORT-AI、CDSS研究、NICE/CHEERSの医療経済評価、日本のPMDA・厚生労働省資料を使って、workflow impactを評価項目に落とし込む。

## 先に要点

- workflow impactは「医療者が楽になったか」だけではない。AIが誰に、いつ、どの情報を、どの形式で提示し、どの診療行動を変えたかを、診療時間、アラート、検査、紹介、説明、記録、フォローアップ、管理作業まで含めて測る必要がある[1][3]。
- DECIDE-AIは、AI意思決定支援をアルゴリズム単体ではなく、ユーザー、導入環境、human factors、臨床ワークフローとの相互作用を含む複合介入として報告する枠組みである[1]。
- CONSORT-AIは、AI介入の使用方法、入力・出力、人間とAIの相互作用、エラー解析を臨床試験報告に含めるよう求める。workflow impactの評価でも、AI出力がどの意思決定に使われたかを曖昧にしないことが重要である[2]。
- eCDSのスコーピングレビューでは、ワークロードや診療時間への影響は多くの研究で主目的ではなく、客観的な時間測定よりも主観的報告が多かった。AIでも、時間短縮を主張するならタイムスタンプ、観察、ログ、業務量データを設計時から集めるべきである[4]。
- アラート型AIでは、偽陽性そのものよりも、割り込み頻度、低価値アラート、上書き率、上書きの妥当性、重要アラートの見落としが問題になる[5][6]。
- 検査数・紹介数が増えることは、早期発見という利益にも、過剰診断・過剰検査・医療資源圧迫という害にもなり得る。[[clinical utilityとは何か]]や[[decision curve analysisの基礎]]と接続して読む必要がある。
- 経済評価では、AI利用料だけでなく、導入教育、EHR連携、保守、監視、説明時間、追加検査、紹介、再診、スタッフ作業の増減を資源使用量として扱う。NICE ESFとCHEERS 2022は、この種の費用・結果の透明な報告に使える[7][8]。

## 背景

医療AIの評価は、AUROC、感度、特異度、PPV、NPV、calibrationなどの性能指標から始まる。しかし臨床現場での価値は、AIの出力が診療の流れに入った後に決まる。AIが陽性表示を増やせば、追加検査、専門医紹介、患者説明、記録、フォローアップ、保険・事務処理が増える可能性がある。逆に、AIが陰性例を安全に除外できれば、読影・診察・トリアージ・問い合わせ対応を減らせる可能性がある。

この差を測るのがworkflow impactの評価である。DECIDE-AIは、AIベースの意思決定支援システムを「live clinical setting」で早期評価する際に、実際の臨床性能、安全性、human factors、実装環境を報告する必要を強調している[1]。つまり、AIの性能表だけでは、現場で診療時間が伸びたのか、アラート疲労が増えたのか、検査・紹介が増えたのか、スタッフ作業が減ったのかは分からない。

## 基本概念

**workflow impact**  
AI導入によって、臨床業務の順序、時間、担当者、認知負荷、情報入力、確認作業、患者説明、検査・紹介・処方などの下流行動が変わること。患者アウトカムの前段階にある「プロセスアウトカム」として扱う。

**アラート負荷**  
単位時間、患者、オーダー、診療セッションあたりのアラート件数、割り込み型アラートの割合、上書き率、上書き理由、上書きの妥当性、アラート確認に要した時間、重要アラート見落としを含む負荷。CDSS研究では、alert overload、alert content、specificity/sensitivity、timing、presentation、delay、workloadなどがワークフロー適合性に関わる要因として整理されている[5]。

**下流利用量**  
AI出力の後に増減する検査数、画像数、採血数、専門医紹介、救急受診、入院、再診、電話・メッセージ対応、追加説明、カンファレンス、保険・事務処理など。[[偽陽性が危険な医療AI]]で扱うように、低有病率集団で陽性表示が増えると、真陽性より偽陽性由来の作業が多くなることがある。

**スタッフ作業**  
医師だけでなく、看護師、薬剤師、検査技師、放射線技師、医療事務、予約担当、品質管理担当、AI監視担当に移る作業を含む。医師時間が減っても、別職種の確認・説明・調整が増えれば、施設全体のworkflow impactは改善とは限らない。

**資源影響と経済評価**  
費用だけでなく、時間、人員、設備、検査枠、専門外来枠、保守、再学習、性能監視、インシデント対応などの資源使用量を測る。NICE ESFはデジタルヘルス技術の臨床的・経済的評価に使う標準化された枠組みを示し、CHEERS 2022は経済評価の比較対象、視点、資源、費用、結果を透明に報告するための指針である[7][8]。

## 主要論点

### 1. まず「AIが変える行動」を特定する

workflow impact評価の出発点は、AIが何を表示するかではなく、その表示で誰の行動が変わるかである。AHRQのCDS Five Rights modelは、適切な情報を、適切な人に、適切な形式で、適切なチャネルを通じ、ワークフロー上の適切なタイミングで届けることを重視する[3]。AI評価でも同じで、次の問いを先に固定する。

- 誰がAIを見るのか。医師、看護師、薬剤師、技師、事務、患者のどれか。
- いつ見るのか。診察前、診察中、オーダー時、読影時、退院時、フォローアップ時のどれか。
- 何を変えるのか。検査、紹介、処方、説明、優先順位、記録、経過観察、何もしない判断のどれか。
- 陽性、陰性、不確実、入力不足、エラー時に、それぞれ何が起きるのか。

この行動地図がないと、診療時間や検査数が変わっても、AIの効果なのか、導入教育、施設方針、症例構成、診療報酬、季節変動の効果なのかが分からない。

### 2. 診療時間は平均だけでなく分布と作業内訳を見る

AI導入で「平均診療時間が1分短縮」しても、外れ値が増えたり、看護師の電話対応が増えたりすれば、現場の負担は悪化することがある。eCDSのレビューでは、ワークロード影響を扱う研究はあっても、多くは主観的認識で、客観的な診療時間やツール操作時間の測定は限られていた[4]。AI評価では、少なくとも次を分けて測る。

| 項目 | 例 |
|---|---|
| 診療前作業 | AI結果確認、患者リスト確認、優先順位付け |
| 診療中作業 | AI説明、追加問診、意思決定、同意取得 |
| 診療後作業 | 記録、紹介状、検査予約、患者連絡 |
| チーム作業 | 看護師説明、薬剤師確認、技師再撮影、事務調整 |
| システム作業 | 入力修正、ログ確認、エラー報告、再処理 |

単純な平均時間だけでなく、中央値、四分位範囲、診療枠超過率、待ち時間、時間外作業、職種別作業時間を出すと、実装上の影響が読みやすい。

### 3. アラート負荷は「件数」より「有用な割り込み率」を見る

アラート件数の削減だけを目標にすると、必要な警告まで抑制する危険がある。逆に、高感度を狙って低価値アラートを増やすと、重要アラートの信頼性が下がる。CDSSアラートの系統的レビューでは、アラート適合性には、alert overload、内容、特異度・感度、提示タイミング、遅延、ワークロード、トレーニングなどが関わる[5]。また、反復アラートや作業複雑性は応答低下と関係し、alert fatigueを評価するには単なる上書き率だけでなく、時間経過、医師ごとの曝露量、反復性を追う必要がある[6]。

評価指標の候補は次の通り。

| 領域 | 指標 |
|---|---|
| 量 | 100診療あたりアラート数、100オーダーあたりアラート数、割り込み型アラート率 |
| 質 | 真に臨床対応が必要だったアラート割合、重症度別アラート割合 |
| 応答 | 受諾率、上書き率、上書き理由、上書きの妥当性 |
| 負荷 | アラート確認時間、診療中断回数、同一患者での反復アラート |
| 安全 | 重要アラート見落とし、有害事象、ニアミス、遅延対応 |

AIアラートは、[[decision thresholdの決め方]]と密接に関係する。閾値を下げるほど感度は上がりやすいが、偽陽性、アラート数、追加検査、説明作業が増える。したがって、閾値評価では性能指標と同時にworkflow指標を出す必要がある。

### 4. 検査数・紹介数は「増えた/減った」だけで解釈しない

AI導入後に検査数が増えた場合、それは見逃し防止かもしれないし、過剰検査かもしれない。紹介数が減った場合、それは効率化かもしれないし、必要な専門医介入の抑制かもしれない。したがって、下流利用量は患者アウトカムや妥当性と組み合わせる。

最低限、次を同時に見る。

- AI陽性あたり追加検査数
- 真陽性1件を得るための追加検査数
- 偽陽性1件あたり追加作業量
- 専門医紹介率と紹介妥当性
- 緊急紹介、通常紹介、経過観察の内訳
- 検査待ち時間、専門外来待ち時間
- 有害事象、見逃し、診断遅延

この読み方は[[clinical utilityとは何か]]と同じで、検査や紹介というプロセス変化が患者利益につながるかを問う。[[decision curve analysisの基礎]]で扱うnet benefitも、偽陽性の害を重み付けする点でworkflow impactと相性がよい。

### 5. スタッフ作業は職種別に測る

AIが医師の判断を補助する場合でも、現場では作業が別職種へ移ることがある。例えば、AI陽性者への電話、再検査予約、説明文書の準備、画像再撮影、薬剤確認、AI出力の品質チェック、問い合わせ対応は、医師以外の職種に発生しやすい。

評価では、職種別に次を記録する。

- 新規に発生した作業
- 減った作業
- 誰から誰へ移った作業
- 1件あたり所要時間
- 作業のピーク時間帯
- 必要な訓練、資格、監督
- エラー時の対応者とエスカレーション経路

DECIDE-AIがhuman factorsと実装環境を重視する理由はここにある。AIは「モデル」ではなく、使う人、表示、訓練、責任分界、現場の制約を含む介入として評価されるべきである[1]。

### 6. 医療経済ではAI利用料より下流コストが大きいことがある

AIの費用評価では、ソフトウェア利用料だけを見ると過小評価になる。NICE ESFは、デジタルヘルス技術の採用判断に臨床的・経済的証拠を求める枠組みであり、技術が医療システムに便益をもたらすかを一貫して評価する目的を持つ[7]。CHEERS 2022は、比較対象、評価視点、時間範囲、資源使用量、費用、アウトカム、仮定、不確実性を透明に報告するための指針である[8]。

workflow impactを経済評価へ接続するなら、少なくとも以下を資源使用量として扱う。

| 区分 | 資源使用量の例 |
|---|---|
| 導入 | EHR連携、端末、初期設定、職員教育、マニュアル作成 |
| 運用 | ライセンス、保守、監視、問い合わせ、バージョン管理 |
| 臨床 | 検査、紹介、再診、処方変更、入院、救急受診 |
| 作業 | 医師時間、看護師時間、薬剤師時間、技師時間、事務時間 |
| 安全 | インシデント対応、監査、患者説明、苦情対応 |
| 廃止・更新 | モデル更新、閾値変更、再検証、旧システム停止 |

## 信頼できるソースの読み方

このテーマでは、ソースの役割を分けて読む。

| 知りたいこと | 優先ソース | 読むポイント |
|---|---|---|
| AI早期臨床評価で何を報告するか | DECIDE-AI | live evaluation、human factors、workflow integration、導入環境 |
| AI臨床試験で何を報告するか | CONSORT-AI | AI介入、入力・出力、human-AI interaction、エラー解析 |
| CDSとしていつ誰に出すべきか | AHRQ CDS Five Rights | 情報、人、形式、チャネル、タイミング |
| 診療時間・作業量の既存エビデンス | eCDSスコーピングレビュー | 客観的測定が少ない点、主観的負担との区別 |
| アラート負荷 | CDSSアラートレビュー、alert fatigue研究 | 件数、上書き率、妥当性、反復曝露、タイミング |
| 経済・資源影響 | NICE ESF、CHEERS 2022 | 比較対象、費用範囲、資源使用量、時間範囲、不確実性 |
| 日本での規制・責任 | PMDA、厚生労働省資料 | SaMD該当性、承認審査、医師の最終判断責任 |

注意すべきは、性能評価論文だけではworkflow impactをほとんど読めないことである。AIの感度やAUROCが高くても、診療時間、アラート負荷、紹介数、スタッフ作業は別に測定しない限り分からない。

## 日本語ソースで確認した点

PMDAのプログラム医療機器ページでは、疾病の診断・治療等を目的とした単体プログラムも医療機器規制の対象となり得ること、プログラム医療機器の承認審査、相談、評価指標、関連通知、SaMD審査ポイントなどが整理されている[9]。workflow impact評価は承認審査そのものの代替ではないが、導入後の安全性、有効性、使用実態、下流影響を考えるうえで、SaMDとしての位置づけと切り離せない。

厚生労働省の資料では、AIを用いた診断・治療等の支援プログラムを利用して診療する場合でも、診断・治療等を行う主体は医師であり、医師が最終判断責任を負うと整理されている[10]。これはworkflow impact評価にとって重要である。AIが「支援ツール」である以上、評価対象はAI単独の出力ではなく、医師・スタッフがAI出力を受けてどう判断し、どの作業を増減させ、どの責任分界で運用したかになる。

日本語では、DECIDE-AIやCDSS workflow impactに対応する包括的な公式評価枠組みは英語資料ほど見つからなかった。そのため、日本語ソースは規制・責任・SaMD該当性の確認に使い、ワークロード、アラート負荷、経済評価の具体的指標は英語の査読論文・国際資料で補った。

## 限界と未解決問題

- workflow impactは施設依存性が強い。同じAIでも、EHR連携、外来枠、専門医アクセス、看護師権限、診療報酬、患者層で影響が変わる。
- 診療時間短縮が患者アウトカム改善を意味するとは限らない。説明時間が減り、患者理解や共同意思決定が悪化する可能性がある。
- アラート上書き率は単純に低いほど良いとは限らない。低価値アラートを適切に上書きしている場合もあるため、上書きの妥当性が必要である。
- 検査数・紹介数の増減は、疾患見逃し、過剰検査、アクセス格差、施設収益、待機時間に複数方向の影響を持つ。
- 生成AI型の記録支援や患者対応AIでは、診療時間よりも記録品質、訂正作業、説明責任、情報漏えいリスク、監査負荷が主要なworkflow impactになる場合がある。
- 導入直後の学習曲線と、慣れた後の運用負荷は異なる。早期評価、定着後評価、市販後監視を分ける必要がある。

## 次に学ぶべき概念

- clinical utility
- clinical impact study
- implementation science
- human factors evaluation
- usability engineering
- alert fatigue
- automation bias
- decision threshold
- decision curve analysis
- net benefit
- time-motion study
- stepped-wedge trial
- interrupted time series
- health economic evaluation
- budget impact analysis
- cost-consequence analysis
- SaMD post-market surveillance

## 関連ノート

- [[サブグループ評価]]
- [[モデル更新の評価]]
- [[ラベル品質の評価]]
- [[医療経済評価]]
- [[患者アウトカム評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「臨床有用性と患者アウトカム」または「実装後監視とモデル更新」付近に、本ノート `[[workflow impactの評価]]` を追加する候補。
- 「閾値設定と臨床意思決定」から `[[decision thresholdの決め方]]`、`[[decision curve analysisの基礎]]`、本ノートへ進む学習導線を作る候補。
- 「報告ガイドラインと規制」配下に、今後の候補として「DECIDE-AIの読み方」「CONSORT-AIの読み方」「SaMDの市販後性能監視」を置く候補。

## 参考文献

[1] Vasey B, Nagendran M, Campbell B, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. *Nature Medicine*. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[2] Liu X, Cruz Rivera S, Moher D, Calvert MJ, Denniston AK, SPIRIT-AI and CONSORT-AI Working Group. Reporting guidelines for clinical trial reports for interventions involving artificial intelligence: the CONSORT-AI extension. *Nature Medicine*. 2020;26:1364-1374. https://doi.org/10.1038/s41591-020-1034-x

[3] Agency for Healthcare Research and Quality. The Clinical Decision Support Five Rights Model. https://www.ahrq.gov/ncepcr/reports/primary-care-research/results.html

[4] Fletcher E, Burns A, Wiering B, et al. Workload and workflow implications associated with the use of electronic clinical decision support tools used by health professionals in general practice: a scoping review. *BMC Primary Care*. 2023;24:23. https://doi.org/10.1186/s12875-023-01973-2

[5] Olakotan OO, Yusof MM. The appropriateness of clinical decision support systems alerts in supporting clinical workflows: A systematic review. *Health Informatics Journal*. 2021;27(2). https://doi.org/10.1177/14604582211007536

[6] Ancker JS, Edwards A, Nosal S, Hauser D, Mauer E, Kaushal R. Effects of workload, work complexity, and repeated alerts on alert fatigue in a clinical decision support system. *BMC Medical Informatics and Decision Making*. 2017;17:36. https://doi.org/10.1186/s12911-017-0430-8

[7] National Institute for Health and Care Excellence. Evidence standards framework for digital health technologies. https://www.nice.org.uk/what-nice-does/digital-health/evidence-standards-framework-esf-for-digital-health-technologies

[8] Husereau D, Drummond M, Augustovski F, et al. Consolidated Health Economic Evaluation Reporting Standards 2022 (CHEERS 2022) statement: updated reporting guidance for health economic evaluations. *BMC Medicine*. 2022;20:23. https://doi.org/10.1186/s12916-021-02204-0

[9] 独立行政法人 医薬品医療機器総合機構. プログラム医療機器. https://www.pmda.go.jp/review-services/drug-reviews/about-reviews/devices/0048.html

[10] 厚生労働省. AIを用いた診断、治療等の支援を行うプログラムの利用と医師法第17条の規定との関係について. https://www.mhlw.go.jp/content/10601000/000468141.pdf

## 更新ログ

- 2026-04-30: 初版作成。DECIDE-AI、CONSORT-AI、AHRQ CDS、eCDSワークロード、CDSSアラート、NICE ESF、CHEERS 2022、PMDA、厚生労働省資料を確認し、workflow impact評価の指標と読み方を整理した。
