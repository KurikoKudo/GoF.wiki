# Iterator
要素の集まりを保有するオブジェクトの各要素に順番にアクセスする
hasNext(),next()メソッドだけを公開することで, 実体のデータ構造を知らずとも繰り返しを実現する

## 内容

![2018-02-24 15 21 00](https://user-images.githubusercontent.com/28553654/36627412-a894f7e2-1985-11e8-85d1-d54f4df619e5.png)

何らかの集約体が必ずAggregateインタフェースを実装する. 
Aggregateは集約を表すもので, iteratorメソッドだけを持つ.
Iteratorインタフェースには集約体を操作するhasNext(),next()メソッドを定義.
ConcreteAggregateクラスはAggregateを継承したクラスで, 実際の集約体を表す. 
このConcreteAggregateクラスでIteratorオブジェクトを返したいが, Iteratorインタフェースは
インスタンス化できないのでConcreteIterator の役割を果たすクラスを作成する

