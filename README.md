# シャンティー（GBC）有志日本語化パッチ

2002年のゲームボーイカラー専用ソフト『シャンティー』の非公式日本語化。ゲームデータの配布は **BPS差分パッチのみ** で、ゲーム本体のROM・適用済みROM・セーブデータは含めません。

## スクリーンショット

<p>
  <img src="screenshot-dialogue.png" alt="オープニングの日本語会話" width="230">
  <img src="screenshot-item-shop.png" alt="どうぐやの商品一覧" width="230">
  <img src="screenshot-file-select.png" alt="日本語のファイル選択画面" width="230">
</p>

## ダウンロード

日本語化パッチ **1.0.1**。お手持ちのGBC版ROMに対応するパッチを1つ選んでください。

| 対応版 | BPSパッチ | 適用前 CRC32 | 適用後 CRC32 |
| --- | --- | --- | --- |
| 2002年オリジナル版 | [shantae-jp-1.0.1.bps](shantae-jp-1.0.1.bps) | `E994B59B` | `53535484` |
| Limited Run Games 再販版 | [shantae-jp-1.0.1-limited-run.bps](shantae-jp-1.0.1-limited-run.bps) | `96D2774E` | `435F9F9D` |

旧版 1.0: [2002年オリジナル版](shantae-jp-1.0.bps) / [Limited Run Games 再販版](shantae-jp-1.0-limited-run.bps)

## 適用手順

1. 未変更のROM（どちらも **4,194,304バイト**）のCRC32を確認し、表の「適用前 CRC32」に合うBPSを選びます。
2. BPS対応のパッチツールで未変更のROMとBPSを選び、別名で出力します。CRCエラーが出た場合はROMの版を確認してください。

### パッチツールの参考例

- [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)：ブラウザで使えるBPS対応ツール。
- [Floating IPS（Flips）](https://github.com/Sir-Walrus/Flips)：BPSに対応するダウンロード型のツール。

上記は参考例です。BPSに対応していれば、ほかのツールでも適用できます。

会話361件、選択肢、町の施設名、一部のメニューを日本語化しています。タイトルロゴと権利表記は各版のままです。全表記の翻訳、実機、クリアまでの通し確認は未完了です。

[変更履歴](CHANGELOG.md) · [検証状況](QA.md)

日本語フォント: [美咲ゴシック第2（門真なむ）](https://littlelimit.net/misaki.htm)
## バグ報告

文字化け・誤字・表示崩れ・進行できない問題などに気づいたら、[GitHub Issues](https://github.com/technoman0120/shantae-gbc-jp-patch/issues) の **New issue → バグ報告** から、分かる範囲で教えてください。使用したROMの版も添えてもらえると助かります。スクリーンショットは任意です。ROM・セーブデータ・個人情報は添付しないでください。
