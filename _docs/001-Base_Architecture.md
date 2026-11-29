# アスビラボ合同会社 Webサイト 構成・保守ドキュメント

## 1. Jekyll（ジキル）とは？このサイトでの役割

このサイトは、GitHub Pages に標準搭載されている静的サイトジェネレーター **「Jekyll（ジキル）」** で動いています。

### 基本の仕組み
1. **文章（Markdown）** と **デザイン枠組み（HTML）** を別々のファイルで管理する。
2. GitHub に `git push` すると、GitHub 側のサーバーが自動で Jekyll を実行する。
3. Jekyll が「文章」を「HTML枠組み」に流し込んで合体させ、最終的な Web ページ（HTML）を自動生成して公開する。

### よく使う Jekyll 独自の記法（Liquidタグ）
- `---` で囲まれた先頭部分（Front Matter）：そのページがどのレイアウトを使うか、タイトルは何かを指定する設定欄。
- `{{ content }}` ：Markdown で書いた本文がここに差し込まれる。
- `{% include ファイル名 %}` ：`_includes/` フォルダ内の別ファイルをここに読み込む。
- `{{ '/パス' | relative_url }}` ：CSSや画像のパスをサイトのルート基準で正しく変換する。

---

## 2. フォルダ・ファイル構成の詳細

### 全体ツリー
```text
親フォルダ/
 ├── deploy.ps1                  # Windows用ワンクリック更新スクリプト（Git管理外）
 └── asubi-labo.github.io/       # Gitリポジトリ本体（ここが公開される）
      ├── index.md               # トップページの設計図（司令塔）
      ├── policy.md              # サイトポリシーページ（下層ページ）
      ├── README.md              # リポジトリ説明書
      ├── _layouts/              # ページの「外枠（HTMLテンプレート）」置き場
      │    ├── default.html      # 全ページ共通の外枠（ヘッダー・フッター・JS）
      │    ├── home.html         # トップページ専用の組み立てロジック
      │    └── page.html         # 下層ページ（policy.md等）用の外枠
      ├── _includes/             # ページに埋め込む「文章パーツ（Markdown）」置き場
      │    ├── 01_intro.md       # 00 // INTRODUCTION
      │    ├── 02_belief.md      # 01 // BELIEF（要約 ＋ STORY）
      │    ├── 03_philosophy.md  # 02 // PHILOSOPHY（要約 ＋ STORY）
      │    ├── 04_spirit.md      # 03 // SPIRIT（要約 ＋ STORY）
      │    └── 05_company.md     # 会社情報 ＆ お問い合わせ
      └── assets/                # デザイン・画像ファイル置き場
           ├── css/
           │    └── style.css  # サイト全体のスタイル・配色・アニメーション定義
           └── images/
                ├── logo.png     # ヘッダー用ロゴ画像
                └── favicon.png  # ブラウザタブ用アイコン
```

※備考：リポジトリ内に `includes/`（アンダースコアなし）と `assets/image/`（単数形）も残っていますが、現在 Jekyll が実際に読み込んでいるのは **`_includes/`** と **`assets/images/`** です（整理したい場合は将来削除可能）。

---

## 3. トップページが組み立てられる仕組み（重要）

現在のトップページは、**1つのMarkdownファイルに書いた内容を、`_layouts/home.html` が自動分割・再配置する** 特殊な仕組みになっています。

### データの流れ
1. **`index.md` が5つの部品を結合する**
   - `01_intro.md` ～ `05_company.md` を読み込み、それぞれの間に区切り文字 **`===`** を挟んで 1 つの大きなテキストデータにする。
2. **`_layouts/home.html` が `===` で6つのブロックに分割する**
   - `blocks[0]`：`01_intro.md`（00 // INTRODUCTION）
   - `blocks[1]`：`02_belief.md`（01 // BELIEF）
   - `blocks[2]`：`03_philosophy.md`（02 // PHILOSOPHY）
   - `blocks[3]`：`04_spirit.md`（03 // SPIRIT）
   - `blocks[4]`：`05_company.md` の前半（会社情報）
   - `blocks[5]`：`05_company.md` の後半（お問い合わせ）
3. **`blocks[1]`〜`blocks[3]` をさらに `---`（水平線）で前後2つに分割する**
   - `parts[0]`（`---` より上）：ページ前半の **「ハイライト一覧」** に配置され、「詳しく読む ↓」リンクが自動付与される。
   - `parts[1]`（`---` より下）：ページ後半の **「詳細ストーリー（— STORY）」** に配置される。
4. **`_layouts/default.html` が全体を包んで完成**
   - 上記で組み立てられた HTML を `<main>{{ content }}</main>` の中に入れ、上下に `<header>` と `<footer>` を付け、`style.css` と末尾の `<script>`（スクロールアニメーション）を適用する。

---

## 4. 保守・日常運用のルール（どこを直せばいいか早見表）

| 直したい内容 | 編集するファイル | 注意点 |
| :--- | :--- | :--- |
| **文章の誤字修正・追記** | `_includes/01_intro.md` 〜 `05_company.md` | `02`〜`04` にある区切り線 **`---`** と、`index.md` / `05_company.md` にある **`===`** は消さないこと（レイアウトが崩れます）。 |
| **サイトポリシーの修正** | `policy.md` | 先頭の `---` で囲まれた部分は消さないこと。 |
| **色・文字サイズ・余白の変更** | `assets/css/style.css` | 色は先頭の `:root`（変数定義）を変えると全体に反映される。 |
| **アニメーションの速度・動き** | `assets/css/style.css`（末尾）<br>`_layouts/default.html`（`<script>`内） | CSSで動き方、JSで発火タイミング（`threshold` や `rootMargin`）を制御している。 |
| **ヘッダー・フッター・全体枠** | `_layouts/default.html` | 全ページ共通で反映される。 |
| **GitHubへの公開反映** | 1つ上の階層の `deploy.ps1` を実行 | 実行後、反映まで約1〜2分かかる。確認時は `Ctrl + Shift + R`。 |

