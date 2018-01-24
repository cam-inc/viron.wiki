```
Project Root
└── src
    ├── app.js // エントリーポイント。 
    ├── core // 共通機能系。
        ├── chart // Highchart関連。
        ├── constants.js // 定数群。
        ├── fetch.js // FetchAPIのラッパー。
        ├── i18n // 多言語対応。
        ├── mixin // Riotのmixin機能関連。
        ├── polyfill.js // Polyfill群。
        ├── pug.js
        ├── router.js // ルーティング定義。esr。
    ├── store // State Management関連。RiotX。
        ├── actions
        ├── mutations
        ├── states
        ├── getters
    ├── viron // viron要素。ルート要素。Riotタグ。
    ├── components // コンポーネント群。Riotタグ。
        ├── viron-foo // Fooコンポーネント。
            ├── index.tag // HTML部。
            ├── index.js // JS部。
    ├── pages // 各ページ。Riotタグ。
        ├── viron-hoge // Hogeページ。
            ├── index.tag // HTML部。
            ├── index.js // JS部。
            ├── route.js // ページ遷移フック。esr。
```