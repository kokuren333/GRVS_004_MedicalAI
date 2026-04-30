---
title: "decision thresholdの決め方"
description: "医療AIの連続スコアを陽性・陰性に分ける閾値を、感度、特異度、偽陽性・偽陰性の害、decision curve analysis、臨床ワークフローから決めるための整理。"
aliases:
  - "decision threshold"
  - "判定閾値"
  - "カットオフ値"
tags:
  - vault/医療AI評価
  - 種別/リサーチノート
  - 医療AI評価/診断性能
  - 医療AI評価/臨床有用性
research_question: "AI出力を陽性・陰性に分ける閾値を、感度、特異度、害と利益、臨床ワークフローでどう決めるか。decision curve analysis と臨床評価資料から何を確認すべきか。"
source_policy: "DCA原著・臨床意思決定の閾値理論・AI/診断精度の報告ガイドライン・規制/公的資料を優先し、日本語ではPMDAと国立がん研究センターの資料を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# decision thresholdの決め方

## このノートの問い

医療AIが連続スコアや確率を出すとき、どこから「陽性」として介入・精査・アラートに回すべきか。ここでは、単にAUCが高い点やYouden indexが最大になる点を選ぶのではなく、偽陰性の害、偽陽性の害、感度・特異度のトレードオフ、患者集団の有病率、臨床ワークフローの受け皿、decision curve analysis（DCA）を組み合わせて decision threshold を決める考え方を整理する。

## 先に要点

- decision threshold は「モデルが正しそうな点」ではなく、「そのスコアを超えたら次の行動を起こす価値がある点」である。臨床意思決定の閾値理論では、疾患確率が治療・精査の閾値を超えたときに行動する、という形で害と利益を明示する[1]。
- 閾値を下げると一般に [[sensitivityの読み方|感度]] は上がり、偽陰性は減るが、[[specificityの読み方|特異度]] は下がり、偽陽性と後続業務が増える。閾値を上げるとその逆になる。
- Youden index（感度 + 特異度 - 1）やROC上の「最適」カットオフは便利な候補生成法だが、偽陽性と偽陰性の害を同じ重みに置くとは限らず、臨床的な最適閾値とは限らない[4]。
- DCAは、閾値確率ごとに「真陽性を得る利益」と「偽陽性を出す害」を同じ単位に換算し、net benefitでモデル、全員介入、誰にも介入しない戦略を比較する方法である[2][3]。
- AI医療機器・臨床AIでは、固定した閾値だけでなく、使用目的、対象患者、データセット、AI index test、バイアス、公平性、施設差、人間-AIチームの性能、導入後モニタリングまで報告・評価する必要がある[5][6][7][8]。
- 実務では「候補閾値を統計的に出す」「臨床的な害と利益を定義する」「DCAで有用な閾値範囲を見る」「ワークフロー容量で絞る」「外部検証・前向き評価・導入後監視で固定または改定する」の順に進める。

## 背景

医療AIの多くは、確率、リスクスコア、異常度、優先度などの連続値を出す。臨床現場ではそのまま連続値を眺めるだけでなく、「精密検査に回す」「読影者に強調表示する」「救急トリアージを上げる」「陰性として帰宅可とする」などの行動に接続するため、どこかで陽性・陰性、または高リスク・低リスクに分ける必要がある。

この分割点が decision threshold である。閾値の選択はモデル評価の末尾に置かれがちだが、実際にはAIの使用目的そのものを決める。たとえば、見逃しが致命的な救急疾患では低めの閾値で感度を優先する場面がある。一方、健康な多数を対象にする検診や、陽性後に侵襲的検査が続く用途では、偽陽性の害と医療資源消費が大きく、特異度と [[PPVの読み方|PPV]] も重視される[9][10]。

## 基本概念

### 閾値を動かすと何が変わるか

AIスコアを $s$、閾値を $t$ とすると、一般に $s \geq t$ を陽性、$s < t$ を陰性とする。閾値 $t$ を下げれば陽性判定が増え、真陽性も偽陽性も増えやすい。閾値 $t$ を上げれば陽性判定は減り、偽陽性は減るが、偽陰性が増えやすい。

この動きは [[混同行列から医療AIを読む]]、[[sensitivityの読み方]]、[[specificityの読み方]]、[[PPVの読み方]]、[[NPVの読み方]] と一体で読む必要がある。とくに低有病率の集団では、特異度が少し下がるだけで偽陽性の絶対数が大きくなり、PPVが低く見えやすい。これは [[有病率と予測値の関係]] と同じ問題である。

### 治療・精査の閾値確率

臨床意思決定の閾値理論では、疾患がある確率がある値を超えたら治療または追加検査を行い、下回れば行わないと考える[1]。DCAの文脈では、閾値確率 $p_t$ は、偽陽性の害 $L$ と真陽性から得る利益 $P$ の比から次のように解釈できる[3]。

$$
\frac{p_t}{1-p_t}=\frac{L}{P}
$$

つまり、閾値確率が低いほど「偽陽性が多少増えても、真陽性を拾う価値が高い」と置いている。閾値確率が高いほど「陽性扱いの害が大きいので、かなり確からしくないと介入しない」と置いている。

### Net benefit

DCAでよく使われる標準的な net benefit は、人数を $N$ として次の形で表せる[2][3]。

$$
\mathrm{Net\ Benefit}=\frac{TP}{N}-\frac{FP}{N}\times\frac{p_t}{1-p_t}
$$

この式では、真陽性を増やす利益から、偽陽性を出す害を閾値確率で重み付けして引く。モデルの曲線が「全員介入」や「誰にも介入しない」より高い閾値範囲であれば、その範囲では臨床的に使う価値がある候補になる。

## 主要論点

### 1. まず「陽性後の行動」を決める

閾値はスコア単体では決められない。陽性後に何が起こるかで、許容できる偽陽性率と偽陰性率が変わる。例として、陽性後の行動が「読影者に注意喚起するだけ」なら偽陽性の害は比較的小さいかもしれない。一方、陽性後に侵襲的検査、抗凝固、入院、手術、告知、保険上の不利益が続くなら、偽陽性の害は大きい。

逆に、陰性後に患者を帰宅させる、フォローアップを省く、治療を遅らせる用途では、偽陰性の害が大きい。[[偽陰性が危険な医療AI]] で扱うような疾患では、感度を優先した閾値を候補にしつつ、陽性後の確認検査で偽陽性を吸収する設計が必要になる。

### 2. Youden indexは候補であって結論ではない

Youden index は $J=\mathrm{sensitivity}+\mathrm{specificity}-1$ を最大化する閾値を選ぶ方法で、診断マーカーの初期検討では便利である。しかし、Youden index は臨床上の偽陽性コストと偽陰性コストを明示的に入力しない。Smitsは、Youden indexを用いると暗黙のコスト比が有病率と結びつき、意思決定者の選好を本当に表しているとは限らないと論じている[4]。

したがって、Youden index最大の点は「統計的な出発点」として扱う。最終閾値は、疾患の重篤度、治療可能性、追加検査の侵襲、患者の価値観、医療資源、臨床導線に照らして見直す。

### 3. DCAで「使う価値のある閾値範囲」を見る

DCAの強みは、AUCや感度・特異度だけでは見えない臨床的帰結を閾値ごとに比較できる点にある。VickersとElkinの原著は、予測モデルを精度指標だけで評価すると臨床的帰結を扱えないため、閾値確率における害と利益から net benefit を計算する方法を提案した[2]。

実務では、1点の閾値をいきなり決めるより、DCAで次を確認する。

- 想定される臨床閾値範囲で、AIが「全員陽性扱い」や「全員陰性扱い」より高い net benefit を持つか。
- 閾値を少し動かしても net benefit が大きく崩れないか。
- 施設・サブグループ・疾患重症度別に、有用な閾値範囲が変わらないか。
- 陽性後の行動が複数ある場合、1段階閾値ではなく低・中・高リスクの多段階運用にした方がよいか。

### 4. 臨床ワークフロー容量を閾値に反映する

閾値は、統計と倫理だけでなく運用設計でもある。陽性数が1日10件なら対応できるが、100件なら読影者・検査枠・救急導線を圧迫する、ということがある。閾値を下げて感度を上げても、後続の精査が詰まり、真陽性の治療開始が遅れるなら、全体としての利益は下がりうる。

DECIDE-AIは、臨床AIを単なるアルゴリズムではなく、AIシステム、使用者、導入環境が相互作用する複雑な介入として評価する必要を強調している。早期臨床評価では、小規模の実臨床環境で性能、安全性、人間工学的要素を確認することが重要である[7]。したがって閾値は、オフライン検証だけでなく、実際のワークフローで「誰が、いつ、何を見て、どの行動を取るか」まで含めて評価する。

### 5. AIでは閾値の固定性と更新管理を明示する

AIモデルは、データ分布、施設、装置、前処理、バージョン更新、導入後のユーザー行動によって性能が変わる。STARD-AIは、AI中心の診断精度研究に対して、データセット実務、AI index test、評価方法、アルゴリズムのバイアスと公平性を報告することを求めている[5]。TRIPOD+AIも、回帰・機械学習を問わず臨床予測モデル研究の透明な報告を重視している[6]。

FDAなどのAI/ML医療機器資料でも、AI/MLは反復的・データ駆動的な開発特性を持ち、全製品ライフサイクルを考慮した安全で有効な開発が必要とされる[8]。したがって、閾値を「承認時の値」として固定するのか、性能監視に基づき再較正・再設定するのか、変更時にどの検証を行うのかを事前に決める必要がある。

## 信頼できるソースの読み方

このテーマでは、ソースを次の順に読むとよい。

1. **臨床意思決定の理論**  
   Pauker/Kassirerの閾値理論は、疾患確率、治療の利益、治療しない害、治療の害を結びつける基礎として読む[1]。

2. **Decision curve analysis**  
   Vickers/Elkinの原著とDCA revisitedは、閾値確率、net benefit、全員介入・誰にも介入しない戦略との比較を理解する中心資料である[2][3]。

3. **カットオフ最適化の統計的限界**  
   Youden indexなどの「最適」カットオフは、臨床的害と利益を十分に表さない場合がある。統計的候補と臨床的決定を分けて読む[4]。

4. **AI/診断精度・予測モデルの報告ガイドライン**  
   STARD-AI、TRIPOD+AI、DECIDE-AIは、閾値を含む性能評価を、データセット、対象者、使用環境、人間-AI相互作用、バイアス、公平性、一般化可能性と一緒に読むための枠組みである[5][6][7]。

5. **規制・公的資料**  
   FDAやPMDAの資料は、製品ライフサイクル、使用目的、市販後性能変化、評価データ、臨床的安全性の観点を補う[8][9]。

## 日本語ソースで確認した点

日本語では、PMDAの「AIを活用したプログラム医療機器に関する専門部会」が、AIを活用したSaMDについて国内外の規制・安全規格、バイアス、市販後学習、評価データ再利用などの課題を検討していることを確認した[9]。また、PMDA関係者によるJ-STAGE総説では、消化器内視鏡領域を中心にAIを用いたプログラム医療機器の薬事承認審査の現状が整理されている[9]。

国立がん研究センターのがん検診資料では、対策型検診は集団全体の死亡率減少を目的とし、限られた資源の中で利益と不利益のバランスを考慮して集団利益を最大化するものと説明されている[10]。また、がん検診の不利益として偽陰性、偽陽性、過剰診断、偶発症が挙げられ、偽陽性により不要な精密検査や心理的負担が生じることも説明されている[10]。これは、AI閾値を決めるときにも「感度を上げれば常によい」とは言えないことを示す日本語の確認材料になる。

## 限界と未解決問題

- DCAは有用だが、閾値確率が本当に患者・医師・施設の価値観を表しているとは限らない。患者選好をどう測るかは別問題である。
- 偽陽性と偽陰性の害は疾患、患者背景、施設、時間帯、医療資源で変わる。単一閾値を全国・全施設に適用できるとは限らない。
- 閾値を後から評価データに合わせて選ぶと、性能が過大評価される。開発データで選んだ閾値は、独立した外部検証と前向き評価で確認する必要がある。
- 多段階ワークフローでは、陽性・陰性の2値化より、低リスク、要フォロー、要確認検査、緊急対応などの複数閾値が現実的な場合がある。
- AI導入後は、人間がAI出力に過信・無視・回避することで実効性能が変わる。アルゴリズム単体の感度・特異度だけでは、運用後の安全性を保証できない[7]。

## 次に学ぶべき概念

- decision curve analysis
- net benefit
- threshold probability
- Youden index
- cost-benefit analysis
- clinical utility
- calibration
- external validation
- prospective validation
- workflow impact analysis
- human factors / usability engineering
- post-market performance monitoring

## 関連ノート

- [[decision curve analysisの基礎]]

## MOC更新候補

- `00_MOC/MOC｜医療AI評価.md` の「閾値設定と臨床意思決定」または「臨床有用性と患者アウトカム」に、本ノート `[[decision thresholdの決め方]]` を追加候補とする。
- 既存ノート `[[sensitivityの読み方]]`、`[[specificityの読み方]]`、`[[PPVの読み方]]`、`[[NPVの読み方]]`、`[[有病率と予測値の関係]]` と相互参照候補。
- 未作成の「decision curve analysisの読み方」「net benefitの計算」を、DCA系の下位ノート候補とする。

## 参考文献

[1] Kassirer, J. P., & Pauker, S. G. (1980). The Threshold Approach to Clinical Decision Making. *New England Journal of Medicine*, 302(20), 1109-1117. https://doi.org/10.1056/NEJM198005153022003

[2] Vickers, A. J., & Elkin, E. B. (2006). Decision Curve Analysis: A Novel Method for Evaluating Prediction Models. *Medical Decision Making*, 26(6), 565-574. https://doi.org/10.1177/0272989X06295361

[3] Baker, S. G., Cook, N. R., Vickers, A., & Kramer, B. S. (2011). Decision curve analysis revisited: overall net benefit, relationships to ROC curve analysis, and application to case-control studies. *BMC Medical Informatics and Decision Making*, 11, 45. https://doi.org/10.1186/1472-6947-11-45

[4] Smits, N. (2010). A note on Youden's J and its cost ratio. *BMC Medical Research Methodology*, 10, 89. https://doi.org/10.1186/1471-2288-10-89

[5] Sounderajah, V., Guni, A., Liu, X., et al. (2025). The STARD-AI reporting guideline for diagnostic accuracy studies using artificial intelligence. *Nature Medicine*, 31, 3283-3289. https://doi.org/10.1038/s41591-025-03953-8

[6] Collins, G. S., Moons, K. G. M., Dhiman, P., et al. (2024). TRIPOD+AI statement: updated guidance for reporting clinical prediction models that use regression or machine learning methods. *BMJ*, 385, e078378. https://doi.org/10.1136/bmj-2023-078378

[7] Vasey, B., Nagendran, M., Campbell, B., et al. (2022). Reporting guideline for the early-stage clinical evaluation of decision support systems driven by artificial intelligence: DECIDE-AI. *Nature Medicine*, 28, 924-933. https://doi.org/10.1038/s41591-022-01772-9

[8] U.S. Food and Drug Administration. (2025). Artificial Intelligence in Software as a Medical Device; Good Machine Learning Practice for Medical Device Development: Guiding Principles. https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-software-medical-device ; https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles

[9] 独立行政法人 医薬品医療機器総合機構. AIを活用したプログラム医療機器に関する専門部会. https://www.pmda.go.jp/rs-std-jp/subcommittees/0024.html ; 内田大輔, 河原﨑秀一, 伊熊睦博. (2021). 人工知能（AI）を用いたプログラム医療機器：PMDAの視点から. *日本消化器内視鏡学会雑誌*, 63(11), 2297-2307. https://doi.org/10.11280/gee.63.2297

[10] 国立がん研究センター がん情報サービス. がん検診について（一般の方へ／医療関係者の方へ）. https://ganjoho.jp/public/pre_scr/screening/about_scr01.html ; https://ganjoho.jp/med_pro/cancer_control/screening/screening.html

## 更新ログ

- 2026-04-30: 初版作成。decision threshold、DCA、臨床ワークフロー、日本語公的資料を整理。
