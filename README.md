# DARTS ARRANGE

## 起動
`index.html` をブラウザで開くと練習できます。

## PWAとしてインストールする場合
PWAのインストールとオフライン機能には、HTTPSで公開されたWebサーバーが必要です。
このフォルダ一式をHTTPS対応の静的ホスティング（例：GitHub Pages等）に配置してください。
公開後、AndroidはChromeのメニューから「アプリをインストール」または「ホーム画面に追加」、
iPhoneはSafariの共有メニューから「ホーム画面に追加」を選択します。

## ルール上の前提
- セパレートブル：25点と50点を別々に入力
- ファットブル：ブルは50点
- ダブルアウト：最後はダブルまたは50点ブル
- マスターアウト：最後はダブル、トリプル、または50点ブル
- ダブル/マスターアウトでは残り1点はバースト
- 出題数字は、選択ルールで3投以内に上がれる1〜180の数字から抽選
- 正解ルートは固定せず、入力された3投の結果で判定


Version 1.3: Desktop screens are centered horizontally and vertically. The settings screen has a narrower centered width; the game keeps its two-column layout. Mobile layout and app behavior are unchanged.


## Sound effects
- Dart hits use original synthesized arcade-style sounds.
- T16–T20 have a distinct triple sound; outer and inner bull also differ.
- TON 80, Hat Trick, Three in a Bed, and 100+ High Out trigger award fanfares and English callouts.
- Award voices use the browser/device speech engine; availability and voice quality depend on the device/browser.


## Sound update (v1.6)
- Browser text-to-speech award voices have been removed.
- Award events now use synthesized electronic fanfares only.
- Outer and inner bull use layered low resonant impacts with a brighter attack; inner bull is stronger.
