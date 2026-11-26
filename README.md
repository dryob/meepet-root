# MeePet のブートローダー解除・root 取得ガイド

MeePet で Magisk 31.1 を導入し、通常起動後の `adb shell` から root を使えるようにする手順です。3台で `su -c id` の `uid=0` と SELinux `Enforcing` を確認しています。実機の結果と未検証事項は[検証記録](https://github.com/dryob/meepet-root/blob/main/docs/validation.md)にまとめています。

Android の boot image、MTK の DA、パーティションバックアップを扱える端末所有者・管理者向けです。一括実行できるスクリプトではありません。

## 対象端末と完了条件

| 項目 | 確認した構成 |
|---|---|
| 端末 | MeePet |
| SoC | MediaTek MT8168 |
| Android | 10 |
| board | `t7531_p4mme_T8_64d` |
| ファームウェア | 1.2.3 |
| 出荷時の制限 | OEM の Device Owner によるキオスクモード・LockTask |

完了条件は、Magisk 31.1 の追加セットアップと Shell の許可を済ませ、通常起動後に `su -c id` が `uid=0` を返し、SELinux が `Enforcing` のままであることです。root 取得後の UI 改修やアプリ設定は本ガイドの範囲外です。

3台の成功は、別の FW・board や全個体での動作保証ではありません。バックアップ、パッチ適用、書き込み、検証は1台ずつ行います。

## 作業前に守ること

1. 自分が所有する端末、または所有者から明示的な許可を得た端末だけを扱います。
2. 同じ端末から stock boot と seccfg を保存し、検証してから書き込みます。他の個体のイメージを流用しません。
3. seccfg の変更、データ消去、boot の書き込みは別々に判断します。対象不明・エラー・タイムアウトでは停止します。
4. バックアップがあっても復旧できるとは限りません。実際の stock boot 書き戻しと完全復旧は未検証です。

解除・root 化は保証やサポートの対象外となる可能性があります。データ消失、起動不能、端末を操作できなくなるリスクがあります。`userdata,metadata,cache` の消去は取り消せません。実施による損害について、本ガイドは保証しません。

## 読む順序

初回は[手順書](https://github.com/dryob/meepet-root/blob/main/docs/rooting.md)を通読し、停止条件と復旧の限界を確認してください。

- [準備から root 成功まで](https://github.com/dryob/meepet-root/blob/main/docs/rooting.md)：ツールの固定、個体別バックアップ、解除、消去、Magisk、Shell 許可
- [トラブルシューティング](https://github.com/dryob/meepet-root/blob/main/docs/troubleshooting.md)：症状別の対処と避ける操作
- [検証記録](https://github.com/dryob/meepet-root/blob/main/docs/validation.md)：3台の結果、証拠の範囲、新しい個体の確認表

## 公開内容とライセンス

このリポジトリは文書のみです。個体の識別情報、ローカル環境の情報、未加工の実機ログ、OEM APK、ファームウェア、stock／パッチ適用済みイメージは含めません。ツールは手順書の公式リンクから取得してください。

文書は [CC BY 4.0](https://github.com/dryob/meepet-root/blob/main/LICENSE) で提供します。上流のツール、APK、ファームウェアの権利や再配布条件はそれぞれの権利者・ライセンスに従います。この文書のライセンスは、それらの再配布を許可するものではありません。
