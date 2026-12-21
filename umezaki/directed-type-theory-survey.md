# 有向型理論の先行研究と実装の調査メモ

AnTT（Cartesian cubical type theory）に有向区間 𝟚 を足すことを考えるための下調べ（2026-12-19）。まだ作るかどうかは決めていない。

---

## 0. 要点

- **理論の中心**は Riehl–Shulman の単体的型理論（2017）。HoTT に有向区間（≤ を持つ全順序束）と、形（shape）の上の拡張型を足し、Segal 型・Rezk 型を ∞-圏として扱う
- **実装**は Rzk（Kudasov）が唯一の本格的なもの。Riehl–Shulman の理論の計算的な変種を実装し、∞-圏の米田の補題の初めての形式化に使われた。ライブラリは sHoTT。ただし cubical ではない
- **cubical に有向区間を足す**先行研究がある：Weaver–Licata の双立方体（bicubical）有向型理論。有向 univalence の構成的なモデルを与え、**cooltt を拡張した試作実装**もある。AnTT は cooltt のコファイブレーションと拡張型を受け継いでいるので、これがいちばん近い先行例
- **宇宙と有向 univalence**は 2024〜2026 年に大きく進んだ：Gratzer–Weinberger–Buchholz（triangulated type theory、空間の ∞-圏、米田埋め込み、∞-圏の ∞-圏）、Cavallo–Riehl–Sattler（∞-トポスの単体的対象での有向 univalence）
- **型理論以外の道**：Lean の ∞-コスモス計画（公理的）、Cisinski–Cnossen–Nguyen–Walde の総合的圏論の本（公理的、agda-unimath に形式化あり）

---

## 1. 単体的型理論の基礎

- **Riehl–Shulman, A type theory for synthetic ∞-categories**（Higher Structures 1(1), 2017; arXiv:1705.07442）
  - HoTT の上に、(∞,1)-圏の総合的な理論の基礎を与える
  - 三層構造：立方体（点の住む空間）、トープ（その制限）、型と項
  - 拡張型（Lumsdaine–Shulman のアイディア）が中心
  - 米田の補題（9節）、Rezk 型（10節）、随伴（11節）、単体的空間での意味論（付録 A）
  - Riehl の講演の要約：「依存米田の補題は、HoTT のパス帰納法の有向版」
- **Buchholtz–Weinberger, 総合的なファイバー付き (∞,1)-圏論**（arXiv:2105.01724）：cocartesian ファイブレーションと、その米田の補題
- **Weinberger の学位論文**（arXiv:2202.13132）：ファイブレーションと意味論
- **Bardomiano Martínez**（arXiv:2202.12386）：単体的 HoTT での極限・余極限

## 2. 宇宙と有向 univalence

- **Gratzer–Weinberger–Buchholz, Directed univalence in simplicial homotopy type theory**（arXiv:2407.09146、v2 は 2026-01）
  - 単体的型理論で、非自明な射を持つ型を初めて構成
  - モダリティと新しい推論原理を足した **triangulated type theory** で、離散型の宇宙 𝒮（空間の ∞-圏）を作り、有向 univalence（𝒮 の射 = 普通の関数）を証明
  - 例として「リストの和」と「モノイド準同型」の可換性が、可逆でない f については univalence から出ないことを動機に挙げる（構造準同型原理）
- **Gratzer–Weinberger–Buchholz, The Yoneda embedding in simplicial type theory**（arXiv:2501.13229）
  - 前の仕事の 𝒮 を使って前層の圏を定義し、米田埋め込み、前層の圏の普遍性、随伴、Kan 拡張、Quillen の定理 A を扱う
  - 「難しい ∞-圏論の結果を、ずっと少ない複雑さで出せる」という証拠を示したと主張
- **Gratzer–Weinberger–Buchholz, The ∞-category of ∞-categories in simplicial type theory**（LICS 2026; arXiv:2602.02218）
  - もともと cubical type theory のために開発された技法を使って空間の ∞-圏を構成する、という流れの延長
  - 構造準同型原理の新しい例
- **Cavallo–Riehl–Sattler, Directed univalence for simplicial objects in an ∞-topos**（arXiv:2607.02420、2026-07）
  - 任意の ∞-トポスの単体的対象で有向 univalence を確立
  - 2017 年の研究集会から始まった仕事。有向 univalence の公理の最初の記録は Nuyts の修士論文とのこと

## 3. cubical な有向型理論（AnTT にいちばん近い）

- **Weaver–Licata, A Constructive Model of Directed Univalence in Bicubical Sets**（LICS 2020; doi:10.1145/3373718.3394794）
  - cubical type theory から出発し、二つ目の区間で Hom 型を定義、共変ファイブレーションの宇宙を作って有向 univalence を内部で構成する方針
  - 単体的集合での構成的なモデルは知られていないので、cubical 側で構成的なモデルを与える
- **Weaver の学位論文 Bicubical Directed Type Theory**（Princeton, 2024-11）
  - 路（パス）と有向の射の二種類を、どちらも cubical なデータで表す
- **Licata–Weaver, Theory and Implementation of Bicubical Directed Type Theory**（HoTT 2023 の要旨）
  - **cooltt を拡張した試作実装**（進行中）
  - Dedekind 立方体の connection を実装しなくて済む、共変ファイブレーションの一般化した定義。不等式のコファイブレーションを持つ任意の立方体圏で使える
  - 拡張型に「ファイバーごとに Kan な変数」の新しい文脈領域を足し、充填問題を Kan 型の中に留める
  - 有向 univalence を持つ共変ファイブレーションの宇宙はまだ未対応
  - コードの所在は要旨には書かれていない
- **Gratzer–Weinberger–Buchholz による位置づけ**：Weaver–Licata は計算の振る舞いがよい代わりに、∞-圏論を正しく扱えない、という別のトレードオフを取っている。構成的なモデルなので canonicity が成り立つと予想されている
- **Doherty–Kapulkin–Lindsey–Sattler, Cubical models of (∞,1)-categories**（Memoirs AMS 297, 2024; arXiv:2005.04853）
  - 立方体集合の上の Joyal 型のモデル構造。ファイブラント対象は内側の開いた箱への持ち上げで定義（cubical quasi-category）
  - Joyal のモデル構造との Quillen 同値には connection が少なくとも一つ必要。**AnTT は connection を意図して持たない**ので、この点は注意が要る

## 4. 実装とライブラリ

- **Rzk**（https://github.com/rzk-lang/rzk、BSD-3、Haskell、Hackage の最新は 0.10.0）
  - Riehl–Shulman の論文を「動かす」ために始まった実験的な証明支援系
  - 内部にトープ層のソルバ（形の論理の自動証明器）を持つ。関連プロジェクト simple-topes
  - 論文：Kudasov–Sim–Ahrens, Rzk: a Proof Assistant for Synthetic ∞-Categories（arXiv:2607.12207）。Riehl–Shulman の理論の計算的な変種を実装し、元の理論との間の翻訳が忠実で、自然な断片では保守的であることを示す
  - Rzk を使った展開：Lossin の修士論文（cocartesian ファイブレーション）、Lean 4 ゲーム風の証明ゲーム（米田ゲーム）、**有向 univalence へ向けたモダリティの拡張（Talipov–Kudasov）**、ICERM の研究集会「Teaching Higher Category Theory with Computers」（2026-08）の実習
- **sHoTT ライブラリ**（https://github.com/rzk-lang/sHoTT、表示 rzk-lang.github.io/sHoTT/）：単体的 HoTT と総合的 ∞-圏論の形式化
- **Kudasov–Riehl–Weinberger, Formalizing the ∞-Categorical Yoneda Lemma**（CPP 2024; arXiv:2309.08340）
  - Rzk による ∞-圏論の最初の形式化
  - 総合的な理論のおかげで、多くの構成が自動的に自然・関手的になる
  - 当時の Rzk は実験段階で、暗黙引数・タクティク・型クラスがなく、証明が細かくなりがちとのこと
  - 論文に合わせた凍結版は emilyriehl.github.io/yoneda/

## 5. 型理論以外の道（比較のため）

- **∞-コスモス計画**（Lean、https://emilyriehl.github.io/infinity-cosmos/）
  - Riehl・Carneiro・Verity が率いる。∞-コスモス（単体的豊穣圏）という公理的な枠組みで、Mathlib の 1-圏・2-圏・豊穣圏の理論を使って ∞-圏論の基本を形式化
  - Riehl は形式化の戦略を「解析的・公理的・総合的」の三つに分け、総合的な戦略には専用の証明支援系（Rzk など）が必要、としている
- **Cisinski–Cnossen–Nguyen–Walde, Synthetic Category Theory**（旧題 Formalization of Higher Categories、執筆中の本）
  - 高次圏論を集合論の上に作るのではなく、公理的に導入する
  - 2026 年に K-理論、ind 対象、安定圏の章が追加
  - agda-unimath に「synthetic category theory」として部分的な形式化がある
  - Sattler–Wärn（HoTT/UF 2026）は、Rocq や Agda での形式化を念頭に、この本の公理を整理する提案をしている

---

## 6. AnTT に 𝟚 を足すことへの示唆（Claude の見立て）

- **最も近い設計は Licata–Weaver の cooltt 拡張**。AnTT は cooltt のコファイブレーションと拡張型を受け継いでいるので、二つ目の区間と不等式コファイブレーションの入れ方は参考にしやすい。connection を避ける共変ファイブレーションの定義は、connection を持たない AnTT と相性がよい
- **トープ（形）の判定**は Rzk のトープ層ソルバ（simple-topes）が参考になる
- **何を目指すかで設計が分かれる**：Weaver–Licata 型（計算がよいが ∞-圏論には弱い）か、Riehl–Shulman / Gratzer–Weinberger–Buchholz 型（∞-圏論を正しく扱えるが、宇宙のためにモダリティなどが必要）か。六関手形式のような応用を見据えるなら後者の発展を追う必要がある
- まず試すなら、Rzk と sHoTT を実際に動かして、Riehl–Shulman 流の書き心地を確かめるのが安上がり
