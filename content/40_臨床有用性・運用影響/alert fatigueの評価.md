---
title: "alert fatigueの評価"
description: "CDSや医療AIアラートの件数、陽性率、偽陽性、上書き率、無視率、患者安全への影響を評価するための指標と読み方を整理する。"
aliases:
  - "alert fatigue"
  - "アラート疲労"
  - "アラート疲弊"
tags:
  - "vault/医療AI評価"
  - "種類/リサーチノート"
  - "評価/clinical-decision-support"
  - "評価/patient-safety"
research_question: "アラート数、陽性率、false positive、医師の無視率、疲弊が臨床安全に与える影響をどう整理し、CDS評価や患者安全資料からどう評価するか。"
source_policy: "CDS・処方アラートは査読論文、システマティックレビュー、AHRQ/FDA等の公式資料を優先し、医療機器アラーム疲労はJoint Commission等の患者安全資料を確認した。日本語ではAPSF日本語版と厚労省・日本医療機能評価機構の医療事故情報収集等事業を補助的に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# alert fatigueの評価

## このノートの問い

医療AIやCDSのアラートは、見逃しを減らすために増やせばよいわけではない。アラートが多すぎる、陽性率が低い、false positiveが多い、同じ患者・同じ医師に反復される、臨床行動に結びつかない、という状態では、医師がアラートを上書き・無視しやすくなり、重要なアラートまで埋もれる。このノートでは、alert fatigueを「件数」「陽性率・偽陽性」「上書き率・無視率」「臨床安全への影響」の4層で評価する。

## 先に要点

- alert fatigueは単なる不快感ではなく、CDSの有効性を下げ、重要な警告への反応低下、処方エラー、対応遅れ、患者安全上の有害事象につながりうる実装リスクである[1][2]。
- 評価の最小セットは、アラート総数、患者・医師・診療科あたりのアラート率、陽性率または臨床的妥当率、false positive率、acceptance rate、override rate、無反応率、下流介入率、有害事象率である[3][4]。
- override rateは重要だが、単独では「悪い指標」と決められない。システマティックレビューでは上書き率は高く、46.2%から96.2%まで幅があり、上書きの妥当性もアラート種別で大きく変わる[5]。
- 低価値なアラートは[[偽陽性が危険な医療AI]]と同じ構造を持つ。低い[[PPVの読み方|PPV]]、低い臨床的妥当性、反復提示が重なると、アラートは「臨床安全の信号」ではなく「処理すべきノイズ」になる[1][6]。
- Anckerらの研究では、同一患者への反復アラートが多いほど受諾率が低下し、診療リマインダーでは1 encounterあたりの追加リマインダーごとに受諾可能性が30%低下した[1]。
- 薬剤関連CDSでは、実データ上の上書き率が非常に高い。Bryantらは4日間で2,455件の可視アラート中2,280件、つまり93%が上書きされたと報告し、薬物相互作用アラートでは95.1%だった[6]。
- 患者安全資料では、医療機器アラームも同じ構造を示す。Joint Commissionは、病院内のアラーム信号の85-99%が臨床介入を要しない可能性があり、2009年1月から2012年6月までの報告98件中80件が死亡に至ったと警告した[7]。
- 医療AI評価では、[[AUROCの意味と限界|AUROC]]や感度だけでなく、[[clinical utilityとは何か|clinical utility]]、[[decision thresholdの決め方|decision threshold]]、[[calibrationとは何か|calibration]]、ワークフロー負荷を同時に見る必要がある。

## 背景

CDSは、診断・処方・検査・重症化予測などの時点で、患者固有のデータを使って医療者の判断を支援する仕組みである。AHRQ PSNetは、CDSSが診療時点で患者固有の情報を使い、診断・治療プロセスの意思決定を改善するシステムだと整理している[2]。一方で、過剰または標的化が不十分な警告は、医療者のalert fatigueを招き、CDSの効果を低下させる[2]。

医療AIでこの問題が重要になるのは、AIが「スコア」や「リスク」を返すだけでなく、実装時にはしばしばアラートとして表示されるからである。たとえば敗血症リスク、転倒リスク、再入院リスク、薬剤相互作用、検査異常、画像AIの要確認所見は、最終的には「誰に、いつ、どの強さで、何を促すか」というCDS設計に変換される。この段階でfalse positiveや低価値通知が多いと、性能評価上は高感度でも臨床安全上は逆効果になりうる。

## 基本概念

**alert fatigue**  
アラートが多い、反復される、臨床的価値が低い、または作業文脈に合わないために、医療者の反応性が低下する状態。認知負荷による過負荷と、反復曝露による鈍感化の両面で説明される[1]。

**アラート率**  
分母を明示して数える。例: 100処方あたりアラート数、1患者日あたりアラート数、1診察あたりアラート数、1医師1日あたりアラート数。単なる総数では、診療量や患者重症度の差を補正できない。

**陽性率・アラート発火率**  
AIやCDSが対象ケースのうち何%にアラートを出すか。感度を上げるために閾値を下げると発火率は上がりやすい。発火率が高いモデルは、[[decision thresholdの決め方|閾値設定]]とセットで評価する。

**false positive率とPPV**  
アラートが出たが、実際には臨床的に介入不要、対象事象なし、または推奨が不適切だった割合。医療現場では、統計上の偽陽性だけでなく「正しくても今この医師に出す必要がない」通知も低価値アラートとして扱う必要がある。これは[[PPVの読み方|PPV]]と[[有病率と予測値の関係]]の問題でもある。

**acceptance rate / action rate**  
アラートに従って注文変更、薬剤中止、検査追加、専門家相談、確認記録などの行動が起きた割合。非割り込み型アラートでは、クリック、オーダーセット起動、推奨アクション選択などで定義する。

**override rate / ignore rate**  
割り込み型アラートで、医師が警告を上書きして元の注文や方針を続行した割合。非割り込み型では、表示されたが操作されなかった割合、確認されなかった割合、推奨行動が起きなかった割合を無視率に近い指標として扱う。

**上書きの妥当性**  
overrideがすべて危険とは限らない。患者が過去に同じ薬剤を安全に使用していた、代替薬がない、モニタリング計画がある、などの理由で妥当な上書きもある[3][5]。評価では「上書き率」だけでなく「不適切な上書き率」を見る。

## 主要論点

### 1. アラート数は分母を固定して読む

アラート総数だけでは、診療量が多い施設や重症患者を多く診る部署ほど悪く見える。評価では次のように分母を固定する。

| 指標 | 例 | 読み方 |
|---|---:|---|
| 処方あたりアラート | 100処方あたりDDIアラート数 | 薬剤CDSの負荷 |
| encounterあたりアラート | 1外来診察あたりBPA数 | 診察中の認知負荷 |
| 患者日あたりアラート | ICU 1患者日あたりアラーム数 | 監視環境のノイズ |
| 医師あたりアラート | 1医師1日あたり件数 | 個人の疲弊負荷 |
| 反復アラート率 | 同一患者・同一医師・同一期間で再提示された割合 | 低情報価値の代理指標 |

Anckerらは、112人のプライマリケア医療者、430,803 encounter、1,266,325件の診療リマインダー、326,203件の薬剤相互作用・薬剤アレルギーアラートを用いて評価した[1]。この規模のデータでは、件数だけでなく、同一患者内の反復、encounterあたり件数、患者複雑性を分けて見ることが必要になる。

### 2. 陽性率・false positive・PPVはalert fatigueの入口指標である

低い陽性率、低いPPV、高いfalse positive率は、alert fatigueの主要な原因である。アラートが出ても多くが臨床的に不要であれば、医師は「このシステムは信頼できない」と学習し、重要なアラートにも反応しにくくなる[1][2]。

AIアラートのPPVは、次の形で整理できる。

$$
PPV = \frac{TP}{TP + FP}
$$

ただし、alert fatigue評価では、統計上のFPだけでは足りない。臨床現場では次の3種類を分ける必要がある。

| 種類 | 意味 | 例 |
|---|---|---|
| 統計的false positive | 対象事象が実際には起きない | 敗血症アラート後に敗血症でなかった |
| 臨床的false positive | 事象はありうるが介入不要 | 既に治療中、既に確認済み、軽微で行動不要 |
| 文脈的false positive | 情報は正しいが相手・時点・表示形式が不適切 | 夜間当直に低優先度通知、既読情報の反復提示 |

CDS評価では、この3つを別々に数えないと、モデル性能の改善とアラート疲弊の改善が一致しない。[[specificityの読み方]]や[[偽陽性が危険な医療AI]]で扱う偽陽性は、実装時には「人間が処理するノイズ」として再評価される。

### 3. override rateは高くても、解釈には妥当性評価が必要

薬剤関連CDSでは、高いoverride rateが繰り返し報告されている。Bryantらは、461人の医師、18,354件の医師入力処方に対して2,455件の可視アラートが発生し、その93%が上書きされたと報告した[6]。薬物相互作用アラートでは上書き率95.1%、薬剤アレルギーでは90.9%だった[6]。

一方で、上書きがすべて悪いわけではない。Nanjiらの入院薬剤CDS研究では、患者アレルギー、薬物相互作用、重複薬剤アラートの上書き率は全体で73.3%だったが、上書き理由の約60%は妥当と判定された[3]。システマティックレビューでも、平均上書き率は46.2%から96.2%、上書きの妥当性は29.4%から100%まで幅があった[5]。

したがって、評価表には少なくとも次を置く。

| 指標 | 目的 |
|---|---|
| override rate | アラートが止められている割合を見る |
| appropriate override rate | 医師の上書きが臨床的に妥当だった割合を見る |
| inappropriate override rate | 本当に危険な無視・上書きを数える |
| reason quality | 「医師判断」だけでなく、具体的理由が記録されているかを見る |
| post-override harm | 上書き後に有害事象、再入院、治療遅延が増えたかを見る |

### 4. 反復アラートは低価値アラートの強い候補である

Anckerらは、同じ患者に同じ医療者へ同年内に繰り返し出るアラートを「低情報価値」の代理指標として扱った[1]。診療リマインダーの中央値で26.2%、薬剤アラートの中央値で31.8%が同一患者内の反復だった[1]。さらに、診療リマインダーでは1 encounterあたりの追加リマインダーごとに受諾可能性が30%低下し、反復リマインダー割合が5ポイント上がるごとに受諾可能性が10%低下した[1]。

これは医療AIの実装にも直接関係する。たとえば同じ入院患者に毎時間「高リスク」を出し続ける敗血症AI、同じ検査値異常を複数職種に重複通知するCDS、既に対応済みの所見を消せない画像AIは、モデル自体が正しくてもalert fatigueを作る。

### 5. 医療機器アラーム疲労は患者安全上の実害を示す参照例である

CDSアラートと医療機器アラームは同一ではないが、患者安全上は参考になる。Joint CommissionのSentinel Event Alert 50は、病院ではユニットごとに数千、病院全体で数万のアラーム信号が日々発生しうること、85-99%が臨床介入を要しない可能性があることを示した[7]。同資料は、2009年1月から2012年6月までに報告された98件のアラーム関連イベントのうち80件が死亡、13件が永続的機能喪失、5件が予期しない追加治療または入院延長だったと報告している[7]。

APSF日本語版も、アラーム疲労を患者安全上の問題として扱い、治療処置中の高頻度アラーム、誤報、鈍感化、対応遅れのリスクを説明している[8]。日本語でCDS alert fatigueそのものを扱う公的資料は限られるが、医療事故情報収集等事業は、事故・ヒヤリハットを収集、分析、公開し、医療安全対策に活用する枠組みとして参照できる[9][10]。

### 6. CDS評価では「5 rights」と実装後モニタリングを組み込む

AHRQ PSNetは、CDSSが処方エラーなどを予防しうる一方で、過剰または標的化不十分な警告がalert fatigueを招くと整理している[2]。評価はモデルの[[AUROCの意味と限界|AUROC]]、感度、特異度だけでなく、次の実装条件を含めるべきである。

- 正しい情報か。
- 正しい相手に届くか。
- 正しい形式か。
- 正しいチャネルか。
- 正しいタイミングか。

FDAのCDSソフトウェアFAQは、時間依存・生命危機に関わる出力がアラームやアラートで医療者に通知される場合、医療者が推奨の根拠を理解する時間があるとは限らず、非デバイスCDSの条件を満たしにくいと説明している[11]。これは、alert fatigue評価を「UI改善」だけでなく、リスク分類、規制、責任分界、監視体制の問題として扱う必要があることを示す。

## 信頼できるソースの読み方

| 問い | 優先ソース | 読み方 |
|---|---|---|
| alert fatigueの機序 | Anckerらの実証研究、ヒューマンファクター文献 | 認知負荷、反復、低情報価値を分けて読む |
| override rateの実態 | 薬剤CDSの観察研究、システマティックレビュー | 上書き率だけでなく妥当性、アラート種別、分母を見る |
| CDSの患者安全上の位置づけ | AHRQ PSNet、FDA CDS guidance/FAQ | CDSSの有効性、限界、規制上の扱いを分ける |
| アラーム疲労の実害 | Joint Commission、APSF | 医療機器アラームとCDSアラートを混同せず、患者安全上の類推として使う |
| 日本語での確認 | 厚労省、日本医療機能評価機構、APSF日本語版 | 直接のCDS資料が少ないため、医療安全・アラーム疲労の枠組みとして読む |

このテーマでは、単一施設のoverride rateを一般化しすぎないことが重要である。アラートの種類、EHR製品、薬剤知識ベース、施設のカスタマイズ、医師の職種、患者重症度、法的・組織的圧力で数値は大きく変わる。

## 日本語ソースで確認した点

日本語で「CDS alert fatigueの評価指標」を包括的に示す公的資料は多くない。確認できた日本語資料では、APSF日本語版が「アラーム疲労と患者安全」として、医療機器の誤報・高頻度アラームが医療者の鈍感化と対応遅れにつながるリスクを説明している[8]。

厚生労働省は、医療事故情報収集等事業について、医療機関から報告された事故等事案やヒヤリ・ハット事例を分析し、医療安全対策に有用な情報として共有・公開する事業だと説明している[9]。日本医療機能評価機構の医療事故情報収集等事業サイトも、報告書、分析テーマ、再発・類似事例、医療安全情報を公開している[10]。このノートでは、これらを「AI/CDSアラートの直接評価基準」ではなく、アラート疲弊が患者安全問題として扱われるべきことを確認する補助ソースとして位置づける。

## 限界と未解決問題

- alert fatigueには統一された単一指標がない。override rate、acceptance rate、無反応率、反復率、false positive率は、それぞれ別の側面を測る。
- 高いoverride rateは、アラートが悪い場合と、医師の判断が危険な場合の両方で起きる。妥当性レビューなしに結論を出せない。
- アラートの「正しさ」と「出す価値」は異なる。正しいアラートでも、既に対応済み、低優先度、相手違い、時点違いなら低価値になりうる。
- 患者安全への影響は、アラート受諾率だけでは測れない。重要アラートの見逃し、有害事象、治療遅延、過剰検査、医師の認知負荷、バーンアウトまで見る必要がある。
- 医療AIでは、オフライン性能、ライブ実装、臨床行動変化、患者アウトカムの間にギャップがある。[[clinical utilityとは何か|clinical utility]]評価と実装科学の設計が必要である。

## 次に学ぶべき概念

- clinical decision support
- alarm fatigue
- override appropriateness
- positive predictive value
- false positive rate
- alert burden
- human factors engineering
- workflow integration
- noninterruptive alert
- interruptive alert
- tiered alerting
- clinical utility
- implementation science
- post-market surveillance
- safety monitoring

## 関連ノート

- [[サブグループ評価]]
- [[モデル更新の評価]]
- [[ラベル品質の評価]]
- [[医療経済評価]]
- [[患者アウトカム評価]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の主要テーマに「CDS評価とalert fatigue」「実装時の患者安全」「human factors評価」を追加する候補。
- 「臨床有用性と患者アウトカム」系の項目に、本ノート `alert fatigueの評価` を追加する候補。
- 「偽陽性・PPV・decision threshold」系の流れから、アラート発火率、false positive、override rateへ進む学習導線を作る候補。

## 参考文献

[1] Ancker JS, Edwards A, Nosal S, Hauser D, Mauer E, Kaushal R. Effects of workload, work complexity, and repeated alerts on alert fatigue in a clinical decision support system. *BMC Medical Informatics and Decision Making*. 2017;17:36. https://doi.org/10.1186/s12911-017-0430-8

[2] Agency for Healthcare Research and Quality, PSNet. *Clinical Decision Support Systems*. Last reviewed 2025. https://psnet.ahrq.gov/primer/clinical-decision-support-systems

[3] Nanji KC, Slight SP, Seger DL, et al. Medication-related clinical decision support alert overrides in inpatients. *Journal of the American Medical Informatics Association*. 2018;25(5):476-481. https://doi.org/10.1093/jamia/ocx115

[4] Van Dort BA, Zheng WY, Sundar V, Baysari MT. Optimizing clinical decision support alerts in electronic medical records: a systematic review of reported strategies adopted by hospitals. *Journal of the American Medical Informatics Association*. 2021;28(1):177-183. https://doi.org/10.1093/jamia/ocaa279

[5] Poly TN, Islam MM, Yang HC, Li Y-CJ. Appropriateness of Overridden Alerts in Computerized Physician Order Entry: Systematic Review. *JMIR Medical Informatics*. 2020;8(7):e15653. https://doi.org/10.2196/15653

[6] Bryant AD, Fletcher GS, Payne TH. Drug Interaction Alert Override Rates in the Meaningful Use Era: No Evidence of Progress. *Applied Clinical Informatics*. 2014;5(3):802-813. https://doi.org/10.4338/ACI-2013-12-RA-0103

[7] The Joint Commission. *Sentinel Event Alert 50: Medical device alarm safety in hospitals*. 2013. https://www.jointcommission.org/en-us/knowledge-library/newsletters/sentinel-event-alert/issue-50/

[8] Anesthesia Patient Safety Foundation. Ruskin KJ, Bliss JP. アラーム疲労と患者安全. 2019. https://www.apsf.org/ja/article/%E3%82%A2%E3%83%A9%E3%83%BC%E3%83%A0%E7%96%B2%E5%8A%B4%E3%81%A8%E6%82%A3%E8%80%85%E5%AE%89%E5%85%A8/

[9] 厚生労働省. 医療事故情報収集等事業について. https://www.mhlw.go.jp/stf/newpage_22786.html

[10] 公益財団法人日本医療機能評価機構. 医療事故情報収集等事業. https://www.med-safe.jp/

[11] U.S. Food and Drug Administration. Clinical Decision Support Software Frequently Asked Questions (FAQs). Content current as of 2026. https://www.fda.gov/medical-devices/software-medical-device-samd/clinical-decision-support-software-frequently-asked-questions-faqs

## 更新ログ

- 2026-04-30: 初版作成。CDS評価、処方アラート、医療機器アラーム疲労、患者安全資料、日本語ソース確認をもとに、alert fatigueの評価指標を整理した。
