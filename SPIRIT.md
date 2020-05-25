## 概要
## インストール
インストールは基本的にはCMakeによるビルドで行う．
というかビルドのみであって`make install`は行わない (https://github.com/spirit-code/spirit/issues/567#issuecomment-630083756)．
## GUI
GUIを使うにはQt Chartsを含めたQt5が必要．SPRITをビルドする際に`SPIRIT_UI_CXX_USE_QT`をオプション
でつけとけばいいみたい．spritフォルダ内に実行ファイルが生成される．
aliasをつけとくなどすると便利．
## 参考文献
- [公式リポジトリ](https://github.com/spirit-code/spirit)
- [公式ドキュメント](https://spirit-docs.readthedocs.io/en/latest/README.html)