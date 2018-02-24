## Prototypeパターン

　　あらかじめ用意しておいた「原型」からインスタンスを生成するようにするためのパターン

## 内容

  ざっくりいうと複製を作成するためのメソッドを用意すること.
  インスタンス化に時間がかかるメソッドがあるクラスを複数インスタンス化したい場合等に有効. 
  はじめにインスタンス化したクラスを一つ作り, あとはその原型クラスを複製するだけで時間のかかるインスタンス化を省いて生成できる.

![2018-02-25 1 55 46](https://user-images.githubusercontent.com/28553654/36632831-0495d40a-19cf-11e8-84e4-c52269066dc0.png)

  mapなどを活用したprototypekeeperを作成することで, フィールドの値が違うだけの同じようなクラスをいくつも作る必要がなくなる.
  PrototypeKeeper に登録できるインスタンスを、CloneAndCuttable インタフェースを実装するものなどとしておくことで, 
  PrototypeKeeper から取り出せるものはすべて CloneAndCuttable なものとして扱うことができる. (FactoryMethodと同様の効果)

![2018-02-25 1 56 02](https://user-images.githubusercontent.com/28553654/36632835-1366c444-19cf-11e8-9055-9afadcdf4833.png)




  
  
  