# AtomS3R-CAM v1Bでは地磁気センサーが省略されている

2026年12月31日確認。M5Stackの公式製品比較表と変更履歴によると、2026年12月29日に発売されたAtomS3R-CAM v1Bは旧版とセンサー構成が異なる。

| SKU | 慣性・地磁気センサー |
|---|---|
| C126-CAM | BMI270、BMM150 |
| C126-CAM-V1B | BMI270のみ |

両版ともGC0308カメラとESP32-S3-PICO-1-N8R8を搭載し、FlashとPSRAMは各8MBと記載されている。

## 設計上の注意

同じ製品名でも地磁気センサーの有無が異なるため、購入時にSKUを確認する。ファームウェアではセンサーの存在確認と、地磁気センサーがない場合の処理を設けるとよい。6軸IMU単独では一般に絶対方位の長期ドリフトを拘束できないため、絶対Yawが必要なら別の観測手段を検討する。

## 根拠と限界

[メーカー公式製品情報](https://docs.m5stack.com/en/core/AtomS3R-CAM) のProduct ComparisonとVersion Changeを確認した。上記は公開仕様と一般的な設計上の注意であり、実機比較や既存ファームウェアの動作検証は行っていない。

## AI Chatbot KitのSKUにも注意

公式ストアの変更履歴では、音声ベース付きのAtomS3R-CAM AI Chatbot Kit v1B（K147-CAM-V1B）は2026年12月18日発売で、同じくBMM150を削除している。単体のC126-CAM-V1BとはSKU・発売日が異なる。キットの実機互換性も未検証。

[公式ストア：AI Chatbot Kit v1B](https://shop.m5stack.com/products/atoms3r-cam-ai-chatbot-kit-8mb-psram-v1b)（2026年12月31日確認）。
