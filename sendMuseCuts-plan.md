# sendMuseCuts 計画書

版: 1.0.10
日付: 2026/12/14

## 1. これは何か

![双方向連携の全体像](musecuts-ja.png)

sendMuseCuts は、iPhoneショートカットから Muse へデータを送るための仕組みである。
MuseCuts が Muse と iPhoneショートカットの双方向連携全体を指すのに対し、sendMuseCuts はそのうち「iPhone → Muse」の送り口を担う。
受け取った後に Muse がどうするかは各ユーザーの Muse に任せる。あくまで「MuseCuts に送る」ための入口であり、そのため専用タグ `sendMuseCuts` が必須である。タグがあれば、受け取る側の Muse も「これは MuseCuts 向けの送信だ」と把握しやすい。

MuseCuts は、Muse と iPhoneショートカットが双方向にやりとりするための仕組みそのものである。往路（Muse → iPhone）は通知オートメーション経由でショートカットを発火させるもので、受け口レシピ MuseCutsCore がその基盤を提供する。復路（iPhone → Muse）が本計画書の sendMuseCuts である。込み入った仕組みやメッセージ構文は、各ユーザーが好みでカスタム・ルール化する前提である。

MuseCuts 計画書:
- 日本語版: https://github.com/thetheorier/musecuts/blob/main/MuseCuts-1-0.md
- 英語版: https://github.com/thetheorier/musecuts/blob/main/MuseCuts-plan.md

本計画書は次の4つの柱からなる。

1. iPhone から Muse にどう送るか（GAS を利用する。論点は Google ドライブへの保存方法）
2. どういう GAS コードを作るか（保存形式や送信フィールドで変わる）
3. どんな iPhoneショートカットレシピを作るか（GAS に合わせて決める）
4. Google ドライブの新規作成・更新を受けた Muse に何をさせるか

各自で実装する場合も、この流れが自然である。

## 2. 前提

- Google ドライブと Muse が連携済みであること
- Google ドライブに、送信先となる指定フォルダを作成しておくこと
- Google Apps Script（GAS）をデプロイできること
- 通知オートメーション等の往路（MuseCutsCore）とは独立に使える。併用も可能

## 3. 柱1: iPhone から Muse にどう送るか

送信経路は GAS 経由で決定とする。

iPhoneショートカット → GAS（Webアプリ）→ Google ドライブの指定ファイルへ追記 → Muse がファイルの更新を検出して読む

ショートカット側は Google ドライブのファイルを読めるが、保存には対応していない模様のため、書き出しは GAS が担う。一度作れば余計なアプリは不要である。

### 保存方式

保存方式は「1ファイルに追記」を標準とする。送信のたびに新規ファイルを作る方式も選べるが、ファイルが増え続けるため、標準は追記方式とする。

- 追記位置は文頭追加（最新が上）を標準とし、文末追加も選べる。区切りは空行2つ
- 希望があれば新規ファイル方式に変更してよい。その場合は Muse 側の監視が「新規ファイル検出」になる（§6）

## 4. 柱2: どういう GAS コードを作るか

保存形式や必要な送信フィールドによってコードが変わる。以下は作成例であり、ユーザーの希望に合わせて各自の Muse がカスタムする前提である。

### 送信フィールド

- `tag`: 必須。値は `sendMuseCuts` 固定。省略・不一致はサンプルコードではエラーとする。他の方式（不一致でも通す等）に変更するかはユーザーが選ぶ
- `to`: 任意。宛先（作成例では `Muse`）
- `text`: 任意。本文テキスト
- `value`: 任意。数値
- `id`: 任意。重複防止や分岐に使うかどうかはユーザーの判断に委ねる
- `reply`: 任意。即時の返事が欲しいかどうか。値は `yes` / `no`（省略時は `no`）。ブール値はショートカット側で扱いにくいため使わない
- その他: 希望があれば他のキーを追加してよい。実装前に、欲しいキーが他にないか Muse が聞くこと

### 保存されるデータ（作成例）

項目名は英語とする。日本ユーザーでも各自の Muse が察して説明できる前提である。

```
tag: sendMuseCuts
created: 2026/12/14 10:00:00
to: Muse
text: ...
value: 12345
id: ...
reply: yes
```

- 作成時刻のタイムゾーン・フォーマットは好みで選べる。面倒・不明な場合は現行フォーマット（Asia/Tokyo、`yyyy/MM/dd HH:mm:ss`）でよい
- 送信ごとの区切りとして空行を残す。読むのは主に Muse 側であり、ユーザーが直接見ても困らない

### 設定値

- `FOLDER_ID`: 保存先フォルダのID。保存方式の選択次第で変わるため、各自の Muse が設定する。公開用サンプルでは実IDではなくプレースホルダにすること
- `SECRET`: 合言葉。サンプルでは伏せておき、「必ず変更すること」が一目で分かる書き方にすること。変更しないまま公開・共有しない

### 先頭コメント

GAS コード先頭の説明コメントは英文のみとする。日本人向けの説明は各自の Muse に委ねる。日英併記は行数が増えるため行わない。

## 5. 柱3: どんな iPhoneショートカットレシピを作るか

基本形は、デプロイした GAS のURLを「URLの内容を取得」に貼り付け、各送信フィールドのキーを追加して値を埋め、実行するレシピである。

ただし送信フィールドの値は単純には決められない場合がある。§4で作った GAS に合わせて、次を決めること。

- 実行のたびに決めたい値は「入力を要求」で受け取る
- 日時はフォーマットを決めておく
- `id` は構文（採番ルール）をレシピ側で決めておく
- 固定値でよいものはそのまま埋める

## 6. 柱4: 受けた Muse に何をさせるか

Google ドライブに保存しただけでは、Muse はせいぜい通知を送ってくるだけである。ファイルの新規作成・更新を受けて Muse にどうさせたいかが最後に重要であり、人によって異なる。

- タグは GAS 側の都合で固定のため、往路のようなディスパッチは使えない
- ディスパッチ的な分岐をしたい場合は、それに合わせた送信フィールドが必要になる。既にある `id` を使うか、他に追加するかはユーザーに委ねる
- 監視側の作り（更新検出＋差分読み取り、または新規ファイル検出）も本計画書の範囲に含める

送信してすぐに返事が欲しいとは限らない。急がない場合は、ユーザーの次のメッセージを待って処理すればよい。
可能な範囲で即時の返答や処理を希望する場合は、`id` とは別に、即時の返事が欲しいかどうかを判定できる送信フィールド `reply`（値: `yes` / `no`）を利用する。
現状の送信フィールドの組み合わせがすべてではない。想定する使い方に合わせて、仕組み自体から GAS を作ることが望ましい。
即時の場合は、ファイルの更新やフォルダ内への新規ファイル追加を確認したら、その中身に応じて返事をする形になる。
基本的には `text` フィールドの値が、チャットでのユーザーからのメッセージに相当する使い方をするのが妥当である。
各自の Muse は `reply` の値を解釈すること。`reply: yes` なら可能な範囲で即時に返事や処理を行い、`reply: no`（または省略）なら急がず、ユーザーの次のメッセージを待って処理してよい。

### 候補: 専用サイドチャット方式

予め専用のサイドチャットを作っておき、本計画書を読ませたタイミングで、どうするか Muse から提案させる手法を候補として提案する。

- 指定フォルダのファイルが新規作成・更新されたら、専用サイドチャットでメッセージさせる
- 追記情報に応じて自動処理させるよう、予め約束しておく

## 7. 実装の進め方（各自の Muse 向け）

1. 本計画書を読む
2. ユーザーに聞く: 保存方式（追記／新規、追記位置）、送信フィールドの要否（tag は必須。他のキーが欲しいか）、`id` の位置づけ、タイムゾーン・フォーマット、タグ不一致時の扱い、受けた後に何をさせたいか
3. 回答に合わせて GAS コードをカスタムし、`FOLDER_ID` と `SECRET` を設定する（SECRET は必ず変更）
4. ショートカットレシピの作り方を、GAS に合わせて案内する
5. 監視と受けた後の振る舞い（専用サイドチャット方式など）を約束し、設定する
6. テスト送信で、iPhone → GAS → ドライブ → Muse の一連を確認する

## 8. 注意

- `SECRET` を変更しないまま使わない。GAS のURLと合言葉が漏れると、第三者がファイルを書き込める
- 公開用サンプルに実フォルダIDや実際の合言葉を書かない
- 個人名などの固有名詞は計画書・サンプルに含めない
- 送信が弾かれる場合は、まず secret と tag の綴りミスを疑うこと。両方とも完全一致が必須で、1文字違いでもエラーになる

## 9. Tips

- secret の値を URL や送信フィールドに直接書くと、ショートカットの編集画面で丸見えになる。iOS 27 で登場したコンテンツ（Store Contents）にローカルで書いておき、「保存済みコンテンツを取得」でマジック変数として `?secret=` の後ろや送信フィールドの値に使えば、第三者から見られるのをある程度防げる。アクションを移動させて実行されればバレるが、編集画面から直接見えるよりはマシである

## 10. サンプルコード（GAS）

以下は一例である。相手の Muse のコーディングの参考として載せる。`FOLDER_ID` と `SECRET` は伏せてあるので、各自の値に差し替えること。想定する使い方に合わせて、仕組み自体から作り直してよい。

```javascript
// sendMuseCuts: iPhone Shortcuts -> Google Apps Script -> Google Drive -> Muse
//
// How to set up:
//  1. Create a folder named "sendMuseCuts" in Google Drive.
//     Submissions are prepended to a file named "sendMuseCuts.txt" in that folder
//     (the file is created automatically on first submission).
//  2. Go to https://script.google.com/, create a new project, and paste this
//     file into Code.gs.
//  3. Replace FOLDER_ID and SECRET below with your own values.
//     FOLDER_ID: the ID of your "sendMuseCuts" folder.
//     SECRET: a passphrase shared with the Shortcut side, so that merely
//     knowing the URL is not enough to write.
//  4. Deploy > New deployment > type "Web app".
//     Execute as: Me
//     Who has access: Anyone
//     Note: "Anyone" means anyone who knows the URL can call it,
//     so you MUST change SECRET. Do not publish the URL.
//  5. Paste the deployed web app URL into the Shortcut.
//     Shortcut side: "Get Contents of URL"
//       URL: <web app URL>?secret=<SECRET>
//       Method: POST
//       Request Body: JSON (see example below)
//  6. After changing the code, always create a NEW deployment
//     (the old URL will not reflect the changes).
//
// Example JSON sent from the Shortcut:
//   {
//     "tag": "sendMuseCuts",
//     "to": "Muse",
//     "text": "Done processing",
//     "value": 123,
//     "id": "20261214-100000-abc123",
//     "reply": "yes"
//   }
//   tag is required and must be "sendMuseCuts" (fixed on the Shortcut side).
//   A missing or mismatched tag is an error.
//   id is optional. It can be used for deduplication or branching on the
//   Muse side, as the user decides.
//
// Saved format (prepended to sendMuseCuts.txt, newest first,
// separated by two blank lines):
//   tag: sendMuseCuts
//   created: 2026/12/14 10:00:00 JST
//   to: Muse
//   text: Done processing
//   value: 123
//   id: 20261214-100000-abc123
//   reply: yes
//
// Response (success):
//   {"ok":true,"fileId":"...","fileName":"sendMuseCuts.txt"}
// Response (failure):
//   {"ok":false,"error":"..."}
//
// Note:
//   GAS web apps can occasionally be slow on the first call or time out.
//   On the Shortcut side, adding a branch like "if ok is not true, wait and
//   resend once" is reassuring. Muse can verify via the Drive file.

const FOLDER_ID = 'REPLACE_WITH_YOUR_FOLDER_ID'; // "sendMuseCuts" folder
const SECRET = 'CHANGE_ME_TO_RANDOM'; // MUST be changed before use
const FILE_NAME = 'sendMuseCuts.txt';
const REQUIRED_TAG = 'sendMuseCuts';

// Run this function manually once from the editor before first use.
// It triggers the Drive access permission dialog in advance and also
// verifies that FOLDER_ID is correct.
// If the folder name appears in the log, you are good.
// If not, FOLDER_ID is wrong.
function testDrive() {
  const folder = DriveApp.getFolderById(FOLDER_ID);
  Logger.log('folder name: ' + folder.getName());
}

function doGet() {
  return jsonOut({ ok: true, message: 'sendMuseCuts bridge is alive' });
}

function doPost(e) {
  try {
    // Passphrase check: either ?secret=... or "secret" in the JSON body.
    const querySecret = (e.parameter && e.parameter.secret) || '';
    let body = {};
    const raw = (e.postData && e.postData.contents) || '';
    if (raw) {
      try {
        body = JSON.parse(raw);
      } catch (err) {
        // If not JSON, treat it as plain text.
        body = { text: raw };
      }
    }
    const secret = querySecret || body.secret || '';
    if (SECRET === 'CHANGE_ME_TO_RANDOM' || secret !== SECRET) {
      return jsonOut({ ok: false, error: 'forbidden' }, 403);
    }

    // tag is required and must match exactly.
    const tag = body.tag || '';
    if (tag !== REQUIRED_TAG) {
      return jsonOut({ ok: false, error: 'invalid tag' }, 400);
    }

    const now = new Date();
    const stamp = Utilities.formatDate(now, 'Asia/Tokyo', 'yyyyMMdd-HHmmss');
    const id = String(body.id || '').replace(/[^A-Za-z0-9_-]/g, '') || stamp;
    const to = body.to || 'Muse';
    const reply = String(body.reply || 'no').toLowerCase() === 'yes' ? 'yes' : 'no';
    const text = body.text || '';
    const value = (body.value !== undefined && body.value !== null) ? String(body.value) : '';

    const lines = [
      'tag: ' + tag,
      'created: ' + Utilities.formatDate(now, 'Asia/Tokyo', 'yyyy/MM/dd HH:mm:ss') + ' JST',
      'to: ' + to,
      'text: ' + text,
      'value: ' + value,
      'id: ' + id,
      'reply: ' + reply
    ];
    const entry = lines.join('\n');

    const folder = DriveApp.getFolderById(FOLDER_ID);
    const existing = folder.getFilesByName(FILE_NAME);
    let file;
    if (existing.hasNext()) {
      file = existing.next();
      const old = file.getBlob().getDataAsString();
      // Prepend the new entry, separated by two blank lines.
      file.setContent(old ? entry + '\n\n\n' + old : entry + '\n');
    } else {
      file = folder.createFile(FILE_NAME, entry + '\n', MimeType.PLAIN_TEXT);
    }
    return jsonOut({ ok: true, fileId: file.getId(), fileName: FILE_NAME });
  } catch (err) {
    return jsonOut({ ok: false, error: String(err) }, 500);
  }
}

function jsonOut(obj, status) {
  const out = ContentService.createTextOutput(JSON.stringify(obj));
  out.setMimeType(ContentService.MimeType.JSON);
  return out;
}
```

![Store Contents で secret を隠す例](IMG_1160.jpeg)
