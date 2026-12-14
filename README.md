# TinyBox Voice Add-on

導入済みTinyBoxのローカルLLMに、日本語の音声入力・読み上げ・呼びかけ待受を追加します。

**バージョン：1.2.3**

```text
「もしもし」
  →「合図の音が鳴ってから話してください。」
  → ピッ（受付開始の合図）
  → 質問を録音 → 録音全体を認識 → LLMが回答 → 音声で読み上げ
```

初回準備後は、Voskによる音声認識、既存のllama-serverによる回答生成、Open JTalkによる読み上げをローカルで処理します。会話処理で外部APIを呼びません。

[ソースコード](https://github.com/Kawakami4649/TinyBox-Voice-Addon) ／ [変更履歴](CHANGELOG.md) ／ [検証記録](VALIDATION.json) ／ [録音処理の設計レビュー](REALTIME_REVIEW.md)

## できること

- 呼びかけを検出して、日本語の質問を録音・認識する
- 導入済みのローカルLLMへ質問し、回答を読み上げる
- 呼びかけ、受付案内、男性・女性の読み上げ音声、速度、録音時間を変更する
- systemdサービスとしてログインなしで自動起動する
- 必要なときだけ、認識に使用したWAVと境界情報を保存して調べる

質問は固定時間録音してから全文認識します。短く話し終えても録音終了まで待ちます。呼びかけだけは逐次認識します。回答生成・読み上げ中の割り込み会話には対応していません。

## 確認できている範囲

| 対象 | 結果 |
|---|---|
| Dell Vostro 1520、Core2 Duo P8600、使用可能メモリ3.3GiB、Ubuntu Server 26.04 LTS | 1.2.0＋新しい受付案内で「日本の首都はどこですか」の全文認識、「東京」との正答、待受復帰を確認 |
| 同じ実機の診断記録 | 認識入力と保存PCMのハッシュが一致。認識処理約4.5秒、回答生成14.1秒という1回の記録あり |
| 本版1.2.3 | Windows上の68件の自動テスト成功。構文・配布整合性も確認 |
| 1.2.2の新規導入・更新 | この新版インストーラ自体の実機適用は未確認 |
| Raspberry Pi・CM5 | ARM64を環境検査の対象とする実装。実機動作は未確認 |
| ネット回線を切った会話試験 | 未確認。外部APIを使用しない実装であることとは区別 |

実測値はその1回の結果で、平均速度や全質問への正答を保証するものではありません。小型LLMは事実を誤ることがあり、正しい音声認識と正しい回答も別の確認です。

## 必要な環境

- systemdを使用するUbuntu 24.04系／26系、amd64またはARM64
- TinyBox導入済み（`/etc/tinybox`または`/usr/local/lib/tinybox`を検査）
- 既存LLMの`http://127.0.0.1:8000/health`がHTTP 200、`{"status":"ok"}`を返すこと
- ALSAで録音・再生できるマイクとイヤホン／スピーカー
- 既存の非rootユーザーとsudoによる導入操作
- 配置先の空き容量：新規導入は1GiB以上、更新・設定変更は100MiB以上

Raspberry Pi OSや32bit環境は現在の検査対象外です。Ubuntu／CPUの検査に通ることは、すべての機種での成功を意味しません。最初の確認には、再生音をマイクが拾いにくいイヤホンを使ってください。

本体の参照：[TinyBox 共通インストーラー 20261210版](https://github.com/Kawakami4649/TinyBox-Ubuntu/releases/tag/20261210)

このアドオンはTinyBox本体の再インストールではありません。LLM本体・LLMモデルや、AP・メール・メッシュなどの設定は更新対象にしていません。

## 入手して計画を見る

ソースは[このリポジトリ](https://github.com/Kawakami4649/TinyBox-Voice-Addon)から入手してください。以下は1.2.3の配布アーカイブをホームへ配置した例です。リリースURLやアーカイブの直接URLは、このREADMEでは仮定していません。

```bash
cd ~
tar xzf TinyBox-Voice-Addon-1.2.3.tar.gz
cd TinyBox-Voice-Addon
sha256sum -c SHA256SUMS
bash install.sh --plan
```

ZIPでも展開できます。`install.sh`のあるフォルダで操作してください。`--plan`はシステム設定を変更しません。SHA256SUMSは配布内の整合性確認用で、発行者を認証する電子署名ではありません。

## 新規導入・手動版からの移行

### 1. LLMと音声機器を確認する

```bash
curl -i --max-time 10 http://127.0.0.1:8000/health
bash install.sh --list-devices
```

`arecord`・`aplay`がない場合は先に導入します。

```bash
sudo apt install alsa-utils
sudo arecord -l
sudo aplay -l
```

`card 1: Webcam`、`device 0`なら、録音先は`plughw:CARD=Webcam,DEV=0`です。機器名は機体ごとに異なります。カード番号ではなくIDを指定することで、番号の入れ替わりへの依存を減らせます。

一般ユーザーでは `no soundcards found`、sudoでは一覧が表示される場合、音声機器の未接続ではなくアクセス権不足の可能性があります。`id` と `ls -l /dev/snd` で確認してください。通常ユーザーがaudioグループに入っていなくても、このインストーラは常駐サービスに `SupplementaryGroups=audio` を設定します。`/dev/snd` の権限を一括変更する必要はありません。sudoでも一覧が出ない場合は接続・ドライバーを確認します。

### 2. インストールする

**実際に接続している機器に合う例を1つ選んでください。** Dell用の `Webcam` / `Intel` は共通の名前ではありません。一般ユーザーのシェルで実行し、必要なコマンドだけsudoを使います。

#### USBマイク＆スピーカーを使う例（Pi 5・小型PCなど）

`sudo arecord -l` と `sudo aplay -l` の両方に次のように表示される場合の例です。カード番号は0や2など、接続環境で変わります。

```text
card 0: Device [USB Composite Device], device 0: USB Audio [USB Audio]
```

録音・再生ともIDが `Device`、デバイス番号が `0` なので、両方に同じ指定を使います。

```bash
ADMIN_USER=$(id -un)

sudo bash install.sh --install --user "$ADMIN_USER" \
  --mic 'plughw:CARD=Device,DEV=0' \
  --speaker 'plughw:CARD=Device,DEV=0'
```

これはPi 5やgmktecで今回確認した機器表示に対応する例です。USB機器すべてのIDが `Device` になるわけではありません。別のIDなら実際の表示へ置き換えてください。HDMI再生先が並んでいても、USBスピーカーを使う場合はUSB側のIDを選びます。

#### DellでUSBカメラのマイクと本体イヤホン端子を使う例

Dell実機で使った録音IDは `Webcam`、再生IDは `Intel` です。この組み合わせが表示される端末だけで使ってください。

```bash
ADMIN_USER=$(id -un)

sudo bash install.sh --install --user "$ADMIN_USER" \
  --mic 'plughw:CARD=Webcam,DEV=0' \
  --speaker 'plughw:CARD=Intel,DEV=0'
```

`Cannot get card index for Webcam` や `No such device` が出る場合は、指定した機器名と `sudo arecord -l` / `sudo aplay -l` を照合してください。

#### 内蔵マイク＆スピーカーを使う例（ProBook）

ProBookの一覧では、録音・再生の両方に次のAnalog機器が表示されました。これは音声デバイスの認識確認であり、内蔵マイクでの録音やスピーカー実音の成功確認とは別です。

```text
card 0: PCH [HDA Intel PCH], device 0: 92HD91BXX Analog [92HD91BXX Analog]
```

この場合は録音・再生とも `PCH`、デバイス番号 `0` を指定します。HDMI側は内蔵スピーカーの指定には使いません。

```bash
ADMIN_USER=$(id -un)

sudo bash install.sh --install --user "$ADMIN_USER" \
  --mic 'plughw:CARD=PCH,DEV=0' \
  --speaker 'plughw:CARD=PCH,DEV=0'
```

管理版が導入済みなら、機器変更は次の設定コマンドを使います。旧管理版の場合は先に新版フォルダで `sudo bash install.sh --update` を実行してください。

```bash
sudo bash install.sh --configure \
  --mic 'plughw:CARD=PCH,DEV=0' \
  --speaker 'plughw:CARD=PCH,DEV=0'
```

`PCH` はこの端末でのIDです。別端末では `sudo arecord -l` と `sudo aplay -l` の実際のカードID・デバイス番号へ置き換えてください。USB機器の例の `Device` やDellの `Webcam` / `Intel` をそのまま流用しないでください。

内蔵マイクと外部マイク端子が同じAnalogデバイスに属する場合は、ミキサーで入力元を選ぶ必要があります。

```bash
sudo alsamixer -c PCH
```

- `F3`：Master・Speakerなどのミュートと音量を確認。再生ミュートは `M` で切り替えます。
- `F4`：Internal MicやInput Sourceがあれば内蔵マイクを選択し、録音レベルを調整。録音スイッチがある項目はSpaceで有効にします。
- 項目名は機種ごとに異なります。Analog録音デバイスがあるだけでは、物理的な内蔵マイクの搭載は保証されません。

#### 導入後の試聴と機器の変更

インストール完了後に確認します。`--test-speech` や `--check` は初回導入の代わりにはなりません。

```bash
sudo bash install.sh --test-speech \
  --test-text 'こんにちは。USBスピーカーのテストです。'
sudo bash install.sh --check
```

管理版が導入済みで、USB機器へ切り替える場合は再インストールではなく設定変更を使います。旧管理版を使っている場合は、先に新版フォルダで `sudo bash install.sh --update` を実行してください。

```bash
sudo bash install.sh --configure \
  --mic 'plughw:CARD=Device,DEV=0' \
  --speaker 'plughw:CARD=Device,DEV=0'
```

設定変更時はサービスを再起動します。`PROBE OK` は録音・無音再生・音声合成・LLM health等の検査結果であり、実際に音声が聞こえたことや会話の正しさは別に確認します。

録音・再生がそれぞれ1候補なら対応する指定を省略できます。複数候補がある場合は、自動で推測して選ばず停止します。

初回は通常ネット接続が必要です。OSパッケージと専用venvを用意し、Vosk 0.3.45を導入します。OSパッケージはalsa-utils、python3-venv、open-jtalk、open-jtalk-mecab-naist-jdic、hts-voice-nitech-jp-atr503-m001です。

既存のVosk小型日本語モデルがある場合は、同じコマンドに次のオプションを追加できます。

```text
--model-dir /home/tinybox/tinybox-voice/vosk-model-small-ja-0.22
```

パスは各環境に合わせてください。モデルは管理領域へコピーし、元のモデル・手動版スクリプトは保持します。

モデルは、明示した`--model-dir`、管理版の既存モデル、指定ユーザーの`~/tinybox-voice/vosk-model-small-ja-0.22`、公式HTTPS取得の順で用意します。構造・リンク・展開パス等を検査しますが、精度や真正性を保証する検査ではありません。取得時のSHA256は記録しますが、事前公開値との照合ではありません。

手動版を前面実行中なら、先に終了してマイクを空けてください。同名の音声サービスはバックアップ後に切り替えます。既存drop-inがある場合は自動削除せず停止するので、次で内容を確認してください。

```bash
sudo systemctl cat tinybox-voice.service
```

## スピーカー音量・マイク録音レベルの調整

以下はUSB機器のカードIDが `Device` の例です。最初に `sudo arecord -l` / `sudo aplay -l` で確認し、実際のIDへ置き換えてください。DellのUSBカメラのマイクなら `Webcam`、本体イヤホン出力なら `Intel` など、入力と出力が別カードの場合もあります。

### 画面で調整する（alsamixer）

```bash
alsamixer -c Device
```

- `F3`：再生側。Master、Speaker、Headphone、PCMなど、実際にある項目を左右キーで選び、上下キーで音量を調整します。
- `M`：選択した再生項目のミュート切り替え。`MM` はミュート、`OO` は解除です。Masterと出力先の両方を確認してください。
- `F4`：録音側。Mic、Captureなどを選び、上下キーで録音レベルを調整します。録音スイッチがある項目はSpaceで切り替え、CAPTURE表示を確認します。
- `F5`：全項目、`F6`：カード選択、`Esc`：終了。

項目名・スイッチの有無は機器ごとに異なります。出力は低めから上げ、録音は実際の声を録って確認します。Mic Boostがある場合も、上げ過ぎると雑音や音割れが増えます。USB機器に録音レベル調整機能がない場合もあります。

### コマンドで確認・調整する（amixer）

まず存在する項目を調べます。

```bash
amixer -c Device scontrols
```

次は `Speaker` と `Mic` が表示された場合だけ使う例です。項目がMasterやPCM、Capture等なら、その名前へ置き換えます。

```bash
# スピーカー：現在値を確認し、例として50%・ミュート解除
amixer -c Device sget Speaker
amixer -c Device sset Speaker 50% unmute

# マイク：現在値を確認し、例として80%・録音有効
amixer -c Device sget Mic
amixer -c Device sset Mic 80% cap
```

`unmute` は再生スイッチ、`cap` は録音スイッチがある場合に使います。音量調整だけの項目では末尾の指定を外してください。`Unable to find simple control` は項目名が合っていない可能性があります。権限エラーなら、まず同じ確認コマンドにsudoを付けて比較してください。

**80%は推奨値や感度を上げる指定ではなく、操作例です。** 既に100%なら80%へ下げると入力は小さくなります。以前のWebcamでは100%が0.00dB、80%が約-18.93dBでした。他の機器にも同じ換算は適用できません。`sget` に表示されるdB値と録音結果で判断してください。

100%でも声が小さい場合は、まずマイクの距離・向き・物理的な音量つまみを確認します。ハードウェアの上限を超える増幅を、このアドオンの設定で行う機能はありません。

### 録音して聞き比べる

常駐サービスとのマイク競合を避けるため、一時停止してから8秒録音します。サービスが元々停止中だった場合は、最後のstartは必要なときだけ実行してください。

```bash
sudo systemctl stop tinybox-voice.service

arecord -D plughw:CARD=Device,DEV=0 \
  -f S16_LE -r 16000 -c 1 -d 8 ~/tinybox-level-check.wav

aplay -D plughw:CARD=Device,DEV=0 ~/tinybox-level-check.wav

sudo systemctl start tinybox-voice.service
```

録音中は普段の距離と声量で話します。声が小さい場合はマイク側、再生全体が小さい場合はスピーカー側を分けて調整してください。声が割れる場合は録音レベルやBoostを下げます。録音と再生に別カードを使う場合は、それぞれの `CARD=` を変更します。

再生音のマイクへの回り込みを避けるには、スピーカー音量を控えめにし、距離や向きを調整します。最初の切り分けにはイヤホンも使えます。このアドオンにエコーキャンセルはありません。

### 調整値を保存する

聞き比べて適切な設定になったら、ALSAのミキサー状態を保存できます。

```bash
sudo alsactl store Device
```

これは音声アドオンのconfig.jsonとは別の保存です。再起動・USB再接続後に設定が維持されるか確認してください。復元動作はOSのALSAサービスや機器に依存し、デスクトップの音声管理機能が値を変更する場合もあります。必要に応じて保存値を手動復元できます。

```bash
sudo alsactl restore Device
```

録音したWAVには発話内容が残るため、公開用の配布物には含めないでください。

## 管理版から更新する

管理版1.0.0～1.2.0が導入済みなら、新しい配布物のフォルダで実行します。

```bash
sudo bash install.sh --update
```

既存venvとVoskモデルを再利用し、新しいアプリを別世代へ配置します。apt/pipやモデルの再取得は行いません。ただし、同時に未取得のMei音声を選ぶ場合は、その初回取得にネット接続が必要です。

手動版だけで`/etc/tinybox-voice/config.json`がない場合は、`--update`ではなく`--install`を使います。

1.2.2への更新時は、旧標準返事の「はい、どうぞ。」「はい。」を新しい受付案内へ移行します。独自文言・返事なしは保持します。明示カスタム設定の記録がある場合も保持します。旧標準文言を明示して使い続ける場合は、更新時にも指定できます。

```bash
sudo bash install.sh --update --wake-reply 'はい。'
```

ただし、質問の受付開始を示すのは開始音です。

## 会話の手順と録音の境界

1. 「呼びかけ受付開始」または初回の「待受準備完了」を確認する。
2. 「もしもし」と呼ぶ。
3. 案内文と短い「ピッ」という開始音を待つ。
4. 開始音が終わってから、8秒以内に質問する。
5. 録音・認識・回答生成・読み上げの終了を待つ。再び待受へ戻る。

**案内文が終わった直後には話し始めず、開始音を待ってください。** 実機試験では、この違いが先頭の取りこぼしを切り分けるうえで重要でした。常に2秒待つ必要があるという設定ではありません。

```text
案内文を再生して終了を待つ
  → 新しい録音経路を開く
  → 0.6秒分のPCMを排出し、新しい録音世代を確認
  → 開始音（この後はキューを消さない）
  → 8秒録音＋後端保護0.8秒
  → 録音を停止・取りこぼし診断を確認
  → 全Result＋FinalResultを結合してLLMへ送信
```

録音中にVoskの質問認識を行わず、録音終了後に全区間を処理します。最初の発話区切りだけで送信しません。overrun・キューあふれ・過度の遅延・録音の異常終了を検出した質問は、LLMへ送らず録り直しを案内します。

開始音がマイクへ入ることはあります。エコーキャンセルは実装していません。また、再生ガードと後端保護は調整値で、機器内の正確な遅延を自動測定した値ではありません。

## 設定変更

```bash
sudo bash install.sh --configure --wake 'もしもし' --wake 'おはよう'
sudo bash install.sh --configure --wake-reply '合図の音が鳴ってから話してください。'
sudo bash install.sh --configure --voice mei --speech-rate 0.9
```

| オプション | 内容・範囲 | 新規導入の既定値 |
|---|---|---|
| `--wake` | 呼びかけ。複数回指定可能 | もしもし |
| `--wake-reply` | 受付前の案内。改行なし200文字以内 | 合図の音が鳴ってから話してください。 |
| `--voice male` | 標準男性音声 | male |
| `--voice mei` | Mei女性音声。未取得時は取得 | 未取得 |
| `--voice-file` | 任意のOpen JTalk用htsvoice | 指定なし |
| `--voice-license` | 任意音声の著作権表示を保存 | 指定なし |
| `--speech-rate` | 読み上げ速度0.5～2.0 | 1.0 |
| `--question-seconds` | 設定できる録音時間の上限、3～60秒 | 20 |
| `--record-seconds` | 固定録音時間、2秒～上記上限 | 8 |
| `--playback-guard` | 開始音前に排出するPCM、0～2秒 | 0.6 |
| `--capture-tail` | 録音末尾の保護、0.2～2秒 | 0.8 |

省略した設定は保持します。ただし、旧標準案内の移行は上記ルールに従います。`--wake`を指定すると、呼びかけ一覧を指定内容で置き換えます。

```bash
sudo bash install.sh --configure --record-seconds 10 --playback-guard 0.6 --capture-tail 0.8
```

返事なしは`--wake-reply ''`です。返事を明示変更した設定はカスタムとして記録し、以後の更新でも保持します。300文字を超える質問は、途中で切って送らず、短く分けるよう案内します。

### 音声の選択・試聴

```bash
bash install.sh --list-voices
sudo bash install.sh --configure --voice male
sudo bash install.sh --configure --voice mei
sudo bash install.sh --test-speech
sudo bash install.sh --test-speech --test-text 'こんにちは。音声のテストです。'
```

選んだ音声は案内文とLLM回答の両方に使います。別々の音声にはできません。Meiは初回に公式サンプルから音声とCOPYRIGHT.txtを取得します。取得後はローカルの音声を使用します。男女の切替は音声モデルの変更で、男性音声のピッチだけを変えるものではありません。

任意音声の例です。`/path/to`は実際の場所へ置き換えてください。

```bash
sudo bash install.sh --configure \
  --voice-file /path/to/custom.htsvoice \
  --voice-license /path/to/COPYRIGHT.txt
```

32MiB以下のOpen JTalk用htsvoiceを管理領域へコピーし、合成を検査します。`--voice`と`--voice-file`は同時指定できません。

## 診断する

### 認識内容と実際の録音を確認

```bash
sudo bash install.sh --test-voice --debug-wake \
  --diagnostic-dir "$HOME/tinybox-voice-diagnostics"
```

前面で動作し、Ctrl+Cで終了します。元が常駐中なら一時停止し、診断終了後に再開します。認識に渡したPCMと同じWAV、境界時刻・キュー統計・PCMハッシュ・認識結果のJSONを保存します。

通常運転では録音を保存しません。診断保存先は実行ユーザー所有の0700、ファイルは0600です。会話を含むため共有前に内容を確認してください。不要な診断ファイルは利用者が削除します。

保存音声を同じモデルで再認識する例です。`保存名.wav`を表示された実ファイル名へ置き換えます。

```bash
sudo bash install.sh --transcribe-file "$HOME/tinybox-voice-diagnostics/保存名.wav"
```

この操作では録音・LLM送信を行いません。診断JSONの時刻はPC側のイベント時刻であり、ADC/DACのハードウェア時刻ではありません。

### よくある症状

| 症状 | 確認すること |
|---|---|
| 呼びかけに反応しない | `--debug-wake`で認識文字を確認。「ねえ」「ねぇ」などの表記差は別の語として扱う |
| 質問の先頭が欠ける | 案内文で話し始めず開始音を待つ。診断WAVの先頭を確認 |
| 誤認識が多い | 診断WAVを再生し、同じWAVを再認識。音量不足・音割れ・モデルの誤認識を切り分ける |
| 録音の取りこぼしを案内される | journalのoverrun、キュー・遅延情報、他プロセスの負荷を確認 |
| 正しく認識したのに回答が誤る | LLMの履歴・生成条件・モデル性能を別に評価する |
| 音声設定変更後に停止 | statusとjournalを確認。1.2.2は再起動後のPCM受信まで待って完了とする |

呼びかけは専用ウェイクワードエンジンではなく、Voskの認識文を文字列照合します。周囲の会話やTVでも反応し得ます。「こんにちは」が「今日は」と認識されるなどの差は自動で同一視しません。

履歴は直近2往復をメモリ内に保持し、会話間隔が5分以上空くと次の質問前に消去します。確実に消す場合は、診断を終了して音声サービスを再起動します。

```bash
sudo systemctl restart tinybox-voice.service
```

## 起動・停止・検査・復元

```bash
sudo systemctl status tinybox-voice.service --no-pager -l
sudo journalctl -u tinybox-voice.service -n 100 --no-pager
sudo systemctl stop tinybox-voice.service
sudo systemctl start tinybox-voice.service
sudo bash install.sh --check
sudo bash install.sh --rollback
```

導入・更新・設定変更後は自動起動を有効にして再起動し、モデル読込とマイクPCM受信後のREADY通知を待ちます。手動restartの追加は通常不要です。`--no-start`を付けると適用後は停止したままですが、以前の自動起動設定は保持します。

`--check`はモデル読込、1秒の録音、1秒の無音再生、音声合成、LLM healthを検査します。実際に聞こえたことや回答の正しさを証明する検査ではありません。常駐中なら一時停止し、検査後に再開します。

`--rollback`は直前の設定・unitと記録した起動状態を戻します。繰り返して履歴を順にさかのぼる操作ではありません。適用時の検査や起動準備の失敗時にも設定・unitを復元しますが、apt/pip導入物・新しいモデル・音声・未使用のreleaseは保持します。将来のすべての不具合を自動復旧する機能ではありません。

自動起動も止める場合：

```bash
sudo systemctl disable --now tinybox-voice.service
```

## 初回からオフライン導入する

対象と同じCPU・Python版のオンライン環境でwheelを取得します。

```bash
python3 -m pip download --only-binary=:all: --dest wheelhouse 'vosk==0.3.45'
```

対象機のOS依存パッケージを事前導入し、wheelhouseと展開済みVoskモデルを転送します。以下の`/path/to`、ユーザー名、機器IDは環境に合わせてください。

```bash
sudo bash install.sh --install --user tinybox --offline \
  --wheelhouse /path/to/wheelhouse \
  --model-dir /path/to/vosk-model-small-ja-0.22 \
  --mic 'plughw:CARD=Webcam,DEV=0' \
  --speaker 'plughw:CARD=Intel,DEV=0'
```

`--offline`ではapt更新やモデル取得を行わず、pipも指定フォルダのみを参照します。Mei未取得なら標準音声を使うか、音声ファイルも事前に用意してください。依存wheel全体まで固定した完全な再現ビルドではありません。

## 配置と権限

| パス | 用途 |
|---|---|
| `/opt/tinybox-voice/releases/` | アプリ世代、専用venv、Voskモデル |
| `/opt/tinybox-voice/voices/` | 追加の読み上げ音声・著作権表示 |
| `/etc/tinybox-voice/config.json` | デバイス・呼びかけ・案内・音声・録音設定 |
| `/etc/systemd/system/tinybox-voice.service` | 常駐サービス |
| `/var/lib/tinybox-voice/backups/` | 変更前の設定・unit |

コードとモデルはroot管理領域へ配置し、音声サービスは指定した非rootユーザー＋audioグループで実行します。NoNewPrivileges、ProtectSystem、ProtectHome、PrivateTmpを設定します。配置先の権限が不適切なら、自動で緩めず停止します。

通常の常駐では質問・回答文をログへ出しません。診断やサービスへの`--log-text`・`--debug-wake`追加では内容が表示・記録されます。合成WAVは一時領域で作成し、再生後に削除します。

## ライセンス・参照先

本コードは[MIT License](LICENSE)です。Vosk、モデル、Open JTalk、音声データ、OSパッケージは各ライセンスに従います。それらの実体は本配布に同梱していません。

Mei音声：HTS Voice “Mei”、MMDAgent Project Team、Copyright (c) 2009–2013 Nagoya Institute of Technology、CC BY 3.0。取得時に著作権表示を保存します。任意音声も取得元の条件を確認してください。`--voice-license`は表示の保存用で、許諾の自動取得・判定ではありません。[Mei公式著作権表示](https://raw.githubusercontent.com/mmdagent-ex/example/master/voice/mei/COPYRIGHT.txt)

- [Vosk導入案内](https://alphacephei.com/vosk/install)
- [Voskモデル一覧](https://alphacephei.com/vosk/models)
- [Vosk 0.3.45](https://pypi.org/project/vosk/0.3.45/)
- [Open JTalk](https://open-jtalk.sourceforge.net/)
- [MMDAgent公式サンプル](https://mmdagent-ex.dev/docs/run/)
- [ALSA PCM](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)
- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)


## 1.2.2の初回導入修正とUSB音声

初回導入中の `systemctl reset-failed tinybox-voice.service` の非ゼロ終了だけで設定が巻き戻る問題を修正しました。失敗状態の消去は補助処理として扱います。daemon-reloadやサービス起動の失敗は引き続きエラーとして扱い、設定を復元します。

USB Composite Deviceが録音・再生とも `CARD=Device,DEV=0` として認識された環境の導入例です。名前は `sudo arecord -l` と `sudo aplay -l` で確認してください。

```bash
sudo bash install.sh --install \
  --mic 'plughw:CARD=Device,DEV=0' \
  --speaker 'plughw:CARD=Device,DEV=0'
```

管理版導入済みなら新版フォルダで `sudo bash install.sh --update`、音声機器の変更だけなら `--configure --mic ... --speaker ...` を使います。

利用者はgmktecで同等のreset-failed修正を適用後、USBスピーカーでの再生を確認しました。新しい1.2.2配布物そのものの実機導入、USBマイク認識精度、音声会話全体の成功は未確認です。


## 1.2.3：システム共有ディレクトリの事前確認

導入・更新・設定時、apt/pip・モデル取得より前に `/usr/share` と親パスの安全性を確認します。root以外の所有、グループ／その他への書込許可、シンボリックリンクを検出すると停止し、確認方法を表示します。安全チェックを緩めたり、所有者・権限を自動変更したりはしません。

Pi 5の利用者環境では `/usr/share` がraspi5:raspi5・775だったため停止しました。通常のディレクトリであることを確認し、そのディレクトリ自体だけをroot:root・0755へ修正後、USB Composite Deviceを録音・再生の両方に指定して再導入し、PROBE OKとサービスactiveを確認しました。再帰的な権限変更は不要です。

```bash
sudo bash install.sh --install --user raspi5 \
  --mic 'plughw:CARD=Device,DEV=0' \
  --speaker 'plughw:CARD=Device,DEV=0'
```

機器名は各端末のsudo arecord -l / sudo aplay -lで確認してください。DellのWebcam/IntelをPiへそのまま流用しません。Piの基本検査成功は、スピーカー実音や音声会話全体の成功を証明するものではありません。今回の新しい1.2.3配布物そのものの実機適用も未確認です。

管理版導入済みの場合は新版フォルダで `sudo bash install.sh --update` を実行します。
