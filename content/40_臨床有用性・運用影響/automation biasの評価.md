---
title: "automation biasの評価"
description: "AIの誤った推奨に医療者が従ってしまう危険を、human factors、医療安全、AI支援診断研究から評価するための観点を整理する。"
aliases:
  - "automation biasの評価"
  - "自動化バイアスの評価"
  - "医療AIのautomation bias"
tags:
  - "vault/医療AI評価"
  - "種別/リサーチノート"
  - "評価/human-factors"
research_question: "AIの誤った推奨に医療者が従ってしまう危険を、医療AI評価ではどのように測るべきか。"
source_policy: "human factorsの古典、CDSSの系統レビュー、電子処方・画像診断AIの実験研究、AI支援診断の報告ガイドライン、FDA/PMDAの公的資料を優先した。日本語ソースはPMDAのAI活用プログラム医療機器資料を確認し、automation biasそのものの日本語一次資料は限定的と扱った。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# automation biasの評価

## このノートの問い

医療AIの評価では、モデル単体の感度・特異度・AUROCだけでなく、「AIが誤った推奨を出したとき、医療者がそれをどの程度受け入れてしまうか」を評価しなければならない。automation biasは、医療者が自分で確認できる情報を十分に検討せず、AIやCDSSの出力を判断の近道として使ってしまう現象である[1][2]。

このノートでは、AI支援診断・電子処方・医療機器ユーザビリティの文脈で、automation biasをどう測り、どのような条件で危険が増え、どのような評価設計が必要かを整理する。

## 先に要点

- automation biasは「AIを信用しすぎる」という態度の問題だけではない。誤アラートへの従属、未アラート時の見落とし、確認行動の省略、責任境界の曖昧化を含む人間-AI系の安全問題である[1][2][3]。
- 評価では、AI単体性能ではなく「AIありの医療者」と「AIなしの医療者」を比較し、さらにAIが正しいケースと誤るケースを意図的に含める必要がある[4][5][6]。
- 誤ったAI助言は、胸部X線読影や電子処方の実験で、診断・処方判断を悪化させうることが示されている[4][5]。
- automation biasの主なアウトカムは、commission error（誤った推奨を受け入れる）、omission error（AIが警告しないため問題を見落とす）、確認行動の減少、判断時間、確信度、反証情報への反応である[2][3][4]。
- AI支援診断研究では、推奨の提示形式、根拠表示、確信度表示、ワークフロー内のタイミング、対象ユーザーの専門性を明示して評価しないと、実装後の危険を見積もれない[7][8]。
- 公的資料では、FDAのCDS guidanceが「医療者が推奨に主として依存しないよう、推奨根拠を示す」ことを非医療機器CDSの重要条件に置き、PMDAはAI活用プログラム医療機器で機械学習バイアスや市販後性能変化を検討課題としている[9][10]。

## 背景

医療AIは、画像診断、トリアージ、リスク予測、電子処方、検査優先順位づけなどで、医療者の判断を支援する。ここで危険なのは、AIの平均性能が高いほど、医療者が「この出力はたぶん正しい」と考えやすくなる点である。高性能なAIでも、分布外データ、低品質入力、サブグループ差、施設差、ラベルの偏り、閾値設定、表示設計によって誤った推奨を出す。

human factorsの古典的整理では、自動化の問題はuse、misuse、disuse、abuseに分けられる。automation biasは主にmisuse、すなわち自動化への過信によって監視や判断が弱まる問題として扱われる[1]。医療では、AIの誤りが診断遅れ、不要検査、過剰治療、禁忌薬処方、専門医紹介の遅れにつながりうるため、単なるユーザー満足度ではなく医療安全のアウトカムとして評価する必要がある。

## 基本概念

### automation bias

automation biasは、CDSSやAIの出力を、注意深い情報探索・処理の代替として使ってしまう傾向である[2][4]。医療者がAIの根拠を確認し、自分の臨床情報と照合できる場合でも、忙しい環境、低い自己確信、複雑なタスク、AIへの制度的信頼、画面上の強い誘導によって、確認が省略されることがある。

### commission error

commission errorは、AIまたはCDSSが誤った推奨や警告を出したとき、ユーザーがそれに従って誤った行動を取ることである[2][4]。例として、実際には禁忌でない薬剤を誤アラートに従って中止する、異常でない画像をAIの陽性判定に従って過剰検査する、誤った鑑別診断を第一候補に上げる、などがある。

### omission error

omission errorは、AIが警告しなかったため、ユーザーが本来検出すべき問題を見落とすことである[2][4]。これは「AIが何も言わないなら安全だろう」という依存であり、偽陰性が危険な診断AIでは特に重要である。既存ノートの[[偽陰性が危険な医療AI]]と合わせて読むと、AI非警告時の残余リスクを整理しやすい。

### trust calibration

trust calibrationは、AIを信頼すべき場面では信頼し、疑うべき場面では疑える状態を指す。automation bias評価の目的は「AIを信用しない医療者を増やす」ことではなく、適切な信頼配分を測ることである。AIの出力が正しいケースで助けになり、誤るケースで医療者が踏みとどまれるかを同時に見る必要がある。

## 主要論点

### 1. AI単体性能が高くても、人間-AI系の性能は上がるとは限らない

皮膚がん認識研究では、AIの助言が臨床医の性能を改善しうる一方、AIの確信度や提示方法によって人間側の判断が影響を受けることが示された[6]。胸部X線の助言実験では、不正確な助言を受けた参加者の診断精度が低下し、助言の出所がAIか人間かだけではなく、助言そのものの正誤が重要だった[5]。したがって、評価単位は「AIモデル」だけでなく「AIを見た医療者の最終判断」である。

この観点は[[clinical utilityとは何か]]と直結する。AIが単体で高いAUROCを示しても、医療者が誤出力を見抜けず、過剰検査や見落としが増えるなら、clinical utilityは低い。

### 2. 誤った推奨ケースを評価セットに入れないと危険を測れない

automation biasは、AIが正しいときだけを評価しても見えない。評価セットには、少なくとも次の条件を意図的に入れる必要がある。

- AIが正しく、医療者単独では間違えやすいケース
- AIが誤り、医療者単独なら正答できるケース
- AIも医療者も難しいケース
- AIが警告しないが、実際には危険があるケース
- AIが陽性とするが、臨床文脈では低リスクのケース

電子処方実験では、CDSの品質を正しい、誤り、なしに分けて評価し、誤アラートへの従属と未警告時の見落としを測っている[4]。医療AIでも同じく、AI正答率だけでなく「AI誤答時の医療者救済率」を置くべきである。

### 3. automation biasは専門性で消えるとは限らない

高い専門性は、AI出力を批判的に読む助けになるが、automation biasを完全には消さない。Gaubeらの胸部X線研究では、放射線科医と内科・救急系医師を分けて評価し、不正確な助言が診断精度を悪化させうることを示した[5]。専門医、研修医、非専門診療科、看護師、薬剤師、放射線技師など、想定ユーザー別に評価しないと、実装後のリスクを過小評価しやすい。

評価では、経験年数、専門領域、AI使用経験、タスク経験、自己確信度、反証情報を探す習慣を共変量として記録する。ユーザー群をまとめた平均だけでは、誰が誤ったAI推奨に弱いかが見えない。

### 4. 表示設計は安全機能にも危険要因にもなる

同じAI出力でも、赤い警告、ランキング、確信度、根拠画像、推奨文の強さ、デフォルト選択肢、ワンクリック承認の有無によって、医療者の行動は変わる。FDAのCDS guidanceは、医療者向けCDSが推奨の根拠を示し、医療者が推奨に主として依存しないようにすることを重視している[9]。これはautomation bias対策として重要だが、根拠表示があるだけで十分とは限らない。

評価では、次のUI条件を比較する。

- 推奨だけを表示する
- 推奨と根拠を表示する
- 推奨と不確実性を表示する
- 反証すべき所見を表示する
- AI出力を見る前に医療者の初期判断を入力させる
- AI推奨に従う場合、確認項目をチェックさせる

特に「AI出力を見る前の独立判断」と「AI出力後の最終判断」を両方取ると、AIが判断をどの方向にどれだけ動かしたかを測りやすい。

### 5. omission errorは偽陰性評価と分けて測る

モデルの偽陰性は、AIが疾患を見逃す性能上の誤りである。一方、automation biasによるomission errorは、AIが警告しないことで医療者の確認行動が弱まり、医療者も見逃す運用上の誤りである。両者は連鎖するが、評価指標は異なる。

たとえば同じ偽陰性AIでも、AIなし条件では医療者が30%検出でき、AIあり条件では10%しか検出できないなら、AIは単に間違えただけでなく、人間の見落としも増幅している。これは[[sensitivityの読み方]]や[[偽陰性が危険な医療AI]]だけでは捉えきれない、人間-AI系の感度低下である。

### 6. 実装前評価と実装後監視をつなぐ

DECIDE-AIは、AI駆動型意思決定支援の早期臨床評価で、実装環境、ユーザー、ワークフロー、人間-AI相互作用、安全性を報告する枠組みを示している[8]。automation bias評価も、ラボ実験だけで完結しない。実運用では時間圧、夜間勤務、複数患者対応、アラート疲れ、責任分担、施設文化が加わる。

PMDAのAI活用プログラム医療機器専門部会は、機械学習におけるバイアス、市販後学習、評価データ再利用、国内外の規制動向を検討課題としている[10]。日本の医療AI評価では、承認前の性能試験と、市販後の使用実態・誤使用・性能変化を分けずに接続することが重要になる。

## 信頼できるソースの読み方

このテーマでは、ソースを4層に分けて読むとよい。

1. human factorsの基礎文献  
   ParasuramanとRileyは、自動化のuse、misuse、disuse、abuseを整理し、過信や監視失敗をautomationの設計問題として扱う基盤になる[1]。

2. 医療CDSSの系統レビュー  
   Goddardら、LyellとCoieraは、automation biasを医療CDSSに接続し、commission error、omission error、verification complexityを評価軸にしている[2][3]。

3. 医療タスクでの実験研究  
   電子処方、胸部X線、皮膚がん認識など、具体的タスクでAIまたはCDS助言の正誤を操作した研究を重視する[4][5][6]。ここでは、被験者が医療者か学生か、タスクが現実の臨床にどれだけ近いかを確認する。

4. 公的ガイダンス・報告ガイドライン  
   FDA CDS guidance、DECIDE-AI、PMDA資料は、評価時に報告すべき情報、推奨根拠の提示、ユーザー依存リスク、実装後監視の観点を補う[8][9][10]。

避けるべき読み方は、「AIの平均性能が高いからautomation biasは小さい」と推論すること、「説明可能AIを付ければ過信は解決する」と単純化すること、「医師が最終判断するから安全」と責任を人間側に戻して評価を終えることである。

## 日本語ソースで確認した点

日本語の公的資料では、PMDAの「AIを活用したプログラム医療機器に関する専門部会」が重要である。同ページは、AI/MLにより市販後性能が変化しうるSaMDを背景に、国内外の規制や安全規格、機械学習におけるバイアス、市販後学習、評価データ再利用、臨床情報データベースなどを検討項目として示している[10]。

ただし、確認できた範囲では、日本語公的資料は「automation bias」という人間-AI相互作用上の過信・見落としを、独立した評価指標として詳述するものはまだ限られる。したがって、日本語資料は規制・SaMD・市販後評価の文脈を確認するために使い、automation biasの測定設計は英語のhuman factorsおよびCDSS研究で補うのが現実的である。

## 限界と未解決問題

- 実験室研究は、現場の時間圧、責任、患者説明、チーム医療、電子カルテ文脈を十分に再現しにくい。
- AI助言の「誤り方」は多様である。完全な誤診、部分的に正しいが優先順位が悪い推奨、不確実性の過小表示、根拠が妥当でない推奨を分ける必要がある。
- 説明可能AIや根拠表示がautomation biasを減らすかは、表示内容とユーザー教育に依存する。説明がもっともらしいだけなら、かえって過信を強める可能性がある。
- 専門家がAIに反する判断をした場合の責任、記録、説明義務は制度設計と結びつく。Kheraらは、AI駆動CDSによる害をautomation biasの観点から論じ、AI支援の責任と安全評価の必要性を強調している[7]。
- 長期使用で医療者のスキルがどう変わるかは、短期実験では測りにくい。AI依存による学習機会の減少、確認技能の低下、若手教育への影響は別途評価が必要である。

## 次に学ぶべき概念

- human factors engineering
- usability validation
- use-related risk
- clinical decision support
- commission error
- omission error
- verification complexity
- trust calibration
- algorithmic aversion
- alert fatigue
- explainable AI
- cognitive forcing function
- prospective clinical evaluation
- simulation-based evaluation
- post-market surveillance
- model drift

## 関連ノート

- [[サブグループ評価]]
- [[モデル更新の評価]]
- [[ラベル品質の評価]]
- [[医療経済評価]]
- [[患者アウトカム評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「主要テーマ」にある「臨床有用性と患者アウトカム」または「バイアス、公平性、サブグループ評価」の近くに、本ノート `automation biasの評価` を追加する候補。
- 「実装後監視とモデル更新」系の項目を作る場合、automation bias、alert fatigue、human factors evaluation、post-market surveillanceをまとめる候補。
- 既存ノート群では、[[clinical utilityとは何か]]、[[fairnessとbiasの評価]]、[[偽陰性が危険な医療AI]]、[[偽陽性が危険な医療AI]]から本ノートへ相互リンクする候補。

## 参考文献

[1] Parasuraman R, Riley V. Humans and Automation: Use, Misuse, Disuse, Abuse. Human Factors. 1997;39(2):230-253. https://doi.org/10.1518/001872097778543886

[2] Goddard K, Roudsari A, Wyatt JC. Automation bias: a systematic review of frequency, effect mediators, and mitigators. Journal of the American Medical Informatics Association. 2012;19(1):121-127. https://doi.org/10.1136/amiajnl-2011-000089

[3] Lyell D, Coiera E. Automation bias and verification complexity: a systematic review. Journal of the American Medical Informatics Association. 2017;24(2):423-431. https://doi.org/10.1093/jamia/ocw105

[4] Lyell D, Magrabi F, Raban MZ, Pont LG, Baysari MT, Day RO, Coiera E. Automation bias in electronic prescribing. BMC Medical Informatics and Decision Making. 2017;17:28. https://doi.org/10.1186/s12911-017-0425-5

[5] Gaube S, Suresh H, Raue M, et al. Do as AI say: susceptibility in deployment of clinical decision-aids. npj Digital Medicine. 2021;4:31. https://doi.org/10.1038/s41746-021-00385-9

[6] Tschandl P, Rinner C, Apalla Z, et al. Human-computer collaboration for skin cancer recognition. Nature Medicine. 2020;26:1229-1234. https://doi.org/10.1038/s41591-020-0942-0

[7] Khera R, Simon MA, Ross JS. Automation Bias and Assistive AI: Risk of Harm From AI-Driven Clinical Decision Support. JAMA. 2023;330(23):2255-2257. https://doi.org/10.1001/jama.2023.22557

[8] Vasey B, Nagendran M, Campbell B, et al. Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. Nature Medicine. 2022;28:924-933. https://doi.org/10.1038/s41591-022-01772-9

[9] U.S. Food and Drug Administration. Clinical Decision Support Software: Guidance for Industry and Food and Drug Administration Staff. FDA. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software

[10] 独立行政法人 医薬品医療機器総合機構. AIを活用したプログラム医療機器に関する専門部会. PMDA. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

## 更新ログ

- 2026-04-30: 初稿作成。human factors、CDSS系統レビュー、電子処方・画像診断AI実験、DECIDE-AI、FDA CDS guidance、PMDA資料を確認し、automation biasの評価指標と実験設計を整理した。
