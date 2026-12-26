---
title: "エミュレーター: RetroArch のメモ"
linkTitle: "RetroArch"
url: "/p/n9nybnx"
date: "2020-08-14"
lastmodSage: "2026-12-26"
tags: ["エミュレーター"]
---

設定ファイルの場所
----

キー設定などが保存された設定ファイルは下記のパスに置かれています。

- macOS の場合: **`~/Library/Application Support/RetroArch/config/retroarch.cfg`**

キー設定を間違えて、にっちもさっちもいかなくなってしまった場合は、この `retroarch.cfg` を削除して RetroArch を再起動すれば、初期状態に戻ります。

メニュー画面で設定変更するより、この設定ファイルを直接編集してしまった方が早いこともあります。
このファイルをすぐエディタで開けるように、エイリアスコマンドを作っておくと便利です。
ただし、**設定ファイルを直接編集する場合は、RetroArch を終了した状態で行う必要があります**（RetroArch が終了するときに設定ファイルを上書きしてしまうため）。

{{< code lang="zsh" title="~/.zshrc" >}}
alias e-retroarch-config="nvim ~/Library/Application\ Support/RetroArch/config/retroarch.cfg"
{{< /code >}}


設定メモ
----

{{% private %}}
- https://docs.libretro.com/guides/input-and-controls/
{{% /private %}}

### ホットキーの設定

メニューの表示や早送りのボタンを割り当てておくと便利です。
ファミコンなど L2/R2 ボタンを使わないゲームでは、L2/R2 に早送りを割り当てておくとゲームスピードを上げられて便利です。

- 設定 (Settings) ＞ 入力 (Input) ＞ ホットキー (Hotkeys)
  - メニューに切り替え: **`ゲームパッドの PS/Home ボタン`**
  - 早送り（切り替え）: **`ゲームパッドの L2 ボタン`**
  - 早送り（保持）: **`ゲームパッドの R2 ボタン`**

早送り（切り替え）の方は、ボタンを押すたびに通常速度と早送りが切り替わります。
早送り（保持）の方は、ボタンを押している間だけ早送りになります。

### スクリーンショット (`F8`) やセーブファイルの保存先

スクリーンショットは **`F8`** キーで撮れます。
スクリーンショットやセーブファイルは、Dropbox などのクラウド上に保存するようにしておくと安心です。

- 設定 ＞ ディレクトリ
  - 録画: `$DROPBOX/fun-game/retro-records`
  - スクリーンショット: `$DROPBOX/fun-game/retro-screenshots`
  - セーブファイル: `$DROPBOX/fun-game/retro-saves`
  - ステートセーブファイル: `$DROPBOX/fun-game/retro-states`


メニュー項目の検索
----

メニュー (`F1`) を開いた状態で、**`S`** / **`/`** キーを押すと、キーボード UI が表示されて、メニュー内の項目を検索できます。
間違えて開いてしまった場合は、そのまま `Enter` キーを押せばよいです。

誤って起動してしまう場合は、サーチ機能を無効化できます。

- 設定 (Settings) ＞ 入力 (Input) ＞ メニューコントロール (Menu Controls) ＞ Disable Search Button → **`ON`**


その他
----

macOS でゲームコントローラーを使っているとき、セレクトボタンを押すと macOS のゲームメニューが開いてゲームの操作に支障が出るため、オフにしておきます。

- macOS のシステム設定 ＞ ゲームコントローラ ＞ コントローラのショートカット
  - コントローラショートカットを有効にする: **`OFF`**


スクリーンキャプチャの解像度メモ
----

- `Nintendo - NES / Famicom` の場合 → `256x224`

