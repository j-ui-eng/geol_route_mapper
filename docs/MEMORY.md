# MEMORY: GeolRouteMapper

## 1. プロジェクトの現状
- 現在のフェーズ: フェーズ 2（実機 GUI 検証・コード品質改善・配布準備）
- 最後に完了したタスク: バイリンガル README (`README.md`, `README.ja.md`) 追加および `/project-docs` 整備
- 次に着手するタスク: T-020（QGIS Desktop 実機での一連の動作確認）および T-021（`QgsField` 非推奨警告の解消）
- ブロッカー: なし

## 2. 重要な意思決定
| 日付 | 決定 | 理由 | 代替案 | 影響 |
|---|---|---|---|---|
| 初期〜2026-11 | `dip_constrained`（傾斜制約付き加重最小二乗）を曲面モデルのデフォルト採用 | 座標のみの RBF では露頭での走向・傾斜を保持できないため | RBF のみ | `create_curved_stratum_raster()` が `outcrop_attitudes` 有無で切替 |
| 2026-11 | Processing ID を `resolve_algorithm_id()` で動的解決 | QGIS 3.28 (`grass7:`/`qgis:`) と 3.36+/3.44 (`grass:`/`native:`) の双方に対応するため | 固定文字列 | 3.28〜3.44 で互換性維持 |
| 2026-11 | `reinstall.ps1` で `.NET ZipFile` による ZIP 生成を採用 | Windows 環境で Python 依存なく配布用 ZIP を作成するため | `Compress-Archive` 等 | `dist/geol_route_mapper.zip` のパス区切り問題を回避 |

## 3. 既知の制約
- 技術的制約: 垂直層（`dip >= 90°`）は $z(x, y)$ として一価に表現できないため `strike_dip_to_normal()` が `ValueError` を送出する。
- テスト制約: `test_export_vector_with_style_and_mbtiles` 内の MBTiles 出力はヘッドレス環境のため `processing.run` モックで検証されており、実機での `native:tilesxyzmbtiles` 出力は別途実機検証が必要。

## 4. 既知の問題と対処
| 問題 | 原因 | 対処 | 再発防止策 |
|---|---|---|---|
| `core/exporter.py` 実行時に `DeprecationWarning: QgsField constructor is deprecated` が出る | `QVariant.String` / `QVariant.Double` を使用しているため（`exporter.py` L69-73） | T-021 としてタスク化済み（`QMetaType.Type` + 3.28 フォールバックへ移行予定） | QGIS 4.x 互換チェックを単体テストで確認 |

## 5. Open Questions
| 質問 | 必要な決定者 | 未解決のまま禁止する作業 |
|---|---|---|
| Tab 2 の断面プロファイル可視化 UI（T-023）は Matplotlib 等によるダイアログ描画とするか CSV 出力とするか | ユーザー / オーナー | T-023 の UI 実装着手 |
| `metadata.txt` の `author` / `email` / `icon` の正式値 | ユーザー / オーナー | QGIS 公式プラグインリポジトリへの公開申請 |

## 6. 次回セッションへの引き継ぎ
- 次回最初に読むべきファイル: `docs/TASKS.md`, `core/exporter.py`
- 次回最初に実行する検証: `& "C:\Program Files\QGIS 3.44.15\bin\python-qgis-ltr.bat" -m unittest discover -s tests -v`
- 次回最初に実装するタスク: T-021（`QgsField` 非推奨警告解消）または QGIS 実機での T-020 動作確認

---
- 最終更新日: 2026-11-28
- 更新理由: `/project-docs` 整備および `TODO.md` からの課題・制約統合のため新規作成
