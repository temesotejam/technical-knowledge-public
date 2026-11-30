---
title: PDFの互換性エラーは構造・検索性・受理を分けて検証する
date: 2026-11-30
tags: [PDF, compatibility, linearization]
---

# PDFの互換性エラーは構造・検索性・受理を分けて検証する

PDFが閲覧ソフトで正常に表示されても、別の処理系が受け付けるとは限りません。変換後に提出できたとしても、検索可能な文字や図の品質が保持されたかは別の問題です。

## まず区別したい3つの評価

| 評価 | 確認する内容 |
|---|---|
| 内部構造 | PDFの版、リニアライズ、相互参照情報、構造上のエラー |
| 文書品質 | 文字抽出、フォント埋込み、ページ寸法、図形・リンク |
| 互換性 | 実際に対象の処理系で受理され、必要な処理を完了できるか |

リニアライズ（Fast Web View）は、ファイル全体の受信前から一部のページを表示しやすくするための内部構造です。画像の圧縮やPDFの容量削減とは別の概念です。再保存後にエラーが解消しても、リニアライズだけが原因だったとは限りません。

## 変換方法の選び方

1. 元のPDFを保管し、まずそのまま利用する。
2. 形式エラーがある場合は、対象システムの要件を確認した上でPDFの構造を再保存する方法を検討する。Adobe Acrobatやブラウザ内蔵のPDF保存などは候補だが、出力は機能やバージョンによって異なる。
3. 仮想プリンターによる印刷再生成は、文字情報、ベクトル図、リンク、注釈などが変わる場合があるため、他の方法が使えないときに検討する。

## 再保存前後の検査

Popplerとqpdfが利用可能な環境での検査例です。以下は変換手順ではなく確認用コマンドです。

```sh
pdfinfo original.pdf
pdfinfo converted.pdf
pdffonts original.pdf
pdffonts converted.pdf
pdftotext -layout original.pdf original.txt
pdftotext -layout converted.pdf converted.txt
qpdf --check original.pdf
qpdf --check converted.pdf
```

ページ数と寸法、ファイルサイズ、PDFの版、リニアライズの有無、抽出テキストの差、必要なフォントの埋込みを確認します。さらに画面上で細い線・数式・図表・文字化け・リンクを比較し、実際の受理を別途確認します。抽出テキストが一致しても、描画やアクセシビリティが完全に一致するとは限りません。

## 適用範囲と未確認事項

これは一般的な検証手順で、特定システムの受理や個別製品の出力品質を保証するものではありません。構造検査はPDF/A等の規格適合検査を代替しません。署名付きPDFの変更は署名を無効化する可能性があるため、元文書を保管し、提出要件に反する変換は避けてください。

## 参考資料

- [qpdf: Linearization](https://qpdf.readthedocs.io/en/stable/linearization.html)
- [qpdf: CLI documentation](https://qpdf.readthedocs.io/en/11.8/cli.html)
- [Poppler: pdfinfo](https://manpages.debian.org/trixie/poppler-utils/pdfinfo.1.en.html)
- [Poppler: pdftotext](https://manpages.debian.org/trixie/poppler-utils/pdftotext.1.en.html)

公開資料の確認日：2026-11-30。個別環境の再現試験ではなく、公開文書に基づく一般的な確認方法です。
