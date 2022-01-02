# airbnb スタイルを使用するにあたって
そのままだとやや厳格すぎる箇所があり使いにくい。カスタムするポイントをメモっておく。
なお、以下のコードは全て `.eslintrc.js(json)` の `rules` セクションに追記するものである。

## `arrow-parens`
airbnb: アロー関数の引数が1つでも()を要求する  
custom: 省略可能なときは()を要求しない（引数が1つのときは省略可）  
**追記するルール**
```js
    "arrow-parens": [
      "error",
      "as-needed",
    ],
```

## `object-curly-newline`
```js
    "object-curly-newline": [
      "error", {
        "multiline": true
      }
    ],
```

## `react/jsx-one-expression-per-line`
例えば `create-react-app` で作成した `App.js` には下記のようなコードがあるが、airbnb ルールではエラーになる。
```js:App.js
Edit <code>src/App.js</code> and save to reload.
```

そこで下記を追加する。
```js
    "react/jsx-one-expression-per-line": [
      0,
    ],
```

## `'react/prop-types'` -> `'off'` 911a77c
いろいろめんどいので `js` ブランチでは `'off'` でよいと判断した。 
[参考](https://wp-kyoto.net/refactor-react-componet-by-eslint/)

## `react/react-in-jsx-scope` -> `'off'` 7effc3d
`plugin:react/recommended` に含まれるルールなのだが、React v17 以降は不要なのでオフ。 [参考](https://github.com/yannickcr/eslint-plugin-react/blob/HEAD/docs/rules/react-in-jsx-scope.md)

## `arrow-body-style` -> `0`
設定できるのは下記の３つだが、どれもうざいのでルールごとオフ。[参考](https://eslint.org/docs/rules/arrow-body-style)
> - "always" enforces braces around the function body
> - "as-needed" enforces no braces where they can be omitted (default)
> - "never" enforces no braces around the function body (constrains arrow functions to the role of returning an expression)