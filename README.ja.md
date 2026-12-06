# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

JSON データから検索可能な,ページ化された HTML ビューのためのゼロランタイム依存性 JavaScript ライブラリ.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## 設置

```bash
npm install senangwebs-index
```

npm 入口ポイントは,コンストラクタをCommonJS経由で輸出する.

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

ブラウザを直接インストールするには,両方の資産をロードします. `@latest`を生産に使用する代わりに,検証したバージョンをピンします. バージョン 1.1.0 は,このリポジトリの未公開版であり,そのCDNURLは出版後利用可能になります.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

UMDパネルが暴露する `window.SenangWebsIndex`偽名 `window.SWI`そして `window.SWIDeclarativeHandler`. CommonJS コンストラクタをインポートするには DOM が不要で,インスタンスを作成するにはブラウザ DOM が必要です. 本体ESM輸出とTypeScript宣言は含まれていません.

`new SenangWebsIndex(options)` または `new SWI(options)` をブラウザで使用します. 両名は同じコンストラクタを指し,同じオプションを受け入れます. JavaScript ソースは `SWI` を源をバンドルするプロジェクトに名前名として輸出します.

<a id="declarative-quick-start"></a>
## 宣言式の早いスタート

商品の包装の中に隠されたテンプレートを置く. 検索とページ化制御は,その包装の外に位置します. 結合は,HTMLとして解釈せずに`<`や`&`のような文字を含むテキストを挿入する.

```html
<div data-swi-id="products" data-swi-source="./data.json"
     data-swi-page-size="10" data-swi-search-key="name,category">
  <label for="product-search">Search products</label>
  <input id="product-search" type="search" data-swi-search-input placeholder="Search...">
  <button type="button" data-swi-search-action>Search</button>
  <div class="swi-item-container swi-grid">
    <div data-swi-template="item" style="display: none;">
      <h3 data-swi-value="item.name"></h3>
      <p data-swi-value="item.description"></p>
    </div>
  </div>
  <div data-swi-pagination></div>
</div>
<script src="./dist/swi.js" defer></script>
```

DOMの準備時にインスタンスを初期化する. `SWIDeclarativeHandler.init()`への繰り返し呼び出しは,既存のインスタンスを再利用する. ダイナミックに宣言マークアップを追加した後で呼び出します. 識別子はユニークでなければならない 巣の例は,親のアイテム包装の外にある必要があります.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## プログラム速 start

インスタンスを構築する前にコントロールを作成します. `container`は,SWIが置き換えることができる領域のみを特定する. このDOMテンプレートは,信頼されていないデータを安全に表示するために `textContent` を使用します.

```html
<label for="catalog-search">Search products</label>
<input id="catalog-search" type="search">
<div id="catalog-items" class="swi-item-container"></div>
<div id="catalog-pages"></div>
```

```javascript
const catalog = new SWI({
  container: '#catalog-items',
  data: './data.json',
  itemTemplate(item) {
    const card = document.createElement('article');
    card.className = 'swi-item';
    const title = document.createElement('h3');
    title.textContent = item.name;
    const description = document.createElement('p');
    description.textContent = item.description;
    card.append(title, description);
    return card;
  },
  search: { selector: '#catalog-search', searchKey: ['name', 'category'] },
  pagination: { selector: '#catalog-pages', itemsPerPage: 10 }
});

catalog.ready.then(() => {
  catalog.search('electronics');
  catalog.goToPage(2);
}).catch(error => {
  console.error('Catalog initialization failed', error);
});
```

`ready` は初期化されたインスタンスのように解決します. Fetch, JSON,データセット,および初期テンプレート失敗はそれを拒否しエラー状態を表示します. 図書室は内部の拒否を観察し,監視されていない初期化が処理されていない拒絶を生じさせることを防ぐため. このインスタンスをリロードして `ready`の約束を入れ替える. `AbortError`で準備を拒絶し,遅いレンダリングを防ぐ.

<a id="options"></a>
## 選択肢

| 選択肢 | 受け入れられた値 | 行動 |
| --- | --- | --- |
| `container` | CSSセレクターまたはDOM `Element` | 要求される; 表記された項目および状態は,その内容を置き換える. |
| `data` | ゼロでないオブジェクトの配列または空でない JSON URL | 必要なこと,すべての記録が検証される. アレイは浅いコピーです リモート応答は成功し,アレイを含みなければならない. |
| `itemTemplate` | 返信する関数 `Element` またはHTML文字列 | 必須;各項目ごとに別々の要素または,正確に1つのルーツ要素を持つ空き文字列を返します. |
| `search` | ボールまたは構成オブジェクト | デフォルトで無効化; 対象がそれを有効にする `enabled: false`. |
| `pagination` | ボールまたは構成オブジェクト | デフォルトで無効化; 対象がそれを有効にする `enabled: false`. |

検索設定をサポートする `selector` (入口または包装は text/search 入力) `searchKey` (デフォルトとして `name`), `inputElement`, 選択的 `actionElement`. 検索入力イベントは300msでデボーン;アクションクリックはすぐに検索し,待機中のデボーンをキャンセルします. `search: true` 単体で入力を作らない. 選択器と要素参照は,レンダリングされたアイテム容器の外で解決する必要があります.

ページ設定サポート `selector`直接 `containerElement`そして `itemsPerPage` (デフォルト10). ページサイズは正の安全な整数値でなければならない. `pagination: true` コントロールを作成せずにデータセットを切り開きます.ナビゲーションを表示するためのターゲットを提供します. ナビゲーション表示 first/last 現在のページの両側に最大2つの隣人, elipseが付いている.

HTML文字列は ** 信頼性マークアップ** です. SWIは消毒しない. 信頼されていない JSON を文字列に直接インターポラすることは決してありません. `textContent` の DOM テンプレートを好みます. 宣言の結合や図書館生成されたメッセージは常にテキストを挿入します.

<a id="methods-and-lifecycle"></a>
## 方法とライフサイクル

| インターフェイス | 行動 |
| --- | --- |
| `ready` | 現在の初期化または再試用のための約束 |
| `search(query, searchKey)` | 設定されたフィールドでケース不敏感なサブ文字列検索;ページを 1 にリセットします. रिक्तのクエリで全てのレコードが復元されます その呼び出しにはオプションのフィールドが適用されます. |
| `goToPage(page)` | ページ設定が有効であるときに整数ページへ移動する. invalid/out-of-range 輸入は無視されます. |
| `render()`| 現在のビューを再構築する. 過去のレンダリングビューを交換する前に無効なテンプレート出力が投げられます. |
| `destroy()`| アボート 読み込み,タイマーを取り消し,オーディナーと申告登録を削除し,所有のビューをクリアする. 繰り返し通話することは安全です 後者のUI方法では何もできません |
| `showLoading()` / `hideLoading()` | 手動で show/remove 負荷状態と更新 `aria-busy`. 呼び出し `render()` 手動で荷付けした後,物品を復元する. |
| `showError(message, details)` | テキストメッセージとインスタンスのローカルリトリボタンを表示する. |

検索フィールドは,文字列, kommaと分離された文字列,または数列を受け入れます. フィールドの周りのホワイトスペースと空きフィールドエントリは無視されます. 空きフィールドリストは `name` に戻ります. Missing/null値はスキップされ,ゼロと偽は検索可能のままである. フィールド名は,巣の路線ではなく,トップレベルのプロパティを対象としています.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## HTML属性

| 属性 | 行動 |
| --- | --- |
| `data-swi-id` | 必要なユニークなインスタンスの識別子 |
| `data-swi-source` | 必要な JSON URL |
| `data-swi-page-size`| ポジティブな整数桁;デフォルトは10に省略されます. |
| `data-swi-search-key` | 検索フィールド; デフォルトで `name`. |
| `data-swi-template="item"`| 隠されたテンプレート要素が必要 |
| `data-swi-value="item.prop"` | テンプレートルーツまたは子孫のテキスト結合 missing/null 値が空きテキストになる. |
| `data-swi-search-input` | このインスタンスのオプション入力 |
| `data-swi-search-action`| すぐ検索のためのオプションボタンは |
| `data-swi-pagination` | このインスタンス所有のオプションナビゲーションターゲット. |

<a id="styling-and-accessibility"></a>
## スタイリングとアクセシビリティ

すべてのライブラリ CSS クラスは `swi-` プレフィックス 一般的なクラスには `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`そして `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWIは繁忙な指標,status/error発表,現在のページセマニクス,ナビゲーションフォーカス保持,および運動縮小スタイリングを提供しています. カスタマイズされたテンプレートで入力とアクセス可能なコンテンツのラベルを提供します. キーボードユーザーは Tab を使用してネイティブボタンをナビゲートし, Enter または Space を使用して起動できます.

<a id="browser-support-and-examples"></a>
## ブラウザサポートと例

Chrome,Firefox,Safari,Edgeの最新バージョンをターゲットにします IE11はサポートされていません. HTTP で例を表示するので,JSON は作業を集める. `file://` はサポートされたデモ設定ではありません.

- [ 完全なデモ](examples/demo.html)
- [宣言例](examples/declarative.html)
- [ プログラム例](examples/programmatic.html)

<a id="development-and-release"></a>
## 開発とリリース

Node.js 24と約束されたロックファイルを使用します

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

組み立て出力は `dist/swi.js`と `dist/swi.css`で構成されています. `prepack`は包装前に資産を再構築する. パッケージ検証は,開発のみのDOM環境を使用して実際のタールボール,CommonJSインポート,CDNグローバル,CSS,および両方の初期化モードを検査します.システム`tar`コマンドが必要です. CIはテスト,パッケージの内容,依存性に関するアドバイス,およびコミットされた配分一貫性をチェックします.

クロム,ファイアフォックス,サファリ,エッジで,キーボードナビゲーションを含む, error/retry壊れてしまった DOM 回帰チェックは,実際のブラウザの検証を代替するものではありません. 見てください [リリース.md](RELEASE.md) チェックリストと [CHANGELOG.md](CHANGELOG.md) 1.1.0の検証変更について 出版は別々の許可された公開活動です

<a id="license-and-contributions"></a>
## 免許及び貢献

MIT; [LICENSE](LICENSE) を参照. 引き出願は歓迎です [GitHubの問題トラッカー](https://github.com/a-hakim/senangwebs-index/issues)を通じて問題を報告する.
