# Visitorパターン

「処理」を訪問者である Visitor オブジェクトに記述することで、処理の追加を簡単にする.
処理対象となる Acceptor オブジェクトは、Visitor オブジェクトを受け入れる accept(Visitor visitor)メソッドを実装している必要がある.

## 内容

visitorオブジェクトが変わっても,スーパークラスが同じであれば同じacceptメソッドで対応することができる.
例えば以下のように家庭訪問を例に取ると,各家庭(Homeを継承しているSuzukiHomeなど)はVisitorオブジェクトがRookieTeacherでなくとも,Teacherを継承しているクラスなら既存のacceptで問題なく受け入れることができる

![2018-02-25 17 10 58](https://user-images.githubusercontent.com/28553654/36639387-dfdf5944-1a4e-11e8-99eb-16dbed1ef77b.png)

よって,Visitorパターンのクラス図は以下のようになる.

![2018-02-25 17 10 45](https://user-images.githubusercontent.com/28553654/36639389-e29238f0-1a4e-11e8-976e-fd0e1be113d9.png)
