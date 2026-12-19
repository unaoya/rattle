# AnTT の試し書き

自前の自然数 ℕ と加法を定義し、次を証明した小さなプロジェクト。

- `add_comm`：加法の可換性
- `zero-add-fun`：関数外延性（`fun_ext`、公理ではなく定義）を使って `(λ n. 0 + n) ≡ (λ n. n)`

## 検査のしかた

`antt/` で AnTT をビルドしてから、このフォルダで次を実行する。

```
export ANTT_CACHE_DIR=$(mktemp -d)
../../antt/target/release/antt check .
../../antt/target/release/antt-core --show test.Test.add_comm $ANTT_CACHE_DIR
```
