# TurnScale｜六方向・複数ポーズを共通倍率で正投影する

[配布ZIPをダウンロード](./TurnScale-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


English（配布ZIP内: `README.en.md`） · 六方向見本PDF（配布ZIP内: `examples/harbor/review.pdf`） · Blenderカメラ（配布ZIP内: `examples/harbor/cameras.blend`） · モデル・検証（配布ZIP内: `METHODS.md`） · [MIT](LICENSE)

キャラクターや小物の向き別図を個別にトリミングすると、カメラ倍率が異なり体の見かけの大きさが変わることがあります。TurnScaleは指定した3Dランドマーク・複数ポーズを全て含め、全画面に共通の最大整数画素倍率と正規化した原点位置を求めます。六方向合成例は19px/モデル単位、共通原点(500,686)/1000で成立。20は不成立で、希望原点を上へ94/1000移動します。縦横の異なる画面例も同梱。2D絵からの3D推定ではなく、既知3D点からの撮影準備です。

## 使い方
ZIPを展開してPDFまたはBlender 4.3.2でcameras.blendを開く。View_Front等の各シーンに別解像度・正投影カメラを設定、共有ランドマークのガイド集合（点と原点を結んだ線：完成キャラではない）を確認できます。
```sh
python3 turn_scale.py examples/harbor.json my-cameras
blender -b --python-exit-code 8 --python build_blender.py -- examples/harbor.json my-cameras/report.json my-cameras.blend
```
Python 3.10以降標準ライブラリ。生成は別バックグラウンドBlenderのみ、未作成の出力先とBLEND名、計画再照合。既存制作シーンは読み込まず変更しません。report.jsonには共通倍率、原点範囲と制約元、カメラ位置・幅・クリップ、正確な投影画素座標、より大きい倍率の不成立根拠を記録。不可能時は報告と図のみ（終了値2、入力エラー1）。

## 入力
posesは1〜8ポーズ、名前付き整数XYZ点（±500、合計64点まで）。モデル原点(0,0,0)も常に保護対象。viewsは1〜8方向、sizeは幅・高さ32〜2048、safeは包括境界の画面矩形[left,top,right,bottom]、right/upは互いに直交する座標軸X+/X-/Y+/Y-/Z+/Z-。カメラの後方はright×up。全ポーズ全点を各方向に収めます。scale_rangeは画素倍率1〜256の整数範囲。anchor_bounds=[u最小,u最大,v最小,v最大]、current_anchor=[u,v]は0〜1000の千分率で共通原点を指定（画面左上から右・下）。最大成立倍率を選び、現行原点にマンハッタン距離が最も近い成立位置を選択。

点の境界だけを対象とし、境界ちょうどの点も成立。線の太さや実物形状の余白を必要に応じて追加してください。メッシュ自動抽出、輪郭・隠れ、透視、任意角度、未指定ポーズ、テクスチャ・照明・キャラ原画の生成、構図の美的判断は対象外。Blender実検証は正確なカメラ投影であり、描画画素の一致や実キャラ撮影を保証しません。
