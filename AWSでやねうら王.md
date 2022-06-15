# AWSでやねうら王を動かす手順についてです

Windows環境 + 将棋所で使う場合について書いています。他の環境で使う場合も、参考になると思います。

🌈 やねうら王チームの勉強会の動画

[![AWSでやねうら王を動かす手順を動画で解説](https://img.youtube.com/vi/Qiv4pqVA-is/0.jpg)](https://www.youtube.com/watch?v=Qiv4pqVA-is)

## AWS EC2起動

AWS EC2を借りて起動します。

今回は、Ubuntu 20.04を使います。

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

- makeを使えるようにして、 👉  [makeコマンドが使えるまで](やねうら王のビルド手順#makeコマンドが使えるまで)
- makeコマンドでビルドします。 👉  [makeでビルドする場合](やねうら王のビルド手順#makeでビルドする場合)

## engineの.batファイルを作成します。

例えば、aws-engine.bat というファイルを新規に作成して、以下の内容にします。

```aws-engine.bat
ssh -i "保存したpemファイルの名前.pem" ubuntu@【ここにIPアドレス】 ./YaneuraOu-by-gcc
```

⚠ この .batファイルと同じフォルダに .pemファイルが存在している必要があります。

## 将棋所でエンジンとして登録します

上で作成した.batファイルは、将棋所からエンジンとして登録できます。




