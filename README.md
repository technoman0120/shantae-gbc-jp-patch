# シャンティー（GBC）有志日本語化パッチ

2002年のゲームボーイカラー専用ソフト『シャンティー』の非公式日本語化。ゲームデータの配布は **BPS差分パッチのみ** で、ゲーム本体のROM・適用済みROM・セーブデータは含めません。

## スクリーンショット

<p>
  <img src="screenshot-dialogue.png" alt="オープニングの日本語会話" width="230">
  <img src="screenshot-item-shop.png" alt="どうぐやの商品一覧" width="230">
  <img src="screenshot-file-select.png" alt="日本語のファイル選択画面" width="230">
</p>

## ダウンロード

**1.0:** [shantae-jp-1.0.bps](shantae-jp-1.0.bps)（適用後 CRC32: `29B63EFC`）

## 適用手順

1. 利用可能な未変更の米国版ROMのコピーを用意します。対象は **4,194,304バイト、CRC32 `E994B59B`** です。
2. BPSに対応するパッチツールで、未変更のROMと `shantae-jp-1.0.bps` を選び、別名で出力します。過去のパッチを適用済みのROMに重ねないでください。
3. 出力のCRC32が `29B63EFC` であることを確認し、元のROMとセーブはそのまま保管してください。BPSファイルのSHA-256は [SHA256SUMS](SHA256SUMS) にあります。

### パッチツールの参考例

- [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)：ブラウザで使えるBPS対応ツール。
- [Floating IPS（Flips）](https://github.com/Sir-Walrus/Flips)：BPSに対応するダウンロード型のツール。

上記は参考例です。BPSに対応していれば、ほかのツールでも適用できます。

会話361件、選択肢、町の施設名、一部のメニューを日本語化しています。タイトルロゴと権利表記は原版のままです。全表記の翻訳、実機、クリアまでの通し確認は未完了です。

[変更履歴](CHANGELOG.md) · [検証状況](QA.md)

日本語フォント: [美咲ゴシック第2（門真なむ）](https://littlelimit.net/misaki.htm)


## バグ報告

文字化け・誤字・表示崩れ・進行できない問題などに気づいたら、[GitHub Issues](https://github.com/technoman0120/shantae-gbc-jp-patch/issues) の **New issue → バグ報告** から、分かる範囲で教えてください。スクリーンショットは任意です。ROM・セーブデータ・個人情報は添付しないでください。
