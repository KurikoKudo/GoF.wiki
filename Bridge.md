# Bridge

機能と実装を分離して、それぞれを独立に拡張することができるように橋渡しをするパターン

## 内容

実装の変更が考えられるメソッドに関しては、実装用のクラス階層に委譲するように設計する.

具体的には, 実装クラス（ConcreteImplementerA,B）とその親クラス（Abstraction,拡張が予想されるもの）の間にImplementerを挟むことで,
親クラスの拡張(RefineAbstraction)に備える.

![2018-02-25 15 56 44](https://user-images.githubusercontent.com/28553654/36638949-8717f6a4-1a44-11e8-8726-d9f0ff81a24f.png)


