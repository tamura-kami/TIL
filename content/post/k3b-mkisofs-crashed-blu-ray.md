---
title: "K3bの mkisofs crashed エラーを解消する"
date: 2026-09-22
tags:
  - K3b
  - Blu-ray
  - Linux
summary: "BDへの書き込み時に発生した K3b の mkisofs crashed エラーに対して試した対処方法"
---

## ご相談

K3bでBDにファイルを書き込もうとしたところ、`k3b mkisofs crashed` エラーになりました。以下の対処を行った結果、書き込みに成功しました。

## 解決

### バックエンドプログラムの権限を変更する

端末で以下を実行します。

```bash
sudo chmod 4711 /usr/bin/wodim
sudo chmod 4711 /usr/bin/cdrdao
sudo chmod 4711 /usr/bin/growisofs
```

環境によって改善しない場合は、権限を `4775` に変更して試す方法もあります。実行後にPCを再起動します。

### BD-Rの容量に余裕を持たせる

一層式BD-Rでは、追加するデータ量を最大23,609 MB（約23.6 GB）以下に抑えます。K3b画面下部の「Available」バーも確認し、緑色の範囲内に収めます。

### 書き込みアプリをGrowisofsにする

K3bの「設定」→「K3bを設定」から「書き込み」を開き、「高度なGUI要素を表示する」を有効にします。書き込み画面の「Writing app」を `Auto` から `Growisofs` に変更します。

今回はこれらの対処を行い、BDへ書き込めるようになりました。
