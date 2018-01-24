CSS方法論に[ITCSS](https://itcss.io/)を採用しています。

事前に下記リンクよりITCSSに関する知識を深めて下さい。

- [プレゼン動画](https://www.youtube.com/watch?v=1OKZOV-iLj4/)
- [プレゼンスライド](https://speakerdeck.com/dafed/managing-css-projects-with-itcss/)
- [Qiita](https://qiita.com/makotot/items/2c3e99f15dca2789d403/)
- [Blog Post by Lubos Kmetko](https://www.xfive.co/blog/itcss-scalable-maintainable-css-architecture/)
- [Blog Post by Harry Roberts](http://www.creativebloq.com/web-design/manage-large-css-projects-itcss-101517528/)
- [awesome-itcss](https://github.com/ahmadajmi/awesome-itcss/)

ITCSSのルールに従うと、カスケードやセレクタ優先度に悩ませることなく、スケーラブルで堅牢なCSS実装を進めることが出来ます。ITCSSは順序立った7つのレイヤーを定義し、実装者は適切なレイヤーにCSSルールを記述します。その恩恵として、実装者はカスケードや優先度やoverrideに悩まされることなく、勇気を持ってCSS改修を行えます。

## Layers

### Layer1 Settings

グローバル変数や全体設定等が定義されるレイヤーです。 例えば、ブランドカラーやテキスト色が該当します。このレイヤーに**CSSルールを定義することはありません**。

```css
/* css/settings/color.css */
:root {
  -—color-brand: #f00;
  --color-text-primary: black;
  --color-text-secondary: gray;
}
```

settingsレイヤーで定義した変数は、別レイヤーのCSSルールにて`var`を用いて参照されます。

```css
/* css/components/Foo.css */
.Foo {
  color: var(--color-text-primary);
  font-size: 12px;
}
```

### Layer2 - Tools

mixinやfunctionが定義されるレイヤーです。例えば、テキストを三点リーダー化するmixinや等が該当します。このレイヤーに**CSSルールを定義することはありません**。

```css
/* css/tools/text.css */
—-text-truncate: {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
```

```css
/* css/tools/layout.css */
--layout-center-center: {
  display:flex;
  align-item: center;
  justify-content: center;
}
```

toolsレイヤーで定義した変数は、別レイヤーのCSSルールにて`apply`を用いて参照されます。

```css
/* css/components/Foo.css */
.Foo {
  @apply --layout-center-center;
}
.Foo__title {
  @apply —-text-truncate;
}
```

### Layer3 - Generics

CSSのリセットやノーマライズを行うレイヤーです。 例えば、form要素スタイルのブラウザ間差異を無くす、box-sizing値を設定する等のCSSルールが定義されます。このレイヤーからCSSルールを定義することが出来ます。

```css
/* css/generics/form.css */
form {
  margin: 0;
}
input,button,textarea,select {
  padding: 0;
  margin: 0;
  background: 0;
  border: none;
  border-radius: 0;
  outline: none;
  appearance: none;
}
```

### Layer4 - Bases

各要素(div, h1等)のCSSルール定義を行うレイヤーです。**要素セレクタのみ使用可能**です。

```css
/* css/bases/all.css */
html {
  font-size: 10px;
  color: var(--color-text-primary);
}
h1 {
  font-size: 14px;
  font-weight: bold;
}
```

### Layer5 - Objects

**装飾を持たないデザインパターン**が定義されるレイヤーです。 OOCSSのオブジェクトに似ており、例えばmediaオブジェクトが例として挙げられます。このレイヤーから**クラスセレクタが使用可能**になります。

```css
/* css/objects/media.css */
.media {
  display: flex;
  align-items: flex-start;
}
.media__image {
  margin-right: 0;
}
.media__body {
  flex-grow: 1;
  width: 0;
  min-width: 0;
}
```
objectsレイヤーで定義したデザインパターンは、html内で以下の様に適用されます。

```html
<div class="media">
  <div class="media__image"><img src="path/to/avatar.png" /></div>
  <div class="media__body">
  	<p>user_name</p>
  	<p>user_comment</p>
  </div>
</div>
```

### Layer6 - Components

UIコンポーネントに関するCSSルールが定義されるレイヤーです。 例えば、Buttonコンポーネント等が該当します。vironプロジェクトではコンポーネントの命名規則に[MindBEMding](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)を採用しています。

```css
/* css/components/Button.css */
.Button {
  border-radius: 2px;
  color: #fff;
  background-color: var(--color-brand);
  padding: 2px 10px;
  cursor: pointer;
}
.Button:hover {
  opacity: 0.5;
}
.Button__label {
  font-weight: bold;
}

.Button--disabled {
  opacity: 0.2;
  cursor: not-allowed;
}
```

### Layer7 - Trumps

上記レイヤー群でカバー仕切れないCSSルールが定義されるレイヤーです。このレイヤーのみ!importの使用が**認められます**。 デザイン上の特殊なケース等で使用されるレイヤーであるため、通常であればこのレイヤーに多数のCSSルールが存在することはありません。

## Viron-Specific Rules

ITCSSのルールに加えて、vironプロジェクトでは以下の拡張ルールを設けています。

### Layer6.5 - Pages

`Componentsレイヤー`と`Trumpsレイヤー`の間に`Pages`レイヤーを設けます。Pagesレイヤーには、UIコンポーネント群の**配置に関する**CSSルールや**UIコンポーネントを一部書き換える**CSSルールを記述します。また、UIコンポーネント化されていない要素に対するCSSルールも記述出来ます。

```html
<div class="UsersPage">
  <div class="UsersPage__title">ニュース一覧</div>
  <div class="UsersPage__tags">
    <div class="Tag">tag01</div>
    <div class="Tag">tag02</div>
    <div class="Tag">tag03</div>
  </div>
  <div class="UsersPage__list">
    <div class="User">user_name01</div>
    <div class="User">user_name02</div>
    <div class="User">user_name03</div>
  </div>
  <div class="UsersPage__ctrl">
    <div class="Button">Cancel</div>
    <div class="Button Button--primary">Submit</div>
  </div>
</div>
```

```css
/* css/pages/Users.css */
.UsersPage {
  padding: 10px;
}
.UsersPage__title {
  font-weight: bold;
  font-size: 18px;
  margin-bottom: 10px;
}
.UsersPage__tags {
 margin-bottom: 10px;
}
.UsersPage__tags .Tag {
  margin-right: 4px;
}
.UsersPage__tags .Tag:last-child {
  margin-right: 0;
}
.UsersPage__list {
 margin-bottom: 10px;
}
.UsersPage__list .User {
 margin-bottom: 4px;
}
.UsersPage__list .User:last-child {
 margin-bottom: 0;
}
.UsersPage__ctrl {
  @apply --layout-center-center;
}
.UsersPage__ctrl .Button:first-child {
  margin-right: 4px;
}
```

## Naming Rules

各レイヤーの命名規則は以下の通りとします。

### Layer1 - Settings

`--[ファイル名]-[メインカテゴリ]-[サブカテゴリ]`とします。サブカテゴリが無い場合は省略して下さい。

```css
/* css/setting/color.css */
:root {
  --color-text-primary: black;
  --color-text-secondary: gray;
  --color-bg-primary: white;
  --color-bg-secondary: gray;
}
```

```css
/* css/setting/size.css */
:root {
  --size-text-xl: 18px;
  --size-text-l: 16px;
  --size-text-m: 14px;
  --size-text-s: 12px;
  --size-text-xs: 10px;
}
```

### Layer2 - Tools

`Settings`と同じ命名規則です。

### Layer3 - Generics

要素セレクタを使用して下さい。

### Layer4 - Bases

要素セレクタを使用して下さい。

### Layer5 - Objects

[MindBEMding](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)を採用します。 Block部はローワーキャメルケース(LCC)で記述して下さい。Block部がLCCであるか否かで`Component`と`Object`を見分けます。

```css
.media {}
.media__image {}
.media__body {}
```

### Layer6 - Components

[MindBEMding](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)を採用します。 Block部はアッパーキャメルケース(UCC)で記述して下さい。Block部がUCCであるか否かで`Component`と`Object`を見分けます。

```css
.Button {}
.Button__icon {}
.Button__label {}
.Button--disabled {}
.Button--disabled .Button__label {}
```

### Layer6.5 - Pages

[MindBEMding](https://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/)を採用します。 Block部はアッパーキャメルケース(UCC)で記述して下さい。Block部にprefix`Page`を加えて下さい。

```css
.UsersPage {}
.UsersPage__title {}
.UsersPage__tags {}
.UsersPage--list {}
.UsersPage--simple .UsersPage__list {}
```

### Layer7 - Trumps

各レイヤーの命名規則に則って下さい。

```css
.Button {
  display: none !important;
}
```

### Class Order

htmlタグのclass属性に複数のクラスを指定する場合は`object` -> `component`の順で指定して下さい。

```html
<div class="media Button"></div>
```

```html
<div class="media UsersPage"></div>
```

### BEM's Modifier

Modifierのみの指定は禁止します。

```html
<!-- Good -->
<div class="Button Button--disabled"></div>
<!-- Bad -->
<div class="Button--disabled"></div>
<!-- Bad -->
<div class="Button--disabled Button"></div>
```

また、cssファイル内の順序にも気をつけて下さい。

```css
/* Good */
.Button {}
.Button--disabled {}

/* Bad */
.Button--disabled {}
.Button {}
```

Modifierには形容詞などを使用しましょう。

```css
/* Good */
.Button--disabled {}

/* Bad */
.Button--gray {}
```