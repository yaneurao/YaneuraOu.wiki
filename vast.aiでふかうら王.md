# vast.aiでふかうら王を動かす

Windowsの将棋所から、Vast.ai上のLinux版ふかうら王をSSH経由で使う手順です。画面名や料金は変わるため、[公式Quickstart](https://docs.vast.ai/guides/get-started/quickstart)も確認してください。

**どこで何を動かすか**

手元の将棋所からSSH越しに、Vast.ai上のふかうら王を呼び出します。

```mermaid
flowchart TB
  gui["手元のWindows<br/>将棋所"] <-->|"USIの標準入出力"| bat["vast-engine.bat"]
  bat <-->|"SSH接続"| engine["Vast.aiのLinux<br/>ふかうら王の探索"]
  engine <-->|"モデルの推論"| gpu["借りたGPU"]
  model["Vast.ai上のeval/model.onnx"] --> gpu
```

図のGPUとのやりとりは、エンジン内の推論バックエンドが行います。GUIからGPUへ直接接続する設定は不要です。

## vast.aiとは

GPUを借りられるマーケットプレイスです。価格はホストや時期によって異なり、GPU使用料に加えてストレージ・通信の料金がかかります。料金は[公式Pricing](https://docs.vast.ai/guides/instances/pricing)と実際の見積もりで確認します。

大会中に中断されたくない場合はOn-demandを選びます。Interruptibleは途中で停止する場合があります。On-demandでもホストの障害・通信断などはあり得るので、事前に接続と対局を確認してください。

## アカウントとSSH鍵の準備

1. [Vast.ai](https://vast.ai/)でアカウントと支払い方法を準備し、利用予定に足りる残高を用意します。自動チャージの設定も確認してください。
2. WindowsのPowerShellなどで`ssh-keygen -t ed25519`を実行し、SSH鍵を作ります。
3. 作成された`id_ed25519.pub`の内容をVast.aiのSSH鍵設定に登録します。秘密鍵の`id_ed25519`は登録・公開しません。

詳しくは[公式SSH Connection](https://docs.vast.ai/guides/instances/connect/ssh)と[Windows SSH Guide](https://docs.vast.ai/guides/instances/connect/windows-guide)を参照してください。鍵のパスは、以下では`%USERPROFILE%\.ssh\id_ed25519`とします。

## イメージとインスタンスの選択

TensorRT版は、エンジンとCUDA・TensorRTの組み合わせを合わせる必要があります。古い`22.12-py3`イメージや「Max CUDAが12以上」という条件を現行版にそのまま流用しないでください。

Linux版の環境は、リポジトリの[Dockerfile.fukauraou-tensorrt](https://github.com/yaneurao/YaneuraOu/blob/master/tools/docker/Dockerfile.fukauraou-tensorrt)を基準にします。現在のベースイメージは`nvcr.io/nvidia/tensorrt:26.05-py3`です。ビルド対象の版のDockerfileでタグを確認し、そのイメージに対応するドライバーを持つホストを選びます。

Vast.aiのテンプレートでは、使用するイメージとSSHで接続できる起動モードを選びます。GPUだけでなく、割り当てCPU・RAM・ディスク容量・通信速度も確認してください。詳細は[公式Templates](https://docs.vast.ai/guides/instances/choosing/templates)を参照します。

GPU料金の概算は「時間単価×使用時間」です。例えば30日間なら720時間ですが、ここにストレージ・通信の料金や為替換算が加わります。以前の固定価格・円換算の例ではなく、契約時の表示を使って見積もってください。

## SSHで接続する

インスタンスが起動したら、管理画面のConnectからSSHコマンドを取得します。ホスト名・ユーザー名・ポートはインスタンスごとに異なるので、画面の指定を使ってください。

```bat
ssh -p 【ポート】 -i "%USERPROFILE%\.ssh\id_ed25519" 【ユーザー】@【接続先】
```

最初は手動で接続し、表示されるホスト鍵を確認します。秘密鍵のアクセス権限でエラーになる場合は、[AWSでやねうら王](AWSでやねうら王#sshコマンドを使う時にunprotected-private-key-fileと出たら)の説明も参考にしてください。

ファイル転送にはSCPやVS Code Remote - SSHなどを使えます。GUIからエンジンを登録する前に、対話型SSHで動作を確認します。

## ふかうら王のビルドと配置

以下は上記のTensorRT開発用イメージ内でビルドする例です。rootの場合は`sudo`を省き、一般ユーザーでは必要に応じて付けてください。

```sh
apt-get update
apt-get install -y build-essential clang lld git python3
cd ~
git clone https://github.com/yaneurao/YaneuraOu.git
cd ~/YaneuraOu/source
make clean YANEURAOU_EDITION=YANEURAOU_ENGINE_DEEP_TENSOR_RT_UBUNTU
make -j8 tournament COMPILER=clang++ YANEURAOU_EDITION=YANEURAOU_ENGINE_DEEP_TENSOR_RT_UBUNTU TARGET_CPU=AVX2 ENGINE_NAME=FukauraOu
cp ./YaneuraOu-by-gcc ~/
mkdir -p ~/eval
```

`TARGET_CPU`はホストのCPUに合わせます。モデルを`~/eval/model.onnx`へ転送し、ホームフォルダで`./YaneuraOu-by-gcc`を起動します。

```text
usi
setoption name ModelArchitecture value dlshogi-WCSC28
isready
bench 64 1 1000 default movetime
quit
```

`ModelArchitecture`は配布モデルの指定に合わせます。入玉特徴量つきモデルなら`dlshogi-WCSC35`です。GPUやモデルの設定は[ふかうら王のお勧めエンジン設定](ふかうら王のお勧めエンジン設定)、ビルドの詳細は[ふかうら王のビルド手順](ふかうら王のビルド手順#ubuntuでふかうら王)を参照してください。

## 将棋所に登録する

Windows側に`vast-engine.bat`を作り、次を記入します。SSHコマンドとリモートのエンジン名は**同じ行**に書きます。

```bat
@echo off
ssh -p 【ポート】 -i "%USERPROFILE%\.ssh\id_ed25519" -o ServerAliveInterval=15 【ユーザー】@【接続先】 ./YaneuraOu-by-gcc
```

手動接続と同じアカウント・秘密鍵を使い、リモートのホームフォルダに実行ファイルと`eval/`を配置した想定です。将棋所でこの`.bat`をエンジンとして登録し、読み込み・通常対局・停止まで確認してください。USIは標準入出力を使うため、Web画面用の`-L 8080:localhost:8080`などのポート転送は不要です。

## 終了と料金の確認

必要なモデルやログを手元へ保存してから、使わないインスタンスをDestroyします。Stopはデータを残す操作で、停止中もストレージ料金が発生します。別途作成したボリュームなども利用状況を確認してください。操作とデータ削除の違いは[公式Managing Instances](https://docs.vast.ai/guides/instances/manage-instances)を参照します。

以前の操作画面を説明した[勉強会動画](https://www.youtube.com/watch?v=Qiv4pqVA-is)もありますが、イメージのバージョンや料金・画面名は本ページと公式資料を優先してください。
