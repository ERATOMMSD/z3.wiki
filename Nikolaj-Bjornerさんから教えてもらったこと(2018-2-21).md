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
具体例をみつけてそこから一般例にするんだ！(あとでかく。QEとCADのアイデア)

## おしえてもらった資料
## メモ
https://drive.google.com/open?id=1efv8_4bUo5BRTKQRpv4vAU0BkV9bZmbl