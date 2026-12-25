# キャチロボ2027 開発フォルダ

ハード(Windows)とソフト(Linux)の共同開発用。ルールは [CLAUDE.md](CLAUDE.md) を参照。

- `spec/robot.yaml` : ロボットの正式な値
- `hardware/` : `step/` 形状データ、`stl/` 3Dプリント用、`drawings/` 図面
- `software/` : ROS 2ワークスペース。パッケージは `src/`、資料は `docs/`
- `handover/` : 相手への連絡。`TEMPLATE.md` をコピーして使う

ROS 2のビルドは `software/` の中で `colcon build` を実行する。
Fusionの元データはFusion側で管理し、ここにはSTEPと図面を置く。
