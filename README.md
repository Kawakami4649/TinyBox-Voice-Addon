# TinyBox Voice Add-on

導入済みTinyBoxのローカルLLMへ、日本語の音声入力・読み上げ・呼びかけ待受を追加します。

**対象バージョン：1.1.1**

```text
「もしもし」→「はい、どうぞ。」→ 質問する → 回答を音声で聞く → 待受へ戻る
```

音声認識はVosk、回答生成は既存のllama-server、読み上げはOpen JTalkで処理します。初回準備後の会話で外部APIを使いません。録音・回答生成・再生は順番に行い、生成・再生中の割り込みには対応しません。

## 検証状況

**先行の手動版の動作確認と、本パッケージ最新版の検証結果は別です。**

| 対象 | 現在の確認範囲 |
|---|---|
| Dell上の先行版 | 音声機器の認識、イヤホン再生、Open JTalk単体の読み上げ、認識文・LLM回答・呼びかけ後の待受復帰のログ |
| 1.1.0の設定変更 | 音声切替後に手動restartが必要という利用者報告。直接原因は未確定 |
| 本パッケージ1.1.1 | Windows上の36件の模擬テスト成功、Python構文と配布アーカイブの整合性確認 |
| 1.1.1の実機適用 | Linux/systemd上での導入・音声切替復旧は未確認 |
| 完全オフライン会話 | 外部APIを使用しない実装。回線切断下の一連の実機試験は未確認 |

1.1.1では設定適用後にサービスを明示的に再起動し、モデル読込後にマイクからPCMを受信してから起動完了を通知します。以前の固定3秒後のactive確認を置き換えたもので、呼びかけの認識精度や長期安定性まで保証するものではありません。

詳細：[検証記録](VALIDATION.json) ／ [変更履歴](CHANGELOG.md)

## 必要な環境

- systemdを使用するUbuntu 24.04系／26系、amd64／arm64。これは環境検査の対象範囲であり、全機種での成功実績ではありません。
- TinyBox導入済み。`/etc/tinybox`または`/usr/local/lib/tinybox`を確認します。
- 既存LLMの`http://127.0.0.1:8000/health`がHTTP 200、`status=ok`であること。別ポートは`--llm-url`で指定できます。
- ALSAで使えるマイクと、イヤホンまたはスピーカー。事前に録音・再生を確認してください。
- 配置先の空き容量：新規導入は1GiB以上、更新・設定変更は100MiB以上を検査します。
- 新規導入時は通常インターネット接続が必要です。初回からのオフライン導入は[後述](#初回からオフライン導入する場合)を参照してください。

本体：[TinyBox 共通インストーラー 20261210版](https://github.com/Kawakami4649/TinyBox-Ubuntu/releases/tag/20261210)

本アドオンはTinyBox本体とは別の追加機能です。本体の`--upgrade`や全体再インストールを実行するものではなく、既存LLMやそのモデルも交換しません。

## 入手・展開

**音声アドオン配布先：公開URL追記予定。** 上のTinyBox本体リリースに、本アドオンも掲載済みという意味ではありません。

配布アーカイブを対象機のホームへ転送した後の例です。

```bash
cd ~
tar xzf TinyBox-Voice-Addon-1.1.1.tar.gz
cd TinyBox-Voice-Addon
sha256sum -c SHA256SUMS
bash install.sh --plan
```

ZIP版も利用できます。展開先の`TinyBox-Voice-Addon`で操作してください。`--plan`は設定やパッケージを変更しません。SHA256SUMSは配布内の整合性確認用であり、発行者を認証する電子署名ではありません。

## 新規導入／手動版からの移行

### 1. LLMと音声デバイスを確認

```bash
curl -i --max-time 10 http://127.0.0.1:8000/health
bash install.sh --list-devices
```

`arecord`と`aplay`がない場合は、先に導入します。

```bash
sudo apt install alsa-utils
arecord -l
aplay -l
```

card欄のカードIDとdevice番号を使います。例えば、`card 1: Webcam`、`device 0`なら`plughw:CARD=Webcam,DEV=0`です。番号より名前を使うことで、カード番号の入れ替わりに依存しにくくなります。

### 2. インストール

以下はDellで使った`Webcam`マイク、`Intel`再生デバイスの例です。カードIDは必ず各機体の値へ置き換え、既存の一般ユーザーでコマンドを実行してください。

```bash
ADMIN_USER=$(id -un)

sudo bash install.sh --install --user "$ADMIN_USER" \
  --mic 'plughw:CARD=Webcam,DEV=0' \
  --speaker 'plughw:CARD=Intel,DEV=0' \
  --wake 'もしもし'
```

録音・再生がそれぞれ1候補なら、対応する指定は省略できます。複数候補を自動で推測して選ぶことはせず、指定を求めて停止します。

初回はOSパッケージを導入し、専用venvへVosk 0.3.45と依存パッケージを入れます。主なOSパッケージはalsa-utils、python3-venv、open-jtalk、open-jtalk-mecab-naist-jdic、hts-voice-nitech-jp-atr503-m001です。

既存の日本語小型モデルを利用するなら、同じコマンドへ次を追加できます。

```bash
--model-dir /home/tinybox/tinybox-voice/vosk-model-small-ja-0.22
```

この行はオプションの抜粋で、単独では実行しません。パスのユーザー名は環境に合わせてください。モデルは管理領域へコピーし、元データを保持します。

モデルの選択順は、明示した`--model-dir`、管理版の既存モデル、指定ユーザーの`~/tinybox-voice/vosk-model-small-ja-0.22`、公式HTTPS取得です。必須ファイル・リンク・展開パスなどを検査しますが、モデルの精度や真正性を保証する検査ではありません。取得したモデルのSHA256は記録しますが、事前公開された値との照合ではありません。

手動版を前面実行中なら、q／Ctrl+Cで先に終了してください。同名の既存音声サービスはバックアップして切り替えます。サービスのdrop-inがある場合は自動削除せず停止するので、`sudo systemctl cat tinybox-voice.service`で内容を確認してください。

### 3. 会話する

1. 完了表示と「待受準備完了」を確認する。
2. 「もしもし」と呼び、「はい、どうぞ。」を待つ。
3. 質問する。話し終わったら少し黙る。
4. 回答生成と読み上げを待つ。終了後に再び呼びかけを受け付ける。

質問受付は既定20秒です。呼びかけと質問を一息に続けると、質問が取りこぼされるため分けて話してください。生成・読み上げ中はマイクを閉じます。

Dellの先行版では短い質問でもAPI応答待ちが32.1秒、35.9秒という単発記録があります。一般的な速度や会話全体の所要時間を示す値ではありません。

## 管理版から更新する

管理版1.0.0／1.1.0が導入済みなら、新しい配布物のフォルダで実行します。

```bash
sudo bash install.sh --update
```

既存の専用venvとVoskモデルを再利用し、新しいアプリを別世代へ配置します。apt/pipやVoskモデルの再取得は行いません。手動版だけで`/etc/tinybox-voice/config.json`がない場合は`--install`を使ってください。

設定オプションを併用できます。新しいMei音声を同時に選ぶ場合、その初回取得にはネット接続が必要です。

```bash
sudo bash install.sh --update \
  --wake-reply 'はい、何でしょうか。' --voice mei --speech-rate 0.9
```

## 呼びかけ・返事・音声を変更する

新配布物のフォルダで実行します。設定変更時は音声サービスを一時停止し、検査後に再起動して待受準備まで確認します。**追加の手動restartは通常不要です。**

| オプション | 内容 | 既定値 |
|---|---|---|
| `--wake` | 検出する呼びかけ。複数回指定可 | もしもし |
| `--wake-reply` | 検出後に読む返事。改行なし200文字以内 | はい、どうぞ。 |
| `--voice male` | 標準男性音声 | male |
| `--voice mei` | Mei女性音声。初回は取得 | 未取得 |
| `--voice-file` | 任意のOpen JTalk用htsvoiceをコピー | 指定なし |
| `--voice-license` | 任意音声の著作権表示を添付 | 指定なし |
| `--speech-rate` | 読み上げ速度、0.5～2.0 | 1.0 |
| `--question-seconds` | 質問受付の上限、3～60秒 | 20 |

省略した設定は既存値を保持します。`--wake`を指定した場合、呼びかけ一覧は指定内容で置き換えます。

```bash
sudo bash install.sh --configure --wake 'もしもし' --wake 'おはよう'
sudo bash install.sh --configure --wake-reply 'はい、どうしましたか。'
sudo bash install.sh --configure --voice mei --speech-rate 0.9
```

返事を読み上げずに質問受付へ進む場合：

```bash
sudo bash install.sh --configure --wake-reply ''
```

音声は呼びかけへの返事とLLM回答の両方に適用します。それぞれ別の音声を選ぶ機能はありません。

### 音声の選択と試聴

```bash
bash install.sh --list-voices
sudo bash install.sh --configure --voice male
sudo bash install.sh --configure --voice mei
sudo bash install.sh --test-speech
sudo bash install.sh --test-speech --test-text 'こんにちは。音声のテストです。'
```

試聴は録音・Vosk・LLMを使わず、選択した音声と速度で再生します。元が常駐中なら一時停止し、試聴後に再開します。

Meiを初めて選ぶと、公式サンプルからmei_normal.htsvoiceとCOPYRIGHT.txtを取得して`/opt/tinybox-voice/voices/`へ保存します。取得後はローカルの音声を利用します。未取得の状態で`--offline --voice mei`を指定すると適用前に停止します。

任意の音声も指定できます。以下の`/path/to`は実ファイルの場所へ置き換えてください。

```bash
sudo bash install.sh --configure \
  --voice-file /path/to/custom.htsvoice \
  --voice-license /path/to/COPYRIGHT.txt
```

32MiB以下のOpen JTalk用htsvoiceを検査・コピーします。ヘッダ検査後、適用時に実際の合成も検査します。`--voice`と`--voice-file`は同時指定できません。

### 呼びかけが反応しないとき

現在はVoskの認識文字列に呼びかけが含まれるかを検査します。専用ウェイクワードエンジンではありません。空白・句読点は正規化しますが、異なる読み取り結果を同じ語とは扱いません。

先行版では「こんにちは」が「今日は」と認識され、反応しない例がありました。「もしもし」は反応した記録があります。安定する言葉を選び、TVや周囲の会話への誤反応も確認してください。

```bash
sudo bash install.sh --test-voice --debug-wake
```

認識文を端末に表示して診断します。常駐中なら一時停止し、Ctrl+C終了後に元の常駐を再開します。

## 起動・停止・検査・復元

```bash
sudo systemctl status tinybox-voice.service --no-pager -l
sudo journalctl -u tinybox-voice.service -n 100 --no-pager
sudo systemctl stop tinybox-voice.service
sudo systemctl start tinybox-voice.service
```

通常の導入・更新・設定変更では自動起動を有効にします。`--no-start`を付けると適用後は停止したままにしますが、以前の自動起動設定は保持されます。

```bash
sudo bash install.sh --check
sudo bash install.sh --rollback
```

`--check`はモデル読込、1秒の録音（保存なし）、1秒の無音再生、音声合成、LLM healthを検査します。常駐中なら一時停止・検査後に再開します。実際に聞こえたこと、質問への回答、認識精度を証明する検査ではありません。

`--rollback`は直前の設定・unitを復元し、記録した起動状態へ戻します。繰り返しても履歴を順にさかのぼる操作にはなりません。

適用時の検査や起動準備に失敗した場合も、設定とunitを変更前へ戻します。apt/pip導入物、新しいモデル、音声、未使用releaseは削除しません。起動準備完了後の将来の不具合まで、自動で戻す機能ではありません。

自動起動も止める場合：

```bash
sudo systemctl disable --now tinybox-voice.service
```

本体のネットワーク、AP、メール、Apache、メッシュ、LLMサービスの設定は変更対象にしていません。

## 初回からオフライン導入する場合

対象と同じCPU・Python版のオンライン環境で、Voskと依存wheelを取得します。

```bash
python3 -m pip download --only-binary=:all: --dest wheelhouse 'vosk==0.3.45'
```

対象機に必要なOSパッケージを事前導入し、wheelhouseと展開済み日本語モデルを転送して実行します。`/path/to`はプレースホルダです。カードIDとユーザー名も各環境へ合わせてください。

```bash
sudo bash install.sh --install --user tinybox --offline \
  --wheelhouse /path/to/wheelhouse \
  --model-dir /path/to/vosk-model-small-ja-0.22 \
  --mic 'plughw:CARD=Webcam,DEV=0' \
  --speaker 'plughw:CARD=Intel,DEV=0'
```

`--offline`ではapt更新やモデル取得を行わず、pipも指定フォルダのみを参照します。Mei未取得なら標準音声を使うか、音声ファイルも事前に用意してください。Vosk以外の依存wheel全体まで固定した完全な再現ビルドではありません。

## 配置・権限・データの扱い

| 場所 | 内容 |
|---|---|
| `/opt/tinybox-voice/releases/` | アプリの世代、専用venv、音声認識モデル |
| `/opt/tinybox-voice/voices/` | 追加読み上げ音声、著作権表示、取得情報 |
| `/etc/tinybox-voice/config.json` | 音声デバイス、呼びかけ、返事、音声、速度など |
| `/etc/systemd/system/tinybox-voice.service` | 常駐サービス |
| `/var/lib/tinybox-voice/backups/` | 変更前の設定とunit |

アプリとモデルはroot管理領域に配置し、サービスは指定した非rootユーザー＋audioグループで実行します。NoNewPrivileges、ProtectSystem、ProtectHome、PrivateTmpも設定します。配置先の所有者やモードが不適切なら、自動で権限を緩めず停止します。

待受音声をファイル保存せず、合成WAVは一時領域で作成・再生後に削除します。会話履歴は直近2往復をメモリ内に保持し、5分以上会話間隔が空くと次の質問前に消去します。再起動時には失われます。

通常の常駐では質問・回答文をログへ出しません。`--debug-wake`や`--log-text`をサービスへ追加すると認識内容がjournalへ残ります。診断で得た会話内容を共有する場合は内容を確認してください。

## ライセンスと参照先

本パッケージのコードは[MIT License](LICENSE)です。Vosk、日本語モデル、Open JTalk、音声データ、OSパッケージには、それぞれのライセンスが適用されます。これらの実体は本アーカイブへ同梱していません。

Mei音声：HTS Voice “Mei”、MMDAgent Project Team、Copyright (c) 2009–2013 Nagoya Institute of Technology、CC BY 3.0。取得時に著作権表示を保存します。任意の音声を使う場合も取得元の条件を確認してください。`--voice-license`は表示ファイルの保存用で、許諾の自動取得・判定ではありません。[Meiの公式著作権表示](https://raw.githubusercontent.com/mmdagent-ex/example/master/voice/mei/COPYRIGHT.txt)

- [Vosk導入案内](https://alphacephei.com/vosk/install)
- [Voskモデル一覧](https://alphacephei.com/vosk/models)
- [Vosk 0.3.45](https://pypi.org/project/vosk/0.3.45/)
- [Open JTalk](https://open-jtalk.sourceforge.net/)
- [MMDAgent公式サンプル](https://mmdagent-ex.dev/docs/run/)
- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)
