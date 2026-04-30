---
title: "医療AIの規制評価"
description: "SaMD、FDA、PMDA、EU MDR、AI Actで求められる臨床評価・性能評価・リスク管理を整理する。"
aliases:
  - "医療AIの規制評価"
tags:
  - "vault/医療AI評価"
  - "種類/リサーチノート"
research_question: "SaMD、FDA、PMDA、EU MDR、AI Actなどで医療AIに求められる臨床評価・性能評価・リスク管理はどう整理できるか。"
source_policy: "IMDRF、FDA、EU、ISO、PMDA、厚生労働省の公式資料を優先し、日本語資料で国内の該当性判断と審査実務を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 医療AIの規制評価

## このノートの問い

SaMD、FDA、PMDA、EU MDR、AI Actなどで、医療AIに求められる臨床評価・性能評価・リスク管理は何か。研究論文の「精度が高い」と、規制上の「安全性・有効性・性能が示された」はどこが違うのか。

## 先に要点

- 医療AIの規制評価は、単一の精度指標ではなく、意図した使用目的、対象患者、使用者、臨床ワークフロー、リスク、変更管理、市販後監視を含む総合評価である。
- IMDRFのSaMD臨床評価は、臨床上の関連性、分析的妥当性、臨床的妥当性を組み合わせ、継続的に臨床エビデンスを生成・評価する枠組みとして読める[1]。
- FDAでは、AI搭載医療機器の市販前申請において、安全性・有効性を支える文書化、PCCPによる予定変更の説明、検証・妥当性確認、変更影響評価が重要になる[2]。CDSソフトウェアは、一定条件を満たす非医療機器CDSと、FDAの医療機器規制対象になる機能を分けて考える[3]。
- EUでは、MDRの医療機器としての適合性評価に、MDCG 2020-1の医療機器ソフトウェア臨床評価・性能評価の考え方を重ねる。さらにAI Actでは、MDR等の製品安全法制と接続しつつ、高リスクAIシステムとしてのリスク管理、データガバナンス、技術文書、透明性、人間による監督を問う[6][7][8]。
- 日本では、厚生労働省の医療機器プログラム該当性資料で「医療機器としての目的性」と「意図どおり機能しない場合の生命・健康への影響」を確認し、PMDAのSaMD審査ポイントで有効性・安全性を評価する試験条件や評価項目を読むのが実務上の入口になる[9][10]。
- リスク管理はISO 14971の医療機器リスクマネジメントを土台に、AI特有のデータシフト、バイアス、再学習、モデル更新、説明可能性、ヒューマンAIチームの誤用リスクまで広げて読む必要がある[4][5]。

## 背景

医療AIは、画像診断支援、内視鏡病変検出、予後予測、トリアージ、治療計画支援、臨床意思決定支援などに使われる。研究段階ではAUROC、sensitivity、specificity、calibration、外部検証などが中心になるが、規制評価ではそれだけでは足りない。規制当局が見るのは「そのAIが、どの患者に、どの臨床場面で、誰に、何をさせるためのものか」であり、その使用で患者に生じる利益とリスクが十分に管理されているかである。

SaMDは、医療機器ハードウェアの一部ではなく、ソフトウェア自体が医療目的を持つ場合に問題になる。AIを含むSaMDでは、訓練データと検証データの独立性、対象集団への代表性、参照標準、サブグループ性能、外部検証、市販後の性能劣化監視が評価の中心になる。さらに、AIモデルを更新する場合には、更新前後で安全性・有効性が保たれることを説明できなければならない[2][4]。

## 基本概念

**SaMD**

Software as a Medical Device。IMDRF文書では、医療機器ハードウェアの一部ではなく、医療目的に使われるソフトウェアを想定している。臨床評価では、ソフトウェアの出力が臨床的に意味のある対象に結びつくか、入力から出力まで技術的に妥当か、実際の臨床目的に対して有効かを分けて考える[1]。

**臨床評価と性能評価**

規制文脈での臨床評価は「AIのスコアが高い」だけではなく、意図した使用目的に対して臨床的に意味のある便益を示す作業である。EUではMDRの臨床評価、IVDRの性能評価、医療機器ソフトウェア向けMDCG 2020-1の枠組みを分けて読む必要がある[6][7]。

**リスク管理**

ISO 14971は、医療機器のハザード特定、リスク推定・評価、リスクコントロール、コントロール有効性の監視をライフサイクル全体で扱う標準であり、SaMDや体外診断用医療機器にも関係する[5]。医療AIでは、通常のソフトウェア不具合に加えて、データ品質、代表性、モデルドリフト、再学習、サイバーセキュリティ、ユーザーの過信、説明不足、サブグループでの性能低下がハザードになり得る。

**PCCP**

Predetermined Change Control Plan。FDAのAI搭載医療機器向けガイダンスでは、予定される変更、変更の開発・検証・実装方法、変更影響評価を市販前申請に含めることで、個々の変更ごとに追加申請を必要としない運用を支える枠組みとして位置づけられている[2]。

**高リスクAI**

EU AI Actでは、医療機器など既存の製品安全法制と接続するAIシステムが高リスクAIに該当し得る。高リスクAIでは、リスク管理、データガバナンス、技術文書、記録保持、透明性、人間による監督、正確性・堅牢性・サイバーセキュリティなどが問われる[8]。

## 主要論点

### 1. 「医療機器に該当するか」が最初の分岐になる

日本では、厚生労働省が医療機器プログラムについて、医療機器としての目的性を有し、意図したとおりに機能しない場合に患者または使用者の生命・健康に影響を与えるおそれがあるものを規制対象として説明している[10]。したがって、単にAIを使っているかではなく、診断・治療・予防などの医療目的を標ぼうするか、出力が医療判断にどの程度影響するか、不具合時のリスクがどれほど大きいかを確認する。

FDAでも同じく、CDSソフトウェアがすべて医療機器になるわけではない。FDAのCDSガイダンスは、21st Century Cures Actに基づき、一定の意思決定支援ソフトウェア機能が医療機器定義から除外される条件を説明しつつ、医療機器に該当するソフトウェア機能には既存のデジタルヘルス政策が適用されると整理している[3]。

### 2. SaMDの臨床評価は三層で読む

IMDRFのSaMD臨床評価は、少なくとも次の三層に分けて読むと理解しやすい[1]。

- 臨床上の関連性: ソフトウェアが扱う入力、出力、疾患、状態、臨床概念の関係が医学的に意味を持つか。
- 分析的妥当性: 入力データから意図した出力を正しく、再現性を持って生成できるか。
- 臨床的妥当性: 意図した使用目的、対象集団、使用環境で、出力が臨床的に妥当な性能を示すか。

医療AIでは、この三層が混同されやすい。たとえば、ラベル付き画像データで高いAUROCを示すことは分析的妥当性や臨床的妥当性の一部にはなるが、実臨床で読影時間を短縮するか、見逃しを減らすか、過剰検査を増やさないか、特定施設や特定装置に偏らないかまでは別に評価する必要がある。

### 3. 性能評価は「固定テストセットの精度」だけではない

AI医療機器の性能評価では、[[AUROCの意味と限界]]、[[sensitivityの読み方]]、[[specificityの読み方]]、[[PPVの読み方]]、[[NPVの読み方]]、[[calibrationとは何か]]、[[decision thresholdの決め方]]を組み合わせて読む。規制評価では、これらの指標を「意図した使用目的」と「リスクコントロール」に接続する必要がある。

たとえば、見逃しが重大な疾患検出AIでは感度を重視する一方、偽陽性が侵襲的検査や過剰治療につながるAIでは特異度やPPVも強く問われる。リスク予測AIではcalibrationが悪いと、治療開始や追加検査の閾値判断が歪む。したがって、性能評価は「平均性能」だけでなく、対象疾患の有病率、臨床閾値、サブグループ、施設差、装置差、時期差を含める。

### 4. FDAではライフサイクルと変更管理が前面に出る

FDAのAI搭載医療機器向けPCCPガイダンスは、AI搭載機器の反復的改善を支えるため、予定変更、変更方法、検証・妥当性確認、変更影響評価をあらかじめ説明することを推奨している[2]。これは、AIモデルが更新され得ることを前提にしながら、更新後も安全性・有効性を保つための規制上の足場である。

GMLPの考え方も、訓練データとテストデータの独立性、対象集団を代表するデータ、参照標準、臨床的に意味のあるテスト、ヒューマンAIチームの性能、市販後性能監視を重視する[4]。したがって、FDA文脈での医療AI評価は、市販前の1回限りのベンチマークではなく、設計、開発、検証、ユーザーへの情報提供、市販後監視を含むTotal Product Lifecycleとして読む。

### 5. PMDAでは該当性、審査ポイント、相談制度をつなげる

PMDAは、SaMDについて認証基準や審査ポイントを順次公表し、承認申請資料の効率化と審査迅速化に資するため、必要な評価項目等を示すものと説明している[9]。公表済みの審査ポイントには、病変検出用内視鏡画像診断支援プログラムや、医用画像の読影支援を目的としたコンピュータ診断支援プログラムが含まれる[9]。

日本語資料で実務的に重要なのは、まず厚生労働省資料で医療機器プログラム該当性を確認し、次にPMDAのSaMD相談・審査ポイント・個別製品群の評価項目を見る流れである[9][10]。AIを使うかどうかだけでなく、使用目的、出力の臨床判断への寄与、リスクの程度、既存の一般的名称や認証基準との関係を確認する。

### 6. EUではMDRとAI Actを二重に読む

EU MDRは医療機器としての安全性・性能・臨床評価・適合性評価の枠組みを与える[7]。医療機器ソフトウェアについては、MDCG 2020-1がMDRの臨床評価とIVDRの性能評価を支えるガイダンスとして使われる[6]。MDCG文書は法的拘束力を持つ規則そのものではないが、MDR/IVDRの実務適用について共通理解を示す資料として重要である[6]。

AI Actは、医療AIを「AIだから特別に別枠で評価する」だけではなく、既存の医療機器規制と接続して読む必要がある。EU公式資料では、AI Actの目的は、人間中心で信頼できるAIの普及と、健康・安全・基本権等の高水準の保護を両立させることとされる[8]。医療機器AIでは、MDRの臨床評価・リスク管理に加えて、AI Act上のデータガバナンス、透明性、人間による監督、技術文書、ログ、堅牢性を整合させる必要がある。

### 7. リスク管理は「危険を列挙する」だけではない

ISO 14971は、ハザードを特定し、リスクを推定・評価し、リスクコントロールを行い、その有効性をライフサイクル全体で監視する体系を示す[5]。医療AIで重要なのは、リスクを性能指標と結びつけることである。

- 偽陰性リスク: 見逃し、治療遅延、トリアージ漏れ。関連ノート: [[偽陰性が危険な医療AI]]
- 偽陽性リスク: 過剰検査、過剰治療、不安、医療資源浪費。関連ノート: [[偽陽性が危険な医療AI]]
- データシフト: 導入先施設、装置、患者構成、診療プロセスの違いによる性能低下。関連ノート: [[データセットシフト]]
- バイアス: 年齢、性別、人種、地域、疾患重症度、撮像条件などのサブグループ性能差。関連ノート: [[fairnessとbiasの評価]]
- 閾値リスク: 開発後に閾値を動かすことで、臨床上の便益と害のバランスが崩れる。関連ノート: [[閾値を後から動かす危険]]

リスク管理文書では、これらのリスクを「検証で何を測るか」「ラベル・参照標準をどう定義するか」「市販後に何を監視するか」「性能低下時にどう止めるか」に落とし込む。

## 信頼できるソースの読み方

この分野では、査読論文よりも規制当局・国際規制フォーラム・標準化団体の公式資料を優先する場面が多い。理由は、求められる評価が「科学的に妥当な指標」だけでなく、申請、適合性評価、市販後監視、変更管理、法的該当性に関わるためである。

- SaMD全体: IMDRFのSaMD臨床評価を基準に、臨床上の関連性、分析的妥当性、臨床的妥当性を分ける[1]。
- 米国: FDAのPCCP、CDS、GMLPを読み、申請資料、非医療機器CDSとの境界、AI/MLライフサイクルを確認する[2][3][4]。
- EU: MDR本文、MDCG 2020-1、AI Actをセットで読む。MDCGはガイダンスであり、法的拘束力はMDRやAI Act本文にある点を区別する[6][7][8]。
- 日本: 厚生労働省の該当性資料とPMDAの審査ポイントを読む。国内申請では日本語資料の方が、具体的な相談・審査の入口として有用である[9][10]。
- 標準: ISO 14971はリスク管理の基本線として使う。ただし、AI固有のデータ・モデル更新・バイアス問題は、GMLPやPCCPなどで補う[4][5]。

## 日本語ソースで確認した点

厚生労働省の「医療機器プログラムについて」では、単体プログラムも医薬品医療機器等法の規制対象になり得ること、医療機器プログラムは医療機器としての目的性と、意図したとおりに機能しない場合の生命・健康への影響を基準に考えることが示されている[10]。このため、医療AIの国内評価では「AIかどうか」より先に、医療機器プログラム該当性、使用目的、リスクの程度を確認する。

PMDAの「医療機器プログラム（SaMD）の審査ポイント」では、SaMDの認証基準や審査ポイントが順次公表されており、承認申請に際して必要な評価項目等を示す資料として位置づけられている[9]。特に、画像診断支援や病変検出支援のようなAIと接続しやすい製品群では、PMDAの審査ポイントを先に確認すると、規制評価で問われる試験条件、評価項目、申請資料の輪郭を把握しやすい。

## 限界と未解決問題

- AI ActとMDRの実務的な接続は、今後の整合規格、通知機関実務、ガイダンス更新で具体化される余地が大きい。
- FDAのAI搭載医療機器ガイダンスは更新が続いており、PCCPやライフサイクル管理の扱いは申請類型や製品リスクによって変わる。
- 日本のSaMD審査ポイントは製品群ごとに順次整備されるため、新規性の高い生成AI、LLM、複合ワークフロー支援AIでは、既存の審査ポイントだけでは足りない可能性がある。
- 規制評価で必要な「臨床的便益」は、研究論文でよく報告される後ろ向き性能評価だけでは示しにくい。前向き評価、実装研究、human factors、医療経済評価、市販後リアルワールド監視との接続が課題になる。
- 医療AIの公平性評価は、法域、対象疾患、データ取得過程、社会的文脈で求められる粒度が変わる。単純なサブグループAUROC比較だけでは不十分な場合が多い。

## 次に学ぶべき概念

- SaMD
- IMDRF
- GMLP
- PCCP
- FDA 510(k), De Novo, PMA
- Clinical Decision Support Software
- EU MDR
- MDCG 2020-1
- EU AI Act
- ISO 14971
- IEC 62304
- Quality Management System
- Post-market surveillance
- Post-market clinical follow-up
- Human factors validation
- Dataset shift
- Model drift
- Predetermined acceptance criteria
- Clinical evaluation report
- Conformity assessment

## 関連ノート

- [[AI支援とAI単独の評価差]]
- [[WHO医療AI倫理と評価]]
- [[fairnessとbiasの評価]]
- [[トリアージAI評価]]
- [[予後予測AI評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` に「規制・標準・市販後評価」セクションを追加し、本ノート「医療AIの規制評価」を置く。
- 既存の「報告ガイドラインと規制」系テーマに、SaMD、FDA、PMDA、EU MDR、AI Act、ISO 14971、GMLP、PCCPをまとめる導線を追加する。
- 既存ノート群のうち、[[医療AI評価の全体像]]、[[外部検証とは何か]]、[[fairnessとbiasの評価]]、[[clinical utilityとは何か]]、[[データセットシフト]]から本ノートへ相互リンク候補。

## 参考文献

[1] International Medical Device Regulators Forum. Software as a Medical Device (SaMD): Clinical Evaluation. IMDRF/SaMD WG/N41FINAL:2017. 2017-09-21. https://www.imdrf.org/documents/software-medical-device-samd-clinical-evaluation

[2] U.S. Food and Drug Administration. Marketing Submission Recommendations for a Predetermined Change Control Plan for Artificial Intelligence-Enabled Device Software Functions: Guidance for Industry and Food and Drug Administration Staff. 2025-08. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence

[3] U.S. Food and Drug Administration. Clinical Decision Support Software: Guidance for Industry and Food and Drug Administration Staff. 2026-01. https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software

[4] U.S. Food and Drug Administration. Good Machine Learning Practice for Medical Device Development: Guiding Principles. Content current as of 2025-12-19. https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles

[5] International Organization for Standardization. ISO 14971:2019 Medical devices - Application of risk management to medical devices. 2019. https://www.iso.org/standard/72704.html

[6] European Commission. MDCG 2020-1 Guidance on Clinical Evaluation (MDR) / Performance Evaluation (IVDR) of Medical Device Software. 2020-03-16. https://ec.europa.eu/docsroom/documents/40323

[7] European Union. Regulation (EU) 2017/745 on medical devices. Official Journal of the European Union. 2017. https://eur-lex.europa.eu/eli/reg/2017/745/oj/eng

[8] European Union. Regulation (EU) 2024/1689 Artificial Intelligence Act. Publications Office of the European Union. DOI: https://doi.org/10.2804/4225375

[9] 独立行政法人医薬品医療機器総合機構. 医療機器プログラム（SaMD）の審査ポイント. https://www.pmda.go.jp/review-services/drug-reviews/about-reviews/devices/0047.html

[10] 厚生労働省. 医療機器プログラムについて. https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/0000179749_00004.html

## 更新ログ

- 2026-04-30: 初版作成。IMDRF、FDA、EU MDR/MDCG、AI Act、ISO 14971、PMDA、厚生労働省資料を確認し、医療AIの規制評価を臨床評価・性能評価・リスク管理・変更管理・国内該当性判断の観点で整理した。
