# 概要
layer0 の pure Lisp コードからλ項への変換についてのまとめ。

## 定数 `K`
```
K :=   If
     | IfTrue1 | IfTrue2(A)
     | IfFalse1 | IfFalse2
     | Eq | Eq2(A)
     | Atom
     | Car | Cdr
     | Cons | Cons2(A)
     | Quote(M)
     | Pair(A, A)
     | nil
```

TODO1: そういえば環境の扱いについて深く考えてなかった。  
TODO2: `Pair` を派生形式として入れるとしても、`K` じゃなくて `A` に入れるべきなのでは、という気持ちもある。

## pure Lisp の BNF
[Layer0 Lisp](https://github.com/kmc-jp/GabeColle/wiki/Lisp)にかかれている EBNF だとラムダ項への変換が若干わかりにくので、以下のように解釈した。

```
sexp := "(" sexp* ")"
       | "atom"
       | "eq"
       | "car"
       | "cdr"
       | "(" "lambda" "(" args* ")" sexp ")"
       | "(" "quote" qexp ")"
       | symbol
symbol := "A" | "B" | ...
qsexp := "(" qsexp* ")"
       | "atom" | "eq" | "car" | "cdr" | "cons"
       | "if" | "quote" | "lambda" | symbol
```

`quote` の中身だけ特別な扱いをするために `qsexp` を別に設けてある。

## Lisp からラムダ項への変換規則
```
(atom x) -> (Atom x)
(eq x y) -> ((Eq x) y)
(car x)  -> (Car x)
(cdr x)  -> (Cdr x)
(cons x y) -> ((Cons1 x) y)
(if x y z) -> (((If x) y) z)
(quote x) -> (Quote(x))
(lambda (x1 .. xn) y) -> (lambda x1.(..(lambda xn. y)..))
(lambda () y) -> ((lambda _. y) _)
```

`if` は短絡評価させるのが理想だけど、規則がややこしくなるので一旦なしの方向でやってみる。

無引数ラムダについては、ダミー変数（定数）を用意して関数適用の形で置いておくことにした。

TODO: シンボルと変数の扱いについては、（シンボルの定義によるけど）字句解析のときは全部変数扱いにして、シンボル名とシンボルがすでに入ってる環境を初期状態にすると区別しなくて良くて楽だと思った。

## デルタ規則
δ関数は、元論文だと何故か `K * K -> K` になっているが、明らかに不便なので `K * A -> A` に変更する。  

```
δ(If, true) = IFTrue1
δ(If, nil) = IFFalse1
δ(IfTrue1, A) = IfTrue2(A)
δ(IfTrue2(A), A')) = A
δ(IfFalse1, A) = IfFalse2
δ(IfFalse2, A) = A
δ(Eq, A) = Eq2(A)
δ(Eq2(Symbol(s)), Symbol(s)) = true  (s = s')
δ(Eq2(Symbol(s)), Symbol(s')) = nil  (s != s')
δ(Atom, Symbol(s)) = true
δ(Atom, _) = nil
δ(Car, Pair(A, _)) = A
δ(Car, Quote(Pair(A, A')) = Quote(A)
δ(Car, _) => nil
δ(Cdr, Pair(_, A)) = A
δ(Cdr, Quote(Pair(A, A')) = Quote(A')
δ(Cdr, _) => nil,
δ(Cons, A) = Cons2(A)
δ(Cons2(A), A') = Pair(A, A')
otherwise = error
```

TODO: 'quote' の中身、'pair' じゃなくて 'list' のほうが良さそうな気がする。