---
title: "human factors評価"
description: "医師がAI出力をどう理解し、過信・不信・自動化バイアスを起こすかを、FDA human factors、DECIDE-AI、臨床意思決定支援資料から評価するためのノート。"
aliases:
  - "human factors評価"
  - "医療AIのヒューマンファクター評価"
tags:
  - vault/医療AI評価
  - 種別/リサーチノート
research_question: "医師がAI出力をどう理解し、過信・不信・自動化バイアスを起こすかをどう評価するか。"
source_policy: "FDA human factors/CDS/透明性資料、DECIDE-AI、automation biasのレビューと臨床AI支援研究、日本のPMDA・厚労省ユーザビリティ資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# human factors評価

## このノートの問い

医療AIのhuman factors評価では、AIモデル単体の性能ではなく、医師がAI出力をどのように読み、疑い、採用し、無視し、最終判断に組み込むかを評価する。特に、正しいAI助言を適切に使えるか、誤ったAI助言に引きずられないか、AIが沈黙した時に必要な追加確認を怠らないか、過信と不信のどちらにも偏らないかが中心になる。

## 先に要点

- FDAのhuman factors/usability engineeringは、意図したユーザー・用途・使用環境で医療機器を安全かつ有効に使えるよう、使用エラーとそれに伴う害を減らす設計・評価プロセスとして位置づけられる[1]。
- 医療AIでは「モデルが正しいか」だけでは不十分で、医師・AI・ワークフローのチーム性能、ユーザー理解、説明のタイミング、アラート設計、責任分担を評価対象にする必要がある[3][4]。
- 自動化バイアスは、誤ったAI助言を採用する commission error と、AIが促さないため必要行動を取らない omission error として現れる[5]。
- 過信だけでなく不信も問題である。正しいAI助言を無視すれば改善機会を失い、誤ったAI助言を採用すれば害が出るため、評価では「適切な依存」を測る[7][8]。
- FDAのCDSガイダンスは、臨床意思決定支援ソフトウェアのうち、どの機能が医療機器規制対象になり得るかを整理している。AI出力の根拠を医療者が独立してレビューできるかは、規制上・設計上の重要な分岐点になる[2]。
- 日本でも、医療機器のユーザビリティについてJIS T 62366-1:2022への適合確認体制が求められ、AIを活用したプログラム医療機器では国内外規制、バイアス、市販後学習、評価データ再利用などが検討課題にされている[9][10]。

## 背景

医療AI評価は、従来はAUROC、感度、特異度、calibration、外部検証など、モデル出力と正解ラベルの関係を中心に語られやすい。しかし実運用では、AI出力は医師の注意、診断仮説、追加検査、患者説明、記録、紹介、治療開始の判断に介入する。したがって、同じ性能のAIでも、表示方法、説明粒度、アラート頻度、ワークフロー上の位置、訓練、責任分担によって臨床影響が変わる。

DECIDE-AIは、AI意思決定支援システムの早期・小規模なライブ臨床評価で、AIシステム、ユーザー、実装環境、ワークフロー、安全性、human factorsを報告すべき対象に含める[4]。これは、[[医療AI評価の全体像]]で扱う性能評価を、実際の医師行動と臨床ワークフローへ接続する段階の評価である。

## 基本概念

human factors評価は、ユーザーが意図通りに操作できるかを確認するだけではない。医療AIでは、次のような認知・行動を観察対象にする。

- 理解: AIが何を入力に使い、何を出力し、どの患者・状況に適用できると医師が理解しているか。
- 信頼較正: AIの得意・不得意に応じて、依存度を調整できるか。
- 過信: 誤ったAI出力を、十分な確認なしに採用するか。
- 不信: 正しいAI出力を、理由なく無視するか。
- 自動化バイアス: AI助言があるため自分の探索や確認を省略するか、AIが警告しないため異常を見落とすか[5]。
- アラート疲労: 頻繁・低精度の通知により、重要な警告まで無視されるか。
- ワークフロー適合: AI出力が、判断前に必要な情報として届くか、判断後の飾りとして届くか。

評価指標としては、AI使用前後の正答率だけでなく、AIが正しいケースと誤るケースを分ける。例えば、初期判断が正しくAI助言が誤りのケースでAIに変更した割合を過信、初期判断が誤りでAI助言が正しいケースで変更しなかった割合を不信として扱える。この整理は「AI依存」そのものではなく「適切な依存」を測るために重要である[8]。

## 主要論点

### 1. FDA human factorsは「使用エラーによる害」を評価する枠組みである

FDAのhuman factors guidanceは、医療機器を意図したユーザー、用途、使用環境で安全・有効に使える可能性を高めるためのプロセスとして、人間工学・ユーザビリティ評価を求める[1]。AI-CDSに当てはめると、危険な使用エラーは「ボタンを押し間違える」だけではない。AI出力の意味を取り違える、対象外患者へ使う、確率を診断確定のように読む、説明不能な推奨を過信する、通知がないことを安全と誤解する、といった認知上の使用エラーが中心になる。

そのため、形成的評価ではプロトタイプを使ったthink-aloud、シナリオベースの模擬診療、時間制約下の判断、例外症例への反応を観察する。総括的評価では、想定ユーザーに近い医師が、訓練後に、代表的・高リスクなタスクを安全に完了できるかを確認する。

### 2. CDSの規制上の分岐は「独立レビュー可能性」と関係する

FDAのClinical Decision Support Softwareガイダンスは、21st Century Cures Actに基づき、一定のCDSソフトウェア機能が医療機器定義から除外され得る条件を整理している[2]。AI出力について医療者が根拠を独立してレビューできない場合、実質的にAIが判断を代替しやすくなる。これは規制分類だけでなくhuman factors上も重要で、医師が「なぜその推奨なのか」を検証できないUIは、過信・不信の両方を増やす。

透明性に関するFDA/Health Canada/MHRAの原則は、情報を誰に、なぜ、何を、どこで、いつ、どのように伝えるかを考える枠組みを示す[3]。AIの説明は多ければよいわけではない。診療中に必要なのは、モデルの全技術説明ではなく、適用対象、主要な入力、信頼できない状況、性能の限界、次に確認すべき臨床情報である。

### 3. DECIDE-AIは早期臨床評価でhuman factorsを報告対象にする

DECIDE-AIは、AI意思決定支援の早期臨床評価を、数学的性能から臨床有用性へ移す中間段階として位置づける。ここでは、AIシステムの説明、対象ユーザー、使用環境、臨床ワークフロー、human factors、安全性、エラー分析、実装上の変更を報告する[4]。これは[[clinical utilityとは何か]]や[[外部検証とは何か]]の次に必要になる評価で、AIが現場でどう使われたかを明示しないと、同じモデルを別施設で再現できない。

### 4. 自動化バイアスは「過信」だけではない

Goddardらのレビューは、臨床意思決定支援が全体性能を改善する一方で、誤った助言に従う過信や、警告が出ないため行動しない見落としを生む可能性を整理した[5]。JAMAの論説も、AI-CDSの誤った推奨が標準治療のように受け取られると、患者害につながり得ると警告している[6]。

実験研究でも、医師はAI助言により判断を変更する。胸痛トリアージのGPT-4支援研究では、医師の判断精度が改善した一方、AI助言が判断変更を起こすこと自体が示された[7]。創傷画像を用いた研究では、正しいAI推奨は診断精度を上げるが、誤ったAI推奨は精度を大きく下げ、誤推奨の無批判な受容リスクが示された[8]。したがってhuman factors評価では、AIが正しい時の改善だけでなく、AIが誤る時に医師が踏みとどまれるかを必ず測る。

### 5. 評価設計は「誤ったAI」を含める必要がある

医療AIのhuman factors試験では、代表症例だけでは不十分である。少なくとも次を含める。

- AIが正しく、人間の初期判断が誤るケース。
- AIが誤り、人間の初期判断が正しいケース。
- AIも人間も迷いやすい境界症例。
- [[データセットシフト]]や対象外患者に相当するケース。
- 偽陽性が重大な害を生むケース。
- 偽陰性が重大な害を生むケース。
- アラートが連続して出るケース。
- アラートが出ないが臨床的には確認が必要なケース。

この設計により、[[decision thresholdの決め方]]や[[閾値を後から動かす危険]]で扱う閾値問題を、医師行動の問題として評価できる。

## 信頼できるソースの読み方

このテーマでは、論文のモデル性能だけでなく、公式ガイダンス、規制文書、ユーザビリティ規格、実験研究を組み合わせて読む。

- FDA human factors guidance: 使用関連リスク、意図したユーザー、タスク、使用環境、形成的・総括的評価の考え方を見る[1]。
- FDA CDS guidance: AI-CDSが医療者の独立判断を支援しているのか、実質的に判断を置き換えているのかを読む[2]。
- FDA/Health Canada/MHRA transparency principles: AI説明を、利用者、タイミング、場所、媒体、ワークフローに合わせて設計しているかを見る[3]。
- DECIDE-AI: 早期臨床評価で、human factors、実装環境、ワークフロー、安全性、エラー分析が報告されているかを見る[4]。
- automation bias研究: 正しい助言で改善したかだけでなく、誤った助言への追従、警告なし時の見落とし、不信による改善機会の喪失を見る[5][8]。

## 日本語ソースで確認した点

PMDAの「医療機器のユーザビリティについて」は、JIS T 62366-1:2022に関する国内の扱いを整理し、基本要件基準第9条・第16条に関わるユーザビリティ、人的要因、使用環境、誤使用リスク低減を説明している[9]。厚労省通知でも、2024年4月1日以降に製造販売される医療機器について、改正後JISへの適合確認体制を整備することが示されている[9]。

またPMDAのAIを活用したプログラム医療機器に関する専門部会は、AI/MLにより市販後性能が変化する医療機器を背景に、国内外規制、安全規格、MLバイアス、市販後学習、評価データ再利用、臨床情報データベースなどを検討対象にしている[10]。日本語資料は「医師の過信・不信」を直接測る試験設計までは詳細でないが、AI SaMDを人間工学・使用環境・市販後評価へ接続する根拠として有用である。

## 限界と未解決問題

- 模擬症例で測った過信・不信が、実患者、時間圧、責任、チーム医療、電子カルテ環境で再現するとは限らない。
- 医師の専門性、AIリテラシー、診療科、過去経験により、同じAI説明でも信頼較正が変わる。
- 説明可能性を増やすと理解が増えるとは限らない。情報過多は判断遅延や責任回避を生む可能性がある。
- AIが誤るシナリオを試験に入れないと安全に見えるが、現実の最大リスクを見逃す。
- LLM型AIでは、確率スコアではなく文章で説得力が出るため、従来型CDSより過信評価が難しい。
- 評価後にモデル、プロンプト、UI、施設ワークフローが変わると、human factors評価の妥当性も変わる。

## 次に学ぶべき概念

- usability engineering
- use error
- summative usability testing
- automation bias
- commission error
- omission error
- trust calibration
- appropriate reliance
- alert fatigue
- human-AI teaming
- explainability
- transparency
- independent review
- clinical workflow integration
- post-market surveillance
- model drift

## 関連ノート

- [[サブグループ評価]]
- [[モデル更新の評価]]
- [[ラベル品質の評価]]
- [[医療経済評価]]
- [[患者アウトカム評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の主要テーマに「human factors・医師行動・過信/不信・自動化バイアス」を追加する候補。
- 「臨床有用性と患者アウトカム」または「報告ガイドラインと規制」の下に本ノート `human factors評価` を追加する候補。
- 既存の [[fairnessとbiasの評価]]、[[clinical utilityとは何か]]、[[decision thresholdの決め方]] と相互参照する候補。

## 参考文献

[1] U.S. Food and Drug Administration. Applying Human Factors and Usability Engineering to Medical Devices: Guidance for Industry and Food and Drug Administration Staff. 2016. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/applying-human-factors-and-usability-engineering-medical-devices

[2] U.S. Food and Drug Administration. Clinical Decision Support Software: Guidance for Industry and Food and Drug Administration Staff. January 2026. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software

[3] U.S. Food and Drug Administration, Health Canada, Medicines and Healthcare products Regulatory Agency. Transparency for Machine Learning-Enabled Medical Devices: Guiding Principles. 2024. https://www.fda.gov/medical-devices/software-medical-device-samd/transparency-machine-learning-enabled-medical-devices-guiding-principles

[4] Vasey B, Nagendran M, Campbell B, Clifton DA, Collins GS, Denaxas S, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Nature Medicine. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[5] Goddard K, Roudsari A, Wyatt JC. Automation bias: a systematic review of frequency, effect mediators, and mitigators. Journal of the American Medical Informatics Association. 2012;19(1):121-127. https://doi.org/10.1136/amiajnl-2011-000089

[6] Khera R, Simon MA, Ross JS. Automation Bias and Assistive AI: Risk of Harm From AI-Driven Clinical Decision Support. JAMA. 2023;330(23):2255-2257. https://doi.org/10.1001/jama.2023.22557

[7] Goh E, Bunning B, Khoong EC, Gallo RJ, Milstein A, Centola D, et al. Physician clinical decision modification and bias assessment in a randomized controlled trial of AI assistance. Communications Medicine. 2025;5:59. https://doi.org/10.1038/s43856-025-00781-2

[8] Kücking F, Busch DA, Przysucha M, Kutza JO, Hannemann N, Hüsers J, et al. Impact of AI recommendation correctness on diagnostic accuracy in clinical decision-making. International Journal of Medical Informatics. 2026;207:106223. https://doi.org/10.1016/j.ijmedinf.2025.106223

[9] 独立行政法人医薬品医療機器総合機構. 医療機器のユーザビリティについて. https://www.pmda.go.jp/review-services/drug-reviews/about-reviews/devices/0050.html

[10] 独立行政法人医薬品医療機器総合機構. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

## 更新ログ

- 2026-04-30: 初稿作成。FDA human factors/CDS/透明性資料、DECIDE-AI、自動化バイアス研究、日本のPMDA・厚労省系ユーザビリティ資料を確認し、医療AIの医師行動評価として整理した。
