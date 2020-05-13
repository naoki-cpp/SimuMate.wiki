## 起動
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
## mmLaunch
OOMMFが起動するとまず最初にmmLaunchという名前のウィンドウが立ち上がる．

![画像の説明](https://github.com/naoki-cpp/SimuMate/wiki/images/oommf/mmLaunch.png)

ローカルホストとユーザのチェックをつけると画像のようにメニューが表示される．
## 各アプリケーションの概要
[User's Guide](https://math.nist.gov/oommf/doc/userguide12a5/userguide12a5_20120928.pdf)
による各アプリケーションの説明は以下．
- mmArchive: to auto-save scalar and vector field data
- mmDataTable: to display current values of scalar outputs
- mmDisp: to display vector fields
- mmGraph: to form x-y plots
- mmProbEd: to grab/modify a problem for mmSolve2D or Oxsii
- mmSolve2D: to control the 2D solver
- Oxsii: to control the 3D solver

OOMMFでは.imfファイルで記述された問題を解く．2Dの問題はmmSolve2D，3Dの問題はOxsiiで解く．
mmSolve2DまたはOxsiiが吐く結果をmmArchive，mmDataTable，mmDisp，mmGraph
などに送るとデータを保存したり可視化したりすることができる．
問題の飽和磁化や物質を変更するにはmmProbEdを使うとよい．
## Examples
`/home/docker/.local/oommf/app/oxs/examples`にすぐに使える.imfファイルが入っている．
## 参考文献
- [User's Guide](https://math.nist.gov/oommf/doc/userguide12a5/userguide12a5_20120928.pdf)