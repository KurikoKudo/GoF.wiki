# Adapterパターン
インタフェースの違いを吸収してうまく利用するパターン. 
継承を利用するものと委譲を利用するものの２つの実現方法がある.

## 内容
＊継承を利用する方法

利用したいメソッドを持つクラス(Adaptee)をextendし、利用したいメソッドを定義するインタフェース(Target)
をimplementsする Adapter を間に挟むことで、両者のインタフェースの違いを吸収している

![2018-02-24 19 31 16](https://user-images.githubusercontent.com/28553654/36629467-685bc1ec-1999-11e8-955a-b22d3bb49df5.png)



＊委譲を利用する方法

Target がインタフェースではなく、抽象クラスとして宣言されている場合やAdapteeクラスがfinalで宣言されている時など, 
継承を利用してAdapterが実装できないときにこの方法を用いる.

![2018-02-24 21 36 47](https://user-images.githubusercontent.com/28553654/36630520-d6ef0860-19aa-11e8-8e89-9381ea65f889.png)




