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
| ~~T-023 の表示方法~~ | 解決（2026-11-30）: Matplotlib ダイアログ + CSV 保存 | — |
| `metadata.txt` の `author` / `email` / `icon` の正式値 | ユーザー / オーナー | QGIS 公式プラグインリポジトリへの公開申請 |

## 4b. 実機確認ログ（2026-11-29）
- ZIP インストール、DEM 配置、沢・等高線の描画は成功。道路取得が失敗しフォールバックダイアログが表示され、キャンセルで道路なしのまま生成が完了した。
- 失敗原因（意図的なオフラインか Overpass 側の問題か）は未特定。T-025 で切り分ける。
- 陰影起伏は生成成功。道路入りの描画・地質モデリング・出力は未確認（T-020 残項目）。
- 平野部にも沢筋が表示される問題を確認（T-026、優先度高）。
- 改善点は T-024（フォールバック UX）、T-025（Overpass 堅牢化）、T-027（DEM 追加ガイド）、T-028（アイコン・ボタンデザイン）に切り出した。
- Linear プロジェクト `geol_route_mapper`（ASA チーム）を新規作成し、T-020〜T-029 を ASA-96〜105 として登録した（T-029 は等高線の標高ラベル）。

## 4b2. 実装済み・実機確認待ち（2026-11-29）
- T-021（`QgsField` 警告解消）は単体テストで完了。
- T-024/T-025（道路取得：ミラー再試行、範囲連動タイムアウト、ローカルファイルの切り出し・座標変換、キャンセル通知）、T-026（平地の沢除外）、T-027（DEM ガイド）、T-028（アイコン・ボタン配色）、T-029（標高ラベル）は実装済み。GUI の見た目と実データでの挙動は実機で確認する。
- T-023（断面プロファイル UI）も実装済み。Matplotlib ダイアログ + CSV 保存を採用。地図クリックでの測線指定は実機で確認する。
- オフスクリーンの Qt は日本語フォントを持たず、ウィジェットの文字が空白になる。UI の文字を見る確認は実機で行う（Matplotlib 部分は画像で確認可）。

## 4b3. レイヤー名・グループ名（2026-11-30 に英語化）
- ベースマップ: グループ `Basemap_Contours_Only` / `Basemap_Streams_Roads`、レイヤ `Contours_<N>m` / `Hillshade` / `Streams` / `Roads_OSM` / `Roads_Local`。
- 構造モデリング: グループ `Trial_NN_<model name>`、レイヤ `Stratum_Contours_<group>` / `Geologic_Boundary_<group>`。モデル名の既定は `Monoclinic`。
- 旧名（`ベースマップ_*`、`試行_*`）のグループは、ベースマップ再生成時に置き換え、仮説一覧では `Trial_*` と同様に認識する。
- GUI の文言（ボタン・ラベル）は日本語のまま。

## 4c. テスト運用上の注意
- `QgsApplication` は 1 プロセスで 1 回だけ作る。`exitQgis()` 後に `initQgis()` し直すとクラッシュする（終了コード 0xC0000409）。各テストクラスは `QgsApplication.instance()` を再利用し、`exitQgis()` を呼ばない。
- `exitQgis()` は GDAL ドライバを登録解除する。GDAL だけを使うテストは `gdal.AllRegister()` を呼ぶ。

## 6. 次回セッションへの引き継ぎ
- 次回最初に読むべきファイル: `docs/TASKS.md`, `core/exporter.py`
- 次回最初に実行する検証: `& "C:\Program Files\QGIS 3.44.15\bin\python-qgis-ltr.bat" -m unittest discover -s tests -v`
- 次回最初に実装するタスク: T-021（`QgsField` 非推奨警告解消）または QGIS 実機での T-020 動作確認

---
- 最終更新日: 2026-11-28
- 更新理由: `/project-docs` 整備および `TODO.md` からの課題・制約統合のため新規作成

## 2026-12-04: asset 機能の移植
- `plan.md` の全 Phase と交点出力を実装。単体テストは通過、QGIS Desktop 実機では未確認。
- ガウス型 RBF の 2 点版（`rbf_epsilon`）は約 1.5 以上で形が破綻するため不採用。2 点間は 3 次ベジェ（α=1/3 で Hermite）。
- Open: α による形の変化が地質学的な意図に合うか、磁気偏角の入力欄の要否、Linear issue の登録。

## 2026-12-04: 入力・仮説管理・範囲指定（ASA-123〜127、ASA-136）
- 緯度経度入力、地図クリック入力、`Model_*` グループと保持数、結果の GeoPackage 保存、処理範囲の指定を実装。単体テスト 54 件成功、実機確認は未了。
- タスクの状態は Linear が正。上の「次回セッションへの引き継ぎ」は古い。
- Open: 試行 JSON とベースマップ結果はプロジェクトのフォルダに保存されない。地層モデルのタブは最小幅 759 px。

## 2026-12-04: 野外利用向けの改善
- 方位は磁気偏角（西偏を正）と子午線収差角で補正する。補正量は試行 JSON に保存し、再描画で再利用する。補正のない古い JSON はそのまま描く。
- 露頭の入力はプロジェクト（`geol_route_mapper/inputs`）に保存する。
- `<プロジェクト名>_geol/` への保存と、パネルの最小幅 759 px の問題は解消した。
- Open: バックグラウンド実行（ASA-131）、断面の改善（ASA-133）、走向・傾斜記号と出力レイヤの選択（ASA-134）、実機確認。

