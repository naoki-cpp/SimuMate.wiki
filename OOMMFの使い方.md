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
[User's Guide](https://math.nist.gov/oommf/doc/userguide12a5/userguide12a5_20120928.pdf)
による各アプリケーションの説明は以下．
- mmArchive: to auto-save scalar and vector field data
- mmDataTable: to display current values of scalar outputs
- mmDisp: to display vector fields
- mmGraph: to form x-y plots
- mmProbEd: to grab/modify a problem for mmSolve2D or Oxsii
- mmSolve2D: to control the 2D solver
- Oxsii: to control the 3D solver
## Examples
`/home/docker/.local/oommf/app/oxs/examples`にすぐに使える.imfファイルが入っている．