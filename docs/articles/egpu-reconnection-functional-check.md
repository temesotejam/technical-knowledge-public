---
id: PC-20261129-003
title: WindowsのeGPU再接続は認識と実動作を分けて確認する
date: 2026-11-29
updated: 2026-12-01
verification: anonymized-firsthand-observation-and-official-docs
tags:
  - eGPU
  - Windows
  - Code 43
  - Code 22
  - CUDA
---

# WindowsのeGPU再接続は認識と実動作を分けて確認する

## 実機検証から得られた教訓

外付けNVIDIA GPUをWindowsに再接続したとき、デバイスのインストールが成功しても、GPUが実際に使えるとは限りません。

ある実機試験では、同じWindows起動中にポートを変更したところ、CUDAで4 KiBのメモリ書込みと読戻しが一致しました。しかし、その後同じポートに再接続した際には、Code 43とCUDA初期化失敗が発生しました。デバイスのインストール処理の成功終了と、表示ドライバーのアンロード失敗は、成功した試行にも失敗した試行にも記録されていました。

この観察から、ポート変更やインストール成功だけを復旧の判定基準にするのは不十分だと分かります。単一構成での結果であり、原因を特定した試験ではありません。

## 確認方法

| 段階 | 確認するもの |
|---|---|
| 接続 | 現在接続中のGPUがデバイスマネージャーに表示されるか |
| デバイス状態 | 問題コード。以前の非接続デバイスと区別する |
| インストール | SetupAPIログの処理結果。GPUの実動作とは別に記録する |
| GPU管理API | `nvidia-smi`で対象GPUを利用可能な状態として確認できるか |
| 機能試験 | 対象GPUを明示したCUDA初期化、小規模なメモリ確保、書込み・読戻しの一致 |

作業データを保存してから、安全な環境で検証してください。内蔵GPUや別のNVIDIA GPUで処理していないことも確認します。接続条件を変更する場合は、一つずつ変え、同一条件での再試行結果も記録すると、切り分けに役立ちます。

## 適用範囲と限界

Microsoftの説明では、Code 43はドライバーがデバイスの障害を報告したことを示します。これだけで故障箇所や原因の種類は特定できません。

小規模なメモリ転送の成功は、その時点の限定的な機能試験です。描画、長時間の高負荷動作、次回の再接続まで保証するものではありません。Code 43については、再起動なしの確実な復旧手順は確立していません。

## 問題コード22と43を区別する

Code 22はデバイスが無効になっている状態です。Code 43とは区別します。Code 22の場合、作業データを保存し、現在接続されている対象GPUを確認してから、デバイスマネージャーで有効にするか、管理者PowerShellで次のコマンドを実行できます（Windows 10 version 2004以降）。

```powershell
pnputil.exe /enable-device '<対象GPUのデバイスインスタンスID>'
```

山括弧を含む部分は、確認した実際のIDに置き換えてください。別のデバイスを対象にしないよう注意します。

匿名化した実機観察では、Code 22のGPUを有効にすることで、再起動なしに問題コード0、外部画面の復帰、nvidia-smiの正常終了、対象GPUの4 KiB CUDAメモリ書込み・読戻し一致を確認できました。有効化前のCUDA試験結果はありません。この一例は無効化された原因やCode 43に対する効果、今後の安定動作を証明するものではありません。

参考資料：[Microsoft Learn：Code 22](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/cm-prob-disabled)、[PnPUtilコマンド構文](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)。

## 参考資料

- [Microsoft Learn：コード43](https://learn.microsoft.com/ja-jp/windows-hardware/drivers/install/cm-prob-failed-post-start)
- [NVIDIA：nvidia-smi公式ドキュメント](https://docs.nvidia.com/deploy/nvidia-smi/)

実機観察は匿名化し、個別機器の識別子、時刻、診断生ログを除いています。
