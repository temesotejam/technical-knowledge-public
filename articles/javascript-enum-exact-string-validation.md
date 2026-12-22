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

## 追補：UTF-8のバイト上限と文字列長は別の検査（2026-12-23）

文字列やJSONの容量制限がUTF-8バイト単位で指定される場合、JavaScriptの length はUTF-16コード単位数であり、そのままバイト数として使えない。[String.length](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/length) と [TextEncoder.encode](https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder/encode) の説明を確認した。

独立Node.js試験（架空データ、2026-12-23）：

| 文字列 | length | UTF-8バイト数 |
|---|---:|---:|
| abc | 3 | 3 |
| 猫 | 1 | 3 |
| 🙂 | 2 | 4 |
| 猫猫 | 2 | 6 |

```js
const fits = v => typeof v === "string" &&
  new TextEncoder().encode(v).byteLength <= 6;
```

6バイト上限で abc、猫、🙂、猫猫、aaaaaa を受理し、aaaaaaa、猫猫a、配列 ["abc"] を拒否する8件すべてが期待値と一致した。JSON全体の上限なら、例えば `new TextEncoder().encode(JSON.stringify({label: "🙂"})).byteLength` は16バイト（文字列lengthは14）となり、フィールド単体ではなく実際に送るシリアライズ結果で判定する。これは合成入力の確認であり、ネットワーク圧縮後のサイズ、受信前の入力制限、パーサの資源制限、実アプリ性能は別途検証が必要である。
