# JavaScriptの列挙値は型と所有プロパティを別々に検査する

## 問題

JSONの種別フィールドを文字列の列挙値に限定したいとき、通常のオブジェクトのプロパティ参照だけで受理すると、意図しない入力が通る。所有プロパティの検査は継承されたキーを除外できるが、入力型の検査とは別である。

ECMAScript 2026の[Object.hasOwnの仕様](https://tc39.es/ecma262/2026/multipage/fundamental-objects.html#sec-object.hasown)では、キーをToPropertyKeyで変換してから所有プロパティを検査する。したがって文字列と、それに変換される配列を区別するには別の検査が必要になる。

## 独自合成試験（2026-12-23）

架空の許容値 draft と final を使い、JavaScriptで以下の3方式を比較した。

```js
const allowed = { draft: 1, final: 1 };
const lookup = v => Boolean(allowed[v]);
const own = v => Object.hasOwn(allowed, v);
const exact = v => typeof v === "string" && Object.hasOwn(allowed, v);
```

| 入力 | lookup | own | exact |
|---|---|---|---|
| "draft" | 受理 | 受理 | 受理 |
| "final" | 受理 | 受理 | 受理 |
| ["draft"] | 受理 | 受理 | 拒否 |
| "constructor" | 受理 | 拒否 | 拒否 |
| "toString" | 受理 | 拒否 | 拒否 |
| "__proto__" | 受理 | 拒否 | 拒否 |
| null | 拒否 | 拒否 | 拒否 |
| 42 | 拒否 | 拒否 | 拒否 |
| "Draft" | 拒否 | 拒否 | 拒否 |
| "draft"に改行を追加 | 拒否 | 拒否 | 拒否 |

10入力の実行結果では、型と所有キーの両方を検査した方式のみ、許容した2文字列だけを受理した。固定した文字列の集合ならSet.hasを使う設計も検討できる。

## 適用範囲

これは架空データの言語動作の確認であり、JSONスキーマ全体の検証、認可、安全性全般を保証しない。大文字小文字や空白を正規化する必要がある仕様では、明示した正規化規則と検証順序が必要である。実アプリの性能や互換性は未測定。

外部仕様確認日：2026-12-23。第三者コード・画像・内部開発資料の転載なし。
