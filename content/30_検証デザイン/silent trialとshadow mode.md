---
title: "silent trialとshadow mode"
description: "医療AIを臨床判断に使わず、実データ上で裏側だけ走らせて評価する silent trial / shadow mode の利点と限界を、DECIDE-AI、医療AI実装資料、患者安全資料から整理する。"
aliases:
  - "silent trial"
  - "shadow mode"
  - "shadow deployment"
  - "サイレントトライアル"
tags:
  - vault/医療AI評価
  - 種別/リサーチノート
  - 評価/実装前評価
research_question: "AIを臨床判断に使わず裏で走らせる評価は、何を安全に確認でき、何を確認できないのか。"
source_policy: "DECIDE-AI、silent trial原著、FDA/Health Canada/MHRA/IMDRF系GMLP、WHO患者安全・倫理資料、Epic Sepsis Model外部検証、日本の厚労省・PMDA資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# silent trialとshadow mode

## このノートの問い

医療AIを実際の診療判断には使わず、診療の裏側でモデルだけを走らせる評価は、しばしば silent trial、silent mode、shadow mode、shadow deployment と呼ばれる。このノートでは、それを「臨床チームや患者の意思決定を変えない状態で、実患者・実ワークフロー・実データ到着タイミングに近い条件でAI出力を記録する評価」として扱う。

問いは、AIを臨床判断に使う前にこの方法で何を確認でき、何を確認できないのかである。特に、DECIDE-AIが求める早期臨床評価、医療AI実装資料が重視するヒューマンAIチーム、患者安全の観点から整理する。

## 先に要点

- silent trial / shadow mode は、AIの出力を臨床判断に提示しないまま、実患者データ上でモデルの性能、データドリフト、欠測、処理遅延、サブグループ差、ワークフロー適合性を確認する「低介入・低リスクの橋渡し評価」である[1][2]。
- 最大の利点は、後ろ向き検証や静的な外部検証では見えにくい「いま、この施設で、この入力経路で動くか」を、患者ケアを直接変えずに観察できる点である[2][3]。
- ただし、AI出力を医療者が見ないため、医療者がAIを信頼するか、無視するか、過信するか、アラート疲れを起こすか、患者アウトカムが改善するかは原理的に評価できない[1][4]。
- DECIDE-AIの文脈では、silent trialは「臨床的に使った証拠」ではなく、早期臨床評価や本格的な前向き試験に進む前の安全性・実装可能性・報告品質を高める段階と読むのがよい[1]。
- 患者安全上は、Epic Sepsis Modelの外部検証で示されたように、広く導入済みのモデルでも現場では識別能、陽性的中率、アラート負荷が期待より悪いことがあるため、導入前のローカル検証と導入後監視を分けて設計する必要がある[5]。
- 日本では、疾病の診断・治療を目的とし、意図通りに機能しない場合に患者・使用者の生命健康へ影響し得るプログラムは医療機器プログラム規制の対象になり得る。shadow modeで「判断に使わない」ことは、研究倫理・個人情報・医療機器該当性・院内ガバナンスの検討を不要にする免罪符ではない[8][9]。

## 背景

医療AIは、開発データで高いAUROCやaccuracyを示しても、導入先の患者構成、診療方針、検査装置、画像形式、電子カルテ入力、アウトカム定義が変わると性能が崩れる。DECIDE-AIは、医療AI意思決定支援を複雑介入として捉え、AI単体の性能だけでなく、ユーザー、臨床ワークフロー、導入環境との相互作用を早期から評価・報告する必要を強調する[1]。

silent trialを明示的に扱ったKwongらの論文では、小児水腎症手術予測モデルを実患者の超音波データで前向きに裏側運用したところ、初回silent trialではAUROCが開発時の0.90から0.50に落ちた。原因として年齢分布、腎臓左右差、画像形式・装置の分布などのドリフトが見つかり、モデルと前処理を修正した後、別のsilent trialデータでAUROC 0.85-0.91まで改善した[2]。この事例は、silent trialが「本番前の形式的チェック」ではなく、モデルの失敗を患者に直接影響させずに発見する工程であることを示す。

一方で、shadow modeはMLOps一般では「実トラフィックを本番モデルと新モデルの両方に流し、新モデルの出力はユーザーに返さずログだけ残す」運用を指すことが多い。医療では、比較対象が既存モデルとは限らず、標準診療、医療者判断、後日確定するアウトカム、既存アラートなどになる。したがって医療でのshadow modeは、単なる技術的デプロイ手法ではなく、研究計画、患者安全、説明責任、データ保護、規制該当性を含む臨床評価設計として扱う必要がある[3][6][8]。

## 基本概念

silent trial:
AI出力を医療者や患者に見せず、診療判断に影響させないまま、実患者のデータでAIを前向きに評価する方法。Kwongらは、初期モデル開発と臨床試験評価の間に置く橋渡しとして位置づけ、データドリフト、バイアス、実装可能性、ステークホルダーの態度を探索する工程とした[2]。

shadow mode / shadow deployment:
本番に近いデータ流で新しいモデルを裏側実行し、出力や処理時間、エラーをログ化して比較する運用。医療AIでは、既存標準診療や後日確定アウトカムと比較し、介入前に実データ上の動作を確認する意味で使われる。

DECIDE-AI:
AI駆動の臨床意思決定支援システムの「Developmental and Exploratory Clinical Investigations」を報告するための合意ベースのガイドラインである。小規模・早期の臨床評価で、実際の臨床性能、安全性、人間工学、ワークフローを報告し、より大規模な試験につなげることを意図している[1]。

患者安全:
AI出力が診療行動を変えると、誤分類、過剰検査、見逃し、アラート疲れ、責任分界の曖昧化が患者へ直接影響する。WHOは医療AIについて、倫理、人権、説明責任、公平性、リスク管理を設計・導入・利用の中心に置く必要を示している[6]。

## 主要論点

### 1. 利点：患者ケアを変えずに本番条件のズレを見つけられる

silent trialの中心価値は、モデルを「後ろ向きテストセット」ではなく、実際のデータ取得順序、欠測、装置差、入力遅延、症例ミックスの中で観察できる点である。開発データで優秀なモデルでも、現場で入力される時点のデータが足りない、検査画像の形式が違う、ラベル確定が遅い、アウトカム定義が変わると、出力は崩れる[2][3]。

Kwongらの事例では、silent trialが分布シフトと前処理問題を発見し、モデル修正と再評価につながった[2]。この種の失敗は、患者にAI出力を提示してから見つけるより、裏側で先に見つけた方が安全である。

### 2. 利点：性能指標だけでなく運用指標を測れる

shadow modeでは、AUROC、AUPRC、感度、特異度、PPV、NPV、calibrationだけでなく、処理時間、入力失敗率、欠測率、出力不能率、閾値別アラート件数、夜間・休日のデータ遅延、サブグループ別性能を測れる。FDA/Health Canada/MHRA/IMDRF系のGMLPは、意図した患者集団、独立したテスト、臨床的に意味のある条件、ヒューマンAIチーム、導入後監視を重視している[3]。

医療AIでは「モデルが当たるか」だけでなく、「何件のアラートが鳴るか」「誰が確認するか」「確認が遅れたときどうなるか」「どの患者群で性能が崩れるか」が患者安全に直結する。Epic Sepsis Modelの外部検証では、病院レベルAUROC 0.63、ESMスコア6以上のPPV 12%、大量のアラート負荷が報告され、既存臨床実践との比較でも見逃しとアラート疲れが問題になった[5]。shadow modeは、このような運用負荷を導入前に推定する場になる。

### 3. 利点：DECIDE-AIの早期臨床評価に入る前の準備になる

DECIDE-AIは、早期臨床評価でAIシステム、利用者、対象患者、導入環境、ワークフロー、安全性、人間工学を報告させる[1]。silent trialは、AI出力を診療に使わないためDECIDE-AIが想定する「AI支援下の判断」そのものではない場合があるが、早期臨床評価に進む前の弱点探索として有用である。

具体的には、次を事前に固められる。

- intended use：どの患者、どの時点、どの意思決定に使うのか
- 入力仕様：診療時点で本当に利用可能なデータだけで動くか
- 閾値：偽陰性と偽陽性の害に照らして妥当か
- 監視指標：どの指標が悪化したら停止・再調整するか
- 説明とUI：医療者・患者にどう伝えるべきか
- 研究移行条件：いつ人に見せる評価へ進むか

### 4. 限界：AIが医療者の判断をどう変えるかは分からない

silent trialでは医療者がAI出力を見ない。そのため、実際にAIを提示したときの過信、無視、選択的利用、確認バイアス、責任回避、アラート疲れ、チーム内の役割変化は評価できない[1][4]。これは小さな限界ではなく、臨床意思決定支援AIの中心問題である。

たとえば、同じ感度・特異度のモデルでも、表示形式、説明文、閾値、アラート頻度、確認者の職種、診療科の文化によって行動変容は変わる。AI単体のshadow mode性能が良くても、医療者が使う段階で患者アウトカムが改善するとは限らない。

### 5. 限界：患者アウトカムとclinical utilityは直接証明できない

AIを診療判断に使わないため、silent trialだけでは死亡率、合併症、診断遅延、不要検査、入院日数、患者満足、医療者負担が改善したとは言えない。clinical utilityを示すには、AIあり・なしの診療戦略を比較する前向き研究、実装研究、ランダム化試験、または慎重に設計された臨床影響評価が必要になる[1][4]。

したがって、silent trialの成功条件は「患者アウトカムを改善した」ではなく、「臨床介入へ進むだけの安全性・妥当性・実装可能性の前提が満たされた」と書くべきである。

### 6. 限界：裏で走らせても倫理・法規制・ガバナンスは残る

AI出力を見せない場合でも、実患者データを収集し、処理し、ログ化し、モデル改善に使うなら、研究倫理、個人情報保護、データ利用契約、セキュリティ、監査ログ、院内承認が問題になる。日本では、疾病の診断・治療を目的とするソフトウェアのうち、意図通りに機能しない場合に患者または使用者の生命・健康に影響を与えるおそれがあるものは医療機器プログラム規制の対象になり得る[8]。

また、PMDAはAIを活用したSaMDについて、国内外規制、安全規格、MLバイアス、市販後学習、評価データ再利用、臨床情報データベースなどを検討課題として扱っている[9]。silent trialは「まだ使っていないから規制や安全設計の外」という位置づけではなく、導入前評価と市販後監視へつなぐガバナンスの一部として設計する方が安全である。

### 7. 何をログに残すべきか

最低限、次を事前に定義してログ化する。

| 観点 | 記録するもの |
|---|---|
| 対象 | 適格基準、除外基準、対象外になった理由、症例数 |
| 入力 | 利用可能時点、欠測、異常値、装置・施設・EHR項目、前処理失敗 |
| 出力 | スコア、分類、閾値、出力不能、処理時間 |
| 性能 | AUROC、AUPRC、感度、特異度、PPV、NPV、calibration、閾値別混同行列 |
| 安全 | 偽陰性・偽陽性の想定害、アラート件数、見逃し候補、停止条件 |
| 公平性 | 年齢、性別、妊娠、併存疾患、施設、保険・地域などのサブグループ差 |
| 実装 | 誰がいつ見る想定か、既存ワークフローとの衝突、説明・UI上の問題 |
| 監査 | モデルバージョン、データ期間、コード変更、再学習有無、アクセスログ |

## 信頼できるソースの読み方

このテーマでは、単一の論文だけで判断しない。読み方の優先順位は次の通り。

1. DECIDE-AIなどの報告ガイドラインで、早期臨床評価として何を報告すべきかを確認する[1]。
2. silent trial原著で、実際に何が見つかり、何が見つからなかったかを確認する[2]。
3. GMLPやWHO資料で、患者安全、ヒューマンAIチーム、公平性、導入後監視の原則を確認する[3][6]。
4. Epic Sepsis Model外部検証のような失敗例で、導入済み・商用・広範利用のモデルでもローカル性能とアラート負荷が問題になることを読む[5]。
5. 日本で使う場合は、厚労省の医療機器プログラム該当性、PMDAのSaMD・AI関連資料を必ず確認する[8][9][10]。

注意すべき誤読は、「silent trialを通ったから臨床的有用性がある」「shadow modeだから患者安全リスクはゼロ」「AI出力を見せないから倫理審査は不要」「全体AUROCが高いから実装してよい」である。

## 日本語ソースで確認した点

厚生労働省の「医療機器プログラムについて」は、単体プログラムでも疾病の診断・治療を目的とし、意図通りに機能しない場合に患者・使用者の生命健康へ影響を与えるおそれがあるものは、医薬品医療機器等法上の規制対象になり得ると説明している[8]。silent trial / shadow modeの段階でも、将来的に診断・治療支援へ使う予定があるなら、研究段階、開発段階、院内利用、承認申請、市販後監視の境界を早めに確認する必要がある。

PMDAの「AIを活用したプログラム医療機器に関する専門部会」は、AI/MLにより市販後性能が変化する性質を持つSaMDについて、規制・安全規格、MLバイアス、市販後学習、評価データ再利用、臨床情報データベースなどを検討対象にしている[9]。これは、silent trialで確認すべき「性能が現在の施設で保たれるか」「再学習やモデル更新で何が変わるか」「評価データをどう再利用するか」と直結する。

PMDA関係者による日本語総説では、AIを用いたプログラム医療機器の研究開発と薬事承認の現状が、消化器内視鏡領域を中心に整理されている[10]。個別製品の審査論点に入る前の概説として有用だが、silent trialそのものの方法論を示す資料ではないため、方法論はDECIDE-AIやsilent trial原著で補う。

## 限界と未解決問題

- silent trialは、臨床判断に介入しないため低リスクだが、患者アウトカム改善の証明にはならない。
- AI出力を医療者が見た瞬間に、人間AI相互作用、責任分担、アラート疲れ、患者説明の問題が新たに発生する。
- 後日アウトカムが確定するまで性能評価できない用途では、silent trial期間中に安全判断を早く下せないことがある。
- 希少疾患、妊娠中患者、小児、高齢者、多併存疾患、少数派集団では、silent trialでも症例数が足りず、サブグループ安全性を判断できないことがある。
- shadow modeのログを使ってモデルを改善すると、検証データと開発データの独立性が崩れる。再学習用データ、検証用データ、最終確認用データを分ける設計が必要である。
- 「AI出力を見せない」ことと「患者・医療者に説明不要」は同義ではない。研究倫理、個人情報、院内掲示、オプトアウト、同意の要否は施設と研究計画ごとに検討する。

## 次に学ぶべき概念

- DECIDE-AI
- CONSORT-AI / SPIRIT-AI
- implementation science
- human factors engineering
- alert fatigue
- dataset shift / data drift
- calibration drift
- post-market surveillance
- Software as a Medical Device (SaMD)
- clinical impact study
- stepped-wedge trial
- model monitoring

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「実装後監視とモデル更新」または「報告ガイドラインと規制」付近に、本ノート `[[silent trialとshadow mode]]` を追加候補とする。
- 「外部検証と一般化可能性」から「実装前・導入前評価」へ橋渡しするノートとして配置候補。
- 関連クラスタ候補: 外部検証、clinical utility、サブグループ評価、calibration、偽陰性・偽陽性、閾値設定、導入後監視。

## 参考文献

[1] Vasey, B., Nagendran, M., Campbell, B., et al. (2022). Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. *Nature Medicine*, 28, 924-933. https://doi.org/10.1038/s41591-022-01772-9

[2] Kwong, J. C. C., Erdman, L., Khondker, A., et al. (2022). The silent trial - the bridge between bench-to-bedside clinical AI applications. *Frontiers in Digital Health*, 4, 929508. https://doi.org/10.3389/fdgth.2022.929508

[3] U.S. Food and Drug Administration, Health Canada, and MHRA / IMDRF. Good Machine Learning Practice for Medical Device Development: Guiding Principles. FDA official page. https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles

[4] Wiens, J., Saria, S., Sendak, M., et al. (2019). Do no harm: a roadmap for responsible machine learning for health care. *Nature Medicine*, 25, 1337-1340. https://doi.org/10.1038/s41591-019-0548-6

[5] Wong, A., Otles, E., Donnelly, J. P., et al. (2021). External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients. *JAMA Internal Medicine*, 181(8), 1065-1070. https://doi.org/10.1001/jamainternmed.2021.2626

[6] World Health Organization. (2021). *Ethics and governance of artificial intelligence for health: WHO guidance*. https://www.who.int/publications/i/item/9789240029200

[7] Sujan, M., Furniss, D., Grundy, K., et al. (2019). Human factors challenges for the safe use of artificial intelligence in patient care. *BMJ Health & Care Informatics*, 26, e100081. https://doi.org/10.1136/bmjhci-2019-100081

[8] 厚生労働省. 医療機器プログラムについて. https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/0000179749_00004.html

[9] 独立行政法人 医薬品医療機器総合機構（PMDA）. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html

[10] 内田大輔, 河原﨑秀一, 伊熊睦博. (2021). 人工知能（artificial intelligence；AI）を用いたプログラム医療機器：独立行政法人医薬品医療機器総合機構（Pharmaceuticals and Medical Devices Agency；PMDA）の視点から. *日本消化器内視鏡学会雑誌*, 63(11), 2297-2307. https://doi.org/10.11280/gee.63.2297

## 更新ログ

- 2026-04-30: 初版作成。DECIDE-AI、silent trial原著、GMLP、WHO、Epic Sepsis Model外部検証、日本の厚労省・PMDA資料を確認し、既存ノートリンクとMOC候補を整理した。
