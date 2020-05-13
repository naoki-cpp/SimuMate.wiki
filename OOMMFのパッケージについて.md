## パッケージのインストール
パッケージをリコンパイルするには`oommf/oommf.tcl`と同じディレクトリ（このリポジトリのdockerイメージでは`~/.local/oommf`）
において
```
tclsh oommf.tcl pimake distclean && tclsh oommf.tcl pimake upgrade && tclsh oommf.tcl pimake
```
を実行する必要がある．我々のDockerイメージでは，
```
ommf pimake distclean && oommf pimake upgrade && oommf pimake
```
でもよい．
## 参考文献
[Oxs package management](https://math.nist.gov/oommf/doc/userguide20a2/userguide/Oxs_package_management_oxsp.html)