# TASKS: GeolRouteMapper

## 現在の状態
- 現在のフェーズ: フェーズ 2（実機 GUI 検証・コード品質改善・配布準備）
- 次に実装するタスク: T-020（QGIS 実機 GUI での一連の動作確認）
- ブロッカー: なし（単体テスト 8 件はパス済み）

## フェーズ 0: 環境構築（完了）
- [x] T-000: プラグイン基盤・ディレクトリ構築（`__init__.py`, `plugin_main.py`, `metadata.txt`）
- [x] T-001: 単体テスト基盤・デプロイスクリプト整備（`tests/test_structure_modeler.py`, `reinstall.ps1`, `reinstall.bat`）

## フェーズ 1: MVP 実装（完了）
- [x] T-010: ベースマップ自動生成（UTM 自動再投影・等高線・陰影起伏・GRASS 水系・Overpass/ローカル道路・2 グループ登録）
- [x] T-011: 地質構造モデリング（平面モデル・傾斜制約付き曲面モデル・RBF モデル・$\Delta Z = 0$ 境界抽出・仮説排他切替・`trial_NN.json` 永続化）
- [x] T-012: モバイル向け二段出力（スタイル属性付き GeoJSON / FlatGeobuf・MBTiles）
- [x] T-013: バイリンガル README 整備（`README.md`, `README.ja.md`）

## フェーズ 2: 実機検証・品質改善・配布準備
### T-020: QGIS 実機 GUI での動作確認（最優先）
- 目的: ヘッドレス単体テストでモックまたは未実施の GUI 統合フローを QGIS Desktop 実機で確認する。
- 受け入れ基準:
  - [ ] WHEN 実 DEM でベースマップ生成を実行する THEN 「ベースマップ_等高線のみ」と「ベースマップ_沢・道入り」（陰影起伏 40%・沢・道路・等高線）が正しく描画される
  - [ ] WHEN ネットワーク遮断環境で `fetch_osm_roads()` を実行する THEN 15 秒タイムアウト後にローカルファイル選択ダイアログへフォールバックする
  - [ ] WHEN 平面・傾斜制約付き曲面モデルで複数の `試行_NN_<モデル名>` を作成する THEN ラジオボタンで排他表示切替ができ、`geol_trials/trial_NN.json` から再読込・再描画できる
  - [ ] WHEN GeoJSON / FlatGeobuf および MBTiles（Z12–Z17）を出力する THEN `EPSG:4326`・スタイル属性付きベクタおよび有効な `.mbtiles` が生成される

### T-021: `QgsField` コンストラクタの非推奨警告解消
- 目的: 単体テストおよび実行時に発生する `DeprecationWarning: QgsField constructor is deprecated` を解消する。
- 変更対象: `core/exporter.py`（69, 71, 73 行目）
- 受け入れ基準:
  - [ ] WHEN `QMetaType.Type`（QGIS 3.38+ / 4.x 対応、3.28 フォールバック付き）へ移行する THEN `test_export_vector_with_style_and_mbtiles` 実行時に `DeprecationWarning` が出力されない

### T-022: リリース・配布準備
- 受け入れ基準:
  - [ ] `metadata.txt` の `icon=` に専用プラグインアイコンを設定する
  - [ ] `reinstall.bat` 実行で生成される `dist/geol_route_mapper.zip` を QGIS の「ZIP からインストール」で読み込み動作することを確認する

### T-023: 断面プロファイル可視化 UI（拡張候補）
- 目的: `core/structure_modeler.py` の `extract_cross_section_profile()` を Tab 2 から利用可能にする。
- 変更対象: `ui/main_dock.py`

## 完了定義
- [ ] 上記実機確認項目および警告解消が完了している
- [ ] 単体テストコマンドがエラー・警告なしで成功する
- [ ] `docs/MEMORY.md` と `docs/TASKS.md` が最新状態に更新されている

---
- 最終更新日: 2026-11-28
- 更新理由: `/project-docs` 整備および `TODO.md` のタスク統合のため新規作成
