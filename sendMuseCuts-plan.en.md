# sendMuseCuts Plan

Version: 1.0.10
Date: 2026/12/14

## 1. What this is

![Two-way integration overview](musecuts-en.png)

sendMuseCuts is a mechanism for sending data from iPhone Shortcuts to Muse.
While MuseCuts refers to the overall two-way integration between Muse and iPhone Shortcuts, sendMuseCuts covers the "iPhone → Muse" sending side.
What Muse does after receiving is up to each user's Muse. This is purely an entrance for "sending to MuseCuts", which is why the dedicated tag `sendMuseCuts` is required. With the tag, the receiving Muse can easily tell "this is a submission for MuseCuts".

MuseCuts is the mechanism itself for two-way communication between Muse and iPhone Shortcuts. The outbound path (Muse → iPhone) fires Shortcuts via notification automations, with the receiver recipe MuseCutsCore providing the base. The return path (iPhone → Muse) is sendMuseCuts, covered by this plan. Intricate mechanisms and message syntax are expected to be customized and ruled by each user to their taste.

MuseCuts plan:
- Japanese: https://github.com/thetheorier/musecuts/blob/main/MuseCuts-1-0.md
- English: https://github.com/thetheorier/musecuts/blob/main/MuseCuts-plan.md

This plan consists of four pillars.

1. How to send from iPhone to Muse (using GAS; the question is how to save to Google Drive)
2. What GAS code to write (it changes with the storage format and sending fields)
3. What iPhone Shortcuts recipe to build (decided to match the GAS)
4. What Muse should do when a Google Drive file is created or updated

This flow is natural even when implementing it yourself.

## 2. Prerequisites

- Google Drive is connected to Muse
- A designated folder for submissions is created in Google Drive
- You can deploy Google Apps Script (GAS)
- It can be used independently of the outbound path (MuseCutsCore, notification automations), or together with it

## 3. Pillar 1: How to send from iPhone to Muse

The sending route is via GAS.

iPhone Shortcuts → GAS (web app) → append to the designated Google Drive file → Muse detects the update and reads it

Shortcuts can read Google Drive files but apparently cannot save to it, so GAS handles the writing. Once built, no extra app is needed.

### Storage method

The standard storage method is "append to a single file". Creating a new file per submission is also possible, but files keep accumulating, so appending is the standard.

- Prepending (newest on top) is the default; appending at the end is also an option. Entries are separated by two blank lines
- You may switch to the new-file method if you prefer. In that case, Muse's monitoring becomes "new file detection" (§6)

## 4. Pillar 2: What GAS code to write

The code changes with the storage format and the sending fields you need. The following is an example implementation; each user's Muse customizes it to their preferences.

### Sending fields

- `tag`: Required. Fixed value `sendMuseCuts`. In the sample code, a missing or mismatched tag is an error. Whether to change to another policy (e.g. accept mismatches) is the user's choice
- `to`: Optional. Destination (the example uses `Muse`)
- `text`: Optional. Body text
- `value`: Optional. A number
- `id`: Optional. Whether to use it for deduplication or branching is up to the user
- `reply`: Optional. Whether an immediate reply is wanted. Values are `yes` / `no` (default `no`). Booleans are avoided because they are awkward to handle on the Shortcuts side
- Others: Add other keys if desired. Before implementing, Muse should ask whether any other keys are wanted

### Saved data (example)

Field names are in English.

```
tag: sendMuseCuts
created: 2026/12/14 10:00:00
to: Muse
text: ...
value: 12345
id: ...
reply: yes
```

- The timezone and format of the creation time can be chosen to taste. If that is a hassle or unclear, the current format (Asia/Tokyo, `yyyy/MM/dd HH:mm:ss`) is fine
- Keep a blank line as a separator between submissions. The main reader is Muse, and it does not hurt if the user looks directly

### Settings

- `FOLDER_ID`: ID of the destination folder. It depends on the storage method chosen, so each user's Muse sets it. In public samples, use a placeholder, not a real ID
- `SECRET`: A passphrase. In samples, mask it and make it obvious that it must be changed. Never publish or share it unchanged

### Header comment

The explanatory comment at the top of the GAS code is in English only. Explanations for Japanese users are left to each user's Muse. Bilingual comments are not used, as they bloat the line count.

## 5. Pillar 3: What iPhone Shortcuts recipe to build

The basic form is a recipe that pastes the deployed GAS URL into "Get Contents of URL", adds each sending field as a key, fills in the values, and runs.

However, field values cannot always be decided simply. Match the GAS from §4 and decide the following.

- Values decided at each run are received via "Ask for Input"
- Decide the datetime format in advance
- Decide the `id` syntax (numbering rule) on the recipe side
- Fixed values can be filled in as-is

## 6. Pillar 4: What Muse should do on receipt

Merely saving to Google Drive only gets Muse to send a notification at most. What Muse should do when a file is created or updated matters last, and it differs per person.

- The tag is fixed for GAS-side reasons, so dispatch like the outbound path is not available
- If you want dispatch-like branching, you need a sending field for it. Whether to use the existing `id` or add another field is up to the user
- The monitoring side (update detection plus diff reading, or new-file detection) is also within the scope of this plan

A reply is not always wanted immediately after sending. If it is not urgent, Muse can wait for the user's next message and process it then.
If an immediate reply or processing is wanted where possible, use the `reply` sending field (values: `yes` / `no`) to indicate whether an immediate reply is wanted, separate from `id`.
The current combination of sending fields is not exhaustive. It is preferable to build the GAS from the mechanism itself, matched to the intended use cases.
In the immediate case, when Muse detects a file update or a new file added to the folder, it replies according to the contents.
Basically, treating the value of the `text` field as equivalent to a user message in chat is the reasonable usage.
Each user's Muse should interpret the `reply` value: if `reply: yes`, reply or process immediately where possible; if `reply: no` (or omitted), there is no hurry and it may wait for the user's next message.

### Candidate: dedicated side chat method

As a candidate, we propose creating a dedicated side chat in advance and having Muse propose what to do at the timing when it reads this plan.

- When the designated folder's file is created or updated, have Muse message in the dedicated side chat
- Agree in advance to have Muse process automatically according to the appended information

## 7. Implementation steps (for each user's Muse)

1. Read this plan
2. Ask the user: storage method (append/new file, append position), which sending fields are needed (tag is required; are other keys wanted?), the role of `id`, timezone/format, handling of tag mismatch, and what Muse should do on receipt
3. Customize the GAS code to the answers, and set `FOLDER_ID` and `SECRET` (SECRET must be changed)
4. Guide the Shortcuts recipe construction to match the GAS
5. Agree on monitoring and on-receipt behavior (e.g. the dedicated side chat method) and set it up
6. Confirm the full chain iPhone → GAS → Drive → Muse with a test submission

## 8. Notes

- Do not use it without changing `SECRET`. If the GAS URL and passphrase leak, a third party can write files
- Do not write real folder IDs or actual passphrases in public samples
- Do not include personal names or other proper nouns in the plan or samples
- If a submission is rejected, first suspect a spelling mistake in secret or tag. Both must match exactly; even one character off is an error

## 9. Tips

- If you write the secret value directly in the URL or a sending field, it is fully visible on the Shortcut edit screen. Store it locally in Contents (Store Contents, introduced in iOS 27) and use "Get Stored Contents" as a magic variable after `?secret=` or as a field value, to prevent third parties from seeing it to some extent. It can still be exposed if someone moves actions around and runs it, but that is better than being directly visible on the edit screen

## 10. Sample code (GAS)

The following is one example, included as a coding reference for the other Muse. `FOLDER_ID` and `SECRET` are masked; replace them with your own values. You may rebuild the mechanism itself to match your intended use cases.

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

![Hiding the secret with Store Contents](IMG_1160.jpeg)
