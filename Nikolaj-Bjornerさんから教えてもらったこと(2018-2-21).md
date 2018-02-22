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
## SPACERについて
model-based projection
## おしえてもらった資料
## メモ
https://drive.google.com/open?id=1efv8_4bUo5BRTKQRpv4vAU0BkV9bZmbl