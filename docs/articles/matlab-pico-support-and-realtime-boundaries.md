# MATLAB・SimulinkのRaspberry Pi Pico対応とリアルタイム制御の区別

2026年12月1日確認。以下はメーカー公式文書に基づく互換性調査であり、実機試験結果ではない。

## 対応する環境

| ボード | MATLAB（R2026b）のArduinoサポート | SimulinkのArduinoサポート |
|---|---|---|
| Pico | USB | 対応（R2024b以降） |
| Pico W | USB・Wi-Fi | 対応（R2024b以降） |
| Pico 2 | USB | 今回の公式対応一覧に記載なし |
| Pico 2 W | USB・Wi-Fi | 今回の公式対応一覧に記載なし |

PicoはLinuxを動かすRaspberry Piとは異なるマイコンボードであり、MathWorksのArduino用サポートパッケージを確認する。Pico 2系のMATLAB対応開始版は今回独立確認できなかったため、R2026bでの掲載確認に限定する。Simulink一覧への未掲載は、非公式な実装や将来の対応を否定するものではない。

## 3種類の利用方法を分ける

- MATLABのArduinoサポート：PCからボードの対応I/Oを操作する。接続時に既存ファームウェアが書き換わる場合がある。
- SimulinkのArduinoサポート：対応するモデルをボード向けにビルド・配置する。利用できるブロックやピンには制約がある。
- 独自ファームウェアとMATLABのシリアル通信：ボード側がUSB CDC等でシリアルポートを提供し、MATLABの `serialport` でデータを送受信する。Arduinoサポートの対応機種一覧とは別の方法である。

例えば、独自ファームウェアが改行付きASCIIデータを出力する場合、MATLAB側では次のように受信できる。ポート名と通信設定は環境に合わせる。以下は未実行の例。

```matlab
serialportlist("available")
s = serialport("COM3", 115200);
configureTerminator(s, "LF");
line = readline(s);
clear s
```

## 制御周期とログの評価（設計上の考察）

PCから命令を送れることは、一定周期での制御を保証しない。高速制御ではボード側に制御ループと取得時刻の記録を置き、PCは指令・可視化・解析を担当する構成が候補となる。USB到着時刻とセンサ取得時刻を区別し、連番、欠損、周期ジッタ、遅延、最大バッファ占有率を別々に確認する。PIO、DMA、SDIO、複数周辺機器の同時利用や独自拡張基板の互換性は、サポート一覧に載っていることだけでは保証されない。

## 出典

- [MathWorks: MATLAB Supported Hardware (R2026b)](https://nl.mathworks.com/help/matlab/supportpkg/supported-hardware.html)
- [MathWorks: arduino](https://www.mathworks.com/help/matlab/supportpkg/arduino.html)
- [MathWorks: Simulink Supported Arduino and Arduino Compatible Hardware](https://www.mathworks.com/help/simulink/supportpkg/arduino_ug/supported-arduino-hardware.html)
- [MathWorks: Simulink Support Package for Arduino Hardware](https://www.mathworks.com/matlabcentral/fileexchange/40312-simulink-support-package-for-arduino-hardware)
- [MathWorks: serialport](https://www.mathworks.com/help/matlab/ref/serialport.html)

実機接続・モデル生成・書込み・制御周期の計測は未実施。個々の製品版、OS、ライセンス、サポートパッケージ、ボード設定は利用前に確認する。

