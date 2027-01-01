# Technical Knowledge

実機検証、製品の互換性、トラブルシューティング、ロボット・電子工作などから得られた技術的知見を整理しています。

## 記事

- [LOE LUP8Aのガススプリング式アームへの換装](articles/loe-lup8a-gas-spring-conversion.md)
- [WindowsのeGPU再接続は認識と実動作を分けて確認する](articles/egpu-reconnection-functional-check.md)
- [ESCの始動不良は通信・電源・チャネル・設定読出しを分けて確認する](articles/esc-diagnostic-layer-separation.md)
- [組込み機器のFlashバックアップと復元成功を分けて検証する](articles/firmware-backup-restore-verification.md)
- [PDFの互換性エラーは構造・検索性・受理を分けて検証する](articles/pdf-compatibility-and-content-verification.md)
- [PCBのパッド検証は中心座標と銅箔外形を分けて確認する](articles/pcb-pad-center-vs-copper-outline.md)
- [MATLAB・SimulinkのRaspberry Pi Pico対応とリアルタイム制御の区別](articles/matlab-pico-support-and-realtime-boundaries.md)
- [3D座標変換の順序と独立検証：拡縮・回転・移動を分けて考える](articles/affine-transform-order-and-independent-verification.md)
- [SVGの水平・垂直線はPlaywrightの可視性判定と描画を分けて検証する](articles/svg-line-playwright-visibility.md)
- [fieldsetのdisabled属性とPlaywrightの子コントロール判定を分けて検証する](articles/fieldset-playwright-disabled-verification.md)
- [G-codeプレビューでは位置不明の区間を勝手につながない](articles/gcode-opaque-position-preview.md)
- [分類結果の順序を保ちながら繰り返し走査を一回にまとめる](articles/single-pass-bucket-classification.md)
- [インスタンス描画の共有固定費とグループごとの損益分岐](articles/instancing-buffer-break-even.md)
- [SPIKEカラーセンサーのRGB取得と独立LED制御は別の機能として確認する](articles/spike-color-sensor-led-rgb-mode-boundary.md)
- [JavaScriptの列挙値は型と所有プロパティを別々に検査する](articles/javascript-enum-exact-string-validation.md)
- [AtomS3R-CAM v1Bでは地磁気センサーが省略されている](articles/atoms3r-cam-v1b-magnetometer-removal.md)
- [iiyama B2888UHSUとGB2888UHSUではPbP同時表示数が異なる](articles/iiyama-b2888uhsu-gb2888uhsu-pbp.md)

各記事では、本人による実機報告・測定結果・推測を区別し、未確認事項や適用範囲を記載します。
