# Routie

Routieは、ランニングのGPXファイルを大量に読み込み、地図の上に軌跡の線を重ねて眺めるためのWebアプリです。

時間やペースなどの詳細な記録を分析するよりも、今まで走ってきた場所と線の形を眺めることを目的にしています。

ブラウザで開く: [https://sharkattack51.github.io/Routie/](https://sharkattack51.github.io/Routie/)

<kbd><img src="docs/routie-screenshot.png" alt="screenshot"></kbd>

## 使い方

1. `gpx.zip` または `.gpx` ファイルを画面にドラッグ＆ドロップします。
2. ファイル選択ボタンから読み込むこともできます。
3. 年の範囲を絞ったり、線の色や濃さを変えたりしながら、軌跡を眺めます。

ファイルはブラウザ内だけで処理され、外部には送信されません。解析済みの経路はブラウザ内（IndexedDB）にキャッシュされ、あとから読み込むことができます。

## GPXportとの連携

iPhoneのヘルスケアに保存されたランニング履歴は、[GPXport](https://github.com/sharkattack51/GPXport)でGPXとして書き出せます。

- 個別のランは「GPX」ボタンから書き出します。
- 期間を指定するか「すべて書き出し」を選ぶと、複数のGPXをまとめた `gpx.zip` を書き出します。
- 書き出したファイルは共有シートから保存し、Routieに読み込みます。
