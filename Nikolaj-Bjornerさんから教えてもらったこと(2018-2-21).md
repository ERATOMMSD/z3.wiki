## μZに入っているPDRはinterpolant生成にiZ3を利用しているのか？
### なぜ聞いたのか
末永さんと奥殿とでZ3のshellからPDRのinterpolant生成までの流れを追っていたが、
src/muz/pdrのなかでiz3への繋りが見つけられなかったし、pdr_farkas_learner.cppというファイルが見つかったので、
ひょっとしてμZはiZ3を利用していないのではという話になったから。
### こたえ
No。そのあたりの計算も自前でやっている。
また、実際には計算しているのはinterpolantでなく**half-interpolant**である。
### Half-interpolant
A(x, y)⇒B(y)が成り立っているとする。I(y)がA(x, y)とB(y)の**half-interpolant**であるとは、
A(x, y)⇒I(y)⇒B(y)が成立していることである。I=Bとすれば自明に成立するが、これらのうちできるだけ弱いものを求めたいらしい。

TODO: 実際に計算しているコードはどこ？

例えば、
```
(A1(x, y)≦b1 ∨ …)∧…∧(An(x, y)≦bn∨…)∧¬B(y)
```
がinfeasibleであることがわかったら、それぞれのclauseから1つずつ式を取り出してきた
```
(A1(x, y)≦b1)∧…∧(An(x, y)≦bn)∧¬B(y)
```
もinfeasibleであることがわかる(B(y)も線形不等式)。ここでFarkasを用いる。
ここで使うFarkasは次の形(一般の場合より多分弱まっている):
```
Ax≦bがinfeasibleならば、ある非負の列ベクトルyがあって、0=yAx, -1=ybとできる。
言い換えるなら、A_1x≦b_1,…,A_nx≦b_nがinfeasibleなら、うまくこれらの線形不等式を非負倍して足し合わせて0≦-1が作れる。
```
ここで、<が出てきたときにはinfinitesimalなεを使って書き直せばなんとかなるらしい(線形なので、εどうしのかけ算をしたときにどうなるかは考える必要がない、ということらしい。本当になんとんかなるのかはあんまり確かめていない)。

ここからhalf-interpolantをどう計算するのかは聞いていなかったのだが、多分次のようにする:
* (A_1(x, y)≦b_1)∧…∧(A_n(x, y)≦b_n)⇒B(y)≦cが成立しているとして、(A_1(x, y)≦b_1)∧…∧(A_n(x, y)≦b_n)とB(y)≦cとのhalf-interpolantを求めたいとする。
* 仮定より、(A_1(x, y)≦b_1)∧…∧(A_n(x, y)≦b_n)∧B(y)>cはinfeasibleになる。
* B(y)>0は、-B(y)≦c-εに直しておく。
* Farkasより、λ_1 A_1(x, y) + … + λ_n A_n(x, y) + λ (-B(y))=0かつλ_1 b_1+…+λ_n b_n + λ(c-ε)=-1をみたす非負数λ_1,…,λ_nとλがある(modulo εでなの？)
* これで、λ_1 A_1(x, y) + … + λ_n A_n(x, y) + λ(-B(y))≦λ_1 b_1 + … + λ_n b_n + λ(c-ε)がhalf-interpolatnになる(とおもう)

## SPACERについて
結構見失ったので想像が多分に入ってます。
###
A(x, y)があったときに、B(y)⇒∃x. A(x, y)がみたされるようなB(y)のうち、できるだけ強いものを求めたいらしい。
### 例
たとえば、
```
A(x, y_1, y_2, z_1, z_2)=(x≦y_1)∧(x≦y_2)∧(z_1≦x)∧(z_2≦x)
```
を考える。
∃x. A(x, y)は、(人間が考えればすぐに)max(z_1,z_2)≦min(y_1,y_2)とわかる。
### SPACERのときかた(model based projection)
Aからなんとかして、
```
(y_1≦y_2≦z_1≦z_2)∨(y_2≦y_1≦z_1≦z_2)∨(y_1≦y_2≦z_2≦z_1)
```
という式を作ってみる。∨で区切られた式はそれぞれ、**それを満足するようなy_1,y_2,z_1,z_2の割り当てが1つでもあれば、その式が∃x.Aをimplyするようにできている**。あとは、それぞれの式の割り当てを探すことになる。

BjornerさんはQEとCADとの関連を言っていて、確かに似ている気がする。
CADはQEの技法で、多変数の多項式に終結式とSturmの定理とを使って、ユークリッド空間を細かい「細胞」に分解する。
その細胞1つ1つは、そのなかから1点を拾ってきてその性質を調べれば、その細胞のどの点も同じ性質を持つように作られている。
詳しくは下記のtutorialをすすめられた。

## おしえてもらった資料
- model based projectionについて: http://theory.stanford.edu/~nikolaj/nus.html#/sec-contents の23章
- IC3について: http://theory.stanford.edu/~nikolaj/q.html#/sec-contents
## メモ
https://drive.google.com/open?id=1efv8_4bUo5BRTKQRpv4vAU0BkV9bZmbl