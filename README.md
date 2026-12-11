# TinyBox Voice Add-on

導入済みTinyBoxのローカルLLMへ、日本語の音声入力・読み上げ・呼びかけ待受を追加します。

**対象バージョン：1.2.1**

```text
「もしもし」→「合図の音が鳴ってから話してください。」→ 開始音 → 質問を録音 → 全文認識 → 回答を音声で聞く
```

音声認識はVosk、回答生成は既存のllama-server、読み上げはOpen JTalkで処理します。初回準備後の会話で外部APIを使いません。録音・回答生成・再生は順番に行い、生成・再生中の割り込みには対応しません。

## 検証状況

**先行の手動版の動作確認と、本パッケージ最新版の検証結果は別です。**

| 対象 | 現在の確認範囲 |
|---|---|
| Dell上の先行版 | 音声機器の認識、イヤホン再生、Open JTalk単体の読み上げ、認識文・LLM回答・呼びかけ後の待受復帰のログ |
| 1.1.0の設定変更 | 音声切替後に手動restartが必要という利用者報告。直接原因は未確定 |
| Dellでの1.2.0＋新しい案内文 | 利用者の103552試行で質問「日本の首都はどこですか」の全文認識、「東京」との正答、待受復帰を確認。診断PCMハッシュも一致 |
| 本パッケージ1.2.1 | Windows上の65件のテスト成功、Python構文と配布アーカイブの整合性確認 |
| 1.2.1の実機適用 | この新版インストーラによる新規導入・更新は未確認。1.2.0で得た成功を全機種・全質問へ一般化しない |
| 完全オフライン会話 | 外部APIを使用しない実装。回線切断下の一連の実機試験は未確認 |

1.1.1では設定適用後にサービスを明示的に再起動し、モデル読込後にマイクからPCMを受信してから起動完了を通知します。以前の固定3秒後のactive確認を置き換えたもので、呼びかけの認識精度や長期安定性まで保証するものではありません。

詳細：[検証記録](VALIDATION.json) ／ [変更履歴](CHANGELOG.md)

## 1.2.1：成功した受付案内を既定値へ反映

Dellの実機試験では、返事を「合図の音が鳴ってから話してください。」に変え、開始音を待って質問した条件で全文認識と正答が得られました。1.2.1ではこの案内を新規導入の既定値にしました。

録音8秒、開始音前のPCM排出0.6秒、末尾保護0.8秒、録音後の全文認識は1.2.0から維持しています。モデル・録音音量・呼びかけ・音声・速度は成功したDellの値で一律上書きせず、各機体の既存設定を保持します。

管理版の更新例：

```bash
sudo bash install.sh --update
```

更新時、旧版に保存された返事が「はい、どうぞ。」または「はい。」で、明示カスタム設定として記録されていなければ、新しい案内文へ移行します。その他の独自文言や返事なしは保持します。今回から--wake-replyで明示した設定はカスタムとして記録し、以後の更新でも保持します。旧来の返事を明示的に使い続ける場合は、更新時にも指定できます。

```bash
sudo bash install.sh --update --wake-reply 'はい。'
```

ただし、受付の合図は常に開始音です。声の返事が終わった瞬間から録音されるという意味ではありません。2秒待ちは診断用に試した条件で、通常運用の固定待機として追加していません。

## 1.2.0：録音境界を見直し、録音完了後に全文認識

実機で保存したWAVを最後まで認識すると「日本の首都はどこですか」が正しく認識できる一方、常駐版では聞き違いや途中確定がありました。この切り分けを受け、質問の録音中にはVoskを動かさない方式を既定にしました。呼びかけの検出だけは引き続き逐次認識します。

```text
呼びかけ → 待受録音を停止
  → 返事を再生（aplayの終了を待つ）
  → 新しい録音経路を開く
  → 0.6秒分のPCMを排出・新しい録音世代を確認
  → 開始音（ピッ）
  → 8秒録音＋末尾保護0.8秒
  → 録音終了・stderrの取りこぼし診断を確認
  → 全PCMのResult＋FinalResultを結合 → LLMへ送信
```

**返事直後ではなく、短い開始音の後に話してください。** 固定録音方式なので、短く話し終わっても録音時間が終わるまで待ちます。最初の発話区切りだけで送信しません。従来より待ち時間が増える代わりに、成功したファイル認識と同じ条件へ近づけています。

開始音前には古いキューを排出し、録音世代を切り替えます。読込開始時の世代が古いPCMは、新しいキューへ戻しません。**開始音後はキューを消さず、合図の直後に話した先頭も保持**します。開始音そのものがマイクへ入る可能性はあるため、最初の確認ではイヤホンを推奨します。これはエコーキャンセルではなく、ドライバ内の正確なADC/DAC時刻を測る機能でもありません。

```bash
# 新しい1.2.0配布物のフォルダで実行
sudo bash install.sh --update

# 既定値。必要な場合だけ変更
sudo bash install.sh --configure --record-seconds 8 --playback-guard 0.6 --capture-tail 0.8
```

`--record-seconds`は2秒～`--question-seconds`上限（既定20秒）、`--playback-guard`は0～2秒、`--capture-tail`は0.2～2秒です。ガードは開始音前に排出するPCMの長さ、後端保護は開始音後の録音時間へ追加する余裕です。ハードウェア遅延を自動測定した値ではありません。

認識文が300文字を超えた場合は、途中で切って送るのではなく、短く分けるよう案内して送信を中止します。

### 実際の入力WAVを保存して比較する

通常運転では音声を保存しません。次の診断コマンドを明示した場合だけ、認識に渡したPCMと同じ内容のWAV、境界時刻・キュー統計・PCMハッシュ・認識結果のJSONを保存します。保存先は実行ユーザー所有の非公開ディレクトリ、ファイルは0600です。

```bash
sudo bash install.sh --test-voice --debug-wake \
  --diagnostic-dir "$HOME/tinybox-voice-diagnostics"
```

実行後、`診断音声:`に表示されたWAVを再生して質問の先頭・末尾を確認できます。常駐の診断をCtrl+Cで終了してから、同じWAVを再認識できます。以下の`保存名.wav`は表示された実ファイル名へ置き換えてください。

```bash
sudo bash install.sh --transcribe-file "$HOME/tinybox-voice-diagnostics/保存名.wav"
```

このコマンドは管理版に設定された同じモデルを使い、WAV全体を認識します。録音やLLMへの送信は行いません。JSONの時刻はホスト側のmonotonic時刻で、機器内の録音・再生時刻ではありません。録音ファイルには会話内容が含まれるため、共有前に内容を確認し、不要になった診断ファイルは利用者が削除してください。

設計の見直し：[録音・再生境界のレビュー](REALTIME_REVIEW.md)

## 1.1.3：返事をする前に質問用マイクを準備

利用者から、呼びかけへの返事が終わった後も音声受付が遅れ、質問の全文が録音されないようだという報告がありました。従来は返事の再生後にVosk認識器を作成し、質問用マイクを開いていたため、話し始めを取りこぼす余地がありました。

1.1.3では、質問用の認識器を先に作り、マイクを開いてPCM受信を確認してから返事を再生します。返事の間も同じマイクを開いたまま読み続けますが、その間の音声はVoskへ渡しません。返事の再生が終わったら、機器の開き直しをせず同じ録音ストリームで質問を受け付けます。質問の受付時間も、この切替後から数えます。

```text
呼びかけ検出
  → 質問認識器とマイクを準備・入力確認
  → 「はい、どうぞ。」（音声を読み捨て、認識には使わない）
  → 同じマイクのまま質問受付へ切替
  → 認識 → LLM → 回答の読み上げ
```

返事の途中から話す割り込みには対応しません。スピーカーの残響や機器内の録音遅延を除去するエコーキャンセル機能でもありません。最初の確認ではイヤホンを使い、返事が終わってから話してください。LLMの回答生成・回答の読み上げ時は、従来どおりマイクを閉じます。

```bash
# 新しい1.1.3配布物を展開したフォルダで実行
sudo bash install.sh --update
sudo bash install.sh --test-voice --debug-wake
```

「質問受付開始（マイク準備済み）」の表示と、認識文に質問の最初の言葉が残っているかを確認してください。1.1.2の取りこぼし検出・異常質問の送信防止も維持しています。実機での解消は未確認です。

## 1.1.2：録音の取りこぼしと誤送信への対策

利用者ログでALSAの`overrun!!!`と「日本の首都」が「日本の秋冬」になる誤認識が報告されました。overrunは録音データの取りこぼしを示しますが、今回の誤認識がすべてoverrunによるものとは断定できません。

従来は認識処理と録音パイプの読込を同じ流れで行っていました。1.1.2では専用の読込スレッドがarecordからPCMを継続取得し、上限付きFIFOを介して認識処理へ渡します。音声キューは最大64ブロック（PCM約200KiB）で、5秒を超える遅延は無効とします。メモリを無制限に増やしたり、古い音声を黙って捨てて認識を続けたりしません。

arecordのstderrも別スレッドで監視し、overrun、キューあふれ、過度の遅延、録音の予期しない終了を検出した質問は、LLMへ送らず録り直しを案内します。認識完了の直前や録音終了時に発生したoverrunも、stderrの読込終了を確認してから判定します。待受中の異常は録音を開き直して待受を継続します。

既存の音声・速度・呼びかけ設定を保持して更新できます。モデルやvenvの再取得は不要です。

```bash
# 新しい1.1.2配布物を展開したフォルダで実行
sudo bash install.sh --update
sudo bash install.sh --test-voice --debug-wake
```

異常時の表示例：

```text
質問の録音を破棄しました。LLMへ送信しません: ALSA録音の取りこぼしを検出しました: ...
```

この場合は「もう一度、呼びかけてから質問してください」という案内後、呼びかけ待受へ戻ります。録音を破棄した質問に対し、LLMが回答することはありません。debug表示は同じ途中認識の連続表示を抑えました。

この修正は、CPU処理能力の不足や、マイク・モデルによる誤認識をすべて解決するものではありません。修正版の実機での改善は未確認です。取りこぼしが出なくても認識文が違う場合は、録音状態とモデルの認識精度を別に評価してください。詳細：[ALSA PCM資料](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)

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

**ソースコード・入手先：[Kawakami4649/TinyBox-Voice-Addon](https://github.com/Kawakami4649/TinyBox-Voice-Addon)**

ソースコードをpublicリポジトリとして公開しています。以下は1.1.1の配布アーカイブを対象機へ用意した場合の手順です。リリースの有無や実際の配布ファイル名はリポジトリで確認してください。

配布アーカイブを対象機のホームへ転送した後の例です。

```bash
cd ~
tar xzf TinyBox-Voice-Addon-1.2.1.tar.gz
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
2. 「もしもし」と呼び、案内文と短い開始音を待つ。
3. 開始音後に質問する。既定8秒の録音中に話し終える。
4. 回答生成と読み上げを待つ。終了後に再び呼びかけを受け付ける。

質問の固定録音は既定8秒に後端保護0.8秒を加えます。呼びかけと質問を一息に続けると、質問が取りこぼされるため開始音を待ってください。LLM生成・回答読み上げ中はマイクを閉じます。

Dellの先行版では短い質問でもAPI応答待ちが32.1秒、35.9秒という単発記録があります。一般的な速度や会話全体の所要時間を示す値ではありません。

## 管理版から更新する

管理版1.0.0～1.2.0が導入済みなら、新しい配布物のフォルダで実行します。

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
| `--wake-reply` | 検出後に読む返事。改行なし200文字以内 | 合図の音が鳴ってから話してください。 |
| `--voice male` | 標準男性音声 | male |
| `--voice mei` | Mei女性音声。初回は取得 | 未取得 |
| `--voice-file` | 任意のOpen JTalk用htsvoiceをコピー | 指定なし |
| `--voice-license` | 任意音声の著作権表示を添付 | 指定なし |
| `--speech-rate` | 読み上げ速度、0.5～2.0 | 1.0 |
| `--question-seconds` | 質問受付の上限、3～60秒 | 20 |
| `--record-seconds` | 固定録音時間、2秒～質問上限 | 8 |
| `--playback-guard` | 開始音前に排出するPCM秒数、0～2秒 | 0.6 |
| `--capture-tail` | 録音末尾の保護、0.2～2秒 | 0.8 |

省略した設定は既存値を保持します。ただし、1.2.1への更新時の旧標準返事は上記の移行ルールに従います。`--wake`を指定した場合、呼びかけ一覧は指定内容で置き換えます。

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
