# Golf Course Generator 開発メモ

ゴルフコースの2D平面図をアップロードすると、画像を解析して Babylon.js で
3Dゴルフコースを自動生成する Web アプリ。`../golf3` を描画のお手本にする。

## 進捗状況

- [x] **Phase 1: 基盤UI**（アップロード・プレビュー・パネルレイアウト）← 完了
- [x] **Phase 2: 画像解析（色分類）**← 完了。セグメントは内部処理のみ（画面表示なし）
- [x] **Phase 3: ハイトマップ生成**（クラス別基準高さ＋強めのぼかし。min-max引き伸ばし撤廃＝高さ場0-1をそのまま0-255へ）。任意表示トグル
- [x] **Phase 4: Babylon.js で 3D 地形構築**（カメラ/光/空/地形色マテリアル）
- [x] **樹木配置**（林領域に Sprite、サイズ・色ランダム、密度スライダー）
- [x] **池の WaterMaterial**（WATER 連結領域ごとに水面、反射・波）
- [x] **ドローン空撮カメラ演出**（UniversalCamera を実時間補間で巡回→終了後ArcRotateへ引継ぎ）
- [x] **Phase 5: 調整UI拡充**← 完了
  - 地形の高さスライダー（MAXH = BASE_MAXH×(0.15+scale×0.85)）
  - バンカーの深さスライダー（buildHeightField の dig 量を制御）
  - 樹木の密度スライダー
  - 「視点をリセット」ボタン（defaultView へ戻す）
  - 解析結果を state.analysis にキャッシュ → スライダー変更は再解析なしでデバウンス(250ms)再構築
  - 再構築時は直前の視点(state.cameraView)を引き継ぎ、視界が飛ばない

## 地形が「高すぎ/カクカク/バンカー激深」の修正（Phase 5で対応済）

- 原因: makeHeightmapCanvas が高さ場を min-max で 0-255 に正規化していたため、
  最も低いクラスが必ず真っ黒(最深)になり、バンカーが極端に深くなっていた。
- 修正: 正規化を撤廃し高さ場(0-1)を直接マップ。CLASS基準高さを圧縮
  （FAIRWAY=0.50基準、WOODSでも0.60）。boxBlur を radius3×5pass に強化。

## ファイル

- `golf-generator/index.html` … 本体（現状 Phase 1 まで実装済み）
  - 左サイドバー＝操作パネル、右＝プレビュー群（source / ハイト（任意）/ 3D）
  - セグメンテーションマップのプレビューカードは削除済み（分類処理は裏側で実施）
  - ハイトマップカードは `showHeightmap` チェックボックスで出し入れ（既定非表示）
  - `state.sourceImage` にアップロード画像を保持（後続フェーズで解析に使う）

## 想定する入力（設計図）の配色ルール

`../golf3/textures/ground/valleygrass.png` をサンプルとして基準にする。

| 色 | 地形 | 高さ方針 |
|---|---|---|
| 濃い緑（背景） | 林 / OB | 高め・木を配置 |
| 中間の緑 | ラフ | 基準より少し高い |
| 明るい緑（中央の帯） | フェアウェイ | 基準の高さ |
| 最も淡い緑（上部） | グリーン | 基準＋わずかに起伏 |
| ベージュ | バンカー（砂） | 基準より低い |
| 青 | 池 | 低い・WaterMaterial |
| 灰色の線 | カートパス | 基準 |

## 次にやること（Phase 2 の方針）

1. `state.sourceImage` を canvas に描画し `getImageData` で全画素取得
2. 各画素を上表のルール（HSV / RGB 距離）で地形クラスに分類
3. 分類結果（クラスマップ）を `state.segmentation` に保持——**画面には表示しない**
4. このクラスマップを Phase 3（ハイトマップ）・Phase 4（マテリアル/樹木）の入力にする

## golf3 から流用予定（Phase 4）

- Skybox（textures/sky/skybox）、HemisphericLight
- `CreateGroundFromHeightMap`（→ 生成ハイトマップ canvas から動的生成に変更）
- 樹木 Sprite（textures/wood/wood.png）→ 林領域に散布、サイズ/色にランダム性
- WaterMaterial（池）、ドローン風カメラアニメーション、ArcRotateCamera

## 確認方法

ブラウザで `golf-generator/index.html` を開き、
`golf3/textures/ground/valleygrass.png` をアップロードしてプレビュー確認。
