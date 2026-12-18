# 作業ルール

## ビルド
必ずこのフォルダ内で作業すること:
C:\Users\shoma\Documents\MyObsidian\.obsidian\plugins\My-YouTube-Summarizer-Plugin\

ビルドコマンドは必ず以下を使うこと:
npx esbuild src/main.ts --bundle --external:obsidian --external:electron --external:child_process --external:util --external:https --format=cjs --target=es2018 --outfile=main.js

main.jsの出力先は必ず上記フォルダ直下にすること。
他のフォルダのmain.jsを絶対に上書きしないこと。
ビルド後は必ずSelect-StringでclaudeApiKey・geminiApiKey・openaiApiKeyが含まれることを確認すること。

# CLAUDE.md — My-YouTube-Summarizer-Plugin 作業ルール

## プロジェクト基本情報

| 項目 | 内容 |
|---|---|
| プラグインフォルダ | `C:\Users\shoma\Documents\MyObsidian\.obsidian\plugins\My-YouTube-Summarizer-Plugin\` |
| Vault パス | `C:\Users\shoma\Documents\MyObsidian`（`MyObsidian\Obsidian` ではない） |
| ソース | `src/main.ts`、`get_transcript.py`、`article_fetcher.py` |
| ビルド成果物 | `main.js`（2026-09-07の清書プロンプト強化後は205KB前後が正常。80KB台・130KB台に戻っていたら別プラグイン混入や差分消失を疑う） |
| 保存先フォルダ | `Obsidian/Youtube要約` |

---

## ファイル構成

```
My-YouTube-Summarizer-Plugin/
├── main.js               # ビルド済み本体（直接編集禁止）
├── manifest.json         # プラグイン定義（変更禁止）
├── styles.css            # UIスタイル
├── get_transcript.py     # YouTube字幕取得
├── get_playlist.py       # 再生リストの動画一覧・再生リスト名・総本数取得（メンバー限定/非公開は除外）
├── article_fetcher.py    # 記事HTML取得・本文抽出・メタ情報取得
├── data.json             # 設定・APIキー・累計コスト・プロキシ設定
├── CLAUDE.md             # このファイル
└── src/
    └── main.ts           # 編集対象ソース
```

**編集するのは `src/main.ts` / `get_transcript.py` / `get_playlist.py` / `article_fetcher.py` のみ。`main.js` は必ずビルドで生成する。**

---

## ビルドコマンド（必ずこれを使う）

```powershell
cd "C:\Users\shoma\Documents\MyObsidian\.obsidian\plugins\My-YouTube-Summarizer-Plugin"
npx esbuild src/main.ts --bundle --external:obsidian --external:electron --external:child_process --external:util --external:https --format=cjs --target=es2018 --outfile=main.js
```

### ビルド後の確認（必須・省略禁止）

```powershell
Select-String -Path ".\main.js" -Pattern "claudeApiKey" | Select-Object -First 3
Select-String -Path ".\main.js" -Pattern "geminiApiKey" | Select-Object -First 3
Select-String -Path ".\main.js" -Pattern "openaiApiKey" | Select-Object -First 3
```

- `claudeApiKey`・`geminiApiKey`・`openaiApiKey` がそれぞれ3件以上 → 正常
- 見覚えのない別プラグイン由来の文字列が出る → 別プラグイン混入。即再ビルド
- main.js サイズ: 255〜275KB前後が正常（2026-12-15時点で264KB。それ以前は205KB前後、清書プロンプト強化前は195KB前後、Gemini/OpenAI対応前は80KB前後だった）

---

## ⛔ 絶対にいじってはいけないもの

以下は変更・リファクタ・整理の対象外。理由があっても触らない。

### 処理フロー
- YouTube処理フロー（`summarizeVideo()` 相当）
- 記事URL処理フロー（`summarizeArticle()`）
- テキスト処理フロー（`summarizeText()`）
- PDF/画像ファイル処理フロー（`summarizePdf()`）

> 上記4フローの「プロンプト構築 → API呼び出し → `parseSections()`」という外形は不変。API呼び出し部分は `callModelWithFallback()` 経由でAnthropic/Gemini/OpenAIどれも呼べるよう共通化されている。

### プロンプト・パース
- 清書セクション名（`---SECTION:清書---`）
- セクションパースロジック（`parseSections()`）
- プロンプトのルール（外部知識禁止・数字優先・⚠️フラグ・出力言語）
- 出力言語ルール（`OUTPUT_LANGUAGE_RULE`）: 2026-09の追加。`SECTIONS_SPEC` の【出力言語（厳守）】と、動画・記事・テキスト・PDFの4フローの【最終確認】に入っている。日本語以外の素材は日本語に翻訳した上で清書させるためのもの（固有名詞・数字・URL・コード内は原文のまま）。削除しないこと。
- プロンプト内に `---` を出力させない指示

### 保存フォーマット
- frontmatterの構造（url / date / category）
- 本文中へのタイトル行挿入禁止（`# タイトル` を入れない）

### 設定・定数
- `manifest.json` の内容
- `USD_TO_JPY`（為替換算定数）
- `MODEL_REGISTRY` の `id` 文字列（Gemini/Anthropic/OpenAIのAPIモデル名と一致させる必要があるため、表示名`label`以外は変更しない）
- プロバイダ判定ロジック（`getModelInfo()` / `ModelInfo.provider` による Anthropic ⇔ Gemini ⇔ OpenAI の分岐）

> `DEFAULT_SETTINGS` の構造・`MODEL_PRICING` の値は2026-08のGemini対応で変更済み（旧ルールを解除）。今後モデルを追加する場合は `MODEL_REGISTRY` と `MODEL_PRICING` の両方に追記すること。

### UI・DOM操作
- ボタンテキスト更新は `textContent =` で行う（`setText()` 禁止・イベントリスナーが消えるため）
- 清書モーダルにカテゴリ欄は置かない（カテゴリは設定画面で管理し、保存前に自動分類する）
- すべてのモード（URL＝単一動画・記事／テキスト／ファイル／再生リスト／Kindle）で、送信後もモーダルを開いたままログエリアに進捗を出す。清書が終わってもモーダルは自動で閉じない（成功・失敗・停止、警告の有無に関係なく）。終わると `endRunningState()` で必ず「閉じる」ボタン（`closeAfterRunBtnEl`）を出し、Shoが押したときだけ閉じる（2026-12-18〜。それまでは成功時に自動で閉じ、2026-12-17からは警告が出たときだけ閉じずに残していた）。成功時は `InputModal.noteRunSaved()` がログに「保存しました」を出し、警告（⚠️・❌・⛔・🔁）が出ていればそのことも書き添える。失敗・停止時は入力（URL・テキスト・添付ファイル）を残したままボタンを「清書開始 ▶」に戻す（2026-12-15からテキスト・ファイルも同じ。以前はこの2モードだけ送信と同時にモーダルを閉じていた）
- フォルダー名ドロップダウン: `new Menu()` は使わない。カスタムdiv（position: fixed）で実装。
  - CSSクラス: `.yt-summarizer-custom-dropdown-list`
  - 開閉時に `getBoundingClientRect()` でボタン座標を取得して top/left を動的にセット
  - z-index: 9999、max-height: 300px、overflow-y: auto
  - リスト外クリック（document の mousedown）で閉じる
- 保存先の行（`buildFolderNameRow()`。ラベルは「保存先フォルダ名」）のレイアウト: 行は `flex-wrap: nowrap`。ドロップダウンのラッパーが `flex:1 / min-width:0`、ボタンは `styleDropdownButton()` で共通クラス `.yt-summarizer-btn` を付けて他のボタンと同じ枠・角丸・高さ（入力欄と同じ）にし、`width:100% / white-space:normal / overflow-wrap:anywhere / justify-content:flex-start / font-weight:normal` だけ上書きして左寄せ・折り返し・太字なしにする（Kindleの本のドロップダウンも同じ関数を使う）。長い保存先名は折り返してボタンの高さが伸びる。`＋`と`✎`は `flex-shrink:0` で常に保存先名の右隣に並ぶ。`flex-wrap: wrap` に戻すとボタンが次の行に落ちるので戻さないこと

### その他
- コスト計算・表示ロジック（`calcCostUsd()`）
- ファイル保存はBOMなしUTF-8

---

## manifest.json（変更禁止）

```json
{
  "id": "youtube-summarizer",
  "name": "YouTube Summarizer",
  "version": "1.0.0",
  "minAppVersion": "1.0.0",
  "description": "YouTube, articles, text, and files cleaner for Obsidian",
  "author": "Custom",
  "isDesktopOnly": false
}
```

> 2026-12-05: スマホ対応のためユーザー承認のうえ `isDesktopOnly` を `false` に変更。`child_process` / `https` はトップレベルでimportせず `nodeRequire()` でデスクトップ時のみ読む（トップレベルに戻すとスマホで起動しなくなる）。スマホ（`Platform.isDesktopApp === false`）では、API呼び出しは `requestUrl`、YouTube字幕は `fetchYouTubeMobile()`（YouTubeプレーヤーAPI直叩き・数字矛盾チェックなし・公開日不明）、記事は `fetchArticleMobile()`（DOMParser版 article_fetcher）を使う。再生リストはPC専用。

---

## DEFAULT_SETTINGS

```typescript
{
  claudeApiKey: "",
  geminiApiKey: "",
  openaiApiKey: "",
  outputFolder: "Obsidian/Youtube要約",
  modelPriority: ["gemini-3.5-flash-lite", "claude-haiku-4-5-20251001", "claude-sonnet-4-6"],
  fallbackMode: "auto",  // "auto" | "manual"
  playlistConcurrency: 2,  // 再生リストの同時処理数（1〜4。loadSettingsでclampPlaylistConcurrency()により範囲外は丸められる）
  categories: ["投資・経済", "心理学", "語学", "ノート術", "学習法"],
  folderNames: [],
  totalInputTokens: 0,
  totalOutputTokens: 0,
  totalCostUsd: 0,
  proxyConfig: {
    username: "",
    password: ""
  }
}
```

### data.json マイグレーション履歴
- `channels` → `fileNames` → `folderNames`（loadSettingsで自動移行済み）
- 「提案: 」プレフィックス付きデータ → プレフィックス除去（loadSettingsで自動修正済み）
- `proxyConfig.host` / `proxyConfig.port` → 廃止（Webshare専用のusername/passwordのみ）
- `model`（単一モデル選択の文字列） → `modelPriority`（3要素配列）+ `fallbackMode`（2026-08、loadSettingsで自動移行済み。旧`model`の値は引き継がず、常にGemini優先のデフォルト値で新規作成される）
- `openaiApiKey` 新設（2026-08、loadSettingsで自動補完済み）
- `playlistConcurrency` 新設（2026-09、未設定のdata.jsonは既定値2で補完。1〜4の範囲外・非数値は`clampPlaylistConcurrency()`が2または境界値に丸める）

---

## モデルレジストリ・料金定数

`MODEL_REGISTRY`（`src/main.ts`）で全モデルを一元管理。設定画面の優先順位1〜3ドロップダウンはここから選択肢を生成する。

```typescript
"gemini-3.5-flash-lite":      provider: gemini,     input $0.30/1M, output $2.50/1M
"gemini-2.5-pro":             provider: gemini,     input $1.25/1M, output $10.0/1M（200K超で$2.50/$15.0だが簡略化して基本料金のみ計算）
"claude-sonnet-4-6":          provider: anthropic,  input $3/1M,    output $15/1M
"claude-haiku-4-5-20251001":  provider: anthropic,  input $1.0/1M,  output $5.0/1M
"claude-opus-4-6":            provider: anthropic,  input $15/1M,   output $75/1M
"gpt-5.6-sol":                provider: openai,     input $5.0/1M,  output $30.0/1M
"gpt-5.6-terra":              provider: openai,     input $2.0/1M,  output $12.0/1M
"gpt-5.6-luna":               provider: openai,     input $0.2/1M,  output $1.2/1M
USD_TO_JPY = 150
```

- `MODEL_PRICING` には旧 `gemini-2.5-flash`（$0.30/$2.50）も残している。`MODEL_REGISTRY` からは外れているが、過去に保存された `modelPriority` や累計の計算で参照されうるため削除しないこと

新モデル追加時は `MODEL_REGISTRY`（id/provider/label）と `MODEL_PRICING`（料金）の両方に追記すること。

---

## フォールバック機構（2026-08追加）

- `settings.modelPriority`: 3つのモデルIDを優先順位順に保持する配列。設定画面で自由に変更可能（Gemini/Claude/OpenAI混在も、同一プロバイダのみに揃えるのも自由）
- `settings.fallbackMode`:
  - `"auto"`: 優先順位1のモデルでエラー（レート制限・通信エラー・APIエラー等）が出ると、自動的に優先順位2→3の順で再試行する
  - `"manual"`: 自動フォールバックせず、常に優先順位1のモデルのみを使用する（優先順位2・3は未使用の控え）
- 実装は `callModelWithFallback()`（`src/main.ts`）。対応するプロバイダのAPIキーが未設定の候補は自動的にスキップする
- 失敗・スキップ・切り替えは開発者コンソールに加えて画面のログ欄にも出す（`callModelWithFallback()` の6番目の引数 `logCallback`）。出す内容は「失敗したモデル名（ID）＋エラー文の要点（1行・200字まで）」と「次のモデルに切り替えます」。エラー文は `redactSecrets()` で設定済みのAPIキー・プロキシ認証情報、`sk-…`/`AIza…`/`key=`/`Bearer` などを `***` に伏せてから出す。最後に投げ直すエラーの message も伏せ字にしてあるため、呼び出し元のNotice・ログにも秘密の値は出ない
- 新しく `callModelWithFallback()` を呼ぶ箇所を足すときは、そのモードの `logCallback` を必ず渡すこと（渡さないと失敗理由が画面に出ない）
- 最後に投げるエラー: 実際に呼んで失敗したモデルのエラー（`failures`）と、APIキー未設定で飛ばしたモデル（`skipped`）は別々に持つ。スキップの文言で本当の失敗理由を上書きしないこと。1モデルだけ失敗→「モデル名: 元のエラー文（APIキー未設定でスキップ: …）」、複数失敗→「すべてのモデルで失敗しました — A: … / B: …」、全部スキップ→「使えるモデルがありません（…）」
- API呼び出しのエラー文には HTTPステータスを入れる（`Claude API エラー（HTTP 429）: …` など）。Gemini が本文を返さないときは `finishReason` / `promptFeedback.blockReason` を、応答がJSONでない（HTMLのエラーページ等）ときは `cancellableRequest()` が HTTPステータスと本文冒頭を添える
- `callGemini()` は本文の `parts` を全部つないで読む（`thought: true` の考え中の部分は除く）。`parts[0]` だけに戻さないこと（本文が複数に分かれて返ると2つ目以降が黙って消える）。`finishReason` が `STOP`・`MAX_TOKENS` 以外（`RECITATION`・`SAFETY` など）のときは、本文が途中まで来ていても失敗として投げる。`callModelWithFallback()` が理由（`finishReason: …`・受け取った字数）を画面ログに出して次のモデルでやり直す。途中までの本文を保存しないこと
- 清書失敗時のNoticeは共通関数 `buildErrorNotice()` / `showErrorNotice(message, source)` で原因別の文言にする（1分間トークン上限 / 入力が長すぎる / 利用枠・残高 / 回数制限429 / APIキー無効 / 使えるモデルなし / サービス混雑 / 安全フィルタ / 通信エラー / その他）。各モードの catch で `message.includes("rate limit")` のような個別判定を書かないこと（以前は回数制限でも常に「入力が長すぎます」と出ていた）
- コスト計算は実際に応答した `modelUsed` を使う（`calcCostUsd(summary.modelUsed, ...)`）。優先順位1のモデル名では計算しないこと（フォールバックが発生した場合に料金を誤計算するため）

---

## 再生リストの並列処理（2026-09追加）

- 同時処理数は `settings.playlistConcurrency`（1〜4、既定2）。設定画面「再生リストの並列処理 → 同時処理数」で変更する。旧実装の `Math.min(2, n)` ハードコードは廃止
- 実装は `runPlaylistSummarize()` のワーカープール（`concurrency = Math.min(clampPlaylistConcurrency(settings.playlistConcurrency), n)`）。ワーカーは共有カウンタ `nextIndex` から次の動画を取るので、並列数を変えても処理順・重複チェック（`checkUrlDuplicates()`）の挙動は変わらない
- **コストは並列数では増えない**（課金はトークン量ベース、1本あたりのトークンは同じ）。ただし並列数を上げるとレート制限に当たりやすくなり、`callModelWithFallback()` が単価の高いモデル（Gemini Flash → Haiku → Sonnet で最大10倍）に切り替わる回数が増えるため、**実効単価は上がりうる**。清書が優先順位1以外のモデルで行われた場合、ログに `⚠️ フォールバック：{モデル名} で清書しました` を出す（並列数を下げる判断材料）
- リトライ待ちは `calcRetryDelayMs(attempt, rateLimited)`：指数バックオフ + ジッター±25%。通常エラーは2秒→4秒、レート制限（`isRateLimitMessage()` が `rate limit` / `RESOURCE_EXHAUSTED` / `429` / `tokens per minute` / `レート制限` に一致）は15秒→30秒、上限60秒。**1秒固定に戻さないこと**（3回とも同じ制限窓に当たって全滅し、動画が丸ごとスキップされるため）
- 3回失敗した動画はスキップされる（`⛔ スキップ：3回失敗しました`）。字幕なし動画も同じリトライ経路を通るため、スキップ確定までに約6秒かかる
- 並列数を上げるほどWebshareプロキシへの同時接続が増え、YouTube側の `IpBlocked` と帯域消費のリスクが上がる。3本が推奨上限
- Kindleのチャンク処理（`summarizeKindle()`）は従来どおり直列・1秒待ちリトライのままで、この変更の対象外

### メンバー限定・視聴不可の動画は一覧の時点で除外する（2026-09-20追加）

- `get_playlist.py` がフラット取得した各エントリの `availability` を見て、`subscriber_only`（メンバー限定）は `membersOnlyCount`、`private` / `premium_only` は `unavailableCount` として数え、**動画一覧（results）には含めない**。`availability` が `null` のものは「バッジ無しの通常動画」なので必ず残す（通常動画は `public` ではなく `null` で返ってくる）
- 除外本数は先頭のメタ行で返す: `{"playlistTitle": "...", "playlistCount": N, "membersOnlyCount": M, "unavailableCount": U}`（0本のキーは出さない）。`callPlaylistScript()` が読み取り、`PlaylistStats.membersOnly` / `.unavailable` に入れて、モーダルの統計行に `メンバー限定 M本（除外）` / `視聴不可 U本（除外）` として出す
- **取得漏れ警告（`読込 100/6092本`）の判定は `読込件数 + 除外件数 < 申告総本数` で行う。** `playlistCount` は除外分も含んだ数を返すので、除外分を足し忘れるとメンバー限定を含む再生リストで毎回yt-dlp更新の誤警告が出る
- 除外の結果0本になっても `callPlaylistScript()` はエラーにしない。`動画URLを取得できませんでした` を投げるのは「動画0本かつ除外も0本」のときだけ
- yt-dlp側の判定はバッジのstyle（`BADGE_STYLE_TYPE_MEMBERS_ONLY`）なので表示言語に依存しない。実測（2026-09-20）: `playlist?list=PL…` にはメンバー限定動画がバッジ付きで含まれる（67本中36本のケースを確認）。一方チャンネルのアップロード再生リスト（`list=UU…`）にはメンバー限定動画がそもそも含まれない
- `get_transcript.py` 側は変更していない。バッジが付かないケースが残った場合は従来どおり3回リトライ後にスキップされる

### 受付.md への追記は必ず直列（重要）

`appendReceptionEntry()` は `vault.read()` → 加工 → `vault.modify()` の read-modify-write で、`await` を挟むため並列に走ると後勝ちで先の追記が消える（ノート本体は保存されるので気づきにくい）。`tryAppendReceptionEntry()` が `this.receptionQueue`（Promiseチェーン）で全呼び出しを直列化している。**このキューを外して直接 `appendReceptionEntry()` を呼ばないこと。** 追記の失敗はキューを止めない（`run.then(() => undefined, () => undefined)` でチェーンを継続させる）。

---

## 動作モード（5種類）

| モード | 条件 | 動作 |
|---|---|---|
| YouTube | YouTube URL あり | 文字起こし＋概要欄 → `callModelWithFallback()`（Gemini/Claude/OpenAI） |
| 記事URL | YouTube以外のURL あり | article_fetcher.py で本文取得 → `callModelWithFallback()` |
| ファイル | URL なし・PDF/画像添付あり | Claude利用時は`type:"document"`/`type:"image"`、Gemini利用時は`inlineData`、OpenAI利用時は`input_file`/`input_image`でネイティブ送信 |
| テキスト | URL なし・ファイル添付なし・テキスト入力あり | テキスト直接 → `callModelWithFallback()` |
| Kindle | 入力方法タブで「Kindle」を選択 | Vault内の `Source/Obsidian/Kindle` のノートを読み、ハイライトを分割して `callModelWithFallback()` を複数回呼び、1ファイルに結合 |

**入力優先順位:** Kindleタブ選択時はKindle処理。それ以外は URL > ファイル > テキスト

> 独立した画像添付・画像のみモードは廃止（2026-07 削除）。`AttachedImage` / `MAX_IMAGES` / `buildImageOnlyPrompt` / `SummarizeMode` は撤去済み。現在はPDF欄を拡張したファイル添付として、PDF/画像を同一フローで扱う。YouTubeは常にA相当の単一フロー。

### ファイル添付モード仕様
- 最大3ファイル（`MAX_PDFS=3`）。PDFは各30ページまで（`MAX_PDF_PAGES=30`）。超過は Notice で拒否
- 画像形式は JPEG / PNG / WebP / GIF。画像は1枚3.75MB以下、各辺8000px以下。超過は Notice で拒否
- ページ数は `countPdfPages()` が base64 を `atob` して `/Type /Page` を数える簡易判定。圧縮PDFで0判定になる場合は通す（安全側で拒否しない）
- PythonやPDFライブラリは不使用。base64データは共通で、Claude利用時は document/image ブロック、Gemini利用時は `inlineData`(`mimeType`+`data`)、OpenAI利用時は `input_file`(`file_data`にdata URI)/`input_image`(`image_url`にdata URI) に変換して送信（`buildAnthropicContent()` / `callGemini()` / `callOpenAI()`）
- プロンプトは `buildPdfPrompt()`（添付ファイルから1行目タイトル抽出 → 清書セクション、`parseSections(text, true)`）
- タイトル: タイトル入力欄 → 添付ファイルから抽出 → ファイル名（拡張子除去）→ `file_日付` の順でフォールバック
- 保存: `savePdfNote()`。frontmatterは `date` / `category`（urlなし）。PDF/画像は `summarizePdf()` の同一フローで処理

### Kindleモード仕様（2026-08追加）
- 入力元は `KINDLE_SOURCE_FOLDER = "Source/Obsidian/Kindle"` 配下の `.md`（obsidian-kindle-pluginが作るハイライトノート）
- 保存先は `KINDLE_OUTPUT_FOLDER = "Source/Obsidian/Kindle清書"` に固定。`settings.outputFolder` とフォルダー名ドロップダウンは一切使わない（Kindleタブ選択中は保存先の行を非表示にする）
- 出力は既存のKindle清書ノートに合わせる。**frontmatterなし・`## 見出し` + `---` 区切りのみ**。`buildStandardCleanNote()` は使わない
- ファイル名は `{書名}_清書版.md`。書名は「タイトル入力欄 → ノートのH1見出し → frontmatterの`kindle-title`（YAMLの`>-`ブロックスカラー対応） → ファイル名（先頭の`著者-`を除去）」の順。空白は `_` に置換する
- Kindleタブでは「Kindleの本」の行をタイトル行の上に差し込む（`contentEl.insertBefore(kindleRow, titleRowEl)`）。本を選ぶ→タイトルを決める、の順にするため
- タイトル欄の右の `▼` はKindleタブなら常に表示する。本を未選択のときは「先に「Kindleの本」を選んでください」とだけ出す。本を選ぶと書名の候補が並ぶ（`buildKindleTitleCandidates()`）。候補は「H1見出し → 各候補の`：`より前 → 各候補の全角スペースより前 → `kindle-title`全文 → ファイル名から著者を除いたもの → ファイル名」の順で重複を除いたもの。先頭が既定値として自動で入る。手入力も従来どおり可能
- カテゴリ自動分類・`Index/受付.md`への追記は行わない（Youtube清書の一覧・Basesの対象外のため）
- ハイライトは `---` 行で分割し、`— location: [..](kindle://..)` と `^ref-xxxx` を除去してからAIに渡す
- `KINDLE_CHUNK_CHARS = 9000` 文字ごとにチャンク化し、チャンクごとに `callModelWithFallback(..., CLEANUP_MAX_TOKENS)` を呼ぶ。結果は `\n\n---\n\n` で連結して1ファイルに保存する
- チャンクは3回までリトライ（1秒待ち）。3回失敗した範囲はスキップして続行し、Noticeとログに失敗回数を出す
- 実装は `summarizeKindle()` / `saveKindleNote()` / `buildKindlePrompt()` / `extractKindleHighlightBlocks()` / `chunkKindleHighlightBlocks()` / `cleanKindleCleanupOutput()`
- Kindleのプロンプトは `---SECTION:清書---` 形式を使わない。Markdown本文を直接出させ、`parseSections()` は通さない（見出し間の `---` 区切りが必要なため）

---

## プロンプトルール（変更禁止）

1. 文字起こし・概要欄・入力テキストの情報のみ使用。外部知識補完禁止
2. 概要欄に数字・金額・パーセント・年号がある場合は概要欄絶対優先
3. 相対時間表現（去年・今年）は概要欄の絶対年号に置き換え
4. `[⚠️不確か]` フラグ箇所は要約内に ⚠️ マーク付きで注意喚起
5. 出力セクションは以下の1つ固定（名称変更禁止）:
   - `---SECTION:清書---`
6. セクション内に `---` を出力しない
7. **清書の定義（2026-09-07 追加・削除禁止）**: 清書とは「文字起こしの整形」ではなく「不要な発話を削って読める文章に書き直すこと」。プロンプトには以下の3ブロックを必ず含める。外すとモデルが逐語のまま出力し、全文文字起こしと変わらないノートになる
   - `CLEANUP_REMOVAL_SPOKEN`（動画）/ `CLEANUP_REMOVAL_WRITTEN`（記事・テキスト・ファイル）: 挨拶・自己紹介・チャンネル登録誘導・宣伝・**前置き**・フィラー・脱線・繰り返しを削除対象として明示する
   - `CLEANUP_STYLE_RULES`: 逐語で書き写さない／書き言葉に直す／`##`・`###` の見出しを付ける／数字を使った比較・割合・倍率・順位・主張を支える例え・話し手の結論とおすすめの行動（冒頭や最後の寸劇・アニメ・まとめの結論も）は短くしても必ず残す（2026-12-17 追加。無いと「半分以下」の分量指示で具体的な話から先に消える）
   - `CLEANUP_KEEP_CHECK`（動画・字幕なし動画・記事・テキスト・ファイルの5つの【最終確認】の最後）: 出力前に「数字を含む話／比較と分類／例え・計算の例／結論・おすすめの行動（寸劇・アニメ・オチも。まとめの見出しに書く）」の4種類を1つずつ点検し、抜けていれば足させる。`CLEANUP_LENGTH_SPOKEN` にも「減らすのは削除対象の発話で、数字・比較・例え・結論は減らさない」を付けた（2026-12-17 追加。`CLEANUP_STYLE_RULES` の1行だけでは Gemini 3.5 Flash-Lite が残さなかった）
   - `CLEANUP_KEEP_FIRST`（動画・字幕なし動画・記事・テキスト・ファイルの5つの指示の冒頭、「清書とは…」の直後）: 「分量の目標より優先」として、数字を含む文・比較と分類と別の選択肢・例え・結論を1つも落とさず入れるよう先に読ませる（2026-12-17 追加。【最終確認】の点検だけでは同じ動画でも回によって37倍・事業所得・100万円の比較・転職活動が抜けた）
   - `CLEANUP_QA_WRITTEN`（記事・テキスト・ファイルのみ、`CLEANUP_STYLE_RULES` の直後）: 質疑応答は消さず、末尾に `## 質疑応答` として短く残す。分割清書のときは各回の `## 質疑応答` を `joinCleanupParts()` が1つにまとめ、ノートの最後にだけ置く（2026-12-16 追加。無いと削除対象の「繰り返し・脱線」扱いで質疑応答が丸ごと落ちる）
   - `CLEANUP_LENGTH_SPOKEN`（元の半分以下）/ `CLEANUP_LENGTH_WRITTEN`（目安7割以下）: 分量の目標。**これが無いとモデルは安全側に倒れて逐語のまま出力する**
8. **「そのまま」を無条件に書かない（2026-09-07 追加）**: `COMMON_RULES` / `OUTPUT_LANGUAGE_RULE` の「そのまま使う」には必ず「数字・日付・固有名詞・年号の表記に限る」「言語を変えないという意味」の限定を付けること。限定なしの「そのまま」は7の削除指示と綱引きになり、逐語出力の原因になる
9. **素材を `substring()` で打ち切らない（2026-09-07 追加）**: 長い素材は `chunkLongText()` で分割して複数回清書する。打ち切ると後半が無警告で消える

---

## ノート保存フォーマット（変更禁止）

`buildStandardCleanNote()` が組み立てる（YouTube・記事・テキスト・ファイル共通。Kindleは別形式）。

```markdown
---
url: {url}            # テキストモードは空。YouTubeは再生位置の指定（t= / start= / time_continue= / #t=）を外す（stripYouTubeTimeParam()）
date: {date}           # YouTubeは公開日（取れないときは空欄）、それ以外は保存日
channel: {channel}
category: {category}
source_type: {youtube|article|text|file}
status: 清書済み
fact_check: {要外部確認|未確認|低優先|要確認}   # YouTube以外は常に「要確認」
model: {model}
aliases:
  - {元のタイトル（ファイル名用に【】などを消す前のもの。aliasTitle()で | # ^ [ ] だけ置き換え）} / {チャンネル} / {カテゴリ} / （YouTubeのみ）YouTube
---

## 関連テーマ
- [[03 Theme/{category}|{category}]]

## 1行要約
{清書の最初の1文（見出し・コード・表の行、「講演テーマ：…」のようなラベル行（isLabelLine()）、「## 概要欄」の節は除く、150字まで）。「3つのスキルがある」のように数だけで名前が無く、清書に同じ数の番号付き見出し（1. 行動力 …）があれば「…（行動力・時間管理能力・簿記スキル）。」と名前を足す（withEnumeratedNames()）。「以下の3つ」「次の3つ」は「行動力・時間管理スキル・簿記スキルの3つ」に書き換える。名前は番号付き見出しが無ければ、「3つ」を含む見出し（無ければ最初の見出し）のすぐ下の段の見出しから取る（findEnumeratedNames()）。清書が「## 副業に必要な3つのマストスキル」のような見出しで始まり、すぐ子の見出しが続く（説明文が無い）ときは「副業に必要な3つのマストスキルは、行動力・時間管理スキル・簿記スキルである。」と見出しから1文を作る（summaryFromEnumeratedHeading()）}

## 要点
- {最大5件。清書の見出しごとに1件ずつ取る（各節の中は 数字の入った箇条書き → その他の箇条書き → 段落の最初の1文（20字以上） の順。ただし箇条書きが「。」の無い25字未満の短い言葉だけの節は、段落の最初の1文（12字以上）を先に使う）。節が5つより多いときは最初から最後まで均等に選び、少ないときは各節の2件目で埋める。並びは常に清書の見出しの順。見出し・ラベル行・1行要約と同じ文・「概要欄」「質疑応答」の節・「以下の3つである。」のような前置きの行・すぐ下に子の箇条書きがある親の行は使わない（子の項目を使う）}

## YouTube清書から活かせること   # YouTube以外は「この内容から活かせること」
- {YouTubeはカテゴリ別の定型3行（buildUseSection()）。YouTube以外は空欄「- 」}

## 自分のメモ
- 

## 関連リンク
- {YouTubeのみ: [[MOC-Youtube清書]] と、カテゴリ別の [[MOC-Youtube清書_…]]（getTopicMoc()）。YouTube以外は空欄「- 」}

## 清書
### {清書本文の見出し。AIが出した ## は ###、### は #### に1段下げて入れる（demoteCleanupHeadings()）}
...
```

- 関連リンクのMOCは `Youtube清書` フォルダのYouTube動画だけをまとめたものなので、テキスト・記事・ファイルには入れない。カテゴリの入口は「関連テーマ」の `03 Theme/{カテゴリ}` が受け持ち、比較MOC（`MOC-比較_…`）もTheme側から辿る。比較MOCはカテゴリ名だけで固定に入れると内容と関係ないものが付くため、ノートには自動で入れない
- 清書本文の「概要欄」の節は `cleanDescriptionSection()` で整える。`<a href="URL">URL</a>` は普通のURLに戻し、宣伝・アフィリエイト・キャンペーンの項目（`DESCRIPTION_AD_PATTERN`）と「※」の注意書きは外す。項目は箇条書きの行のほか、空行とURLの行でも区切る（箇条書きでない概要欄で、1つの宣伝行のせいで全体が外れないように）。項目が残らなければ見出しごと外す。指示文でも、概要欄のURLはURLの文字列だけで書き、宣伝・注意書きは書かないよう指示している
- 清書本文は保存前に `normalizeCleanupHeadings()` で見出しの段をそろえる。区切り線（`---` / `***` / `___` だけの行）は外す。最初の見出しがタイトル（`looksLikeTitle()`: 括弧・記号・空白を無視して動画タイトル等とほぼ同じ）なら、そのあとのタイトルと同じ段以上の見出しを1段下げ、その下の見出しも一緒に下げる（AIが「## タイトル / ## 1. 〜 / ## まとめ」と全部同じ段で書くことがあるため）。1行要約・要点もそろえた後の本文で選ぶ
- 清書本文の見出しはノートの `## 清書` より1段下にする。`#` は `###`、`######` はそのまま、コードブロックの中は変えない。1行要約・要点・概要欄の除外は下げる前の本文で判定する

---

## 保存パス

```
フォルダー名あり: {outputFolder}/{フォルダー名}/{タイトル}.md
フォルダー名なし: {outputFolder}/{タイトル}.md
再生リスト:      {outputFolder}/{動画のチャンネル名}/{動画タイトル}.md（チャンネル名未取得時は選択済みフォルダー。通常は再生リスト名）
Kindleモード:    Source/Obsidian/Kindle清書/{書名}_清書版.md（フォルダー名は使わない）
```

**タイトルのフォールバック（優先順）:**
1. タイトル入力欄の値（手動入力 or 自動取得）
2. YouTube動画タイトル / 記事タイトル / テキスト先頭30文字
3. 各モード固有のフォールバック
4. ドメイン+日付は使わない（廃止済み）

**フォルダー名禁止文字:** `\ / : * ? " < > # [ ] 【】『』「」（）() {}` を除去。半角`|`のみ例外で全角`｜`に置き換え(2026-08〜。YouTubeチャンネル名などに`|`が含まれるケースで、削除すると意味が失われるため)

---

## モーダルUI構成

```
清書を作成

入力方法
[ URL ] [ テキスト ] [ ファイル ] [ Kindle ]

URL
[YouTube・記事・プレイリストのURL]

※ 入力方法が「テキスト」の場合のみ:
テキスト
[textarea 4行]

※ 入力方法が「ファイル」の場合のみ:
ファイル
[ドロップエリア 最大3件 / PDF各30ページまで / 画像3.75MB・8000pxまで]

※ 入力方法が「Kindle」の場合のみ（ファイルタイトルの上に表示する）:
Kindleの本
[ドロップダウン Source/Obsidian/Kindle のノート一覧]

ファイルタイトル
[1行入力（URLは自動取得、Kindleは書名を自動セット、テキスト・ファイルは任意）]  [▼ Kindleのみ: 候補から選ぶ]

保存先フォルダ名  [RIT ▼]  [✎]   ※ Kindleタブでは非表示

[清書開始 ▶]   ※ 処理中は同じ位置が [■ 停止] に入れ替わる
```

### 処理ログ欄（`.yt-summarizer-log-area`）
- 色はObsidianのテーマ変数（背景 `--background-secondary`、文字 `--text-normal`、枠 `--background-modifier-border`）。固定色（旧 `#1e1e1e` / `#d4d4d4`）に戻さないこと（ライトテーマで浮くため）
- `appendLog()` は各行（`.yt-summarizer-log-line`）の先頭に時刻（`HH:MM:SS`、`.yt-summarizer-log-time`）を付け、`❌`/`⛔` を含む行に `.is-error`（`--text-error`）、`⚠️` を含む行に `.is-warn`（`--text-warning`）を付ける。スタイルは `styles.css`

### キーバインド
- `Enter` → 清書開始
- `Shift+Enter` → 改行

### 処理の停止（2026-09追加）
- 清書を開始すると「清書開始 ▶」を隠して同じ位置に「■ 停止」（`.yt-summarizer-btn.is-danger.is-wide`）を出す。状態の切り替えは `InputModal.beginRunningState()` / `endRunningState()` に集約する（各分岐で `submitBtn.disabled` を直接触らない）。
- 停止の実体は `RunController`。`plugin.beginRun()` で作って `activeRuns` に登録し、完了・失敗・停止のいずれでも `endRun()` で外す。
- `requestUrl` は中断できないので、**送信済みの1リクエストは最後まで待つ**。止まるのはチャンクの区切り・リトライ待機・モデルのフォールバック切り替えなどのチェックポイント。Pythonスクリプトは子プロセスを `kill()` するので即死する。
- 停止は `AbortedError` で伝える。`callModelWithFallback()` は `AbortedError` を**フォールバック対象にせず**そのまま投げ、`classifyCategory()` も握りつぶさずに再送出する。
- 再生リスト・Kindleは停止時点までの結果を保存する（再生リストは未処理分を「停止したため未処理」として結果一覧に残す）。停止したときはログを読めるようモーダルを閉じない。
- モーダルから走らせる処理は全モードともモーダル側（`beginRunningState()`）が `RunController` を持ち、「■ 停止」で止められる。`executeModalResult()` は controller なしで呼ばれた場合のみ自前で作る。コマンドパレットの **「実行中の清書を停止」**（id: `stop-summarize`）は `stopAllRuns()` で実行中の全ジョブを止める（モーダルを閉じてバックグラウンドで続いている処理もこちらで止める）。
- 停止ボタンを押した時点ではログに「⏹️ 停止中…」だけを出し、ボタンも「⏹️ 停止中…」にする。「停止しました」は処理が実際に止まってから出す（各処理の停止パスが出す。出さずに終わった場合は `endRunningState()` が補う）。押した瞬間に「停止しました」と出さないこと（送信済みのAI通信は応答を待つので、実際にはまだ止まっていない）
- 進捗Notice（`duration: 0`）は `ProgressNotice` で1本にまとめる。個別に `n1`/`n2`/`n3` を作ると途中で例外が出たとき後半のNoticeが消えずに残るため、`new Notice(..., 0)` を直接増やさないこと。

### ドロップダウンの動作
- フォルダー名ドロップダウン: `new Menu()` は使わない。カスタムdiv（position: fixed）で実装。
  - CSSクラス: `.yt-summarizer-custom-dropdown-list`
  - 開閉時に `getBoundingClientRect()` でボタン座標を取得して top/left を動的にセット
  - z-index: 9999、max-height: 300px、overflow-y: auto
- リスト外クリック（document の mousedown）で閉じる
- ボタンテキスト更新は `textContent =` で行う（`setText()` 禁止）
- フォルダー名ドロップダウンはVaultの実フォルダをスキャンして表示する。
  settings.outputFolder 配下のサブフォルダを TFolder でスキャンし、ソートして一覧表示。
  settings.folderNames は後方互換のため残すが、ドロップダウン表示には使わない。
  Vaultでフォルダを削除すると次回モーダルを開いたとき自動的に一覧から消える。
- フォルダー名の `[✎]` ボタン: autoFolderNameをインライン編集可能にする。
  インライン入力欄は keydown Enter と blur の両方で selectedFolderName・autoFolderName を更新して refreshFolderNameButton() を呼ぶ。
  Enterを押さずに清書開始ボタンをクリックしても編集内容が反映される。

### フォルダー名の自動取得（autoFolderName）
- YouTube URL → `fetchChannelName()` でチャンネル名取得（500ms debounce）
- 記事URL → `article_fetcher.py --meta-only` でサイト名取得（500ms debounce）
- 再生リストURL → `get_playlist.py`が動画一覧と一緒に再生リスト名を返し、チャンネル名を取得できない動画の保存先フォールバックとして保持（入力時点ですでに手動選択していた場合はその名前）。取得済み再生リストでは保存先選択を隠し、各動画を動画情報から取得したチャンネル名のフォルダーへ保存する
- 取得した名前を `autoFolderName`（一時）と `selectedFolderName` に即セット
- ドロップダウン先頭にセパレーター付きで表示（Vaultスキャン結果に同名があればスキップ）
- モーダルを閉じると消える（`folderNames` には保存しない）

### カテゴリ分類
- 清書モーダルにはカテゴリ欄を表示しない。
- カテゴリ候補は設定画面の「カテゴリ管理」で追加・編集・削除する。
- 清書保存前に、タイトル・URL・フォルダー名・概要欄・清書本文を使い、既存カテゴリ一覧からAIが1つだけ選ぶ。再生リストでは、その動画の実際の保存先フォルダー名（チャンネル名、取得不能時は再生リスト名）を分類に渡す。
- AI分類が失敗した場合は `未分類` を保存する。
- AIに新しいカテゴリ名を作らせない。
- 分類は清書の中身で決める（チャンネル名・保存先フォルダ・ついでに出てくる単語だけで決めない）。合うカテゴリが無ければ無理に選ばず `未分類` にする（一覧に `未分類` が無くても候補に足して受け付ける）。
- カテゴリ名に「副業」を含むものは、関連リンクを「発信」と同じ `[[MOC-Youtube清書_副業・SNS・マーケティング]]` にする。「活かせること」は副業用の文（必要なスキル・始める手順・時間とお金の管理を分けて整理する／今日できる小さな行動を1つ決める）にする。fact_check は要外部確認。

### タイトルの自動取得
- YouTube URL → 動画タイトルを取得して入力欄にセット（500ms debounce）
- 記事URL → `article_fetcher.py --meta-only` の `title` をセット
- テキスト・ファイル → 空欄（ファイルはClaudeが内容から抽出、なければファイル名）

---

## article_fetcher.py 仕様

### 通常モード
```
python article_fetcher.py "{url}"
stdout: {"title": "...", "siteName": "...", "text": "..."}
stderr: ERROR: ... （エラー時、exit code 1）
```

### メタのみモード
```
python article_fetcher.py --meta-only "{url}"
stdout: {"title": "...", "siteName": "...", "text": ""}
```

- タイムアウト: 10秒 / User-Agent: `Mozilla/5.0`
- JS描画サイト非対応（本文500文字未満でエラー）

### サイト名取得ロジック（優先順）
1. `<meta property="og:site_name">`
2. `<meta name="application-name">`
3. `<title>` を `｜ / - – —` で分割し、先頭・末尾トークンのうち短い方を採用（2026-08修正: 「サイト名｜記事タイトル」「記事タイトル｜サイト名」どちらの並びでも対応するため。以前は末尾固定だったため、サイト名が先頭にある形式で記事タイトル側を誤取得していた）
4. 取れなければ `""`

---

## get_transcript.py 仕様

- `youtube-transcript-api` v1.2.4
- 手動字幕優先、なければ自動字幕
- 数字矛盾: `[⚠️数字矛盾 手動:X 自動:Y]`
- 低信頼度セグメント: `[⚠️不確か:...]`
- ビデオID抽出: URL・短縮URL・IDのみすべて対応
- Webshare Rotating Residentialプロキシ使用（`WebshareProxyConfig`）
- 公開日（`publish_date`）は動画ページのHTMLから取る（`fetch_video_meta()` → `_parse_video_meta()`）。JSON-LD の `datePublished` → `<meta itemprop="datePublished">` → プレーヤー情報の `"publishDate"` → `"uploadDate"` → `<meta itemprop="uploadDate">` の順。取れなければページを1回だけ読み直す（ローテーションプロキシで別のIPになり、同意画面など公開日の無いページが返ることがあるため。2026-12-17〜）

### エラーコード一覧

| code | 原因 |
|---|---|
| `IP_BLOCKED` | YouTubeがIPをブロック |
| `NO_TRANSCRIPT` | 字幕が存在しない |
| `TRANSCRIPTS_DISABLED` | 字幕が無効化されている |
| `VIDEO_UNAVAILABLE` | 動画が非公開・削除・地域制限 |
| `INVALID_VIDEO_ID` | ビデオIDが不正 |
| `NETWORK_ERROR` | ネットワーク接続エラー |
| `UNKNOWN_ERROR` | その他 |

---

## Webshareプロキシ設定

- プラン: Rotating Residential $3.50/月（1GB帯域幅）
- 設定場所: Obsidian設定 → YouTube Summarizer → Webshareプロキシ設定
- Proxy Username / Proxy Password: `https://dashboard.webshare.io/proxy/settings` で確認
- 帯域幅確認: `https://dashboard.webshare.io`
- 月約1,800〜4,000本が1GB以内の目安
- 解約は即時反映（月末まで使いたい場合は更新日直前にキャンセル）

---

## コスト表示

```
✅ 清書完成！
清書モデル: {model}
カテゴリ分類: {model}
今回: {input}in + {output}out tokens
今回: ${cost}（約{円}円）
累計: ${total}（約{円}円）
```

設定画面: 累計入力・出力トークン、累計コスト表示、リセットボタン

---

## よくあるバグと対処

| 症状 | 原因 | 対処 |
|---|---|---|
| プラグインが認識されない | manifest.json に BOM 混入 | BOMなしで再保存 |
| 別プラグインの動作をする | main.js に別ファイルが混入 | 再ビルド後に `claudeApiKey` 確認 |
| 追加後ドロップダウンが開かない | `setText()` でイベントロスト | `textContent =` を使う |
| IP_BLOCKED エラー | YouTubeにIPブロックされている | Webshareプロキシ設定を確認 |
| NETWORK_ERROR エラー | プロキシ認証情報が誤り | Obsidian設定のUsername/Passwordを確認 |
| 字幕が取得できない | youtube-transcript-api バージョン不一致 | `pip show youtube-transcript-api` でv1.2.4確認 |
| 記事本文が空 | JS描画サイト | エラーNotice表示。対応外 |
| ProxyConfigインポートエラー | パッケージ内のパスが変わった | `from youtube_transcript_api.proxies import WebshareProxyConfig` を使う |
| 入力が長すぎます（1分間のトークン上限を超えました） | 動画・テキストが長すぎてAPIのレート制限に抵触（Claude/Gemini/OpenAI共通） | テキストを分割して入力するか短い動画で試す |
| Geminiが選ばれず常にClaudeが使われる | `geminiApiKey`未設定、または`fallbackMode`が期待通りでない | 設定画面でGemini APIキーと優先順位1〜3、フォールバックモードを確認 |
| GPTが選ばれない | `openaiApiKey`未設定 | 設定画面でOpenAI APIキーと優先順位1〜3を確認 |
| 記事の自動フォルダ名(サイト名)に｜が含まれる部分が入らない/記事タイトル側が入ってしまう | `extract_site_name()`が「サイト名｜記事タイトル」の並びを「記事タイトル｜サイト名」と誤認識(2026-08修正済み、`article_fetcher.py`) | 現在は先頭・末尾トークンのうち短い方をサイト名として採用。それでも誤取得する場合はサイト側の`og:site_name`未設定が原因なので手動でフォルダ名を編集 |
| 再生リスト処理後に`Index/受付.md`のエントリが動画本数より少ない | 並列処理中の`appendReceptionEntry()`のread-modify-writeが競合し、後勝ちで上書きされていた（2026-09修正済み） | `tryAppendReceptionEntry()`の`receptionQueue`による直列化が入っているか確認。消えた分は手動で追記 |
| 再生リストのメンバー限定動画が3回リトライしてスキップされる | 一覧の時点で除外していなかった（2026-09-20修正済み） | `get_playlist.py` が `availability == "subscriber_only"` を除外しているか確認。除外されていればモーダルの統計行に `メンバー限定 N本（除外）` と出る |
| 再生リストが100本までしか読み込まれない | yt-dlpが古く、YouTubeの仕様変更で2ページ目以降の継続取得に失敗している。エラーも警告も出さず1ページ目の100件だけを返す（2026-09-09に検知機能を追加） | モーダルに `読込 100/6092本` と警告行が出ていたら `python -m pip install --upgrade yt-dlp` を実行してObsidianを再起動する |
| フォルダー名に含めた半角`\|`が保存後に消える | 半角`\|`はWindowsのファイル/フォルダ名禁止文字のためNTFS上に作成できず、`sanitize()`/`normalizeFolderNameCandidate()`が除去していた | 2026-08〜、半角`\|`は削除ではなく全角`｜`に自動置換されるよう修正済み(他の禁止文字`\ / : * ? " < >`は従来通り削除) |

**実装メモ:** `callAnthropic()`/`callGemini()`/`callOpenAI()` の `catch` ブロックでエラーメッセージに `"rate limit"` または `"tokens per minute"` が含まれる場合、日本語の専用メッセージを Notice で表示する（全モード共通、Gemini側は429/RESOURCE_EXHAUSTED時、OpenAI側は429/rate_limit_exceeded時に明示的に`"rate limit"`を付与）。`callModelWithFallback()`が`fallbackMode:"auto"`の場合、この判定はモデルごとに行われ、失敗した候補は次の優先順位へ回される。

---

## 字幕なし動画のフォールバック（2026-08追加）

- 対象: `TranscriptError`のcodeが`NO_TRANSCRIPT`または`TRANSCRIPTS_DISABLED`の場合（字幕が存在しない・無効化されている動画）
- `geminiApiKey`が設定されている場合のみ発動。未設定なら従来通り「❌ この動画には字幕がありません」のNoticeで終了
- 動作: 文字起こしを使わず、YouTube動画のURLをそのままGemini APIに`fileData.fileUri`として渡し、Geminiに動画（音声・映像）を直接視聴させて清書を生成する（`buildVideoUrlPrompt()` → `callGemini(..., videoUrl)` → `parseSections()`）
- 実装: `YTSummarizerPlugin.summarizeVideoByUrlWithGemini()`。単一URL処理は`runSummarize()`の`NO_TRANSCRIPT`/`TRANSCRIPTS_DISABLED`ケース内、プレイリスト処理は`summarizeSingleVideoForPlaylist()`の`fetchYouTubeData()`失敗時キャッチ内から呼ばれる
- 使用モデル: `getFallbackGeminiModelId()`が`modelPriority`内の最初のGeminiモデルを選ぶ（`modelPriority`にGeminiが無ければ`gemini-3.5-flash-lite`にフォールバック）。Claude/OpenAIへのフォールバックは行わない（この機能はGemini API固有のため）
- タイトル・概要欄・公開日は`fetchVideoMeta()`（`get_transcript.py --meta-only`）から取得。`--meta-only`モードは従来`publish_date`を常に空文字で返していたが、この対応で実際の値を返すよう修正済み
- 保存フォーマット・清書セクション構成・プロンプトの基本ルールは通常のYouTube処理フローと同一。「文字起こし」を「添付された動画」に置き換えた専用プロンプト（`buildVideoUrlPrompt()`）を使う点のみ異なる

---

## 変更履歴

- 2026-12-18: 清書のモーダルのラベル「各ファイルタイトル」を「ファイルタイトル」に変えた（Sho依頼）
- 2026-12-18: ボタンの高さを入力欄の高さにそろえた（Sho依頼）。入力欄は `.yt-summarizer-input` で高さを決めておらず、Obsidian標準の `input[type=text]{height:var(--input-height)}`（1.15.1 では 30px）になっているため、`.yt-summarizer-btn` の `min-height` を 40px から `var(--input-height, 30px)` に変えた（入力欄は変えていない）。保存先のドロップダウンは太字をやめ、Kindleの本のドロップダウンにも同じ枠を付けた（どちらも `styleDropdownButton()`）
- 2026-12-18: 清書のモーダルの保存先の行を直した（Sho依頼）。ラベルを「保存先」から「保存先フォルダ名」に変え、保存先のドロップダウンのボタンに枠が無かったため共通クラス `.yt-summarizer-btn` を付けて他のボタンと同じ見た目にした（左寄せ・折り返しは上書きで残す）。Kindleの本のドロップダウンは変えていない
- 2026-12-18: 清書のモーダルを、警告の有無に関係なく清書が終わっても自動で閉じないようにした（Sho依頼）。成功・失敗・停止のどれでも `endRunningState()` で「閉じる」ボタンを出し、押したときだけ閉じる。`closeAfterSuccess()` は `noteRunSaved()`（ログに「保存しました」と、警告があればその旨を出すだけ）に置き換えた
- 2026-12-17: 同じ両学長の動画の5回目のテストから修正（Sho許可済み）。(1) 見出しが「#### 行動力」と番号なしで、1行要約に3つの名前が入らなかったため、`findEnumeratedNames()` で「3つ」を含む見出しのすぐ下の段の見出しからも名前を取り、タイトル見出しの下に説明文が無いときは `summaryFromEnumeratedHeading()` で見出しから1文を作るようにした。(2) 要点が「副業の種類を決める」などの短い子の箇条書きになっていたため、箇条書きが短い言葉だけの節は説明文の最初の文を使うようにした。(3) 37倍・事業所得・100万円の比較・転職活動が回によって抜けたため、`CLEANUP_KEEP_FIRST` を全モードの指示の冒頭に足した。(4) date が空欄になったため、`get_transcript.py` で `"publishDate"` / `"uploadDate"` からも公開日を取り、取れなければ1回読み直すようにした。(5) 成功するとモーダルが自動で閉じて警告ログが読めなかったため、警告が出たときだけ閉じずに「閉じる」ボタンを出すようにした（※2026-12-18に、警告の有無に関係なく常に閉じず「閉じる」ボタンを出す形へ変更）
- 2026-12-17: 両学長の動画で清書が「…必須のスキルは以下の」で切れて保存された（1行要約も同じ所で切れ、要点は空。出力上限の警告なし）。直前の見出しそろえ等の変更は本文を切らないことを確認したうえで、Geminiの返事の受け取り方の穴を2つ直した（Sho許可済み）。(1) `parts[0]` だけを読んでいたので、本文が複数の parts に分かれると2つ目以降が消えていた → 全部つなぐ（`thought: true` は除く）。(2) `finishReason` が `RECITATION`（ネット上の文章と同じになったため停止）などでも、途中までの本文を成功として保存していた → `STOP`・`MAX_TOKENS` 以外は失敗にし、理由を画面ログに出して次のモデルでやり直す。今回がどちらだったかは、ノートが削除されログも残っていないため確認できていない
- 2026-12-17: 同じ両学長の動画の3回目のテストから修正（Sho許可済み）。(1) 1行要約が「マストスキルは以下の3つである（行動力・…）。」になっていたため、`withEnumeratedNames()` で「以下の3つ／次の3つ」を「行動力・時間管理スキル・簿記スキルの3つ」に書き換えるようにした。(2) AIが「## タイトル / ## 1. 行動力 / ## まとめ」と全部同じ段で書き、`---` の区切り線も入れたため、`normalizeCleanupHeadings()` で区切り線を外し、最初の見出しがタイトルならそのあとの見出しを1段下げてそろえるようにした。(3) 「副業」のカテゴリで「活かせること」が発信向けの文（媒体・ターゲット・導線…）になっていたため、副業用の文を作った（MOCは発信と同じまま）。概要欄はAIが書いていなかったため、このままにした
- 2026-12-17: 同じ両学長の動画を清書し直したテストから追加修正（Sho許可済み）。(1) 要点に「時間管理のポイントは以下の3つである。」が入っていたため、「以下の／次の…」で終わる前置きの行と、すぐ下に子の箇条書きがある親の行を候補から外し、子の項目（「残業をやめる：…」）を使うようにした。(2) 清書に「1年後37倍」「事業所得は避けて通れない」「100人に1人」「最後のアニメの結論」がまだ入らなかったため、全モードの【最終確認】の最後に `CLEANUP_KEEP_CHECK`（数字・比較と分類・例え・結論の4種類を出力前に点検して足す）を追加し、動画の分量指示にも「数字・比較・例え・結論は減らさない」を付けた。(3) `cleanDescriptionSection()` が箇条書きでない概要欄を1つの項目として扱い、宣伝行が1つあると概要欄全体を外していたため、空行とURLの行でも項目を区切るようにした（今回のノートで概要欄が消えた原因がこれかは、AIの元の出力が残っていないため確認できていない）。(4) カテゴリが「副業」になって fact_check が「要外部確認」から「未確認」に変わっていた（`decideFactCheck()` が「副業」を知らなかった）ため、「副業」を要外部確認の語に足した
- 2026-12-17: YouTubeのテスト（両学長「副業に興味がある人は絶対に身に着けておくべき３つのスキル」）から7点を修正（Sho許可済み）。(1) カテゴリ: 副業の動画が「投資」になっていた（一覧に「副業」が無く、チャンネルにも引っ張られた）。分類の指示文に「清書の中身で決める・合うものが無ければ未分類」を足し、`未分類` は一覧に無くても受け付けるようにした。「副業」はShoが設定で追加する。「副業」を含むカテゴリは発信と同じMOC・活かせることにした。(2) 1行要約に「3つのマストスキル」の名前が入っていなかったため、`withEnumeratedNames()` で番号付き見出しの名前を足すようにした（上限を150字に）。(3) 要点で2件目で埋めた分が一番下に回っていたため、清書の見出しの順に並べ直すようにした（ノート自体は Obsidian 再読み込み前の古いコードで作られていた）。(4) 清書で数字の比較・上位1%・1年後37倍・最後のアニメの結論などが消えていたため、`CLEANUP_STYLE_RULES` に「数字の比較・割合・倍率・例え・結論は必ず残す」を足し、削除対象の「脱線した例え話」に「主張を支える例え・比較は残す」と限定を付けた。(5) 概要欄に `<a href>` タグと宣伝・※の注意書きが並んでいたため、指示文をURLの文字列だけ・宣伝は書かないに変え、`cleanDescriptionSection()` で保存時にも整えるようにした。(6) aliases の1件目が【】の消えたファイル名になっていたため元のタイトル（`aliasTitle()`）にし、「Youtube」と「YouTube」の重複を「YouTube」1つにした。(7) url の `&t=34s` を `stripYouTubeTimeParam()` で外すようにした。すでに保存済みのノートは変えていない
- 2026-12-17: テキストモードのテスト（個人開発の講演メモ）から修正（Sho許可済み）。(1) 1行要約が「講演テーマ：…」というラベル行になっていたため、短いラベル＋「：」で始まる行（`isLabelLine()`）を飛ばして最初の普通の文を使うようにした。(2) 要点が5件とも最初の2つの見出しの中から取られ、後半（施策3・うまくいかなかったこと・展望）が入っていなかったため、`deriveKeyPoints()` を見出しごとに1件ずつ取る方式に変えた。「質疑応答」の節も候補から外し、1行要約と同じ文は要点にしない。`stripDescriptionSection()` は任意の段の見出しで節を外せる `stripSectionsByHeading()` に置き換えた
- 2026-12-17: ノート形式を2点修正（Sho許可済み）。(1) 関連リンク: テキストモードの商店街の報告に `MOC-Youtube清書` `MOC-Youtube清書_副業・SNS・マーケティング` `MOC-比較_副業・SNS収益化比較` が入っていた。MOCは `Youtube清書` のYouTube動画だけの一覧なので、YouTube以外のノートには入れず空欄にした。比較MOCはカテゴリ名の部分一致（例: 投資→新NISA・S&P500比較）で全ノートに固定で入り、内容と関係ないものが付くため `getCompareMoc()` ごと削除した（`03 Theme/{カテゴリ}` から辿れる）。あわせてYouTubeの「活かせること」の「比較MOC」を「MOC」にした。(2) 見出しの段: 清書本文の `## 概要` などがノートの `## 清書` と同じ段になっていたため、`demoteCleanupHeadings()` で1段下げた（YouTube・記事・テキスト・ファイル共通。Kindleは別形式のため対象外）。すでに保存済みのノートは変えていない
- 2026-12-17: ボタンの見た目を共通クラス `.yt-summarizer-btn` 1つにまとめた。形・大きさ・上下左右の中央ぞろえ（`display:flex`、高さ`auto`・最小40px。※2026-12-18から最小の高さは入力欄と同じ `var(--input-height, 30px)`）・角丸・太字はこのクラスだけで決め、ボタンごとに変えるのは文字と色（`is-primary` 青 / `is-danger` 赤 / `is-success` 緑 / なしはグレー、横幅いっぱいは `is-wide`）だけ。ホバー・フォーカス・押下で見た目は変えない。対象は清書開始・停止・入力方法の切替（選択中は `is-active` で枠が青）・＋・✎・▼・ログをコピー・追加欄の保存/×・閉じる・URLをまとめてコピー・設定画面の追加/編集/保存/キャンセル/削除。添付画像の×、設定画面のリセットは対象外（保存先・Kindleの本のドロップダウンは2026-12-18から対象。太字にはしない）。`styleIconActionButton()` と旧クラス（`.yt-summarizer-stop-btn` / `-submit-btn` / `-edit-btn` / `-cat-list-edit` / `-cat-list-del` / `-cat-add-btn` / `-add-save-btn` / `-result-copy-btn` など）は削除。ボタンを表示し直すときは `style.display = ""` に戻す（`"block"` にすると flex の中央そろえが消える）
- 2026-12-16: YouTubeのテスト結果から修正。(1) 要点が「## 概要欄」の注意書き（投資判断はご自身の責任で 等）になっていたため、`stripDescriptionSection()` で概要欄の節を要点・1行要約の候補から外した。段落は空行と見出しで区切り、各段落の最初の1文を使う（コードブロックの中は使わない）。(2) 1行要約に3文入り120字で途中切れしていたため、`firstSentence()` で最初の1文だけにした。(3) 停止ボタンが最初は赤くなかった（Obsidian標準の `button:not(.clickable-icon)` の指定に負け、hover時だけ赤くなっていた）ため、`styles.css` で `.yt-summarizer-modal button.yt-summarizer-stop-btn` と強く指定し、ホバー・フォーカス・押下時も色や効果が変わらないようにした（ホバー時の処理なし）。(4) 停止ボタンの文字が上下中央でなかった（表示時に `display: block` で flex が消え、Obsidianの固定の高さと上下paddingで文字がずれていた）ため、`display: flex` で出し、高さを `auto`（最小40px）にした
- 2026-12-16: TypeScript（`typescript` のみ、devDependencies）と `tsconfig.json` を追加し、`npm run typecheck`（`tsc --noEmit -p .`）で型チェックできるようにした。動きを変えない型の直しを3か所（`cancellableRequest()` の `unregister` の型、`settings`/`receptionQueue` の `!`、画像の `mediaType` の確認）。続けて `@types/node`（devDependencies）を入れ、`tsconfig.json` の `types` に `node` を指定して、型エラーは0件になった
- 2026-12-16: (1) YouTubeの公開日が取れないとき、ノートの `date:` 欄に「動画公開日不明」と入っていたのを空欄にした（`saveNote()`/`saveNoteForPlaylist()`。受付.md の一覧には従来どおり「動画公開日不明」と書く）。(2) 記事・テキストの分割清書で各回の末尾に出た `## 質疑応答` を `joinCleanupParts()` で1つにまとめ、ノートの最後にだけ置くようにした
- 2026-12-16: 清書ノートの不具合をまとめて修正。(1) `parseSections()` が清書本文の先頭にある `## 見出し` を毎回消していた（最初のまとまりの見出しが無いノートになっていた）。外すのは先頭の `# タイトル` の繰り返しと `## 清書` だけにした。(2) `deriveOneLineSummary()` が見出しの行を1行要約にしていたため、見出し・コードブロック・表の行を候補から外した。(3) テキスト・ファイルモードで出力が上限で切れたときの警告が画面ログに出ていなかったのを直した（`notifyCleanupTruncated(logCallback)`）。テキストモードにも分割清書の進み具合（`📏 …回に分けて清書します` / `🤖 清書中 i/n`）を出すようにした。(4) 再生リストで動画タイトルが禁止文字だけのとき、ファイル名が空（`.md`）になっていたのを `video_{日付}` にした。プロンプト・保存フォーマットの項目は不変
- 2026-12-16: 清書ノートの3つの問題を修正（Sho許可済み）。(1) `deriveKeyPoints()` の「要点」が見出しだけになっていたため、見出しを候補から外し、数字の入った箇条書きを優先するようにした。(2) テキスト・記事・ファイルにもYouTube用の定型3行が入っていたため、`sourceType` がYouTube以外のときは見出しを「この内容から活かせること」にし中身を空欄にした。(3) テキスト等で質疑応答が消えていたため、`CLEANUP_QA_WRITTEN`（質疑応答は末尾に `## 質疑応答` として短く残す）を記事・テキスト・ファイルの指示文に追加。CLAUDE.md の「ノート保存フォーマット」を実際のコードに合わせて書き直した
- 2026-12-15: (1) `callModelWithFallback()` で、APIキー未設定のスキップが本当の失敗理由を上書きしていた問題を修正。エラー文にHTTPステータス、Geminiの `finishReason`/`blockReason`、JSON解析失敗時のHTTPステータスを入れた。(2) テキスト・ファイルモードも失敗・停止時にモーダルを閉じず入力を残すようにした（URLモードと同じ `doneCallback` 方式。`saveTextNote()`/`savePdfNote()` が保存先パスを返す）。(3) 失敗時Noticeを `buildErrorNotice()` に一本化し、回数制限（429）でも「入力が長すぎます」と出ていた問題を修正。(4) ログ欄の色をテーマ変数にし、行に時刻と `.is-error`/`.is-warn` を付けた。(5) 停止ボタンを押した瞬間に「停止しました」と出ていたのを「停止中…」→実際に止まってから「停止しました」に変更。プロンプト・`parseSections()`・保存フォーマットは不変
- 2026-12-15: モデル呼び出しの失敗理由（モデル名・エラー要点、秘密の値は伏せ字）と次モデルへの切り替えを清書中の画面ログにも出すようにした（`callModelWithFallback()` に `logCallback` 引数、`redactSecrets()`/`summarizeErrorForLog()` を追加。テキスト・ファイル添付モードとカテゴリ分類にも `logCallback` を通した）。CLAUDE.md の旧 `gemini-2.5-flash` 表記を `gemini-3.5-flash-lite` に更新
- 2026-10-18: 再生リスト動画の保存先を他のYouTube動画と同じチャンネル名フォルダーに統一。カテゴリ分類にも実際の保存先名を渡し、再生リスト取得後は誤解を招く手動保存先の行を隠してチャンネル別保存を表示。標準ビルドでNode組み込みの`https`を外部扱いにし、`main.js`を更新できるようにした。
- 2026-09-20: **`MODEL_PRICING` の Claude Haiku 4.5 の単価を実際の料金に修正した。** `claude-haiku-4-5-20251001` を input $0.8/1M・output $4/1M としていたが、現行の公式料金は input $1.0/1M・output $5.0/1M（旧Haiku 3.5の$0.8/$4を引きずっていた）。Haiku で清書した分のコストが約25%過小計上されていた（`calcCostUsd()` が今回分・累計の両方に使うため、`data.json` の `totalCostUsd` に記録済みの過去分はそのまま。必要なら設定画面の累計リセットで作り直す）。料金定数以外は不変。
- 2026-09-20: **再生リスト結果モーダルの失敗一覧を「URL一括コピー＋理由のみ」に変更した。** 従来は失敗した動画ごとにカード（動画タイトル＋URL入力欄＋コピーボタン＋理由）を並べていたため、失敗が多いと1本ずつコピーする必要があり、タイトルの情報量も再試行の役に立っていなかった。失敗URLを改行区切りでまとめた読み取り専用テキストエリア（`.yt-summarizer-result-url-area`、最大10行・縦リサイズ可）と`URLをまとめてコピー（N件）`ボタン（`.yt-summarizer-result-copy-all-btn`）に置き換え、動画タイトルの表示は廃止して理由だけを出すようにした。理由は同一文言でまとめて `理由: 〜 ×N件` と表示する（`.yt-summarizer-result-reason-list`）。あわせて失敗理由が空文字のときに `（3回リトライ済み）` だけになっていたのを直し、`不明なエラーが発生しました（3回リトライ済み）` と出るようにした（`runPlaylistSummarize()` の `results.push`）。クリップボードAPIが失敗したときはテキストエリアを選択状態にして手動コピーへ逃がす。旧CSS（`.yt-summarizer-result-failed-title` / `-url-row` / `-url-input`）は未使用になったため削除。再生リストの処理フロー・リトライ回数・プロンプト・パース・保存フォーマットは不変。
- 2026-09-20: **メンバー限定動画を再生リスト取得の時点で除外するようにした。** 従来はメンバー限定動画も一覧に含まれ、字幕も動画本体も取れないまま3回リトライして `⛔ スキップ：3回失敗しました` になっていた（1本あたり待機込みで約6秒＋字幕なし扱いでGeminiフォールバックを無駄打ちする可能性）。`get_playlist.py` がフラット取得エントリの `availability` を見て `subscriber_only` を除外し、除外本数を `membersOnlyCount` としてメタ行で返すようにした。あわせて非公開・Premium限定（`private` / `premium_only`）も `unavailableCount` として除外する。`callPlaylistScript()` の戻り値・`PlaylistStats`・モーダルの統計行に除外本数を通し、取得漏れ警告の判定を「読込件数＋除外件数」に修正した（除外分を足さないとメンバー限定を含む再生リストで毎回yt-dlp更新警告が誤発生するため）。単一動画URL・記事・テキスト・ファイル・Kindleの各フロー、プロンプト・パース・保存フォーマットは不変。
- 2026-09-19: **清書処理を途中で止められるようにした。** 従来は開始すると中断手段が無く（ボタンが `処理中...` で無効になるだけ、`Esc` でモーダルを閉じても処理はバックグラウンドで継続）、止めるにはObsidian自体のリロードしかなかった。`RunController`（`abort()` / `throwIfAborted()` / 中断可能な `sleep()` / 子プロセスの `kill()`）と `AbortedError` を追加し、モーダルに「■ 停止」ボタン、コマンドパレットに「実行中の清書を停止」（`stop-summarize`）を新設。`callModelWithFallback()` / `classifyCategory()` / 各 `*WithModel()` のチャンクループ / 再生リストのワーカーとリトライ待機 / Kindleのチャンクループに停止チェックを入れ、`execFileAsync`（`promisify(execFile)`）を子プロセスを保持する `execFileText()` に置き換えた。`requestUrl` は中断できないため送信済みの1リクエストは待つ。再生リスト・Kindleは停止時点までの結果を保存する。あわせて進捗Noticeを `ProgressNotice` に一本化し、清書中・分類中に例外が出ると `n2`/`n3` のNoticeが消えずに残っていた不具合を修正した。4処理フローの「プロンプト構築 → API呼び出し → `parseSections()`」の外形・プロンプト・パース・保存フォーマットは不変。
- 2026-09-09: **再生リストが100本までしか取得できていなかった問題を修正。** 原因はプラグイン側ではなく yt-dlp 2026.3.17 で、YouTubeの仕様変更により再生リストの2ページ目以降の継続取得に失敗し、エラーも警告も出さずに1ページ目の100件だけを返していた（`playlist_count` は6092と正しく認識した上で100件しか返さない。`extract_flat` の値変更・`playlistend` 指定・`ignoreerrors:False` のいずれでも回避不可）。yt-dlp を 2026.8.19 に更新して解消（6092本全件を23.6秒で取得、stdoutは732KBで `maxBuffer: 5MB` に収まる）。**`ensure_ytdlp()` は import 失敗時にしかインストールしないため、一度入ったyt-dlpは自動では上がらない。同じ劣化は再発する。** 再発時に気づけるよう、`get_playlist.py` が再生リストの申告総本数を `{"playlistTitle": "...", "playlistCount": N}` として先頭行に出力し、`callPlaylistScript()` の戻り値に `playlistCount` を追加、`PlaylistStats.total` に保持して、取得件数が総本数に届かない場合はモーダルの統計を `読込 100/6092本` 表示に切り替えたうえで警告行（`.yt-summarizer-playlist-warning`）を出すようにした。非公開・削除された動画を含む再生リストでは取得件数が総本数を下回るのが正常なため、**処理はブロックせず警告表示にとどめている**（ハードエラーにすると通常の再生リストで誤検知するため）。単一動画URLの出力形式・処理フロー・プロンプト・パース・保存フォーマットは不変。
- 2026-09-07: **清書が「全文文字起こしの整形」になっていた問題を修正。** 原因は2つで、(1) プロンプトの削除対象が「話し言葉・フィラー・脱線した例え話・繰り返し・冗長な表現」の5つだけで、**前置き・挨拶・チャンネル登録誘導・宣伝が削除対象に入っておらず**、分量の目標も無かったこと、(2) `COMMON_RULES` の「文字起こしの表現をそのまま使うこと」×2 と `OUTPUT_LANGUAGE_RULE` の「そのまま清書すること」が限定なしで効いていて、削除指示と綱引きになっていたこと。対応として `CLEANUP_REMOVAL_SPOKEN` / `CLEANUP_REMOVAL_WRITTEN` / `CLEANUP_STYLE_RULES` / `CLEANUP_LENGTH_SPOKEN` / `CLEANUP_LENGTH_WRITTEN` を新設し、動画・記事・テキスト・ファイルの4フローの `cleanupSpec` を全面的に書き直したうえで、「そのまま」に限定句を付けた（プロンプトルール7・8）。処理フロー・セクション名・`parseSections()`・保存フォーマットは不変。
- 2026-09-07: **長い素材が無警告で途中まで保存されていた問題を修正。** (1) 入力側: `buildVideoPrompt()` / `buildArticlePrompt()` / `buildTextPrompt()` の `substring(0, 30000)` を廃止し、`chunkLongText()`（`CLEANUP_CHUNK_CHARS = 12000` 文字、文の切れ目で分割）でチャンク化して、`summarizeVideoWithModel()` / `summarizeArticleWithModel()` / `summarizeTextWithModel()` がチャンクごとにAPIを呼び結果を連結する方式にした（Kindleと同じ方式）。2番目以降のチャンクには `buildChunkPartNote()` が「前後の範囲に触れない・導入とまとめを書かない」注意を入れる。`## 概要欄` セクションは最後のチャンクでのみ生成する。(2) 出力側: 出力上限を `8000` から `CLEANUP_MAX_TOKENS = 16000` に引き上げ、`LlmCallResult.truncated`（Anthropic `stop_reason==="max_tokens"` / Gemini `finishReason==="MAX_TOKENS"` / OpenAI `status==="incomplete"`）を追加。上限で切れた場合は `notifyCleanupTruncated()` がNoticeとログに警告を出す。従来は9,000字前後で無警告に切れていた。進捗ログのため `summarizeVideoWithModel()` / `summarizeArticleWithModel()` / `summarizeSingleVideoForPlaylist()` に `logCallback` を追加した。
- 2026-09: 再生リストの同時処理数を設定画面から1〜4本で変更できるようにした（`settings.playlistConcurrency`、既定2。旧`Math.min(2, n)`ハードコードを廃止）。あわせて並列度を上げても安全に回るよう2点を修正: (1)`Index/受付.md`への追記を`receptionQueue`で直列化し、並列完了時に追記が上書きで消えるレースを解消、(2)再生リストのリトライ待ちを1秒固定から指数バックオフ+ジッター（通常2秒→4秒、レート制限15秒→30秒、上限60秒）に変更。さらに優先順位1以外のモデルで清書された場合に`⚠️ フォールバック：{モデル名}`をログに出すようにした（単価上昇の検知用）。処理フロー・プロンプト・パース・保存フォーマットは不変。
- 2026-09: 保存先の行のレイアウトを修正。長い保存先名でドロップダウンボタンが横に伸び、`＋`/`✎`が次の行に折り返してしまっていた。行を `flex-wrap: nowrap` にし、ボタン側を折り返し可（`white-space:normal` / `overflow-wrap:anywhere` / `height:auto`）にして、保存先名は複数行で全文表示・`＋`/`✎`は常に名前の右隣に固定されるようにした。
- 2026-09: 単一URL（YouTube動画・記事）でも再生リストと同じ処理ログを出すよう変更。従来は清書開始と同時にモーダルを閉じてNoticeだけで進捗を出していたが、URLモードではモーダルを開いたまま`yt-summarizer-log-area` にログを流し、完了時に`doneCallback`でモーダルを閉じる（失敗時はボタンを「清書開始 ▶」に戻して再実行可能）。`ModalResult`に`logCallback`/`doneCallback`を追加し、`runSummarize()`と`summarizeArticle()`が受け取る。ログ形式は再生リストに合わせた `[1/1] 処理開始：` / `[1/1] ✅ 完了：` / `[1/1] ❌ 失敗：`。併せて`saveNote()`/`saveArticleNote()`が保存先パスを返すようにした（`saveNoteForPlaylist()`と同じ）。テキスト・ファイル・Kindleモードの挙動は変更なし（※テキスト・ファイルは2026-12-15に同じ方式へ変更）。4処理フローの「プロンプト構築 → API呼び出し → `parseSections()`」の外形は不変。
- 2026-08: Gemini優先 + 3段階フォールバック機能を追加。`geminiApiKey`/`modelPriority`/`fallbackMode`を新設し、旧`model`単一選択を置き換え。API呼び出しを`callAnthropic()`/`callGemini()`/`callModelWithFallback()`に共通化（4処理フローの外形・プロンプト・パースロジックは不変）。この変更に伴い、旧CLAUDE.mdの「DEFAULT_SETTINGS構造・モデル料金定数は絶対にいじらない」ルールをユーザー承認のうえ解除し、本ファイルを新構成に合わせて更新した。
- 2026-08: OpenAI(GPT-5.6ファミリー: sol/terra/luna)を3つ目のプロバイダとして追加。`openaiApiKey`を新設し、`callOpenAI()`(Responses API `/v1/responses`使用)を実装、`callModelWithFallback()`の分岐に組み込み。優先順位1〜3の選択肢にGPT-5.6系3モデルが追加され、Gemini/Claude/OpenAIを自由に混在・並び替え可能。
- 2026-08: `article_fetcher.py`の`extract_site_name()`を修正。「サイト名｜記事タイトル」の並び(サイト名が先頭)で記事タイトル側を誤ってサイト名として返していたバグを修正し、先頭・末尾トークンのうち短い方を採用するよう変更。
- 2026-08: フォルダー名・タイトルのサニタイズ処理(`sanitize()`各所・`normalizeFolderNameCandidate()`)を修正。半角`|`はWindows禁止文字のため従来は削除していたが、YouTubeチャンネル名などで意味が失われるため、削除ではなく全角`｜`に自動置換するよう変更。
- 2026-08: 再生リストのフォルダー名自動取得に対応。`get_playlist.py`がプレイリスト抽出時に`info.get("title")`(再生リスト名)を`{"playlistTitle": "..."}`行として先頭に出力するよう変更し、`callPlaylistScript()`の戻り値を`Array<{url,title}>`から`{items, playlistTitle}`に変更。`fetchPlaylistUrls()`が単一動画URL・記事URLと同様に`autoFolderName`/`selectedFolderName`へ即セットする。
- 2026-08: 入力方法タブに4つ目の「Kindle」を追加。`Source/Obsidian/Kindle` のハイライトノートをドロップダウンで選び、`Source/Obsidian/Kindle清書/{書名}_清書版.md` に保存する。既存のKindle清書ノートに合わせてfrontmatterなし・`## 見出し`＋`---`区切りの形式で出力し、カテゴリ分類と受付追記は行わない。長い本は9000文字ごとに分割してAIを複数回呼び、結果を1ファイルに結合する（チャンクごとに3回リトライ、失敗分はスキップして続行）。`settings.outputFolder`・保存先ドロップダウンは変更していない。
- 2026-08: 清書モーダルからカテゴリ欄を削除。カテゴリ候補は設定画面で管理し、清書保存前にAIが既存カテゴリ一覧から1つだけ分類する。分類失敗時は`未分類`を保存する。
