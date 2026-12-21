# HoTT・cubical 系の証明支援系と AnTT の比較

2026-12-19 の調査メモ。AnTT（Cartesian cubical type theory）と、ホモトピー型理論を扱う他の証明支援系を比べる。

---

## 0. 要点

- HoTT を扱う証明支援系は、等号（パス）と univalence の扱い方で大きく五つの流れに分かれる
  1. **公理として足す（Book HoTT）**：Rocq（Coq）の HoTT ライブラリ、UniMath、Agda の agda-unimath。univalence は公理なので計算しない
  2. **De Morgan（CCHM）型の cubical**：Cubical Agda（agda/cubical、1Lab）、cubicaltt、Aya。区間に反転と connection がある
  3. **Cartesian cubical**：RedPRL、redtt、cooltt、yacctt、cctt、そして **AnTT**。反転と connection がなく、対角 i = j を使う
  4. **区間型つき HoTT（完全な cubical ではない）**：Arend（JetBrains）
  5. **区間を使わない新しい方式**：Narya（高次観測的型理論）
  - 別枠で、有向（∞-圏）向け：Rzk（単体的型理論）、Weaver–Licata の双立方体の試作（cooltt の拡張）
- AnTT は 3 の流れの直系（cooltt のコファイブレーションと拡張型、Cavallo–Harper の帰納型、cctt の評価の工夫を参照）
- AnTT が他と違うのは「利用者が AI であることを前提にした設計」「小さく分離したカーネル（二つ）」「Lean の Mathlib のほぼ全体を翻訳したライブラリ」「速さ」。弱いのは「保守されない研究プレビュー」「人間向けの対話的な機能が薄い」こと

---

## 1. 各証明支援系

### Book HoTT（公理として足す）

- **Rocq（Coq）の HoTT ライブラリ**：univalence・HIT・総合的ホモトピー論・圏論・モダリティを形式化。HIT は Coq の private inductive types で実装、univalence は型クラスとして導入された公理
- **UniMath（Coq）**：Voevodsky の Foundations（2010）が起源。Coq の型システムの小さな部分集合だけを使う方針
- **agda-unimath（Agda）**：`--without-K` と `--exact-split` で、いくつかの公理（postulate）を置く。HIT の計算規則はパスの意味でしか成り立たない。円周は ℤ-torsor の型として構成。排中律や選択公理が必要な数学はまだ少ない
- 共通点：univalence と HIT が計算しない（canonicity がない）。その代わり既存の成熟した証明支援系の上に載る

### De Morgan（CCHM）型の cubical

- **Cubical Agda**：Agda の `--cubical` モード。区間型とパス型、一般化された transport、部分元、hcomp、Glue 型、HIT、cubical な identity 型。区間は De Morgan 代数で、i0・i1 と ∧・∨ の法則が定義的に成り立つ
  - ライブラリ：agda/cubical、1Lab（cubical な HoTT の相互リンクつき参考資料）
  - 意味論上の注意：Swan の identity 型を含む全体の意味論ははっきりしない、と nLab にある
- **cubicaltt**：CCHM の最初の実装（Mörtberg ら）
- **Aya**：Java 製。依存型、パターンマッチ、商帰納帰納型、cubical な機能を持つ。開発中

### Cartesian cubical（AnTT の流れ）

- **RedPRL**：Nuprl 流の計算的型理論。正確な等式（証明無関係）とパスの二層型理論
- **redtt**：拡張型（n 次元立方体の境界をまとめて指定）、暗黙引数、累積的で univalent な宇宙、ユーザー定義の HIT
- **cooltt**：redtt の後継の試作。NbE とエラボレーション。コファイブレーションの選言を除去する仕組みで定義的 η を完全に実装。コファイブレーションのライブラリ kado
- **yacctt**：Cartesian cubical の概念実証（cubicaltt のコードベース）
- **cctt**（Kovács・Cavallo・Jack・Mörtberg）：高速な評価のための実装。環境機械、明示的な区間の代入、閉じた評価の近道、空の合成の回避。Brunerie 数の三つの定義がどれも即座に計算できた
- **AnTT**：cooltt のコファイブレーションと拡張型、V 型、Cavallo–Harper の添字付き HIT を、Agda 風の構文で。カーネルは別に分かれていて二つ（主カーネルと、⊥ を受理しないことを Lean で示した第二のカーネル）

### 区間型つき HoTT

- **Arend**（JetBrains Research、2015年〜）：Isaev の HoTT-I（区間型を持つ HoTT）。区間は二つの構成子と coe で定義され、正則性（区間に依存しない族に沿った coe は恒等）がある。完全な canonicity はない。宇宙はサイズとホモトピーレベルの二つの添字を持つ。IntelliJ の IDE、ライブラリ arend-lib（構成的代数、位相、総合的ホモトピー論）

### 区間を使わない方式

- **Narya**（Shulman ら）：区間を持たない実験的な証明支援系。高次観測的型理論（identity 型を型ごとに観測的に定義する）、内部パラメトリシティ、displayed type theory。OCaml 製

### 有向（∞-圏）向け

- **Rzk**：Riehl–Shulman の単体的型理論。詳細は `directed-type-theory-survey.md`
- **双立方体の有向型理論の試作**（Licata–Weaver）：cooltt の拡張

---

## 2. AnTT と近い系の比較

| | Cubical Agda | cooltt / redtt | cctt | Arend | AnTT |
|---|---|---|---|---|---|
| 区間 | De Morgan（反転・connection あり） | Cartesian | Cartesian | 区間型（正則性あり） | Cartesian（反転・connection・正則性なし） |
| univalence | Glue 型で計算 | V 型で計算 | 計算 | 計算規則は部分的 | V 型で計算 |
| HIT | 一般のスキーマ | ユーザー定義・添字付き | あり | あり（高次帰納帰納型も） | 添字付き HIT |
| Prop | Agda の Prop は別系統 | なし | なし | h-レベル付きの宇宙 | なし（意図して） |
| カーネル | Agda の型検査器と一体 | 一体 | 一体 | 一体 | 分離した小さなカーネル二つ |
| 古典論理 | 公理を置けば可 | — | — | — | `lem`・`ac` をプロジェクトごとに許可 |
| 想定する利用者 | 人間（Emacs の対話） | 研究用 | 研究用 | 人間（IntelliJ） | AI エージェント |
| ライブラリ | agda/cubical、1Lab | 小さい | 小さい | arend-lib | 標準ライブラリ、Cubical の移植、Mathlib の翻訳 |
| 保守 | 活発 | 試作 | 研究 | 活発 | 保守されない研究プレビュー |

速さについて：AnTT のベンチマーク（`antt/bench/cross/`）では、cctt の negPath（not の univalence パスを n 回合成して輸送）で、Cubical Agda は 10³ で約10秒、10⁴ で約30分かかる、と書かれている。AnTT と cctt はずっと速い（同じ表に AnTT 1.05 秒・cctt 0.65 秒 at 10⁵、古い計測）。

---

## 3. 見立て（Claude）

- **数学をたくさん書いて読むなら**：今は Cubical Agda（1Lab・agda/cubical）が最も成熟している。人間が対話的に書く道具立てもそろっている
- **Book HoTT で古典的な既存ライブラリと付き合うなら**：Rocq の HoTT ライブラリや UniMath。ただし univalence は計算しない
- **AnTT の独自性**：
  - Cartesian cubical の理論（cooltt・cctt の流れ）を、AI が大量に書く前提で、速さ・決定性・小さなカーネルに振った実装
  - Lean の Mathlib を翻訳したライブラリを持つので、「cubical な部分」と「古典数学の部分」を同じ系の中で使える。他の cubical 系にはない
  - 弱点：保守されない、人間向けの対話機能が薄い、コミュニティがない
- **∞-圏を見据えるなら**：Rzk（単体的型理論）が実働。cubical に有向区間を足す方向は Licata–Weaver の cooltt 拡張が先行例で、AnTT はその土台（cooltt 系）に近い
