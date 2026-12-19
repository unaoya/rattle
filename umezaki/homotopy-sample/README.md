# ホモトピー論のサンプル

- `src/Circle.antt`：円周 S¹ を高次帰納型として定義し、univalence で二重被覆を作って、ループが自明でないこと、S¹ が集合でないことを示す
- `src/Winding.antt`：標準ライブラリの巻き数（π₁(S¹) ≅ ℤ の encode）で、具体的なループの巻き数が `refl` で計算されることを確かめる

すべて公理なしで通る。

## 検査のしかた

`antt/` で AnTT をビルドしてから、このフォルダで次を実行する。

```
export ANTT_CACHE_DIR=$(mktemp -d)
../../antt/target/release/antt check src
```
