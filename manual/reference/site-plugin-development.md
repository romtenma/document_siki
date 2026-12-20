---
title: サイトプラグインを作る
description: 外部サイトに対応するサイトプラグインと5ch/BBSPINK向けパッチプラグインの作り方、SDK・API仕様、テスト、Sikiでの確認、公開手順を説明します。
---

# サイトプラグインを作る

Sikiの**サイトプラグイン**を作成すると、内蔵していない掲示板や外部サイトの閲覧・BBSMenu供給・書き込み機能を追加できます。また、5ch・BBSPINKの通信箇所だけを差し替える**パッチプラグイン**も同じSDKで作成できます。

::: warning セキュリティと配布時の注意
サイトプラグインは Siki 本体と同じ権限で動作し、ファイルやネットワークにアクセスできます。配布するときは、通信先や送信項目などプラグインの動作を `README.md` に明記してください。
:::

## 必要な環境と公開リソース {#prerequisites}

- **Node.js 20 以降**
- **Siki**（`apiVersion: 1` 対応版。高い `siki.apiLevel` を使う場合はその level に対応した版）
- **SDK**：npm の [`@romtenma/siki-site-plugin-sdk`](https://www.npmjs.com/package/@romtenma/siki-site-plugin-sdk)（型定義、テスト用ヘルパー、検証・ZIP作成コマンド `siki-site`）
- **登録一覧と審査手順**：[sikiapp/siki-site-plugins](https://github.com/sikiapp/siki-site-plugins)
- **既存の公式サイトプラグイン実装例**：[github.com/sikiapp](https://github.com/sikiapp) 配下の各 `siki-site-*` リポジトリ（例：`siki-site-machi`、`siki-site-bakusai`、`siki-site-girlschannel`、`siki-site-2chan` など）

## プロジェクトの最小構成 {#setup}

プラグインは `package.json` と、1ファイルにバンドルした CommonJS（既定は `dist/index.js`、`platform: node`、`format: cjs`）で構成します。`electron` や Siki 本体の内部モジュールには依存できません。

```text
siki-site-example/
├─ package.json
├─ tsconfig.json
├─ src/
│  └─ index.ts
├─ test/
│  └─ plugin.test.ts
├─ README.md
└─ LICENSE
```

### 1. 依存パッケージの導入

```sh
npm init -y
npm install --save-dev @romtenma/siki-site-plugin-sdk esbuild tsx typescript @types/node
```

### 2. `package.json` の設定

```json
{
  "name": "siki-site-example",
  "version": "0.1.0",
  "description": "Siki site plugin for example.com",
  "private": true,
  "main": "dist/index.js",
  "license": "MIT",
  "siki": {
    "type": "site",
    "id": "example",
    "apiVersion": 1,
    "apiLevel": 2,
    "title": "Example BBS",
    "description": "example.com の掲示板とスレッドを閲覧する",
    "domains": ["example.com"],
    "homepage": "https://example.com/",
    "repository": "https://github.com/owner/siki-site-example"
  },
  "scripts": {
    "build": "esbuild src/index.ts --bundle --platform=node --format=cjs --target=node20 --outfile=dist/index.js",
    "typecheck": "tsc --noEmit",
    "test": "node --import tsx --test \"test/**/*.test.ts\"",
    "validate": "npm run build && siki-site validate",
    "pack": "npm run build && siki-site pack"
  }
}
```

### 3. `tsconfig.json` の例

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM"],
    "module": "Node16",
    "moduleResolution": "Node16",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "noEmit": true,
    "types": ["node"]
  },
  "include": ["src", "test"]
}
```

### 4. `src/index.ts` の最小例

```ts
import type {
  BoardRef, SiteContext, SitePlugin, SiteRef, ThreadFetchOptions, ThreadPage, ThreadRef, ThreadRow,
} from '@romtenma/siki-site-plugin-sdk'

const HOST = 'example.com'

const plugin: SitePlugin = {
  resolveUrl(url: URL): SiteRef | null {
    if (url.hostname !== HOST) return null
    const t = url.pathname.match(/^\/([a-z0-9_]+)\/(\d+)\/?$/i)
    if (t) return { type: 'thread', host: HOST, board: t[1], threadkey: t[2] }
    const b = url.pathname.match(/^\/([a-z0-9_]+)\/?$/i)
    if (b) return { type: 'board', host: HOST, board: b[1] }
    return null
  },

  buildUrl(ref: SiteRef): string {
    return ref.type === 'board'
      ? `https://${HOST}/${ref.board}/`
      : `https://${HOST}/${ref.board}/${ref.threadkey}/`
  },

  async getThreadList(ref: BoardRef, ctx: SiteContext): Promise<ThreadRow[]> {
    const res = await ctx.fetch(this.buildUrl(ref))
    if (res.status === 404) throw ctx.errors.notFound()
    if (res.status !== 200) throw new Error(`HTTP ${res.status}`)
    // HTMLを解析して ThreadRow[] を返す
    return []
  },

  async getThread(ref: ThreadRef, opts: ThreadFetchOptions, ctx: SiteContext): Promise<ThreadPage> {
    const res = await ctx.fetch(this.buildUrl(ref))
    if (res.status === 404) throw ctx.errors.notFound()
    if (res.status !== 200) throw new Error(`HTTP ${res.status}`)
    // HTMLを解析して ThreadPage を返す
    return { posts: [] }
  },
}

export default plugin
```

::: tip SDKのインポート方法
`@romtenma/siki-site-plugin-sdk` のルート入口からは `import type` で型だけを読み込んでください。値（`defineSitePlugin` 等）をルート入口から読み込むと、SDK 全体（登録一覧・ZIP 処理・`tldts` 等）が `dist/index.js` に同梱されます。ランタイムで使う補助部品は専用のサブパス（`/numbering`、`/anchor`、`/bbs2ch`）から読み込みます。
:::

## Manifest（`package.json` の `siki` 項目） {#manifest}

### 基本項目

| 項目 | 必須 | 内容 |
| --- | --- | --- |
| `siki.type` | 必須 | `"site"`（サイト対応プラグイン）または `"patch"`（パッチプラグイン） |
| `siki.id` | 必須 | 英小文字・数字・`-`・`_` の 2〜40 文字（`^[a-z0-9][a-z0-9_-]{1,39}$`）。`siki` で始まる ID や内蔵サイトと重複する ID は不可 |
| `siki.apiVersion` | 必須 | 破壊的変更時に上がる API 版。現行は `1` |
| `siki.apiLevel` | 任意 | 後方互換の追加機能ごとに上がるレベル（省略時は `1`）。下の互換性表を参照 |
| `siki.title` | 必須 | 設定画面や BBSMenu サイト名として表示する名称 |
| `siki.description` | 任意 | プラグイン一覧や詳細に表示する説明 |
| `siki.domains` | 必須 | 対応するドメインの配列（1件以上）。先頭が主ドメイン。サブドメインも含む |
| `siki.homepage` / `siki.repository` | 任意 | http(s) URL。登録一覧へ載せる場合は `repository` に GitHub URL を指定 |
| `siki.http2` | 任意 | `false` を指定すると、そのプラグインの `ctx.fetch` / `ctx.send` をすべて HTTP/1.1 に固定する |

### `apiVersion` と `apiLevel` の対応 {#api-level}

SDK のバージョンは `<apiVersion>.<apiLevel>.<修正>`（例：`1.3.0` は `apiVersion: 1`、`apiLevel: 3`）です。後から追加された機能を使う場合は、対応する `siki.apiLevel` を宣言します。Siki 本体の対応レベルが足りない場合、そのプラグインは読み込まれず「新しい Siki が必要」と表示されます。

| `apiLevel` | 追加された主な機能 |
| --- | --- |
| `1`（既定） | 基本の閲覧 API（`resolveUrl` / `buildUrl` / `getBoardInfo` / `getThreadList` / `getThread` / `getArchive`）、一覧の続き読込、スレッド部分取得・窓、ログイン、書き込み・評価・独自操作、パッチプラグイン |
| `2` | BBSMenu 供給（`siki.bbsmenu` 宣言および `SitePlugin.getBoards(ctx)`。どちらも `siki-site validate` が `siki.apiLevel: 2` 以上を要求します） |
| `3` | `PostContext.getCookie(url, name)`（非 HttpOnly Cookie の取得。Double Submit Cookie 方式の CSRF ヘッダ向け） |

実行中の Siki の対応レベルは `ctx.hostApiLevel` で確認できます。古い Siki でも動作させつつ新機能を任意利用したい場合は、`siki.apiLevel` を上げずに `ctx.hostApiLevel` で分岐してください。

### 任意項目（`type: "site"`） {#manifest-optional}

- **`siki.bbsmenu`**（`apiLevel: 2`）：サイトの `bbsmenu.html` / `bbsmenu.json` の http(s) URL（文字列または最大4件の配列）。BBSMenu 更新時に自動で取得対象に含めます。
- **`siki.login`**：閲覧や書き込みにログインが必要なサイトのログインページ定義（1〜4件）。
  - `label`（1〜40文字）、`url`（`siki.domains` または同一登録可能ドメインの https URL）、任意の `cookie`（ログイン判定用 Cookie 名）と `cookieValue`（値の正規表現、最大200文字）。
  - スレッドのログインメニューに表示され、Siki 内蔵ブラウザでログインした Cookie が `ctx.fetch` / `ctx.send` に適用されます。
- **`siki.post`**：書き込み機能の宣言。宣言と実装関数（`post.reply` 等）が一致しない場合、Siki は書き込みのみを無効化します（`siki-site validate` ではエラーになります）。
  - `reply`: レス投稿（`boolean`）
  - `createThread`: 新規スレッド作成（`boolean`）
  - `files`: 画像・動画添付 `{ types, maxBytes }`（`types` は `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `video/webm`, `video/mp4` から選択、`maxBytes` は最大 100MiB）
  - `deletePassword`: 削除キー入力欄の表示（`reply` または `createThread` が必要）
  - `drawing`: お絵描きキャンバス `{ width, height }`（各 16〜2000px、PNG が `draft.drawing` に渡る）
  - `quote`: 返信・引用時の挿入書式 `{ reply, line? }`（各20文字以内・1行。`reply` は `{num}` または `{postId}` を1つ含む。既定は `>>n` と `> `）
  - `votes`: レス評価ボタン（`['up']` / `['down']` / `['up', 'down']`）
  - `actions`: レスメニューの独自操作（最大8件。`id`, `label`（20文字以内）, 任意で `confirm`（200文字以内）と `deletePassword`）
  - `waitSeconds`: 連続投稿の待機秒数（0〜3600の整数）
- **`siki.thread`**：スレッドの読み込み・表示挙動の指定。
  - `partial: true`: 長いスレッドの部分取得を有効化（[部分取得と窓](#partial-and-window)）
  - `window: { size, step }`: `partial: true` と併用し、最新一定件数のみ保持（`size`: 500〜20000、`step`: 100〜`size`）
  - `slip: true`: 2ch 式の名前欄 slip（`名前</b> (ﾜｯﾁｮｲ xxxx-yyyy)<b>`）を分解して `bbsslip` として扱う
  - `numberAnchors: false`: 本文の `>>n` を自動アンカー化しない（独自アンカーを使うサイト向け）
  - `numberFrom: 0`: 表示上の先頭レス番号を `0` にする（[レス番号と `numberFrom`](#post-numbering) を参照）
  - `markup: "discord"`: 本文の `||ネタバレ||`、`**太字**`、`__下線__`、`*斜体*`、`~~取り消し線~~` を装飾表示する

## 閲覧 API（`SitePlugin`） {#reading-api}

`src/index.ts` で `SitePlugin` 型のオブジェクトを `export default` します。

| メソッド | 必須 | 役割 |
| --- | --- | --- |
| `resolveUrl(url, ctx)` | 必須 | `URL` を板 `{ type: 'board', host, board }` またはスレッド `{ type: 'thread', host, board, threadkey, res?, postId? }` に変換。対象外は `null`（Promise 可） |
| `buildUrl(ref)` | 必須 | `resolveUrl` の逆変換。板・スレッド（およびレス）の URL を返す |
| `getBoardInfo(ref, ctx)` | 任意 | 板名 `title`、名無し `noname`、スレッド上限 `threadLimit` を返す |
| `getThreadList(ref, ctx, opts)` | 必須 | `ThreadRow[]` または続き付き `{ threads, next? }` を返す |
| `getThread(ref, opts, ctx)` | 必須 | `ThreadPage`（`posts`、`title?`、`total?` 等）を返す |
| `getArchive(ref, page, ctx)` | 任意 | 過去ログ倉庫の一覧 `{ page?, ranges, threads }` を返す（初回は `page = 0`） |
| `getBoards(ctx)` | 任意 | `apiLevel: 2`。BBSMenu 用の `{ category, boards: [{ title, url }] }[]` を返す |

### キーの制約

- `board`（フォルダ名に使用）：`/^[A-Za-z0-9_.-]{1,128}$/`（`.` / `..` 不可）
- `threadkey`（ファイル名に使用）：`/^(?:[A-Za-z0-9_.!~'()-]|%[0-9A-Fa-f]{2})+$/`、1〜200文字（`.` / `..` 不可）
- `postId`（レス固有 ID）：`/^[A-Za-z0-9_.+/=-]{1,128}$/`（`.` / `..` 不可）
- `host`：`siki.domains` のいずれか、またはそのサブドメインであること

### スレッド一覧（`ThreadRow`）と続き読込 {#thread-list}

`ThreadRow` の必須項目は `threadkey`、`title`（プレーンテキスト）、`resCount` です。任意で `createdAt`（ミリ秒、勢い計算に使用）、`updatedAt`（ミリ秒）、`speed`、`url`（別サイトを指す場合）、`author`、`boardName`、`thumbnail` を指定できます。

複数ページに分かれた板一覧に対応するには、`getThreadList` から `{ threads, next }` を返します。`next`（1〜1000文字の文字列）があると Siki は一覧末尾に「続きを読む」を表示し、押されたときに `opts.cursor` へ前回の `next` を渡して再度呼び出します。最終ページでは `next` を省略します。

### レス（`Post`）と `ThreadPage` {#post-format}

- **`num`**：1 から始まる整数。差分取得時は返した番号だけを上書きし、返さない番号は保存済みレスを維持します。
- **`name` / `body`**：HTML 形式。改行は `<br>` で表します（生の改行は除去されます）。トリップは `名前 </b>◆trip<b>` の形式で書くと Siki のトリップとして扱われます。
- **`postedAt` / `dateText`**：`postedAt`（ミリ秒）または表示用文字列 `dateText` を設定します。
- **`id` / `host` / `subject` / `deleted` / `isolated` / `level` / `postId` / `votes`**：
  - `id` は `ID:` を除いた文字列。
  - `host` に `.` や `:` が含まれると、書き込み時に「IPが表示されるスレッドです」と警告が出ます。
  - `deleted: true` は消滅・削除済みレス、`isolated: true` は削除依頼等で隔離されたレス（ふたばの del 相当）。
  - `level: { label, value? }` は名前の横に表示するレベルと NG 判定用の整数値。
- **`ThreadPage` の任意項目**：`title`、`author`、`noname`（スレッド固有の名無し、空文字列で板既定へ戻す）、`archived: true`（過去ログ化）、`total`（部分取得時の総レス数）、`expiresAt`（消滅予定時刻のミリ秒）、`cursor`（次回 `opts.cursor` へ引き継ぐ不透明文字列、最大1024文字）。

### レス番号と `siki.thread.numberFrom: 0` の扱い {#post-numbering}

スレ主の投稿を `#0`、返信を `#1` から数えるサイトでは、次の2通りの扱い方を選べます。

| 方式 | 動作と注意点 |
| --- | --- |
| **`numberFrom: 0` を使う** | 表示上の番号が `0, 1, 2…` になり、本文の `>>n` アンカー解決（`>>0` が先頭レスを指す）や返信メニューの `{num}` も 0 始まりになります。ただしプラグイン API 層（`Post.num`、`ThreadRef.res`、`opts.knownCount`、`opts.range`、`PostResult.num`）は常に **1 始まり**（先頭レスが `1`）でやり取りします。 |
| **1 始まりに変換する（既定）** | サイトの `#0` を `num: 1`、`#n` を `num: n + 1`（`postId: String(n)`）として返し、閲覧時と書き込み時で本文中の `>>n` を相互変換します（`siki-site-bakusai` や `siki-site-hostlove` で採用）。 |

### 長いスレッドの部分取得と「窓」 {#partial-and-window}

- **部分取得（`siki.thread.partial: true`）**：`getThread` が一部のレスと全件数 `total` を返すと、未取得の番号は「読み込み中」として表示されます。利用者がその範囲へスクロールすると、`opts.range`（1始まりの両端含む `{ from, to }`）と取得済み区間 `opts.loaded` を付けて `getThread` が呼ばれます。少なくとも `from` を含むレスを返してください（`total` は減らせません）。
- **窓（`siki.thread.window: { size, step }`）**：`partial: true` と併用し、最新一定件数だけを保持します。初回（`knownCount === 0`）は `opts.first` がなく、最新ページと `total`・`title` を返すと Siki が窓の先頭を決めます。2回目以降は保持している最古の番号（1始まり）が `opts.first` に渡されます。

### `SiteContext`（`ctx`）とエラー {#context-and-errors}

| プロパティ / メソッド | 内容 |
| --- | --- |
| `ctx.fetch(url, init?)` | `GET` / `HEAD` 通信。ワークスペースの Proxy・UA・Cookie を使用。`encoding` は `'utf8'`（既定）、`'cp932'`、`'auto'` 等を指定可 |
| `ctx.store` | プラグイン固有の JSON 永続ストレージ（`get` / `set` / `delete`） |
| `ctx.log` | `debug` / `info` / `warn` / `error`。設定画面の「ログ」と本体ログに出力 |
| `ctx.date.parse(text, format)` | ローカル時刻のパース（`yyyy`, `yy`, `M`, `MM`, `MMM`, `d`, `H`, `h`, `m`, `s`, `S`, `a`, `'literal'`） |
| `ctx.hostApiVersion` / `ctx.hostApiLevel` | 実行中の Siki が対応する API 版とレベル |
| `ctx.errors.notFound(msg?)` | 板・スレッドが存在しない（404） |
| `ctx.errors.gone(msg?)` | 過去ログ等で取得不能（保存済みレスは維持して `archived` 扱い） |
| `ctx.errors.unchanged()` | 更新なし（304） |
| `ctx.errors.browser(url, opts?)` | 閲覧前に内蔵ブラウザでの操作が必要（`url` と任意の `opts.done` は `siki.domains` 配下の https） |

### SDK の補助サブパス {#sdk-subpaths}

| インポートパス | 用途 |
| --- | --- |
| `@romtenma/siki-site-plugin-sdk/numbering` | レス番号を持たないサイトで `postId` から連番を振る `numberPosts` |
| `@romtenma/siki-site-plugin-sdk/anchor` | `>>n` 以外の引用や独自レス番号を Siki のアンカーにする `postAnchor(n, html)` |
| `@romtenma/siki-site-plugin-sdk/bbs2ch` | 2ch 互換サイト向け部品（`SETTING.TXT` / `subject.txt` / dat 差分取得、`bbs.cgi` 投稿） |
| `@romtenma/siki-site-plugin-sdk/testing` | ユニットテスト用ヘルパー（`createTestContext`, `readManifest`, `runResolveUrl`, `runThreadList`, `runThread`, `runArchive`, `runBoards`, `runReply`, `runCreateThread`, `runVote`, `runAction`） |

## 書き込み API（`post`） {#writing-api}

`siki.post` で宣言した機能に応じ、default export の `post` プロパティに以下を実装します。

| メソッド | 対応する宣言 | 引数と戻り値 |
| --- | --- | --- |
| `post.reply(ref, draft, ctx)` | `siki.post.reply` | `PostDraft` を受けて `PostResult` を返す |
| `post.createThread(ref, draft, ctx)` | `siki.post.createThread` | `ThreadDraft`（`subject` 付き）を受けて `PostResult` を返す |
| `post.vote(ref, kind, ctx)` | `siki.post.votes` | `kind` は `'up'` / `'down'`。`{ count? }` を返す（失敗時は例外） |
| `post.runAction(action, ref, ctx, input)` | `siki.post.actions` | `{ message?, reload? }` を返す（失敗時は例外） |

### `PostContext` の追加メソッド

- **`ctx.send(url, { method, headers?, body?, encoding? })`**：`siki.domains` 配下への書き込み通信（`GET` / `POST` / `PUT` / `DELETE`）。ワークスペースの書き込み用プロキシ・UA・Cookie を使用します。`body` には文字列、フォーム用オブジェクト（`application/x-www-form-urlencoded`）、または `{ name, value } | { name, file }` の配列（`multipart/form-data`、キー重複不可）を渡せます。
- **`ctx.getCookie(url, name)`**（`apiLevel: 3`）：`siki.domains` 配下の http(s) URL に対し、セッション内の非 HttpOnly Cookie の値を取得します（`HttpOnly` Cookie は取得不可）。`XSRF-TOKEN` 等の CSRF ヘッダ送信に使います。

### `PostResult` の種類

| `status` | 内容 |
| --- | --- |
| `'posted'` | 投稿成功。`postId` / `num` で自分の投稿をマーク、`thread` で新規スレッド遷移先を指定可能 |
| `'confirm'` | `message` を確認ダイアログに表示。利用者が承認すると `draft.confirmed: true` で再実行 |
| `'error'` | `message` をエラー表示 |
| `'login'` | ログインが必要。`siki.login[0].url` を案内 |
| `'browser'` | 内蔵ブラウザで `url`（`siki.domains` 配下の https）を開いて継続。任意の `form`（POST 送信データ）と `done`（完了判定の URL プレフィックス）を指定可能 |

## パッチプラグイン（`type: "patch"`） {#patch-plugin}

内蔵の `5ch` / `bbspink` を残したまま、仕様変更で壊れやすい通信箇所だけを差し替えるプラグインです。

- `package.json` で `"type": "patch"` と `siki.patch: { targets: ['5ch' | 'bbspink'], parts: ['board' | 'thread' | 'post'], untilSiki?: '0.99.99' }` を指定します（`siki.post` / `siki.thread` / `siki.login` / `siki.bbsmenu` は指定不可）。`siki.domains` には書き込み先の許可ホストを書きます。
- default export には `siki.patch.parts` で宣言した `board` / `thread` / `post` 関数を実装します。各関数が `null` を返すか例外・30秒タイムアウトが発生した場合、Siki は自動的に内蔵処理へフォールバックします。

## テスト・検証・Siki での動作確認 {#test-and-verify}

### 自動テストと検証コマンド

`@romtenma/siki-site-plugin-sdk/testing` の `createTestContext({ routes, domains, cookies, now })` を使うと、ネットワークに接続せず保存済み HTML で Siki と同じ変換・検証処理を通したテストを書けます。

| コマンド | 内容 |
| --- | --- |
| `npm run typecheck` | TypeScript の型検査 |
| `npm test` | `test/**/*.test.ts` の実行 |
| `npm run build` | `dist/index.js` をバンドル出力 |
| `npm run validate` | ビルド後に `package.json` と `dist/index.js` を Siki と同じ規則で検証 |
| `npm run pack` | `release/<id>-<version>.siki-site.zip` を生成し SHA-256 を表示 |

### Siki 本体で実機確認する

1. `npm run build` で `dist/index.js` を生成します。
2. Siki の設定「BBSMenu」→「サイトプラグイン」を開き、下部の「詳細設定・開発者向け（GitHub から導入 / 開発用フォルダ）」から「開発用フォルダを追加」でプラグインのフォルダを選択します。
3. 対象サイトの板・スレッド URL を Siki で開いて動作を確認します。BBSMenu 対応プラグインの場合は「BBSMenu を更新」を押して板一覧への反映を確認します。
4. コードを修正したら `npm run build` を実行し、同じ設定画面の「再読み込み」を押すと再起動せずに反映されます。
5. `ctx.log` の出力やエラーは、対象プラグイン行の「ログ」から確認できます。

## 配布と登録一覧への申請 {#publish}

`npm run pack` で生成される `<id>-<version>.siki-site.zip` には `package.json`、`dist/index.js`、`README*`、`LICENSE*` が含まれます。

- **GitHub Release で直接配布する**：GitHub リポジトリの Release に `*.siki-site.zip` を1つ添付して公開します。利用者は Siki の「GitHub から導入」にリポジトリ URL（`https://github.com/owner/repo`）を入力して導入できます。
- **公式の登録一覧へ載せる**：[sikiapp/siki-site-plugins](https://github.com/sikiapp/siki-site-plugins) をフォークし、`index.json` にプラグイン情報（Release の zip URL、SHA-256、`apiVersion`、`apiLevel`、`domains`、`post` 要約など）を追加して `npm run verify` を通したうえで pull request を出します。審査内容の詳細は同リポジトリの README を参照してください。

サイトプラグインの導入・管理・無効化の手順については、[サイトプラグインとプラグインを使う](../customization/plugins.md)を参照してください。
