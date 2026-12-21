# 群同型から証明を運ぶ（AnTT の実験）

2026-12-19 の依頼メモ「AnTT で群同型から証明を運ぶ」に沿った実験。

確かめたかったのは次のこと。群同型から一度だけ群構造の間のパスを作れば、そのあとは性質の定義を展開せずに、同じ `subst` で巡回性・可換性・単純性を運べるか。

## 結論

- 群同型 `GroupIso G H`（台の同値と積の保存）から、群のパス `group_iso_to_path : GroupIso G H → G ≡ H` を作れた
- 輸送補題 `move P e h = subst P (group_iso_to_path e) h` は、群に依存する**任意の**型族 P について1行で書ける。可換性・巡回性・単純性は、どれもこの同じ補題で運べた。性質ごとの同型不変性の証明は書いていない
- 恒等でない同型の例として、ループ空間 ΩS¹ から ℤ への巻き数を使った。ℤ について証明した可換性と巡回性を、ΩS¹ に運べた
- 台の輸送が巻き数そのものになることを、`refl`（計算）で確かめた
- 穴なし・公理なし（`axioms: none`）で、二つの検査器の両方を通った

## ファイル

| ファイル | 中身 |
|---|---|
| `src/Group.antt` | 群のデータと法則、群同型、法則が命題であること、単位元・逆元の保存の導出、`group_iso_to_path` |
| `src/Properties.antt` | `move`・`move⁻¹`、可換性・巡回性・単純性の定義、`move_comm`・`move_cyclic`・`move_simple` |
| `src/Example.antt` | ℤ と ΩS¹ の群、巻き数による群同型、ℤ の性質の証明と ΩS¹ への輸送、台の輸送の計算 |

## 設計

### 群（`Group.antt`）

- **データ** `GroupStr X`：単位元 `ε`、積 `mul`、逆元 `inv` だけで、法則は含めない。台と組にしたものが `RawGroup = TypeWithStr GroupStr`（`std.Sip` の `TypeWithStr` を使う）
- **法則** `GroupLaws G`：台が集合であること（`is_set`）と、結合律・左右の単位律・左右の逆元律
- **群** `Grp = (G : RawGroup) × GroupLaws G`。データと法則を一つの型にまとめる
- 標準ライブラリだけを使った。移植版 Mathlib の `Coded` や型クラスは使っていない

### 群同型

- `GroupIso G H = (e : 台の同値) × (積の保存)`。群同型を最初からパスとしては定義していない
- 単位元と逆元の保存は、`GroupIso` に含めず、H の群の法則から導いた（`iso-ε`、`iso-inv`）。数学の普通の定義（積を保つ全単射）に合わせるため

### 同型から群のパスへ（パスを作るまでの手間）

1. **構造のパス**（`raw_path`）：台は `ua e`。単位元は `ua-glue_path`、積は `ua-glue_op₂`（どちらも標準ライブラリ）、逆元は単項版の `ua-glue_op₁` を新しく書いた（`ua-glue_op₂` と同じ形で、hcom で i = 0 の端を直す）
2. **法則つきのパスへ持ち上げる**（`group_iso_to_path`）：法則の組が命題であること（`laws-prop`）を示し、`is_prop→PathP` で法則の成分のパスを作る。`IsProp (IsProp A)` と `IsProp (IsSet A)` は標準ライブラリに見当たらなかったので自分で書いた（各1行）

手間の内訳は次のとおり。

- 群の定義：約25行
- 法則が命題であること：約15行
- 単位元・逆元の保存の導出：約20行
- `ua-glue_op₁`・構造のパス・持ち上げ：約15行

`std.Sip` の `RawMonoid`（逆元なし）の一般論は使っていない。群用の一般定理は既にあると仮定せず、`sip` と同じ形のパスを直接書いた。

### パスができてからの使い回し（`Properties.antt`）

```
move P e h = subst P (group_iso_to_path e) h
move_comm   e h = move IsCommutative e h
move_cyclic e h = move IsCyclic e h
move_simple e h = move IsSimple e h
```

性質を一つ増やしても、書くのは性質の定義と、`move` を呼ぶ1行だけ。

## 性質の定義（簡略化した点）

- **可換性** `IsCommutative G`：すべての a, b で a · b ≡ b · a
- **巡回性** `IsCyclic G = ∥ ((g : G) × ((x : G) → ∥ ((n : ℤ) × (g^n ≡ x)) ∥₁)) ∥₁`。整数乗が全射になる生成元が命題的に存在する。整数乗 `zpow` は、自然数乗 `npow`（g⁰ = ε、gⁿ⁺¹ = gⁿ · g）から g^(negsuc n) = (gⁿ⁺¹)⁻¹ と定義した
- **単純性** `IsSimple G`：次の二つの組
  - 非自明：`∥ ((x : G) × ¬ (x ≡ ε)) ∥₁`
  - すべての正規部分群 N について、自明か全体か（`∨₁`）
- **正規部分群** `NormalSub G`：台と同じ宇宙の、命題値の述語 `mem`。単位元を含み、積・逆元・共役で閉じる。部分群を述語として表す簡略化をしている。そのため `IsSimple G` は一つ上の宇宙 `Type (ℓ + 1)` に住む

## 例（`Example.antt`）

- `ℤG`（加法群 ℤ）と `ΩS¹G`（円周のループ空間、合成が積）。標準ライブラリの群（平らなレコード）を、データと法則に分けた形に詰め替えた（`of_std`）
- `winding_iso : GroupIso ΩS¹G ℤG`：台の同値は巻き数、積の保存は「合成の巻き数は巻き数の和」（`winding-∙`）
- ℤ の上でだけ証明した性質：`ℤ-comm`（`+ℤ_comm`）と `ℤ-cyclic`（生成元は 1。補題 `zpow-one : 1^k ≡ k`）
- 輸送で得た性質：
  - `ΩS¹-comm : IsCommutative ΩS¹G`：ループの合成が可換
  - `ΩS¹-cyclic : IsCyclic ΩS¹G`
  - `ΩS¹-simple-of : IsSimple ℤG → IsSimple ΩS¹G`：ℤ は単純でないので、仮定からの輸送として同じ補題が使えることだけを示した
  - ΩS¹ についての仮定は何も置いていない（ΩS¹ の側の性質は一切証明していない）
- 同型の向きは ΩS¹ → ℤ なので、ℤ から ΩS¹ へは `move⁻¹`（同じパスを `subst⁻¹` で逆にたどる）を使った。逆同型は作っていない

## 定義的に簡約できたところ

- `carrier-loop : transport carrier loop ≡ 1` が `refl` で通る。群のパスの台の成分に沿ってループを運ぶと、計算で巻き数 1 になる。`carrier` の正規形は `λ i. V i ΩS¹ ℤ (巻き数 …)`、つまり巻き数の同値から作った V 型の線そのもの
- `carrier-two : winding (transport⁻¹ carrier 2) ≡ 2` が `refl` で通る。逆向きにも計算する
- `npow-one zero` と、ℤ の右単位律（標準ライブラリの `idr = λ k. refl`）は `refl`
- 輸送で得た `ΩS¹-comm` などの証明項が、読みやすい形に簡約されるかは確かめていない（`subst` は性質の型族に沿った `coe` で、具体的なループで評価したときの計算量や形は未検証）

## 使ったコマンドと結果

AnTT は `antt/` でビルドした。この Mac（Apple Silicon）ではビルドできないので、型検査は Claude の作業環境（x86-64 Linux、同じフォークの同じコミット）で行った。そのため、ピン留めされた nightly ではなく安定版 Rust 1.97 を使い、LTO を切ってビルドしている（`CARGO_PROFILE_RELEASE_LTO=off CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16 cargo build --release -p antt -p antt-core`）。

```
cd umezaki/group-transport
export ANTT_CACHE_DIR=$(mktemp -d)
../../antt/target/release/antt check --no-cache src
../../antt/target/release/antt check src
../../antt/target/release/antt-core --show grp.Example.ΩS¹-comm $ANTT_CACHE_DIR
```

結果は次のとおり。

- `antt check --no-cache src`：4モジュール・40宣言がすべて受理され、穴なし・拒否なしで終了コード 0。依存する標準ライブラリ17モジュールも含めて約0.4秒
- `antt-core --show`（エラボレータを通さない第二の検査器）で、`group_iso_to_path`・`move_simple`・`ΩS¹-comm`・`ΩS¹-cyclic`・`carrier-loop`・`carrier-two` を確認した。すべて `passed` で、`axioms: none`（追加の公理なし）
- 未完の箇所（穴）はない

## 未着手・今後

- 群同型と群のパスの**同値**（`group_iso_to_path` が同値であること）は示していない。依頼メモでは「余力があれば」とされていた部分
- 単純群の具体例はない。たとえば ℤ/2 の単純性を示すには、正規部分群の述語が 1 を含むかどうかを判定する必要があり、構成的には排中律が要る

## Lean（Mathlib）との比較

- Lean でも、利用者は `e.isCyclic.mp h` のように一行で済む。違いは、ライブラリの作者が新しい性質ごとに補題を書くかどうか
- 移植版 Mathlib（`antt/mathlib/src/GroupTheory/SpecificGroups/Cyclic/Basic.antt`）の `MulEquiv.is_cyclic` は、Lean の `MulEquiv.isCyclic` と同様に、全射準同型の補題 `IsCyclic.of_Surjective` を両方向に適用して作っている。`is_cyclicᵖ` は命題のコードの間のパスで、群のパスとは別物
- この実験では、性質ごとの補題を書かず、一つの `move` で済んだ。ただし全射準同型の補題そのものは同型による輸送より一般的（全射準同型は同型とは限らない）なので、不要になったとは言えない

## 記法

この README と依頼メモでは、`≡` を AnTT のパス型、`=def` を定義的な等しさとして使い分ける。`group_iso_to_path`・`move` などの名前は、この実験で付けたもの。
