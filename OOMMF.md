## 概要
Tcl/Tkを用いたGUIアプリケーション．磁性シミュレーションができる．
Exampleが`oommf/app/mmpe/examples`以下にあるので，これに物質のパラメータを変えて遊べる．
## 使い方
### 起動
ターミナルで
```
tclsh ~/.local/oommf/oommf.tcl
```
を実行するとOOMMFが起動する．このリポジトリにあるDockerイメージでは
`oommf`コマンドをエイリアスとして設定しているので，
```
oommf
```
とするだけで起動する．
### mmLaunch
OOMMFが起動するとまず最初にmmLaunchという名前のウィンドウが立ち上がる．
## 参考文献
- [OOMMF公式HP](https://math.nist.gov/oommf/) 
- [OOMMF公式ドキュメント（quickstart）](https://math.nist.gov/oommf/doc/userguide20a2/userguide/quickstart.html)
- [Duncan Parkesのブログ](https://deparkes.co.uk/oommf/oommf-tutorial/)
- [oommf-tutorial-part-3-mif-examples](https://deparkes.co.uk/2014/05/27/oommf-tutorial-part-3-mif-examples/) 
- [User's guide](https://math.nist.gov/oommf/doc/userguide12a5/userguide12a5_20120928.pdf)