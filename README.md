# Schumann Visualizer

![Schumann Visualizer](banner.png)

音に反応するビジュアライザ（ブラウザで動作、Web Audio API）。
DIYアンビエント楽器（シューマン共振ドローン）の演奏表示用。

**開く:** https://t2r0221.github.io/schumann-visualizer/

## 使い方
開くとまず開始画面のデモが流れる（音は出ない）。見せ方が切り替わり、スライダーが自動で動いて調整の効き方を見せる。画面に触れるかキーを押すと止まり、元の設定に戻る。入力がないまま30秒たつとまた始まる。

画面の表示は英語。操作パネルは INPUT（入力）／VIEW（見せ方）／POSITION（位置）の3つに分かれる。

- INPUT
  - **Input** … マイク・オーディオインターフェース・BlackHole などから入力（複数あれば選択欄が出る）
  - **Demo** … 7.83Hz でゆらぐドローンで動作確認
  - **File** … 手元の曲ファイルを再生して表示
  - **Stop** … 入力・音を止めて開始画面（デモ表示）に戻る
- VIEW … Ring／Spectrum／Phase／Flow／Scope。重ねて表示できる
  - オフの見せ方を押す → オンになり、調整の対象（金色の枠）になる
  - オンで対象でない見せ方を押す → 消えずに調整の対象になる
  - 対象の見せ方を押す → オフ
  - **Adjust** … 対象の見せ方の調整を小窓で開く（Sensitivity・Trail・Hue・Brightness・Size・Rotation、Reset、Done）。値はブラウザに保存される
    - スライダーの形（高さはすべて同じ）：Sensitivity＝入力レベルのメーター（緑→黄→赤で振り切れ）、Trail＝彗星（7つの点）、Hue＝いまの色を中心にした色の矩形、Brightness＝左が黒・右が白の矩形（右ほど明るい）、Size＝大小の円（7つ）、Rotation＝蝶ネクタイ型（中央が0、左が逆回り）
  - Flow には Trail・Rotation はなく、Size は表示する周波数の範囲。Scope の Trail の初期値は0
  - Rotation は回り続ける速さ。0 に戻すとその角度で止まる
- PRESET … 調整を5つまで保存
  - **Save** を押してから **1〜5** を押す → 今の状態（全部の見せ方の調整値・場所・表示中の見せ方）を保存。保存済みは緑の枠
  - **1〜5** を押す → 呼び出す
- POSITION … 中心（場所）は見せ方ごと。対象の見せ方に効く
  - 指で触れる／クリックした所へ移り、ドラッグ中はついてくる。離すとその場に止まる
  - **Follow** を押すと **Locked**（タップやクリックでも動かない）
  - **Center** で画面中央へ、**Full screen** で全画面（iPhone では非表示）

## キー操作（Mac）
| キー | 動作 |
|---|---|
| 1〜5 | 見せ方のボタンと同じ（Ring〜Scope） |
| A | 調整の小窓を開く／閉じる（Esc で閉じる） |
| C | Follow／Locked |
| R | Center |
| F | 全画面 |
| H | 操作パネルの表示／非表示 |
| D | Demo |
| M | Input |
| S | Stop（開始画面へ） |
| Shift+1〜5 | プリセットを呼び出す |
| ↑↓ | 対象の見せ方の Sensitivity |

## ホーム画面・Dockに追加
- iPad: Safari の共有 →「ホーム画面に追加」
- Mac: Safari の「ファイル」→「Dockに追加」

音声はブラウザ内で処理され、どこにも送信されません。

© 2026 Studio T2R0
