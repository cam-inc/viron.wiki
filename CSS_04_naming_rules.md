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