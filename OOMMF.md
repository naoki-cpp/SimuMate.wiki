## 概要
Tcl/Tkを用いたGUIアプリケーション．磁性シミュレーションができる．
Exampleが`oommf/app/mmpe/examples`以下にあるので，これに物質のパラメータを変えて遊べる．

OOMMFはLandau-Lifshitz方程式

<img src="https://latex.codecogs.com/gif.latex?\frac{d}{dt}\vec{M}=-|\overline{\gamma}|\vec{M}\times{}\vec{H}_{{\mathrm{eff}}}-\frac{|\overline{\gamma}|\alpha}{M_{s}}\vec{M}\times{}(\vec{M}\times{}\vec{H}_{\mathrm{eff}})" />

を積分して磁化を数値計算する．ここで<img src="https://latex.codecogs.com/gif.latex?\overline{\gamma}" />はLandau-Lifshitz gyromagnetic ratio．<img src="https://latex.codecogs.com/gif.latex?\alpha" />はダンピング係数．

Landau-Lifshitz-Gilbert方程式の場合は[ここ](https://math.nist.gov/oommf/doc/userguide12b3/userguide/Standard_Oxs_Ext_Child_Clas.html#eq:oxsllode)を参照．

## 参考文献
- [OOMMF公式HP](https://math.nist.gov/oommf/) 
- [OOMMF公式ドキュメント（quickstart）](https://math.nist.gov/oommf/doc/userguide20a2/userguide/quickstart.html)
- [Duncan Parkesのブログ](https://deparkes.co.uk/oommf/oommf-tutorial/)
- [oommf-tutorial-part-3-mif-examples](https://deparkes.co.uk/2014/05/27/oommf-tutorial-part-3-mif-examples/) 
- [OOMMFが使われた論文](https://math.nist.gov/oommf/bibliography.html)
