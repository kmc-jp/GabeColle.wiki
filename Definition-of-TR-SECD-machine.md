# The SECD Machine

## The Lambda Value Calculus

### λ項の定義
```
M -> V | (M M)
V -> A | N
A -> K | λN.M
N -> x | y | ...
```

`M` は term, `V` は value, `A` は answer、`K` は定数を表す。  
`N` は変数であるが、元論文では de Brujin index なので注意。

answer については、「最終的な計算結果」ぐらいにとらえると良さそう。  
プログラムは閉じた項なので、最終結果が変数となることはない。

## The TR-SECD Machine

### TR-SECD で扱うオブジェクトの定義
```
(Closure)      L -> (A, E)
(Stacks)       S -> nil | L :: S
(Environments) E -> nil | (T, L) :: E
(Code)         C -> ret | call | M :: C
(Dumps)        D -> halt | (S, E, C, D)
(Tag)          T -> "x" | "y" | ...
```
`tag` は変数から値への索引として使う。ラムダ抽象の引数名を割り当てることになる。

### TR-SECD の計算、及び実行

#### 1ステップ実行
計算は `step` 関数によって行われる。
```
step : dumps -> dumps
step(L :: S, E, ret, (S', E', C', D')) = (L :: S', E', C', D')
step(S, E, N :: C, D) = (lookup(N, E) :: S, E, C, D)
step(S, E, K :: C, D) = ((K, nil) :: S, E, C, D)
step(S, E, λM :: C, D) = ((λM, E) :: S, E, C, D)
step((λM, E') :: L :: S, E, call, D) = (S, L :: E', M :: ret, D)
step((K, E') :: (K', E'') :: S, E, call, D) = ((δ(K, K'), nil) :: S, E, ret, D)
step(S, E, (M M') :: ret, D) = (S, E, M' :: M :: call, D)
step(S, E, (M M') :: C, D) = (nil, E, M' :: M :: call, (S, E, C, D))  (C != ret)
```

`lookup` は以下で定義される。変数名を索引として環境から対応するオブジェクトを取り出すのに使う。
```
lookup : tag -> closure.
lookup(t, (t, L) :: E) = L
lookup(t, (t', L) :: E) = lookup(t, E)   (t' != t)
```

#### エントリポイント
プログラムのエントリポイントは関数 `run` である。
```
run : dumps -> answers
run(L :: S, E, ret, halt) = real L
run D = run(step D)
```

ここで、関数 `real` は以下で定義される。クロージャから計算結果を取り出す関数である。
```
real : (terms, environments) -> terms
real(M, nil) = M
real(M, L :: E) = real(subst(M, butt(real L, E), 1), E)
```
(TODO: de Brujin index で定義されているので書き換える)

初期状態として環境が `nil` なのであれば、`run` の呼び出し結果の環境も `nil` になる（はず）ため、単純な実装においては `real` は無用かもしれない。


#### 各計算ステップの簡単な説明
```
step(L :: S, E, ret, (S', E', C', D')) = (L :: S', E', C', D')
```
`ret` によって呼び出しもとに計算結果を返す。計算結果は現在のスタックの先頭 `L` である。  
結果を返したあとは、呼び出し時点の状態に戻す必要があり、これはダンプに保存されている。

```
step(S, E, N :: C, D) = (lookup(N, E) :: S, E, C, D)
```
変数を参照する。関数 `lookup` は現在の環境から与えられた変数に対応する値を返す。  
得られた値はスタックの先頭に積まれる。

```
step(S, E, K :: C, D) = ((K, nil) :: S, E, C, D)
```
定数をスタックに積むだけ。定数は環境が必要ないので nil を与えている。

```
step(S, E, λM :: C, D) = ((λM, E) :: S, E, C, D)
```
λ抽象、すなわち関数をスタックの先頭に積む。

```
step((λM, E') :: L :: S, E, call, D) = (S, L :: E', M :: ret, D)
```
関数呼び出しに対応する。引数 `L` を、関数とペアになっている環境 `E'` に追加し、本体 `M` の評価に入る。  
関数呼び出しなので呼び出し元に結果を返すため、コードの末尾に `ret` が追加されている。  
コードが `call` のみしかないことに注意。定義から call はこのような状況でしか現れない。

```
step((K, E') :: (K', E'') :: S, E, call, D) = ((δ(K, K'), nil) :: S, E, ret, D)
```
todo.

```
step(S, E, (M M') :: ret, D) = (S, E, M' :: M :: call, D)
```
末尾関数呼び出し。単純に関数と引数をばらし、コードの先頭が引数となるように追加する。  
関数呼び出しが末尾にあるため、現在のステートをダンプする必要がない。

```
step(S, E, (M M') :: C, D) = (nil, E, M' :: M :: call, (S, E, C, D))  (C != ret)
```
末尾でない位置の関数呼び出し。関数と引数をバラすところは同じ。  
末尾呼び出しではないので、現在の呼び出し側のステートをダンプする必要がある。  
これは新しくスタック領域を確保することに対応する。

### 実行例
```
((λf.λx.f x) (λx.x)) 0
```
を TR-SECD machine で計算する。
```
run (nil, nil, (((λf.λx.f x) (λx.x)) 0) :: ret, halt)
= run(step(nil, nil, (((λf.λx.f x) (λx.x)) 0), halt))
= run(nil, nil, 0 :: ((λf.λx.f x) (λx.x)) :: call, halt)
= run(step(nil, nil, 0 :: ((λf.λx.f x) (λx.x)) :: call, halt))
= run((0, nil) :: nil, nil, ((λf.λx.f x) (λx.x)) :: call, halt)
= (長いので、以降は step をいちいち明示しないこととする)
= run(nil, nil, (λx.x) :: (λf.λx.f x) :: call, ((0, nil) :: nil, nil, call, halt))
= run((λx.x, nil) :: nil, nil, (λf.λx.f x) :: call, ((0, nil) :: nil, nil, call, halt))
= run((λf.λx.f x, nil) :: (λx.x, nil) :: nil, nil, call, ((0, nil) :: nil, nil, call, halt))
= run(nil, ("f", λx.x, nil) :: nil, (λx.f x) :: ret, ((0, nil) :: nil, nil, call, halt))
= run((λx.f x, ("f", λx.x, nil) :: nil), ("f", λx.x, nil) :: nil, ret, ((0, nil) :: nil, nil, call, halt))
= run((λx.f x, ("f", λx.x, nil) :: nil) :: (0, nil) :: nil, nil, call, halt)
= run(nil, ("x", 0, nil) :: ("f", λx.x, nil) :: nil, (f x) :: ret, halt)
= run(nil, ("x", 0, nil) :: ("f", λx.x, nil) :: nil, x :: f :: call, halt)
= run((0, nil) :: nil, ("x", 0, nil) :: ("f", λx.x, nil) :: nil, f :: call, halt)
= run((λx.x, nil) :: (0, nil) :: nil, ("x", 0, nil) :: ("f", λx.x, nil) :: nil, call, halt)
= run(nil, ("x", 0, nil) :: nil, x :: ret, halt)
= run((0, nil) :: nil, ("x", 0, nil) :: nil, ret, halt)
= real (0, nil)
= 0
```

## References
[The Tail-Recursive SECD Machine](http://www.ccs.neu.edu/home/ramsdell/papers/trsecd.pdf)