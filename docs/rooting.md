# MeePet の解除から root 成功まで

同じ端末の stock イメージを保存し、変更するパーティションを限定して Shell root を取得します。[検証記録](https://github.com/dryob/meepet-root/blob/main/docs/validation.md)の成功例を基にした手順です。例示コマンドをつなげて一括実行しないでください。文書化した一部の確認処理は、実機で同じコマンド列を再実行していません。

## 1. 準備と個体の確認

### 必要な環境

- 所有者の許可、端末の前で操作する人、安定した電源と確認済みのデータケーブル
- Linux ホスト、Python 仮想環境、ADB／fastboot／MTK USB を扱う権限
- 個体別バックアップとログを非公開で保存できる空き容量
- DA・GPT・boot image の構造と失敗時の停止判断ができる作業者

同時に端末へ書き込む人は1人にします。モード切り替え、seccfg 変更、データ消去、boot 書き込みをそれぞれ実施前に承認してください。

純正 AC アダプターで十分に充電してからデータケーブルへ切り替えます。ホスト USB 接続中に電池残量が減った例があります。給電表示だけで判断せず、残量・電圧と増減を確認してください。実証された一律の最低残量はありません。

### ツールのバージョンを固定する

| ツール | 使用する版・公式配布元 |
|---|---|
| mtkclient | [commit `f591dcffa90684ea6e6973c373dd06a8a0a5c640`](https://github.com/bkerler/mtkclient/tree/f591dcffa90684ea6e6973c373dd06a8a0a5c640)、バージョン表記 2.1.4 |
| Magisk | [31.1 公式 APK](https://github.com/topjohnwu/Magisk/releases/tag/v31.1)、commit `0972f67d97f9b6302b67c5171283330c74114b4a` |
| KISS | [3.29.0 公式リリース](https://github.com/Neamar/KISS/releases/tag/v3.29.0) |
| adb／fastboot | [Android SDK platform-tools](https://developer.android.com/tools/releases/platform-tools)。原記録の fastboot は 37.0.1-15733141 |

mtkclient の環境と USB 権限は、固定 commit の[導入・使用説明](https://github.com/bkerler/mtkclient/blob/f591dcffa90684ea6e6973c373dd06a8a0a5c640/README-USAGE.md)に従って準備します。作業途中に master へ変更しません。実際に使ったツールの版・パス・ハッシュは非公開で記録します。

APK の SHA-256 は次の値です。

| 公開アーティファクト | SHA-256 |
|---|---|
| Magisk 31.1 公式 APK | `89cefac0a318afa39fb3880c45c87b036c05bc1ebf02a7a715b7f8d7c26ac6e7` |
| KISS 3.29.0 の使用 APK | `858b5eeabe08851453612f41321e97c47d90aa8476489ed71a8cd209a784f09f` |

[Magisk の一般的な導入説明](https://topjohnwu.github.io/Magisk/install.html)は更新される文書です。この手順のフラグは、固定 commit の [boot_patch.sh](https://github.com/topjohnwu/Magisk/blob/0972f67d97f9b6302b67c5171283330c74114b4a/scripts/boot_patch.sh) と [util_functions.sh](https://github.com/topjohnwu/Magisk/blob/0972f67d97f9b6302b67c5171283330c74114b4a/scripts/util_functions.sh) を基準にしています。

### ホスト側の変数

以下はホストの Bash で設定します。`<...>` はすべて手動で置き換えてください。パスは絶対パスを使い、空白・セミコロン・改行を含めません。mtkclient の `multi` にもコマンド解析があるためです。

```bash
ADB='<ADB_PATH>'
FASTBOOT='<FASTBOOT_PATH>'
PY='<VENV_PYTHON_PATH>'
MTK_REPO='<MTKCLIENT_PATH>'
SERIAL='<SERIAL>'
UNIT='<UNIT_LABEL>'
WORKDIR='<WORKDIR>'
MAGISK_APK='<MAGISK_APK_PATH>'
KISS_APK='<KISS_APK_PATH>'
umask 077
mkdir -p "$WORKDIR/$UNIT"
"$ADB" devices -l
"$ADB" -s "$SERIAL" get-state
"$ADB" -s "$SERIAL" shell 'getprop ro.product.model; getprop ro.product.board; getprop ro.build.fingerprint; getprop ro.build.version.release; getprop ro.build.version.security_patch; getprop ro.product.cpu.abilist; getprop sys.boot_completed; dumpsys battery'
sha256sum "$MAGISK_APK" "$KISS_APK"
```

- MeePet、MT8168、Android 10、board `t7531_p4mme_T8_64d`、FW 1.2.3 と対象個体を照合します。外観だけで判断しません。
- 端末は1台だけを接続し、物理 USB ポートと列挙された端末を対応付けます。
- 日時、作業者、実際の出力、許可した範囲を非公開で記録します。
- ADB の serial と fastboot の serial は同じとは限りません。
- 個人データは別に扱います。以下のパーティションバックアップは、ユーザーデータのバックアップではありません。
- 対象が曖昧な場合、ツールのエラー、タイムアウト、電源不足がある場合は停止します。

## 2. MTK の接続とフローの選択

端末と DA（Download Agent）の接続ごとに新しい作業ディレクトリを使います。古い `.state` を再利用しません。複数の client を同時に待機させないでください。

1. ターミナル A で mtkclient を起動して待機させます。
2. client が終了していないことを確認します。
3. ターミナル B で同じ `ADB` と `SERIAL` を設定し、識別済みの端末へ1回だけ reboot を送ります。

```bash
timeout 10 "$ADB" -s "$SERIAL" reboot
```

preloader は接続・切断を繰り返します。検出してから client を起動するのでは間に合わないことがあります。一定秒数の接続時間は保証されません。共通オプションは subcommand の前に置き、`--vid`／`--pid` は追加しません。

DA の `reset` 後は、USB が消えることがあります。現場で USB を抜き差しし、画面と起動状態を確認してください。`reset` が Android を起動するとは限りません。USB の消失やケーブルの取り外しは、内蔵電池を含めた電源断の証拠にはなりません。

### 分割フローを基本にする

1台目・2台目は解除と消去を別 session で実施しました。バックアップをホストで確認してから書き込みに進めるため、本ガイドでは分割フローを基本にします。各 session が終了してから、現場で抜き差し・同じ個体の確認を行い、新しいディレクトリで次の client を起動します。既存の DA 接続に別の invocation を追加しません。

3台目の一括フローを基に、消去の前に確認を挟む例を[第6節](#oneshot)に記載します。分割・一括のいずれか一方だけを実行します。

## 3. 個体別の stock バックアップ

最初は読み取りだけを行います。ターミナル A の例です。起動後、前節のターミナル B から reboot します。

```bash
BACKUP="$WORKDIR/$UNIT/backup-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$BACKUP" && cd "$BACKUP" || exit 1
timeout 420 sudo -n "$PY" "$MTK_REPO/mtk.py" --skipwdt --loglevel info multi "printgpt;r boot $BACKUP/boot.img;r recovery $BACKUP/recovery.img;r seccfg $BACKUP/seccfg-orig.img;r lk $BACKUP/lk.img;r lk2 $BACKUP/lk2.img;r vbmeta $BACKUP/vbmeta.img;reset" > "$BACKUP/run.log" 2>&1
RC=$?
printf 'mtk_exit=%s\n' "$RC"
sudo -n chown -R "$(id -u):$(id -g)" "$BACKUP" || exit 1
sha256sum "$BACKUP/boot.img" "$BACKUP/recovery.img" "$BACKUP/seccfg-orig.img" "$BACKUP/lk.img" "$BACKUP/lk2.img" "$BACKUP/vbmeta.img" > "$BACKUP/SHA256SUMS"
sha256sum -c "$BACKUP/SHA256SUMS"
```

原記録では boot／recovery と残り4パーティションを分けて読み取りました。上の6パーティションをまとめた読み取り例は、実機で同じコマンド列を再実行していません。分ける場合も、それぞれ新しいディレクトリ・ログ・reset を使います。

次をすべて確認するまで解除しません。

- ログで `printgpt` と各読み取りの成功を確認する。終了コード 0 だけでは足りません。
- 各ファイルのサイズを、その個体の GPT の offset／size と照合する。
- boot／recovery の `ANDROID!`、vbmeta の `AVB0` など、構造を確認する。ゼロ埋めファイルをバックアップとみなさない。
- SHA-256 を記録し、変更しない原本と別の場所のコピーを残す。

1台目では boot／recovery は各 33,554,432 bytes、seccfg は 262,144 bytes、lk／lk2 は各 1,048,576 bytes、vbmeta は 11,796,480 bytes でした。新しい個体では自身の GPT を優先し、これらを固定値として使いません。

これは全パーティションのバックアップではありません。super、preloader、NVRAM、すべてのデータを保存した完全復旧用パッケージではありません。

## 4. seccfg の解除と読み戻し

**ここから永続状態を書き換えます。** この個体の stock boot と seccfg 原本が検証済みで、所有者が解除を承認していることを確認します。設定画面の OEM unlocking は原事例で有効でしたが、DA 方式に必須だったことを単独では証明していません。

標準の `fastboot flashing unlock` は音量キーでの確認が必要になり、電源キーしかない実機で操作が止まりました。この標準解除を再試行する手順は含めません。

### 書き込み前の独立した読み取り

新しい session で GPT と seccfg を読み、client を終了させてから確認します。この独立した事前確認を追加した構成は、実機で同じコマンド列を再実行していません。

```bash
PRE="$WORKDIR/$UNIT/unlock-preflight-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$PRE" && cd "$PRE" || exit 1
timeout 300 sudo -n "$PY" "$MTK_REPO/mtk.py" --skipwdt --loglevel info multi "printgpt;r seccfg $PRE/seccfg-preflight.img;reset" > "$PRE/run.log" 2>&1
RC=$?
printf 'preflight_exit=%s\n' "$RC"
sudo -n chown -R "$(id -u):$(id -g)" "$PRE" || exit 1
cmp "$BACKUP/seccfg-orig.img" "$PRE/seccfg-preflight.img" || exit 1
sha256sum -c "$BACKUP/SHA256SUMS" || exit 1
```

終了コード、各読み取り、GPT、サイズ、原本との完全一致を確認します。同じ個体かを再確認し、USB の抜き差しと起動状態の確認後に次へ進みます。Android ADB が使えない状態では、推測で reboot コマンドを送りません。

### 解除 session

```bash
UNLOCK="$WORKDIR/$UNIT/unlock-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$UNLOCK" && cd "$UNLOCK" || exit 1
timeout 300 sudo -n "$PY" "$MTK_REPO/mtk.py" --skipwdt --loglevel info multi "r seccfg $UNLOCK/seccfg-before.img;da seccfg unlock;r seccfg $UNLOCK/seccfg-after.img;reset" > "$UNLOCK/run.log" 2>&1
RC=$?
printf 'unlock_exit=%s\n' "$RC"
sudo -n chown -R "$(id -u):$(id -g)" "$UNLOCK" || exit 1
cmp "$BACKUP/seccfg-orig.img" "$UNLOCK/seccfg-before.img" || exit 1
sha256sum "$UNLOCK/seccfg-before.img" "$UNLOCK/seccfg-after.img"
```

`multi` は途中の subcommand が失敗しても続行する可能性があります。前後の read は証拠であり、同じ session 内で書き込みを止める事前チェックにはなりません。ログと実際の読み戻しを確認してください。

3台の V4 seccfg では、lock flag が 1 → 3 に変わり、差分は offset 12 と 28–59 の計33 bytes でした。以下は、その観測結果を確認するホスト側の関数です。元の操作ログの再掲ではありません。第6節でも同じ関数を使います。

```bash
check_seccfg() {
  python3 - "$1/seccfg-before.img" "$1/seccfg-after.img" <<'PY'
from pathlib import Path
import struct, sys

before, after = (Path(p).read_bytes() for p in sys.argv[1:])
if len(before) != len(after) or len(before) < 512:
    sys.exit('size mismatch')
if struct.unpack_from('<I', before, 12)[0] != 1:
    sys.exit('unexpected before flag')
if struct.unpack_from('<I', after, 12)[0] != 3:
    sys.exit('unexpected after flag')
if before[512:] != after[512:]:
    sys.exit('unexpected trailing changes')
diff = [i for i, (a, b) in enumerate(zip(before[:512], after[:512])) if a != b]
if diff != [12] + list(range(28, 60)):
    sys.exit('unexpected byte differences')
print('PASS: flag 1 -> 3; 33 changed bytes')
PY
}
```

分割フローでは同じ Bash で次を実行します。Python の最適化が有効でも、すべての検査を通った場合だけ `PASS` を表示します。

```bash
check_seccfg "$UNLOCK" || exit 1
```

形式・差分・認証結果が異なる場合は停止します。bytes を手で変更したり、他の個体の seccfg を書いたりしません。確認した after 原本とハッシュも別に保存します。永続記録の変更だけでは完了せず、後の通常起動で bootloader が解除を受け入れたことを確認します。

## 5. userdata・metadata・cache の消去

**消去は別の承認が必要です。** 個人データや設定、ADB の許可が失われます。解除コマンドに暗黙で含まれる処理ではなく、故障時に繰り返す修復手段でもありません。

1台目は解除後に recovery へ進み、別途承認を得て消去後、stock Android に戻りました。原因は確定していません。

まず独立した読み取り session で確認します。解除後の seccfg と一致し、GPT に `userdata`、`metadata`、`cache` が存在し、offset／size が確認できることが条件です。この事前確認を追加した構成も未実機再実行です。

```bash
WPRE="$WORKDIR/$UNIT/wipe-preflight-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$WPRE" && cd "$WPRE" || exit 1
timeout 300 sudo -n "$PY" "$MTK_REPO/mtk.py" --skipwdt --loglevel info multi "printgpt;r seccfg $WPRE/seccfg-preflight.img;reset" > "$WPRE/run.log" 2>&1
RC=$?
printf 'wipe_preflight_exit=%s\n' "$RC"
sudo -n chown -R "$(id -u):$(id -g)" "$WPRE" || exit 1
cmp "$UNLOCK/seccfg-after.img" "$WPRE/seccfg-preflight.img" || exit 1
```

ログと3つの消去対象を確認し、client 終了・USB 再接続・個体確認を済ませてから実行します。

```bash
WIPE="$WORKDIR/$UNIT/wipe-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$WIPE" && cd "$WIPE" || exit 1
timeout 420 sudo -n "$PY" "$MTK_REPO/mtk.py" --skipwdt --loglevel info multi "r seccfg $WIPE/seccfg-before.img;e userdata,metadata,cache;r seccfg $WIPE/seccfg-after.img;reset" > "$WIPE/run.log" 2>&1
RC=$?
printf 'wipe_exit=%s\n' "$RC"
sudo -n chown -R "$(id -u):$(id -g)" "$WIPE" || exit 1
cmp "$UNLOCK/seccfg-after.img" "$WIPE/seccfg-before.img" || exit 1
cmp "$WIPE/seccfg-before.img" "$WIPE/seccfg-after.img" || exit 1
```

3パーティションそれぞれの format 成功と、初期設定画面・実際のデータ状態・stock Android の通常起動を確認します。format 応答は、消去した全内容を読み戻した証拠ではありません。原事例の GPT にない `md_udc` は追加しません。

<a id="oneshot"></a>
## 6. 代替：一括フローでも消去の前に確認する

3台目では1回の `multi` で読み取りから消去まで実施しました。ただし、途中の失敗を `multi` が無視すると、Bash の `set -e` でも同じ呼び出し内の消去を止められません。以下の例では読み戻しと reset で一度終了し、検証後に別の session で消去します。この構成は実機で再実行していません。

**同じ session で取得するバックアップは、解除前には検証できません。** 所有者がこの制約と解除を了承した場合に限ります。第4節の `check_seccfg` の関数定義だけを同じ Bash に読み込みます。各 session の接続は第2節に従います。

入力待ちになったら別のターミナルで `run.log` を開き、GPT、各読み取り、解除、reset の成功を個別に確認します。第3〜5節と同じ基準でバックアップのサイズ・構造・ハッシュと別の場所への保存、消去対象3つの offset／size を確認します。USB 再接続後に同じ個体を確認し、消去の承認を別途得た場合だけ `WIPE` と入力します。失敗や不明点があれば何も入力せず Enter で終了します。

```bash
(
  set -eu
  trap 'printf "oneshot_exit=%s\n" "$?"' EXIT
  declare -F check_seccfg >/dev/null
  ONESHOT="$WORKDIR/$UNIT/oneshot-$(date +%Y%m%d-%H%M%S)"
  mkdir -m 700 "$ONESHOT"
  cd "$ONESHOT"
  printf 'BACKUP=%s\n' "$ONESHOT"
  timeout 420 sudo -n "$PY" "$MTK_REPO/mtk.py" --skipwdt --loglevel info multi "printgpt;r boot $ONESHOT/boot.img;r recovery $ONESHOT/recovery.img;r lk $ONESHOT/lk.img;r lk2 $ONESHOT/lk2.img;r vbmeta $ONESHOT/vbmeta.img;r seccfg $ONESHOT/seccfg-before.img;da seccfg unlock;r seccfg $ONESHOT/seccfg-after.img;reset" > run.log 2>&1
  uid=$(id -u)
  gid=$(id -g)
  sudo -n chown -R "$uid:$gid" "$ONESHOT"
  images=(boot.img recovery.img lk.img lk2.img vbmeta.img seccfg-before.img seccfg-after.img)
  for file in run.log "${images[@]}"; do
    [[ -s "$file" ]] || { printf '%s がないか空です\n' "$file" >&2; exit 1; }
  done
  sha256sum "${images[@]}" > SHA256SUMS
  check_seccfg "$ONESHOT"

  IFS= read -r -p '全ログ・バックアップ・個体を確認し、消去の承認を得た場合だけ WIPE と入力：' answer
  [[ "$answer" == WIPE ]] || exit 1
  sha256sum -c SHA256SUMS
  WIPE="$ONESHOT/wipe"
  mkdir -m 700 "$WIPE"
  cd "$WIPE"
  timeout 420 sudo -n "$PY" "$MTK_REPO/mtk.py" --skipwdt --loglevel info multi "e userdata,metadata,cache;r seccfg $WIPE/seccfg-after.img;reset" > run.log 2>&1
  sudo -n chown -R "$uid:$gid" "$WIPE"
  cmp "$ONESHOT/seccfg-after.img" "$WIPE/seccfg-after.img"
)
```

終了後は `wipe/run.log` と実際の消去結果を第5節と同じ基準で確認します。以降の `BACKUP` は表示された保存先、`STOCK_BOOT` はその `boot.img` を指すように設定します。第4・5節を重ねて実行しません。

## 7. 初回起動後に ADB と管理画面を使えるようにする

### USB デバッグを再設定する

1. DA reset 後は USB を抜き差しし、画面を確認して起動します。
2. 開発者向けオプションを有効にし、USB デバッグをオンにします。
3. RSA 許可画面が出ない場合は、USB を接続したまま端末を完全に再起動します。
4. 端末画面でこのホストを許可し、同じ個体に ADB 接続できることを確認します。

3台とも消去後の USB デバッグはオフでした。2台目・3台目では、オンにしただけでは RSA 画面が出ず、USB 接続中の再起動後に表示されました。共有 ADB server の停止やホスト鍵の交換はしません。

```bash
"$ADB" devices -l
"$ADB" -s "$SERIAL" shell 'getprop sys.boot_completed; getprop ro.boot.flash.locked; getprop ro.boot.verifiedbootstate; getprop ro.boot.vbmeta.device_state; id'
```

原事例では `1`、`0`、`orange`、`unlocked` を確認しました。この時点では Shell は UID 2000 で、まだ root ではありません。通常起動と解除状態を確認できなければ、Magisk へ進みません。

### 危険な OEM アプリを先に無効化する

初回起動後、ADB が使えるようになったら、ほかの操作より先に次の5パッケージを無効化します。どれも起動して中身を調べることはしません。特に `com.autoreboot.android` は、誤って起動した個体がネットワーク経由の ADB で操作できなくなり、USB 接続から無効化して復旧したことがあります。

| パッケージ | 内容 |
|---|---|
| `com.autoreboot.android` | 自動再起動（エージング）アプリ |
| `emdoor.test.factory` | 工場検査アプリ |
| `emdoor.test.ageing` | エージング試験アプリ |
| `com.emdoor.usertofactory` | 工場モード切り替え |
| `com.sourcenext.android.app.meepethome` | OEM のホームアプリ |

```bash
for p in com.autoreboot.android emdoor.test.factory emdoor.test.ageing \
         com.emdoor.usertofactory com.sourcenext.android.app.meepethome; do
  "$ADB" -s "$SERIAL" shell pm disable-user --user 0 "$p"
done
"$ADB" -s "$SERIAL" shell pm list packages -d
```

3台とも、5件すべてが `disabled-user` になったことを読み戻しで確認しました。元に戻すときは `pm enable --user 0 <package>` を使います。APK の削除はしません。OEM の Device Owner 本体（`com.sourcenext.android.app.meepet`）は無効化しません。

### KISS を HOME に設定し、必ず再起動する

OEM の HOME から LockTask に入ると、Magisk や Settings がエラー 101 で開けませんでした。`am task lock stop` では解除できませんでした。先に KISS を既定の HOME にして再起動します。

```bash
"$ADB" -s "$SERIAL" install "$KISS_APK"
"$ADB" -s "$SERIAL" shell cmd package set-home-activity --user 0 fr.neamar.kiss/.MainActivity
"$ADB" -s "$SERIAL" shell cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME
"$ADB" -s "$SERIAL" reboot
```

実際の再起動が終わってから確認し、Magisk APK を導入します。

```bash
"$ADB" -s "$SERIAL" shell 'getprop sys.boot_completed; dumpsys activity activities'
"$ADB" -s "$SERIAL" shell am start -W -n fr.neamar.kiss/.MainActivity
"$ADB" -s "$SERIAL" install "$MAGISK_APK"
"$ADB" -s "$SERIAL" shell am start -W -n com.topjohnwu.magisk/.ui.MainActivity
```

HOME resolver が KISS、`sys.boot_completed=1`、LockTask が `NONE` となり、Magisk の画面を操作できることを確認します。HOME の設定成功だけでは足りず、再起動前は LockTask が残った例があります。権限確認画面は現場でタッチ操作してください。

## 8. 同じ端末上で stock boot をパッチを適用する

通常の Android Shell UID 2000 で、公式 APK 内の `boot_patch.sh` を実行します。Linux ホストで Android ELF を実行したり、別の個体のパッチ適用済み boot を使ったりしません。

### APK から必要なファイルを取り出す

```bash
STOCK_BOOT="$BACKUP/boot.img"
PAYLOAD="$WORKDIR/$UNIT/payload-$(date +%Y%m%d-%H%M%S)"
mkdir -m 700 "$PAYLOAD" || exit 1
export MAGISK_APK PAYLOAD
python3 - <<'PY'
import os, pathlib, zipfile
out = pathlib.Path(os.environ['PAYLOAD'])
items = {'assets/boot_patch.sh': 'boot_patch.sh', 'assets/util_functions.sh': 'util_functions.sh'}
for name in ['magisk', 'magiskboot', 'magiskinit', 'init-ld', 'busybox']:
    items['lib/arm64-v8a/lib' + name + '.so'] = name
with zipfile.ZipFile(os.environ['MAGISK_APK']) as z:
    for member, name in items.items():
        with (out / name).open('xb') as f:
            f.write(z.read(member))
PY
cp "$STOCK_BOOT" "$PAYLOAD/stock-input.img"
sha256sum "$STOCK_BOOT" "$PAYLOAD/stock-input.img"
STAGE="/data/local/tmp/meepet-magisk31100-$(date +%Y%m%d-%H%M%S)"
"$ADB" -s "$SERIAL" shell "test ! -e '$STAGE' && mkdir -m 700 '$STAGE'"
"$ADB" -s "$SERIAL" push "$PAYLOAD/." "$STAGE/"
"$ADB" -s "$SERIAL" shell "sha256sum '$STAGE/stock-input.img'; id; df '$STAGE'"
```

ホストと端末の stock ハッシュが一致し、イメージを複数置ける容量があることを確認します。Magisk 31.1 の名前は `magisk` で、旧版の `magisk64` ではありません。`init-ld` も必要です。

新しい `/data/local/tmp` ディレクトリだけを使い、シンボリックリンクを含めません。`/sdcard` は入力イメージの保存には使えても通常 noexec です。バックアップ原本のディレクトリ、`/data/adb`、`/dev/tmp`、共有ディレクトリで patcher を実行しないでください。公式スクリプトには再帰的な chmod と異常終了時の削除処理があります。

### 端末の Shell で実行する

ホストから `adb -s "$SERIAL" shell` に入り、次の block は端末側で実行します。`STAGE` は直前に作った正確なパスへ置き換えます。

この wrapper は再現用に整理したもので、実機で同じコマンド列を再実行していません。1台目は直接 `boot_patch.sh` を使った成功ログがあり、2台目・3台目は `/data/local/tmp` に展開して実行した記録があります。過去の成功がこの wrapper 全体の実行実績を意味するわけではありません。

```sh
STAGE='<DEVICE_STAGE_PATH>'
cd "$STAGE" || exit 2
[ "$(id -u)" = 2000 ] || exit 2
[ "$(pwd -P)" = "$STAGE" ] || exit 2
for f in busybox magisk magiskboot magiskinit init-ld boot_patch.sh util_functions.sh stock-input.img; do
  [ -f "$f" ] && [ ! -L "$f" ] || exit 2
done
chmod 755 busybox magisk magiskboot magiskinit init-ld || exit 2
unset LD_PRELOAD LD_LIBRARY_PATH LD_CONFIG_FILE ENV BASH_ENV
unset MAGISKTMP MAKEDEV MODPATH OUTFD PREINITDEVICE SOURCEDMODE
export BOOTMODE=true ASH_STANDALONE=1 PATH=/system/bin:/system/xbin
./busybox sh -c '
  cd "$1" || exit 2
  . ./util_functions.sh || exit 2
  mkdir -p "$1/abort-tmp" || exit 2
  export TMPDIR="$1/abort-tmp" MAGISKBIN="$1"
  unset MODPATH MAGISKTMP MAKEDEV OUTFD
  export BOOTMODE=true ASH_STANDALONE=1
  export KEEPVERITY=true KEEPFORCEENCRYPT=true PATCHVBMETAFLAG=false
  export RECOVERYMODE=false LEGACYSAR=false
  PREINITDEVICE=$(./magisk --preinit-device)
  rc=$?
  [ "$rc" = 0 ] && [ -n "$PREINITDEVICE" ] || exit 3
  case "$PREINITDEVICE" in *[!a-zA-Z0-9_.-]*) exit 3 ;; esac
  export PREINITDEVICE SOURCEDMODE=true
  . ./boot_patch.sh "$1/stock-input.img"
  rc=$?
  [ "$rc" = 0 ] && [ -s new-boot.img ] || exit 4
  echo "PATCH_COMPLETE PREINITDEVICE=$PREINITDEVICE"
' meepet-patch "$STAGE" > "$STAGE/patch.log" 2>&1
RC=$?
printf 'patch_exit=%s\n' "$RC"
```

- verity と暗号化を維持するため、`KEEPVERITY=true`、`KEEPFORCEENCRYPT=true` とします。
- `PATCHVBMETAFLAG=false`、`RECOVERYMODE=false`、`LEGACYSAR=false` を明示します。
- `PREINITDEVICE` はこの個体の `magisk --preinit-device` で取得します。他の個体の結果を転記しません。
- `util_functions.sh` が TMPDIR を再設定するため、読み込み後に作業先を設定します。`SOURCEDMODE=true` は再度の読み込みを避けます。
- probe の非ゼロ終了を使う公式スクリプトなので、安易に `set -e` を追加しません。`tee` の終了コードで patch の失敗を隠しません。
- `install_magisk`、`flash_image`、`direct_install` などの書き込み処理は呼びません。失敗した作業ディレクトリで再実行しません。

ホストへ戻り、stock 原本とは別の名前で保存します。ホスト側の `STAGE` は同じパスを維持してください。

```bash
CANDIDATE="$WORKDIR/$UNIT/magisk31-this-unit-boot.img"
"$ADB" -s "$SERIAL" pull "$STAGE/new-boot.img" "$CANDIDATE"
"$ADB" -s "$SERIAL" pull "$STAGE/patch.log" "$WORKDIR/$UNIT/patch.log"
"$ADB" -s "$SERIAL" shell "sha256sum '$STAGE/new-boot.img'"
sha256sum "$CANDIDATE"
```

### 書き込み前のイメージ検査

信頼できる解析ツールを使い、stock と候補を別々の新しいディレクトリで検査します。全項目を確認できなければ書き込みません。

1. stock 原本のハッシュが不変で、ログに stock boot の検出と実際の patch 成功がある。
2. `ANDROID!` header v2、page size 2048、アドレス・cmdline・バージョン欄がこの個体の stock と整合する。ramdisk offset は再計算する。
3. 候補が空でなく、この個体の GPT の boot 容量を超えない。収めるための truncate や根拠のない padding はしない。
4. raw の圧縮 kernel、DTB、付加 DTB、ramdisk 以外の構成要素が元と byte 単位で一致する。
5. ramdisk に元の `init` の `.backup` があり、新しい init と payload が公式 APK の資産と一致する。cpio test は stock=0、Magisk=1 が期待値。
6. `.backup/.magisk` の KEEPVERITY／KEEPFORCEENCRYPT が true、RECOVERYMODE／VENDORBOOT が false。PREINITDEVICE と元 SHA1 はこの個体由来で、fstab の暗号化・AVB・first-stage entries が不変。
7. embedded vbmeta flags が 0 のまま。独立した vbmeta は書き換えない。footer を解析できても、OEM 署名や hash descriptor が再梱包後も有効とは限らない。
8. SELinux の permissive 化、debug adbd、Shell の自動許可を加えていない。

1台目では kernel／DTB／fstab が不変で、ramdisk は init の変更と Magisk の backup／payload 追加だけでした。候補も 33,554,432 bytes でした。別の個体も自身の stock からパッチを適用し、同じ検査を行います。

## 9. fastboot で boot だけを書き込む

**この個体・この候補ハッシュ・boot のみの書き込み**を承認してから進みます。電源供給、現場での操作、未検証の書き戻しリスクを確認します。第7節の Magisk 管理画面を操作できることも前提です。

```bash
"$ADB" -s "$SERIAL" reboot bootloader
timeout 5 "$FASTBOOT" devices
```

物理 USB ポートと列挙結果から fastboot の識別子を確定します。ADB の値をそのまま流用しません。対象不明・複数接続・通信不可なら停止します。

```bash
FB_SERIAL='<FASTBOOT_SERIAL>'
timeout 8 "$FASTBOOT" -s "$FB_SERIAL" getvar serialno > "$WORKDIR/$UNIT/fastboot-identity.log" 2>&1 || exit 1
timeout 8 "$FASTBOOT" -s "$FB_SERIAL" getvar product >> "$WORKDIR/$UNIT/fastboot-identity.log" 2>&1 || exit 1
timeout 8 "$FASTBOOT" -s "$FB_SERIAL" getvar unlocked >> "$WORKDIR/$UNIT/fastboot-identity.log" 2>&1 || exit 1
```

識別ログと解除状態を確認した後でのみ、次を実行します。

```bash
"$FASTBOOT" -s "$FB_SERIAL" flash boot "$CANDIDATE" > "$WORKDIR/$UNIT/fastboot-flash.log" 2>&1
RC=$?
printf 'flash_exit=%s\n' "$RC"
```

ログの sending／writing 成功を確認します。エラーやタイムアウトなら自動で再書き込み・再起動しません。成功を確認した場合は、同じ fastboot 対象で通常起動します。

```bash
"$FASTBOOT" -s "$FB_SERIAL" reboot
```

recovery／system／super／preloader は書きません。AVB を無効化するオプションや `da vbmeta 3` は成功手順に含まれません。パッチ適用済み boot のまま再ロックしないでください。

## 10. Magisk の追加セットアップと Shell の許可

1. 通常起動後、公式 `com.topjohnwu.magisk` を開きます。
2. Android の権限確認と Magisk の additional setup を完了します。
3. 再起動を求められたら実行し、通常起動が完了するまで待ちます。
4. Magisk の **Superuser → ＋／Grant Superuser** を開きます。
5. `adb`／`Shell`／`com.android.shell` を検索し、**Shell UID 2000 だけ**を許可します。
6. Superuser 一覧を開き直し、Shell の許可を確認します。

Magisk 31.1 では、先に `su` を実行して旧来の許可ダイアログを待つ方法は使いません。2台目・3台目では `su: request rejected (2000)` とタイムアウトになり、対話的な許可画面は出ませんでした。Superuser タブから Shell を追加した後に成功しています。全アプリの許可や全体の自動許可は不要です。root がない Shell から `magisk --sqlite` で自分を許可することもできません。

固定版の実装は [SuperuserGrantViewModel.kt](https://github.com/topjohnwu/Magisk/blob/0972f67d97f9b6302b67c5171283330c74114b4a/app/apk/src/main/java/com/topjohnwu/magisk/ui/superuser/SuperuserGrantViewModel.kt) を参照してください。

## 11. 通常起動後の root 検証

```bash
timeout 10 "$ADB" -s "$SERIAL" shell su -c id
"$ADB" -s "$SERIAL" shell 'getprop sys.boot_completed; getprop ro.boot.flash.locked; getprop ro.boot.verifiedbootstate; getprop ro.boot.vbmeta.device_state; getenforce'
"$ADB" -s "$SERIAL" shell "su -c 'magisk -v; magisk -V'"
```

- `su -c id` が `uid=0` を返し、Magisk の context を確認できる。
- Magisk が 31.1 である。`magisk -V` の期待値は 31100 ですが、1台目の保存済み原文にはこの数値の出力がありません。期待値と実測を区別します。
- `sys.boot_completed=1` で、解除後の状態が確認できる。原事例は locked=0、orange、unlocked。
- SELinux が `Enforcing` のままである。root のために permissive に変更しない。

Shell の許可後、実際に書いた boot を読み戻して候補と比較します。許可前にこのコマンドを実行できるとは扱いません。

```bash
READBACK="$WORKDIR/$UNIT/boot-readback.img"
"$ADB" -s "$SERIAL" exec-out "su -c 'cat /dev/block/by-name/boot'" > "$READBACK"
RC=$?
printf 'readback_exit=%s\n' "$RC"
sha256sum "$CANDIDATE" "$READBACK"
cmp "$CANDIDATE" "$READBACK"
```

終了コード 0、正しい容量、候補との一致を確認します。1台目には raw boot と候補のハッシュ一致、uid0、Magisk 31.1、Enforcing の文字記録があります。ただし、公開資料に raw image や取得コマンドの完全な履歴は含まれません。

[検証表](https://github.com/dryob/meepet-root/blob/main/docs/validation.md#checklist)に実測を記入し、通常起動・Shell 許可・uid0・Enforcing がそろえば、本ガイドの root 取得は完了です。

<a id="rollback"></a>
## 12. stock boot への書き戻し候補（未検証）

同じ個体の原本 boot だけを fastboot で書き戻す方法が候補です。**実際の書き戻し・その後の正常起動・完全な原状復帰は未検証**です。バックアップがあることを復旧保証としません。

別途承認を得て、原本のハッシュ、同じ個体、fastboot の通信、電源供給を確認した場合に限る例です。通常手順の続きとして実行しないでください。

```bash
"$FASTBOOT" -s "$FB_SERIAL" flash boot "$STOCK_BOOT"
```

エラー時は停止します。成功時も内容の読み戻しと通常起動を検証するまでは復旧成功と扱いません。元の seccfg 書き戻しも未検証です。自動で locked seccfg を戻したり、bootloader を再ロックしたり、消去や別パーティションの書き込みを追加したりしません。完全な OEM firmware は提供していません。

## 用語

| 用語 | この手順での意味 |
|---|---|
| DA | MTK の Download Agent。端末側でパーティション操作を行います |
| GPT | パーティション名・位置・容量の情報 |
| stock boot | その個体から読み出した変更前の boot イメージ |
| seccfg | bootloader のロック状態に関わる永続記録 |
| LockTask | Android のアプリ切り替えなどを制限する状態 |
| Shell | ADB の操作に使う UID 2000。本手順ではこの対象だけに root を許可します |

問題が起きたら[トラブルシューティング](https://github.com/dryob/meepet-root/blob/main/docs/troubleshooting.md)を確認し、最後の成功段階と未完了項目を所有者・作業責任者へ報告してください。
