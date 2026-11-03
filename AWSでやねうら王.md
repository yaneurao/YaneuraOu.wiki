# AWSでやねうら王を動かす手順についてです

Windows環境 + 将棋所で使う場合について書いています。他の環境で使う場合も、参考になると思います。

🌈 やねうら王チームの勉強会の動画

[![AWSでやねうら王を動かす手順を動画で解説](https://img.youtube.com/vi/Qiv4pqVA-is/0.jpg)](https://www.youtube.com/watch?v=Qiv4pqVA-is)

**手元のPCとEC2の関係**

操作画面は手元に残し、重い探索をEC2で行います。

```mermaid
flowchart TB
  gui["手元のWindows<br/>将棋所"] <-->|"USIの標準入出力"| bat["aws-engine.bat<br/>SSHを起動"]
  bat <-->|"SSH接続"| engine["EC2のUbuntu<br/>やねうら王"]
  eval["EC2上のevalフォルダ"] --> engine
```

評価関数は手元のPCだけでなく、エンジンを実行するEC2側にも配置します。

## AWS EC2起動

AWS EC2を借りて起動します。

UbuntuのLTS版（例えば24.04 LTS）を選び、使用するコンパイラが入ることを確認します。ARM系インスタンスではx86用の実行ファイルは動かないため、CPUに合うターゲットでビルドしてください。

⚠ このあとsshで接続するので、キーペアは .pem 形式のほうを選択してください。

## sshで接続してみます。

コマンドプロンプトから。

> ssh -i "保存したpemファイルの名前.pem" ubuntu@【ここにIPアドレス】

⚠ コマンドプロンプトは、保存したpemファイルのある場所で開いてください。

💡 sshコマンドは、Windows 10 RS4(1803)以降、もしくはWindows 11ならば最初から使える状態になっています。

## sshコマンドを使う時にUNPROTECTED PRIVATE KEY FILEと出たら

秘密鍵のアクセス権限設定に余計なものが付いていると起きる現象です。
（例: 「`NT AUTHORITY\Authenticated Users` : そのコンピュータにログイン出来る人全部」から読み取り可能な場所に秘密鍵ファイルを配置している）

LinuxでSSHを使う場合も、SSH鍵のパーミッションとかが他の一般ユーザーから読み取り可能だったり不適切だと起きるエラーです。

Windowsの場合、Cドライブ直下に掘った、アクセス権限を弄っていない（`NT AUTHORITY\Authenticated Users` からのアクセスが許可されている）作業用フォルダを使っていて、そこに秘密鍵を置こうととした時などに起きやすいです。

- Linuxならパーミッションを600に変更。
- Windowsならそのファイルにアクセス可能なユーザーを自分だけに変更する。
    - 解決しない時　👉 ユーザーフォルダ (`C:\Users\%USERNAME%\`) の下であれば、変なこと（ユーザーフォルダに他ユーザーからのアクセス権限を追加してしまっている、など）をしていなければ、標準ではそのユーザー(+SYSTEM+Administrators)でしかアクセスできない権限設定になっているので、ユーザーフォルダの下にSSH秘密鍵を格納するためのフォルダを作成して入れるのがお勧め。

💡 参考 : SSHでUNPROTECTED PRIVATE KEY FILEと言われたら : https://note.affi-sapo-sv.com/ssh-unprotected-key.php


## VSCode + SSH Remote

VSCode + SSH Remoteを用いて、ソースコードや評価関数ファイルなどを転送します。

## やねうら王をビルドします

- makeを使えるようにして、 👉  [makeコマンドが使えるまで](やねうら王のビルド手順#makeでビルドする場合)
- makeコマンドでビルドします。 👉  [makeでビルドする場合](やねうら王のビルド手順#makeでビルドする場合)

## engineの.batファイルを作成します。

例えば、aws-engine.bat というファイルを新規に作成して、以下の内容にします。

```aws-engine.bat
ssh -i "保存したpemファイルの名前.pem" ubuntu@【ここにIPアドレス】 ./YaneuraOu-by-gcc
```

⚠ この .batファイルと同じフォルダに .pemファイルが存在している必要があります。

初回はコマンドプロンプトから手動で接続し、[EC2のホスト鍵の確認方法](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connection-prereqs.html)に従って接続先を確認してから鍵を登録します。その後にGUIへ登録すれば、通常は初回確認の入力待ちを避けられます。

次は接続確認を15秒間隔で送る例です。実行ファイルはリモートのホームフォルダに置く想定です。秘密鍵のパスを`.bat`の場所から指定するため、`%~dp0`を使っています。

```bat
@echo off
ssh -i "%~dp0保存したpemファイルの名前.pem" -o ServerAliveInterval=15 ubuntu@【ここにIPアドレス】 ./YaneuraOu-by-gcc
```

エンジンの`eval/`もリモートの実行ファイルと同じフォルダに配置します。パスが異なる場合は実際の配置に合わせてください。

## 将棋所でエンジンとして登録します

上で作成した.batファイルは、将棋所からエンジンとして登録できます。


## AWS利用上の注意事項

AWSを初めて使う時は、大きなスペックのインスタンスを使わせてもらえないかも知れません。その場合は、利用枠を広げる申請が必要になります。

👉 オンデマンドインスタンスの EC2 vCPU 制限引き上げをリクエストをする方法を教えてください。 : https://aws.amazon.com/jp/premiumsupport/knowledge-center/ec2-on-demand-instance-vcpu-increase/

AWSのインスタンスを使い終わったら、AWSのダッシュボードで

- 起動中のインスタンスが0になっているか
- ボリュームの数が0になっているか
  - ストレージ容量に対してもわずかだがお金がかかり続ける。

を必ず確認するようにしましょう。

停止・終了後もEBSボリュームやスナップショット、パブリックIPv4などの課金が残る場合があります。削除するデータを確認したうえで、請求画面も確認してください。詳しくは[AWSのインスタンス状態と課金](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)を参照してください。
