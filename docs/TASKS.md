# TASKS: GeolRouteMapper

## 現在の状態
- 現在のフェーズ: フェーズ 2（実機 GUI 検証・コード品質改善・配布準備）
- 次に実施すること: QGIS 実機での確認（T-020 残項目と、実装済みの T-023〜T-029）。並行して T-020 の残項目（道路入りの描画、地質モデリング、出力）を確認する。
- ブロッカー: なし（単体テスト 8 件はパス済み）
- 実機確認の進捗（2026-11-29）: ZIP インストール・DEM 配置・陰影起伏・沢と等高線の描画・道路取得失敗時のフォールバックダイアログ表示とキャンセル続行は確認済み。
- Linear: プロジェクト `geol_route_mapper`（ASA チーム）。T-020 = ASA-96、T-021 = ASA-97、T-022 = ASA-98、T-023 = ASA-99、T-024 = ASA-100、T-025 = ASA-101、T-026 = ASA-102、T-027 = ASA-103、T-028 = ASA-104、T-029 = ASA-105、T-030 = ASA-106。

## フェーズ 0: 環境構築（完了）
- [x] T-000: プラグイン基盤・ディレクトリ構築（`__init__.py`, `plugin_main.py`, `metadata.txt`）
- [x] T-001: 単体テスト基盤・デプロイスクリプト整備（`tests/test_structure_modeler.py`, `reinstall.ps1`, `reinstall.bat`）

## フェーズ 1: MVP 実装（完了）
- [x] T-010: ベースマップ自動生成（UTM 自動再投影・等高線・陰影起伏・GRASS 水系・Overpass/ローカル道路・2 グループ登録）
- [x] T-011: 地質構造モデリング（平面モデル・傾斜制約付き曲面モデル・RBF モデル・$\Delta Z = 0$ 境界抽出・仮説排他切替・`trial_NN.json` 永続化）
- [x] T-012: モバイル向け二段出力（スタイル属性付き GeoJSON / FlatGeobuf・MBTiles）
- [x] T-013: バイリンガル README 整備（`README.md`, `README.ja.md`）

## フェーズ 2: 実機検証・品質改善・配布準備
### T-020: QGIS 実機 GUI での動作確認（最優先） [ASA-96](https://linear.app/asahivault/issue/ASA-96/t-020-verify-plugin-end-to-end-in-qgis-desktop-gui)
- 目的: ヘッドレス単体テストでモックまたは未実施の GUI 統合フローを QGIS Desktop 実機で確認する。
- 受け入れ基準:
  - [ ] WHEN 実 DEM でベースマップ生成を実行する THEN 「Basemap_Contours_Only」と「Basemap_Streams_Roads」（陰影起伏 40%・沢・道路・等高線）が正しく描画される
    - 確認済み: 陰影起伏の生成、沢・等高線の描画、道路をキャンセルした状態での生成完了
    - 問題あり: 平野部にも沢筋が表示される（T-026 で対応）
    - 未確認: 道路入りの描画、2 グループの重ね順
  - [ ] WHEN ネットワーク遮断環境で `fetch_osm_roads()` を実行する THEN 15 秒タイムアウト後にローカルファイル選択ダイアログへフォールバックする
    - 確認済み: フォールバックダイアログの表示とキャンセル後の続行
    - 未確認: 意図的な遮断環境での確認（失敗原因が不明。T-025 で切り分ける）、ローカルファイル選択後の道路描画
  - [ ] WHEN 平面・傾斜制約付き曲面モデルで複数の `Trial_NN_<model name>` を作成する THEN ラジオボタンで排他表示切替ができ、`geol_trials/trial_NN.json` から再読込・再描画できる
  - [ ] WHEN GeoJSON / FlatGeobuf および MBTiles（Z12–Z17）を出力する THEN `EPSG:4326`・スタイル属性付きベクタおよび有効な `.mbtiles` が生成される

### T-021: `QgsField` コンストラクタの非推奨警告解消 [ASA-97](https://linear.app/asahivault/issue/ASA-97/t-021-remove-qgsfield-deprecation-warning-in-exporter)
- 目的: 単体テストおよび実行時に発生する `DeprecationWarning: QgsField constructor is deprecated` を解消する。
- 変更対象: `core/exporter.py`（69, 71, 73 行目）
- 受け入れ基準:
  - [x] WHEN `QMetaType.Type`（QGIS 3.38+ / 4.x 対応、3.28 フォールバック付き）へ移行する THEN `test_export_vector_with_style_and_mbtiles` 実行時に `DeprecationWarning` が出力されない

### T-022: リリース・配布準備 [ASA-98](https://linear.app/asahivault/issue/ASA-98/t-022-release-packaging-and-zip-install-check)
- 受け入れ基準:
  - アイコン設定は T-028 に移した。
  - [x] ZIP インストール自体は 2026-11-29 に確認済み（アイコン・最終版 ZIP での再確認は T-028 後）
  - [ ] `reinstall.bat` 実行で生成される `dist/geol_route_mapper.zip` を QGIS の「ZIP からインストール」で読み込み動作することを確認する

### T-023: 断面プロファイル可視化 UI（拡張候補） [ASA-99](https://linear.app/asahivault/issue/ASA-99/t-023-cross-section-profile-visualization-ui-candidate)
- 目的: `core/structure_modeler.py` の `extract_cross_section_profile()` を Tab 2 から利用可能にする。
- 変更対象: `ui/main_dock.py`、`ui/profile_dialog.py`、`core/profile_plot.py`
- 決定（2026-11-30）: Matplotlib のグラフ表示を基本とし、CSV 保存も付ける（両方を満たす）。
- 受け入れ基準:
  - [x] 測線の 2 点を座標入力または地図上クリックで指定し、選択中の仮説の断面（地表・地層面・ΔZ=0 の交点）を表示する（実装済み）
  - [x] グラフが日本語ラベル付きで描画され、CSV（`distance, x, y, z_terrain, z_stratum, delta_z`、UTF-8・LF）を保存できる（`tests/test_profile_plot.py`、4 件）
  - [ ] 実機の QGIS で、地図クリックによる測線指定と断面ダイアログの表示・CSV 保存を確認する
- 備考: 今回のセッションで作図した仮説だけが対象。再読込した仮説は「試行JSONから再読込・再描画」を実行すると対象になる。

### T-024: 道路取得フォールバックの UX 改善（T-020 実機確認で判明） [ASA-100](https://linear.app/asahivault/issue/ASA-100/t-024-improve-road-fallback-ux-cancel-notice-file-filter-crsclip)
- 目的: 道路が取得できなかった場合に、ユーザーが状況を把握でき、ローカルデータで復旧できるようにする。
- 変更対象: `ui/main_dock.py`（`_pick_local_road_file`, `_on_generate_basemap`）、`core/basemap_generator.py`（`fetch_osm_roads`）
- 受け入れ基準:
  - [ ] WHEN ローカルファイル選択をキャンセルする THEN 「道路なしで生成しました」と通知し、完了メッセージにも道路が含まれないことを明示する（現状は完了メッセージが道路の有無に触れない）（実装済み・実機確認待ち）
  - [x] WHEN ファイル選択ダイアログを開く THEN フィルタに `*.shp` `*.fgb` を含め、警告メッセージの対応形式（現状 GeoJSON/GML のみ記載）とフィルタを一致させる
  - [ ] WHEN ファイル選択ダイアログを開く THEN 初期ディレクトリは前回使用したフォルダ（QSettings 保存）とし、プラグインの `dist/` が開かない（実装済み・実機確認待ち）
  - [x] WHEN ローカル道路ファイルが DEM と異なる CRS・範囲である THEN DEM 範囲でクリップし、プロジェクト CRS で描画される
  - [x] WHEN ローカル道路レイヤが無効（`isValid()` が偽）である THEN ユーザー向けのエラー通知を出す（現状はログのみで道路なしのまま続行）

### T-025: Overpass API 取得失敗の原因切り分けと堅牢化 [ASA-101](https://linear.app/asahivault/issue/ASA-101/t-025-diagnose-and-harden-overpass-api-road-fetch)
- 目的: オンライン環境でフォールバックが出た原因を特定し、取得成功率を上げる。
- 変更対象: `core/basemap_generator.py`（`fetch_osm_roads`, `OVERPASS_ENDPOINT`）
- 受け入れ基準:
  - [ ] 失敗時の例外内容（タイムアウト / HTTP エラー / DNS 失敗）を Python エラーパネルとログで特定し、MEMORY.md に記録する（例外クラス名を含めてログ・通知に出す実装済み。実機での原因特定は未了）
  - [x] WHEN 主エンドポイントが失敗する THEN ミラーエンドポイントを 1 回だけ再試行する
  - [x] WHEN DEM の範囲が広い THEN タイムアウトを範囲に応じて延長する（現状は固定 15 秒）か、範囲過大の警告を出す
  - [x] 単体テストで `urlopen` をモックし、失敗時にフォールバックピッカーが呼ばれることを検証する

### T-026: 平野部の沢筋誤表示の抑制（優先度高） [ASA-102](https://linear.app/asahivault/issue/ASA-102/t-026-suppress-stream-lines-on-flat-terrain-plains)
- 目的: 起伏のほとんどない平野部に沢筋が表示される問題を解消し、実在しない沢がルート判断を誤らせないようにする。
- 変更対象: `core/basemap_generator.py`（`extract_streams`）、`ui/main_dock.py`
- 方針案（実装前に検証）: 傾斜が閾値以下のセルをマスクする。集水面積に加えて局所起伏でも絞る。UI に「平地を除外する傾斜閾値」を追加する。
- 受け入れ基準:
  - [ ] WHEN 平野部を含む DEM で沢を抽出する THEN 平地に沢筋が出ない（実機確認待ち）
  - [ ] WHEN 山地を含む DEM で沢を抽出する THEN 従来どおり沢筋が表示される（実機確認待ち）
  - [x] 合成 DEM（平地 + 急斜面）の単体テストで傾斜閾値の効果を検証する（`tests/test_stream_mask.py`、3 件）
- 実装（2026-11-29）: `mask_flat_stream_cells()` で `r.watershed` の沢ラスタから傾斜 < 閾値のセルを除去してからベクタ化する。UI に「平地除外の傾斜閾値」（既定 2.0°、0 で無効）を追加。全セルが除外された場合はエラーメッセージで閾値の引き下げを促す。

### T-027: プラグイン内の DEM 追加ガイド [ASA-103](https://linear.app/asahivault/issue/ASA-103/t-027-in-plugin-guide-for-adding-a-dem)
- 目的: DEM を QGIS に追加するまでの手順を、パネル内のボタンから見られるようにする。
- 変更対象: `ui/main_dock.py`、`README.md`、`README.ja.md`
- 受け入れ基準:
  - [ ] WHEN パネルの「使い方 / DEM の追加方法」ボタンを押す THEN ガイドが開く（入手元、レイヤ追加、CRS 確認、プラグインでの指定方法）（実装済み・実機確認待ち）
  - [ ] WHEN DEM 未選択でベースマップ生成を押す THEN ガイドへの導線が表示される（実装済み・実機確認待ち）
  - [x] README（日英）の手順とガイドの内容が一致する

### T-028: プラグインアイコン・ボタンのデザイン [ASA-104](https://linear.app/asahivault/issue/ASA-104/t-028-plugin-icon-and-toolbar-button-design)
- 目的: ツールバーボタンとアイコンを専用デザインにし、パネルの見た目を整える。T-022 の `icon=` 設定を含む。
- 変更対象: `metadata.txt`、`plugin_main.py`、`ui/main_dock.py`、アイコン（SVG）
- 受け入れ基準:
  - [ ] ライト・ダーク両テーマで視認できる専用アイコンを作成する（`icons/icon.svg` 作成済み。両テーマでの見え方は実機確認待ち）
  - [x] `metadata.txt` の `icon=` とツールバー / メニューのアクションにアイコンを設定する
  - [ ] ドックパネルのボタンの見た目（ラベル、配色、並び）を整える（主要ボタンにアクセント配色を適用済み・実機確認待ち）
  - [ ] ZIP インストール後もアイコンが表示される（ZIP に `icons/icon.svg` が含まれることは確認済み。表示は実機確認待ち）

### T-029: 等高線への標高ラベル（定期表示） [ASA-105](https://linear.app/asahivault/issue/ASA-105/t-029-add-periodic-elevation-labels-to-contour-lines)
- 目的: 等高線に標高の数字を一定間隔で表示し、標高を読み取れるようにする。
- 変更対象: `core/basemap_generator.py`、`ui/main_dock.py`
- 方針案: 計曲線に `ELEV` のラベルを線に沿って繰り返し配置する（縁取り付き）。UI に表示切替と対象（計曲線のみ / 全等高線）を追加する。
- 受け入れ基準:
  - [ ] WHEN ベースマップを生成する THEN 計曲線に標高が定期的に表示され、重ならず読める（実機確認待ち）
  - [x] WHEN UI でラベルの表示を切り替える THEN 反映される（「計曲線のみ / 全等高線 / 表示しない」、単体テスト済み）
  - [x] 「等高線のみ」「沢・道入り」の両グループで同じ設定になる（単体テスト済み）
  - [ ] 出力でのラベルの扱いを決める（GeoJSON には描画設定が含まれない。MBTiles は描画済みなので反映される）
- 実装（2026-11-29）: `apply_contour_labels()` が `to_int("ELEV")` を縁取り付きで線に沿って配置し、120 mm ごとに繰り返す。`style_contour_layer()` から呼ばれ、2 グループ両方に適用される。`tests/test_contour_labels.py`（4 件）を追加。
- 実機で調整する項目: 繰り返し間隔（`CONTOUR_LABEL_REPEAT_MM`）、文字サイズ（8 pt）、縁取りの太さ。

### T-030: 出力レイヤー名・グループ名の英語化 [ASA-106](https://linear.app/asahivault/issue/ASA-106/t-030-use-english-names-for-generated-layers-and-groups)
- 目的: プラグインが作るレイヤー名とグループ名を英語にする。
- 決定（2026-11-30）: GUI の文言は日本語のまま、出力名のみ英語にする。
- 受け入れ基準:
  - [x] ベースマップ: グループ `Basemap_Contours_Only` / `Basemap_Streams_Roads`、レイヤ `Contours_<N>m` / `Hillshade` / `Streams` / `Roads_OSM` / `Roads_Local`
  - [x] 構造モデリング: グループ `Trial_NN_<model name>`、レイヤ `Stratum_Contours_<group>` / `Geologic_Boundary_<group>`、モデル名の既定 `Monoclinic`
  - [x] 旧名のグループは、ベースマップ再生成時に置き換え、仮説一覧では `Trial_*` と同様に認識する（単体テスト済み）
  - [x] README（日英）と `docs/` の名前表記を更新する

## 完了定義
- [ ] 上記実機確認項目および警告解消が完了している
- [ ] 単体テストコマンドがエラー・警告なしで成功する
- [ ] `docs/MEMORY.md` と `docs/TASKS.md` が最新状態に更新されている

---
- 最終更新日: 2026-11-30
- 更新理由: T-020 実機確認の結果反映、T-023〜T-030 の実装、Linear（ASA-96〜106）へのリンク追加

## T-031 以降（2026-12-04 登録。状態と受け入れ基準は Linear で管理）
- T-031: asset 機能の移植（実装・単体テスト済み、実機確認とコミットは未了） [ASA-121](https://linear.app/asahivault/issue/ASA-121/t-031-port-asset-features-into-structure-modeling)
- T-032: 松本テストデータでの手動 GUI 確認 [ASA-122](https://linear.app/asahivault/issue/ASA-122/t-032-manual-gui-test-of-modeling-features-with-matsumoto-data)
- T-033: 再起動後に試行 JSON とグループを上書きする不具合 [ASA-123](https://linear.app/asahivault/issue/ASA-123/t-033-stop-overwriting-trial-json-and-groups-after-restart)
- T-034: 作図結果の永続保存 [ASA-124](https://linear.app/asahivault/issue/ASA-124/t-034-persist-modeling-outputs-instead-of-temp-and-memory-layers)
- T-035: 緯度経度での露頭入力 [ASA-125](https://linear.app/asahivault/issue/ASA-125/t-035-enter-outcrop-positions-as-latitudelongitude)
- T-036: 地図クリック入力と DEM からの標高取得 [ASA-126](https://linear.app/asahivault/issue/ASA-126/t-036-pick-outcrops-on-the-map-and-sample-elevation-from-the-dem)
- T-037: モデルのプルダウン、モデル別グループ、試行の整理 [ASA-127](https://linear.app/asahivault/issue/ASA-127/t-037-model-dropdown-per-model-trial-groups-and-cleanup)
- T-038: 誤解を招く出力の防止 [ASA-128](https://linear.app/asahivault/issue/ASA-128/t-038-prevent-misleading-results-names-sticky-settings-extrapolation)
- T-039: 露頭の入力・取込の使い勝手 [ASA-129](https://linear.app/asahivault/issue/ASA-129/t-039-improve-outcrop-input-and-import-usability)
- T-040: 地層モデルのパネル構成 [ASA-130](https://linear.app/asahivault/issue/ASA-130/t-040-reorganize-the-structure-modeling-panel)
- T-041: バックグラウンド実行と操作中の反応 [ASA-131](https://linear.app/asahivault/issue/ASA-131/t-041-run-modeling-in-the-background-with-progress-and-feedback)
- T-042: 仮説の比較 [ASA-132](https://linear.app/asahivault/issue/ASA-132/t-042-better-hypothesis-comparison)
- T-043: 断面ツール [ASA-133](https://linear.app/asahivault/issue/ASA-133/t-043-improve-the-cross-section-tool)
- T-044: 出力・走向傾斜記号・偏角・ガイド [ASA-134](https://linear.app/asahivault/issue/ASA-134/t-044-export-options-attitude-symbols-declination-and-guide)
- T-045: 点群からの平面推定とステレオネット（候補） [ASA-135](https://linear.app/asahivault/issue/ASA-135/t-045-best-fit-plane-from-points-and-stereonet-candidate)
- T-046: ドラッグ・数値で指定した範囲だけを処理 [ASA-136](https://linear.app/asahivault/issue/ASA-136/t-046-limit-generation-to-a-dragged-or-typed-extent)
- T-047: 試行 JSON とベースマップ結果をプロジェクトのフォルダに保存 [ASA-137](https://linear.app/asahivault/issue/ASA-137)
- T-048: 入力した露頭を地図に表示 [ASA-138](https://linear.app/asahivault/issue/ASA-138)
- T-049: DEM の選択を 1 か所にして取り違えを防ぐ [ASA-139](https://linear.app/asahivault/issue/ASA-139)
- T-050: 実機確認のレビュー記録 [ASA-140](https://linear.app/asahivault/issue/ASA-140)
- T-051: ベースマップの線の色 [ASA-141](https://linear.app/asahivault/issue/ASA-141)
- T-052: 磁気偏角と子午線収差角の補正 [ASA-142](https://linear.app/asahivault/issue/ASA-142)
- T-053: 沢・道路の配色と不透明度 [ASA-143](https://linear.app/asahivault/issue/ASA-143)
- T-054: 走向・傾斜のプルダウン入力 [ASA-144](https://linear.app/asahivault/issue/ASA-144)
- T-055: ベースマップと同じ計算範囲 [ASA-145](https://linear.app/asahivault/issue/ASA-145)
- T-056: ベースマップを 1 グループに整理 [ASA-146](https://linear.app/asahivault/issue/ASA-146)
- T-057: 平面モデルの点レイヤ読込 [ASA-147](https://linear.app/asahivault/issue/ASA-147)
- T-058: 道路取得の地理院フォールバック [ASA-148](https://linear.app/asahivault/issue/ASA-148)
- T-059: 陰影起伏の初期値と点の読込 [ASA-149](https://linear.app/asahivault/issue/ASA-149)
- T-060: Busk の円弧法を手法に追加 [ASA-150](https://linear.app/asahivault/issue/ASA-150)
- T-061: 複数の α の境界線を重ねる [ASA-151](https://linear.app/asahivault/issue/ASA-151)
- T-062: GemPy 向けの書き出し [ASA-152](https://linear.app/asahivault/issue/ASA-152)
- T-063: 蓄積する出力ファイルの整理 [ASA-153](https://linear.app/asahivault/issue/ASA-153)
- T-064: 道路データの出典表示 [ASA-154](https://linear.app/asahivault/issue/ASA-154)
- T-065: 露頭表のプルダウン入力 [ASA-155](https://linear.app/asahivault/issue/ASA-155)
- T-066: GeoTrail の構造データの取り込み [ASA-157](https://linear.app/asahivault/issue/ASA-157/t-066-import-geotrail-structure-data)
- T-067: 受け渡し仕様の版の確認 [ASA-159](https://linear.app/asahivault/issue/ASA-159/t-067-check-exchange-schema-version)
- T-068: 調査範囲ライブラリ [ASA-164](https://linear.app/asahivault/issue/ASA-164)
- T-069: ベースマップの高速化 [ASA-165](https://linear.app/asahivault/issue/ASA-165)
- T-070: 日本では地理院の道路を優先 [ASA-166](https://linear.app/asahivault/issue/ASA-166)
- T-071: 10 点サンプルデータの追加（内容の確認待ち） [ASA-167](https://linear.app/asahivault/issue/ASA-167)
- T-072: DEM の概算統計の範囲外で等高線が欠ける不具合 [ASA-169](https://linear.app/asahivault/issue/ASA-169)
- T-073: 沢の抽出をオフにする設定 [ASA-170](https://linear.app/asahivault/issue/ASA-170)
- T-074: 位置と標高だけの手法の修正と、手法の説明 [ASA-171](https://linear.app/asahivault/issue/ASA-171)
- T-075: HEAD が未コミットの関数を import している [ASA-205](https://linear.app/asahivault/issue/ASA-205)
- T-076: コードのない座標系で出力の座標が壊れる [ASA-206](https://linear.app/asahivault/issue/ASA-206)
- T-077: 入力状態が次のプロジェクトに残る [ASA-207](https://linear.app/asahivault/issue/ASA-207)
- T-078: 緯度経度の DEM の変換で 0 m のセルができる [ASA-208](https://linear.app/asahivault/issue/ASA-208)
- T-079: Web メルカトルや m でない DEM をそのまま使う [ASA-209](https://linear.app/asahivault/issue/ASA-209)
- T-080: 座標系の違う DEM での再描画で位置がずれる [ASA-210](https://linear.app/asahivault/issue/ASA-210)
- T-081: 試行の再読込で露頭が欠ける [ASA-211](https://linear.app/asahivault/issue/ASA-211)
- T-082: 不完全な Overpass の応答を受け入れる [ASA-212](https://linear.app/asahivault/issue/ASA-212)
- T-083: 沢の失敗でベースマップ全体が失敗する [ASA-213](https://linear.app/asahivault/issue/ASA-213)
- T-084: 範囲と多くの設定が保存されない [ASA-214](https://linear.app/asahivault/issue/ASA-214)
- T-085: 南北・東西に近い走向の表記が読めない [ASA-215](https://linear.app/asahivault/issue/ASA-215)
- T-086: 同じ名前のレイヤの出力が上書きされる [ASA-216](https://linear.app/asahivault/issue/ASA-216)
- T-087: 整数でない等高線間隔の不具合 [ASA-217](https://linear.app/asahivault/issue/ASA-217)
- T-088: 境界線が 0 本でも知らせない [ASA-218](https://linear.app/asahivault/issue/ASA-218)
- T-089: 地層面生成の NaN/NoData マスク統一と露頭表の非有限値拒否 [ASA-219](https://linear.app/asahivault/issue/ASA-219)
- T-090: 地質調査のワークフローを README に追記 [ASA-220](https://linear.app/asahivault/issue/ASA-220)
- T-091: Tab 1 調査前ショートカットボタン（Tab 3 出力へ移動） [ASA-221](https://linear.app/asahivault/issue/ASA-221/t-091-tab-1-pre-survey-shortcut-button-to-jump-to-tab-3-export)
- T-092: Tab 2 露頭テーブル統合（種別 `role`・`raw_lithology` / `unit_label` 2 列読込） [ASA-222](https://linear.app/asahivault/issue/ASA-222/t-092-unify-tab-2-outcrop-table-with-role-and-2-column-lithologyunit)
- T-093: 試行 JSON を `schema_version: 2` へ拡張（v1 後方互換） [ASA-223](https://linear.app/asahivault/issue/ASA-223/t-093-extend-trial-json-to-schema-version-2-with-v1-compatibility)
- T-094: 境界点と `dip_only` 露頭の分離モデリング [ASA-224](https://linear.app/asahivault/issue/ASA-224/t-094-separate-boundary-and-dip-only-constraints-in-structure-modeling)
- T-095: Tab 2-B データ駆動の手法適格ガイド [ASA-225](https://linear.app/asahivault/issue/ASA-225/t-095-data-driven-method-eligibility-guide-in-tab-2-b)
- T-096: Tab 3-A 優先度スタックと岩相分布図下書き生成 [ASA-226](https://linear.app/asahivault/issue/ASA-226/t-096-tab-3-a-priority-stack-and-lithology-draft-generator)
- T-097: 岩相属性エクスポートと未保存プロジェクトフッターバー [ASA-227](https://linear.app/asahivault/issue/ASA-227/t-097-export-lithology-attributes-and-show-unsaved-project-footer-bar)
- T-098: `docs/` SSOT ベースラインと v2.0 仕様書の整合 [ASA-228](https://linear.app/asahivault/issue/ASA-228/t-098-sync-docs-ssot-baseline-with-v20-specification)
- T-099: 等高線の色プリセット [ASA-246](https://linear.app/asahivault/issue/ASA-246)
