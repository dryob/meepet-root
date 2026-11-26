# 症状別の対処と停止条件

問題が起きたら、最後に成功した段階、画面、物理 USB ポート、ツールの終了コード、実際のログを非公開で保存します。タイムアウトはホスト側の待機終了であり、端末の処理中止や復旧を意味しません。このページは追加の書き込み・消去を許可するものではありません。

[手順書](https://github.com/dryob/meepet-root/blob/main/docs/rooting.md)／[検証記録](https://github.com/dryob/meepet-root/blob/main/docs/validation.md)に戻る。

## 電源・モード・USB

| 症状 | 対処と判断の限界 |
|---|---|
| 標準の `fastboot flashing unlock` が音量キー確認で止まる | 実機は電源キーしかなく、標準解除は確認画面で停止しました。再試行せず、承認済みの DA 方式を使います。ホストの timeout は解除の取消を保証しません。 |
| 特殊モードから戻れない | 現場の画面と電源供給を確認して停止します。長押しで必ず戻れるとする検証済み手順はありません。USB を外しても内蔵電池は残ります。 |
| preloader の USB が現れてすぐ消える | mtkclient を先に1つ起動し、識別済みの Android ADB から1回 reboot します。接続時間を固定秒数とみなさず、複数の client を競合させません。 |
| USB 給電中なのに電池が減る | ホスト USB では消費が給電を上回った例があります。作業の間に純正 AC で充電し、実際の残量と電圧の推移を確認します。 |
| DA `reset` 後に USB が消え、Android に戻らない | 3台とも USB 消失を確認しました。現場で USB を抜き差しし、起動と画面を確認します。2台目は再接続後に ADB へ戻りました。USB 消失だけで起動不能と判断しません。 |
| fastboot に対象が出ない | 物理ポートと列挙結果を確認し、書き込みを停止します。ADB と fastboot の識別子が同じとは限りません。dynamic partitions から A/B や fastbootd を推定しません。 |
| 消去後に ADB の RSA 許可画面が出ない | 開発者向けオプションと USB デバッグを再設定します。2台目・3台目は USB 接続中の完全な再起動後に表示されました。共有 server の停止や鍵の交換で対処しません。 |
| 解除後に recovery へ入る | 1台目は別途承認したデータ消去後に stock Android へ戻りました。原因は確定していません。繰り返しの消去、BCB のクリア、GSI の書き込みはしません。 |

## mtkclient・seccfg・バックアップ

| 症状 | 対処と停止条件 |
|---|---|
| `DAXFlash ... Wrong magic` | 古い `.state` が残ったディレクトリで DA reinit が発生した例があります。各接続で新しいディレクトリを使います。失敗前に読み書きが行われたかは実際のログで確認します。 |
| `--vid`／`--pid` 指定で異常終了する | 固定版で default_ids の tuple／integer 処理に問題がありました。明示指定を追加せず、既定の device table を使います。回避のため上流コードをその場で変更しません。 |
| CLI 引数の解析に失敗する | `--skipwdt --loglevel info` は subcommand の前に置きます。固定 commit の構文を確認してから再判断します。 |
| seccfg の単独 invocation 後に reset 接続できない | 独立 invocation が接続を終了し、preloader に残る可能性があります。書き込みは `multi` の read／unlock／read／reset で行います。前の client を終了させ、現場で再接続・個体確認してから次へ進みます。 |
| 解除成功と表示されるが状態が不明 | before とこの個体の原本の一致、after の V4 flag 1 → 3、33 bytes の差分、その後の通常起動を確認します。表示だけでは完了にしません。形式が違えば停止し、手動の byte 変更はしません。 |
| バックアップファイルはあるが内容が不明 | この個体の GPT の容量、magic、実データ、SHA-256 を確認します。別の場所にコピーを残します。一部パーティションの保存を完全復旧用バックアップと呼びません。 |
| 消去対象に `md_udc` がある手順を見つけた | 原事例の GPT にはありません。このガイドの対象は、この個体で存在を確認した `userdata,metadata,cache` だけです。 |
| 終了コードが 0 なのに一部 subcommand が失敗している | `multi` の全処理成功を意味しません。各ログと読み戻しを確認し、次の破壊的処理へ進みません。 |

## Magisk・LockTask・Shell の許可

| 症状 | 対処と避ける操作 |
|---|---|
| Magisk／Settings がエラー 101 で開けない | KISS を入れて HOME に設定し、完全に再起動します。LockTask `NONE` と管理画面の操作を確認します。`am task lock stop` は実機で無効でした。 |
| HOME の設定は成功したのに LockTask が残る | 設定だけでは足りません。実機では再起動後に解除されました。管理画面が使えることを確認してから boot を書き込みます。 |
| 権限確認のクリックが反応しない | 現場で画面をタッチします。入力注入の失敗を実タッチの故障とみなさず、広範囲の権限許可で回避しません。 |
| OEM 工場・検査アプリを試したい | AutoReboot、factory、ageing などは副作用があり得ます。初回起動後に対象パッケージを照合して `disable-user` し、起動による調査を避けます。 |
| patcher が実行できない、abort が危険 | 新しい `/data/local/tmp` の専用ディレクトリで実行します。`/sdcard` は通常 noexec です。原本や共有ディレクトリを使わず、SELinux を permissive にしません。 |
| Magisk payload が足りない | 31.1 は `magisk` と `init-ld` を使います。同じ公式 APK の脚本と ELF をそろえます。旧 `magisk64` や別版を混ぜません。 |
| kernel／DTB の patch に `Failed to patch` が出る | 1台目でも出ましたが、候補の kernel／DTB が元と同じで、全体の patch は成功しました。文字列だけで判定せず、実際の終了コード・イメージ構造・差分を確認します。 |
| AVB を無効化すべきか迷う | 成功例は KEEPVERITY／KEEPFORCEENCRYPT=true、PATCHVBMETAFLAG=false、boot-only です。disable-verity／disable-verification、vbmeta flags の変更を追加しません。 |
| `su: request rejected (2000)`、許可画面が出ない | Magisk 31.1 の Superuser タブで ＋／Grant Superuser を開き、Shell UID 2000 だけを追加します。旧来の対話的な許可画面を待って繰り返し実行する必要はありません。 |
| 管理アプリは動くが Shell は root にならない | 管理アプリの権限と Shell の許可は別です。Superuser 一覧で Shell を確認します。root のない Shell から SQL で自己許可できません。 |
| 許可のために自動 grant や降版を使いたい | 検証済みの解決は KISS HOME・再起動と管理画面からの明示許可です。自動許可 hook、全体の auto-allow、debug adbd、根拠のない降版は加えません。 |

## 解決しない場合

所有者・作業責任者へ「実施段階、実際のエラー、最後に確認できた端末状態、未完了の検証」を報告します。root 成功と書かず、停止した段階を残してください。

同じ個体の stock boot 書き戻しは[未検証の復旧候補](https://github.com/dryob/meepet-root/blob/main/docs/rooting.md#rollback)です。再ロック、seccfg 原本の自動書き戻し、別パーティションの書き込み、追加消去で補おうとしません。
