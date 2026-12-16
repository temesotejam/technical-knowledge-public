# fieldsetのdisabled属性とPlaywrightの子コントロール判定を分けて検証する

## 問題

フォームの一群を無効化するUIでは、親の `fieldset` に `disabled` が付いていても、Playwrightでその親自体を `to_be_disabled()` の対象にすると期待と異なる結果になる場合がある。HTMLの無効化規則と、テストライブラリの判定対象は別である。

[HTML標準](https://html.spec.whatwg.org/multipage/form-elements.html#the-fieldset-element)では、fieldsetのdisabled属性は配下のフォームコントロールに効く。ただし最初のlegend内のコントロールは例外となる。[MDNのdisabledプロパティ解説](https://developer.mozilla.org/en-US/docs/Web/API/HTMLFieldSetElement/disabled)によれば、子要素自身のdisabledプロパティがfalseであっても、祖先の無効化によってCSSの `:disabled` に該当することがある。

[Playwrightのactionability仕様](https://playwright.dev/docs/actionability#enabled)がdisabled判定の対象として挙げるネイティブコントロールには、fieldset自身は含まれていない。

## 確認された事例

2026-12-16の公開[PCB Workbench PR #368](https://github.com/temesotejam/pcb-workbench/pull/368)の合成データを使ったブラウザ試験では、fieldsetを対象とした無効化アサーションが失敗した。[失敗CIログ](https://github.com/temesotejam/pcb-workbench/actions/runs/49766914377/job/153315569073)では、期待値はdisabled、実際のPlaywright判定はenabledだった。

[修正後の公開差分](https://github.com/temesotejam/pcb-workbench/pull/368/files)は、親のdisabled属性と、代表的な子ボタン・選択コントロールのdisabled/enabledを個別に確認する方式になっている。[最終CIログ](https://github.com/temesotejam/pcb-workbench/actions/runs/49767008887/job/153315883185)では実Chromiumの統合試験が成功した。特定の合成試験での結果であり、全ブラウザの検証を意味しない。

## 検証例

以下は説明用に独自作成した最小例であり、上記CIのソースの転載ではない。この例自体は独立実行していない。

```html
<fieldset id="settings" disabled>
  <legend>設定</legend>
  <button type="button">適用</button>
</fieldset>
```

```python
from playwright.sync_api import expect

group = page.locator("#settings")
apply = group.get_by_role("button", name="適用")

# 親の属性の存在と実際に操作する子の状態を別に検査
assert group.evaluate("(el) => el.hasAttribute('disabled')")
expect(apply).to_be_disabled()

# 実アプリでは正規のUI操作で状態を変えた後に確認する
# expect(apply).to_be_enabled()
```

Boolean属性は値の文字列より存在の有無が重要である。操作の拒否そのものが重要な場合は、状態変更前後のデータ・イベント・リクエストも別途検証する。

## 適用範囲と限界

disabled属性はサーバー側認可やデータの妥当性検査の代替ではない。カスタム要素、ARIA、legendの例外、独自イベント処理も個別に確認する。今回の事例では実際の操作に関係する子コントロールを選ぶことが重要だった。任意のPlaywrightバージョンや全ブラウザでの挙動、実操作の独立再現は未確認である。

出典は上記公開CI・公開ソース・公式仕様（2026-12-16確認）。個人情報、非公開原本、第三者画像・コードの転載は含まない。
