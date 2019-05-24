# 概要
layer0 の pure Lisp コードからλ項への変換についてのまとめ。

## 定数 `K`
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
     | Pair(M, M)
     | nil
```

`Lazy` はラムダ項（定数含む）を一旦定数としてくるむことで、SECD マシンが実行しないようにするため。

TODO1: そういえば環境の扱いについて深く考えてなかった。  
TODO2: `Pair` を派生形式として入れるとしても、`K` じゃなくて `M` に入れるべきなのでは、という気持ちもある。この場合δ関数を `K * M -> M` にしないと行けないけど…

## pure Lisp の BNF
[Layer0 Lisp](https://github.com/kmc-jp/GabeColle/wiki/Lisp)にかかれている EBNF だと構文解析が若干やりにくいので、以下のように解釈した。

```
sexp1 := "(" sexp2 ")" | symbol
sexp2 := "ATOM" sexp1
       | "EQ" sexp1 sexp1
       | "CAR" sexp1
       | "CDR" sexp1
       | "CONS" sexp1 sexp1
       | "IF" sexp1 sexp1 sexp1
       | "QUOTE" sexp1
       | "LAMBDA" "(" arg* ")" sexp1
       | sexp1 sexp1
symbol := "A" | "B" | ...
```

## Lisp からラムダ項への変換規則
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

## デルタ規則
δ関数は、元論文だと何故か `K * K -> K` になっているが、明らかに不便なので `K * A -> A` に変更する。  

```
δ(IfGuard, true) = IFTrue1
δ(IfGuard, nil) = IFFalse1
δ(IfTrue1, Lazy(M)) = IfTrue2(M) // TODO
δ(IfTrue2(M), Lazy(M'))) = M // TODO
δ(IfFalse1, Lazy(M)) = IfFalse2
δ(IfFalse2, Lazy(M)) = M // TODO
δ(Eq1, A) = Eq2(A)
δ(Eq2(Symbol(s)), Symbol(s)) = true  (s = s')
δ(Eq2(Symbol(s)), Symbol(s')) = nil  (s != s')
δ(Atom, Symbol(s)) = (Quote T)
δ(Atom, _) = (Quote ()) // TODO
δ(Car, Pair(M, _)) = M // TODO
δ(Cdr, Pair(_, M)) = M // TODO
δ(Cons, M) = Cons1(M) // TODO
δ(Cons1(M), M') = Pair(M, M') // TODO
δ(Quote, Lazy(M)) = M // TODO
otherwise = error
```

評価しないように `Lazy` でくるむ仕事をパーサーがやる羽目になってるけどこれでいいんかなあ。

TODO1: というか、`Pair` が `M` 持ってるせいで型があってないね。どうしようかな。`A` しか来ないって前提でいい？（これ本当？  
TODO2: `A` しか来ないって制限をかけることにためらいがあるのは大体 `QUOTE` のせい。`A` じゃない項が普通にくる気がする。