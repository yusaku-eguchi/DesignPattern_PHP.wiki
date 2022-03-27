## Factory Methodの利点
Factoryクラスで、インスタンスの生成を行うことで
各種Productのインスタンス生成方法を知ることなく、インスタンスを生成できる。

また各種ProductをProductInterfaceを継承する形で生成することで、呼び出すメソッドを決定し
振る舞いを固定化する。


Factoryクラスでは、createメソッドなどを用意し、引数等でどのインスタンスを生成するか判別するための引数を受け取り
その引数にしたがってProductインスタンスを生成し返却する。

例
各種スライムを生成するFactoryメソッドの場合

SlimeFactoryクラスに定義した、createメソッドの引数で、string $type などを受け取る
もし$type　が　'fire' だった場合
FireSlimeインスタンスを生成し返却

もし$typeが、'heal'だった場合
HealSlimeインスタンスを生成し返却

どちらのスライムもSlimeInterfaceを継承し、メソッドuseSkillを定義していると仮定すると

```
slime1 = SlimeFactory->create('fire');
slime2 = SlimeFactory->create('heal');

slime1->useSkill();
// 炎スライムは火炎放射を使った

slime2 = useSkill();
// ヒールスライムはホイミを使った
```

上記のような使い方となり、使用者はインスタンスを直接生成することなく、目的のインスタンスを生成し
そのインスタンスのメソッドを呼ぶことができる。

