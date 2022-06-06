# USIプロトコル対応エンジンの自己対局について

やねうら王/ふかうら王を始めとして、現代の多くの将棋の思考エンジンはUSIプロトコルを採用しています。

USIプロトコル : http://shogidokoro.starfree.jp/usi.html

このUSIプロトコル対応の対局サーバー、対局スクリプトは多数公開されています。

## 対局スクリプト

- engine_invoker : https://github.com/yaneurao/YaneuraOu/blob/master/script/engine_invoker5.py
  - やねうら王で用いている対局スクリプト。
  - ずいぶん昔に書いたものなのでPython2で書かれている。
    - いまどきPython 2.7とかインストールしたくないと思うので、そういう人はDocker環境内でPython2を動かして使うべし。
  - Windows専用。
  - 並列自己対局の機能などが備わっている。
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
