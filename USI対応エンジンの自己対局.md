# USIプロトコル対応エンジンの自己対局について

やねうら王/ふかうら王を始めとして、現代の多くの将棋の思考エンジンはUSIプロトコルを採用しています。

USIプロトコル : https://shogidokoro2.stars.ne.jp/usi.html

このUSIプロトコル対応の対局サーバー、対局スクリプトは多数公開されています。

# USI-Xについて

また、USI-XというUSIっぽい(将棋以外でも使える)対局プロトコルでの対局に対応しているものもあります。

対局ゲーム標準通信プロトコルの提案 : https://yaneuraou.yaneu.com/2022/06/07/standard-communication-protocol-for-games/

**自己対局で誰が進行を管理するか**

対局プログラムが盤面と手番を管理し、それぞれのエンジンへ局面を送ります。

```mermaid
flowchart TB
  manager["対局プログラム<br/>局面・手番を管理<br/>時間・勝敗を判定"] -->|"position・go"| first["先手のエンジン"]
  manager -->|"position・go"| second["後手のエンジン"]
  first -->|"bestmove"| manager
  second -->|"bestmove"| manager
```

エンジン同士を直接つなぐのではなく、対局プログラムを介して交互に指させます。

## 対局スクリプト

- engine_invoker : https://github.com/yaneurao/YaneuraOu/blob/master/tools/script/engine_invoker5.py
  - 旧自己対局スクリプト。現在のエンジンで動かす場合は、オプションや時間設定の互換性を確認する必要があります。
  - ずいぶん昔に書いたものなのでPython2で書かれている。
    - Python 3ではそのまま動作しません。またWindows専用APIを使うため、通常のLinux用DockerコンテナにPython 2を入れるだけでは動きません。
  - Windows専用。
  - 並列自己対局の機能などが備わっている。
  - USI-X対応。(指し手の合法性をチェックしていないので)
  - 気が向いたら作り直す。

- Ayane : https://github.com/yaneurao/Ayane
    - やねうら王のサブプロジェクトで作ったPythonからUSI対応エンジンを操作するアダプター
    - Python 3で書かれている。
    - Windows/Linux対応。
    - 自己対局の機能も備わっているがあまり使いやすくないので自己対局目的で使うのはあまりお勧めではない。
  
- TanukiColiseum : https://github.com/nodchip/TanukiColiseum
    - C#で書かれた対局サーバー。
    - Windows専用。
    - GUIつきなので使いやすい。
    - 並列自己対局の機能などが備わっている。

## 対局サーバー

- floodgate : https://wdoor.c.u-tokyo.ac.jp/shogi/
  - 対局サーバー。
  - Rubyで書かれていて、ソースコードが公開されているのでローカルでこのサーバーを立ち上げることも可能。
  - CSAプロトコルが用いられていて、USI対応エンジンをこの対局サーバーに参加させるには、その変換を行うアダプターが必要になる。
    - 将棋所、ShogiGUIか、[usiToCsa.rb](大会に参加する時の設定#usitocsarb)を使うと良い。👉 [大会に参加する時の設定](大会に参加する時の設定)
