# 概要
layer0 の pure Lisp コードからλ項への変換についてのまとめ。

```
K :=   IfGuard
     | IfTrue1 | IfTrue2(M)
     | IfFalse1 | IfFalse2
     | Eq1 | Eq2(M)
     | Atom
     | Car | Cdr
     | Cons1 | Cons2(M)
     | Quote
     | Lazy(M)
```

`Lazy` はラムダ項（定数含む）を一旦定数としてくるむことで、SECD マシンが実行しないようにするため。

TODO1: そういえば環境の扱いについて深く考えてなかった。

## 変換規則
```
(atom x) -> (Atom x)
(eq x y) -> ((Eq1 x) y)
(car x)  -> (Car x)
(cdr x)  -> (Cdr x)
(cons x y) -> ((Cons1 x) y)
(if x y z) -> (((IfGuard x) Lazy(y)) Lazy(z))
(quote x) -> (Quote Lazy(x))
(lambda (x1 .. xn) y) -> (lambda x1.(..(lambda xn. y)..))
```

`quote` で `Lazy` でくるんでいるのは、評価を防ぐため。

`if` についても同様で、`x` に応じてどちらを評価するかが決めるようにするため。