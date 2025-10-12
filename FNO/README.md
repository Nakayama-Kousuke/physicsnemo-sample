## FNO Examples
このディレクトリでは、Fourier Neural Operator (FNO) による物理ベンチマークを扱います。現在は 2 次元の Darcy 流れの例題を提供しています。

### ファイル構成
- `train_fno_darcy.py`: Darcy 流の学習スクリプト
- `config.yaml`: Hydra 用設定ファイル
- `validator.py`: 検証ロジック

### 必要環境
- Python, PyTorch, PhysicsNeMo, Hydra, OmegaConf

### 使い方
- 実行手順
  - `cd FNO`
  - `python train_fno_darcy.py`

### 補足
- チェックポイントは `./checkpoints` に保存されます（スクリプト設定に依存）。
- ログは PhysicsNeMo の `LaunchLogger` により出力されます。

### 今後の追加
- FNO による他ベンチマーク（例: Burgers 1D, Navier–Stokes 2D）をこのディレクトリに追加予定です。

