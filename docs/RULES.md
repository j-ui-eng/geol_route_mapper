# RULES: GeolRouteMapper

## 1. 最優先ルール
- 破壊的変更を行う前に、影響範囲を説明し、承認を得る
- 既存のテスト（`tests/test_structure_modeler.py`）を壊さない
- 機密情報をハードコードしない
- 不明な仕様は推測で実装せず、`docs/MEMORY.md` の Open Questions に記録する
- ファイルのエンコーディングは UTF-8（BOM なし）・改行コードは LF（`\n`）を維持する

## 2. コーディング規約
- 命名規則: モジュール・関数・変数は `snake_case`、クラス名は `PascalCase`、定数は `UPPER_SNAKE_CASE`。
- Qt インポート: QGIS 3.x / 4.x 互換性のため、`PyQt5` や `PyQt6` を直接インポートせず `qgis.PyQt` 経由でインポートする。
- Processing アルゴリズム ID: QGIS バージョン差（`grass7:` vs `grass:`、`qgis:` vs `native:`）に対応するため、`core/utils.py` の `resolve_algorithm_id()` を使用する。
- 一時ファイル衝突回避: `ensure_projected_dem()` 等で連続実行時のファイルロックを防ぐため、出力ファイル名にはユニーク ID を含める。
- RHR 規約: 走向は傾斜方向を右手に見て北 0° 時計回り `[0, 360]`、傾斜は `[0, 90)` とし、必ず `strike_dip_to_normal()` を通す。

## 3. Git・ブランチ運用
- リポジトリルート: `01_dev/qgis_plugins/geol_route_mapper/`
- コミットメッセージ: Conventional Commits 形式（`feat:`, `fix:`, `docs:`, `chore:`）を使用する。
- 配布用 ZIP: `dist/geol_route_mapper.zip` は `reinstall.ps1` / `reinstall.bat` で生成し、`tests/`, `dist/`, `.git/` 等を含めない。

## 4. テスト規約
- 単体テスト対象: `core/structure_modeler.py`, `core/utils.py`, `core/exporter.py` の主要ロジック（V 字谷の法則、傾斜制約付き断面、UTM 連続再投影、ベクタ/MBTiles 出力、JSON ラウンドトリップ）。
- 実行タイミング: ロジック変更後および `reinstall.ps1` 実行時（`-SkipTests` 未指定時）。

## 5. 検証コマンド
```powershell
& "C:\Program Files\QGIS 3.44.15\bin\python-qgis-ltr.bat" -m unittest discover -s tests -v
```
配布・配備も同時に行う場合:
```powershell
.\reinstall.ps1
```

## 6. 変更後の報告形式
- 変更したファイル / 実装内容 / 実行した検証コマンドと結果 / 残課題 / 懸念点 / 次に推奨する作業

---
- 最終更新日: 2026-11-28
- 更新理由: `/project-docs` 整備のため新規作成
