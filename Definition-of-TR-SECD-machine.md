# The SECD Machine

## The Lambda Value Calculus

### λ項の定義
```
(Terms)     M -> V | (M M)
(Values)    V -> A | N
(Answers)   A -> K | λN.M
(Variables) N -> "x" | "y" | ...
(Constants) K
```
Note: `N` は変数であるが、元論文では de Bruijn index なので注意。

answers については、「最終的な計算結果」ぐらいにとらえると良さそう。
プログラムは閉じた項なので、最終結果が変数となることはない。

`K` および、後に出てくるδ規則については、長くなるので[別ページ](https://github.com/kmc-jp/GabeColle/wiki/Conversion-from-layer0-Lisp-to-lambda-term)にまとめる。

## The TR-SECD Machine

### TR-SECD で扱うオブジェクトの定義
```
(Closures)     L -> (A, E)
(Stacks)       S -> nil | L :: S
(Environments) E -> nil | (N, L) :: E
(Code)         C -> ret | call | M :: C
(Dumps)        D -> halt | (S, E, C, D)
```
Note: 元論文では de Bruijn のために、環境はクロージャのリストで十分であったが、ここでは変数名を導入しているので、変数とクロージャのペアのリストになっている。

### TR-SECD の計算、及び実行

#### 1ステップ実行
計算は `step` 関数によって行われる。
```
step : dumps -> dumps
step(S, E, C, D)
[VAR]   = (lookup(N, E) :: S, E, C', D)             (C = N :: C')
[CONST] = ((K, nil) :: S, E, C', D)                 (C = K :: C')
[ABST]  = ((λN.M, E) :: S, E, C', D)                (C = λN.M :: C')
[CALL]  = (S, E, M' :: M :: call, D)                (C = (M M') :: ret)
[PUSH]  = (nil, E, M' :: M :: call, (S, E, C', D))  (C = (M M') :: C', C' != ret)
[POP]   = (L :: S', E', C', D')                     (C = ret, S = L :: S'', D = (S', E', C', D'))
[APPLY] = (S', (N, L) :: E', M :: ret, D)           (C = call, S = (λN.M, E') :: L :: S')
[DELTA] = ((δ(K, A), nil) :: S', E, ret, D)         (C = call, S = (K, E') :: (A, E'') :: S')
```

TODO: `[DELTA]` について、今は `(δ(K, A), E), E = nil` だけど、`A` に拡張するなら `nil` じゃだめだったりするかもしれない？ 

`lookup` は以下で定義される。変数名を索引として環境から対応するオブジェクトを取り出すのに使う。
```
lookup : (variables, environments) -> closures
lookup(N, (N, L) :: E) = L
lookup(N, (N', L) :: E) = lookup(N, E)   (N != N')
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
real : (answers, environments) -> answers
real(A, nil) = A
real(A, (N, L) :: E) = real(subst'(A, real L, N), E)
```

`subst(M, V, N)` は `M` 中における `N` の自由な出現を `V` に置き換える。
`subst'(A, V, N)` は `A` 中における `N` の自由な出現を `V` に置き換える。
```
subst : (terms, values, variables) -> terms
subst(A, V, N) = subst'(A, V, N)
subst(N, V, N) = V
subst(N', V, N) = N'  (N != N')
subst((M M'), V, N) = (subst(M, V, N) subst(M', V, N))

subst' : (answers, values, variables) -> answers
subst'(K, V, N) = K
subst'(λN.M, V, N) = λN.M
subst'(λN'.M, V, N) = λN'.subst(M, V, N)  (N != N')
```
Note: 元論文の `subst` は `terms` を返すが、これだと `real` での呼び出しにおいて型が合わないので、 `terms` を返す `subst` と `answers` を返す `subst'` とに分離した。

初期状態として環境が `nil` なのであれば、`run` の呼び出し結果の環境も `nil` になる（はず）ため、単純な実装においては `real` は無用かもしれない。

#### 各計算ステップの簡単な説明
1. [VAR]
   ```
   step(S, E, N :: C', D) = (lookup(N, E) :: S, E, C', D)
   ```
   変数を参照する。関数 `lookup` は現在の環境から与えられた変数に対応する値を返す。
   得られた値はスタックの先頭に積まれる。

1. [CONST]
   ```
   step(S, E, K :: C', D) = ((K, nil) :: S, E, C', D)
   ```
   定数をスタックに積むだけ。定数のクロージャは環境が必要ないので nil を与えている。

1. [ABST]
   ```
   step(S, E, λN.M :: C', D) = ((λN.M, E) :: S, E, C', D)
   ```
   λ抽象、すなわち関数をスタックの先頭に積む。

1. [CALL]
   ```
   step(S, E, (M M') :: ret, D) = (S, E, M' :: M :: call, D)
   ```
   末尾関数呼び出し。単純に関数と引数をばらし、コードの先頭が引数となるようにひっくり返して追加する。
   関数呼び出しが末尾にあるため、現在のステートをダンプする必要がない。

1. [PUSH]
   ```
   step(S, E, (M M') :: C', D) = (nil, E, M' :: M :: call, (S, E, C', D))  (C != ret)
   ```
   末尾でない位置の関数呼び出し。関数と引数をバラすところは同じ。
   末尾呼び出しではないので、現在の呼び出し側のステートをダンプする必要がある。
   これは新しくスタック領域を確保することに対応する。

1. [POP]
   ```
   step(L :: S'', E, ret, (S', E', C', D')) = (L :: S', E', C', D')
   ```
   `ret` によって呼び出しもとに計算結果を返す。計算結果は現在のスタックの先頭 `L` である。
   結果を返したあとは、呼び出し時点の状態に戻す必要があり、これはダンプに保存されている。

1. [APPLY]
   ```
   step((λN.M, E') :: L :: S', E, call, D) = (S', (N, L) :: E', M :: ret, D)
   ```
   関数適用に対応する。引数 `L` と仮引数 `N` との対応を、関数に与えられた環境 `E'` に追加し、本体 `M` の評価に入る。
   関数適用の後で呼び出し元に結果を返すため、コードの末尾に `ret` が追加されている。
   コードが `call` のみしかないことに注意。定義から `call` はこのような状況でしか現れない。

1. [DELTA]
   ```
   step((K', E') :: (K'', E'') :: S', E, call, D) = ((δ(K', K''), nil) :: S', E, ret, D)
   ```
   `δ` はいわゆるδ規則と呼ばれるもので、定数2つを受け取って閉じた項を返す関数らしい。
   多分 `succ 0` とかのことだと思う (`δ(succ, 0) = 1`) けど、不安なので詳しい人に説明してほしい。

### 実行例
```
((λf.λx.f x) (λx.x)) 0
```
を TR-SECD machine で計算する (step はいちいち明示しない)。
```
run(nil,
    nil,
    (((λf.λx.f x) (λx.x)) 0) :: ret,
    halt)
--[CALL]->
run(nil,
    nil,
    0 :: ((λf.λx.f x) (λx.x)) :: call,
    halt)
--[CONST]->
run((0, nil) :: nil,
    nil,
    ((λf.λx.f x) (λx.x)) :: call,
    halt)
--[PUSH]->
run(nil,
    nil,
    (λx.x) :: (λf.λx.f x) :: call,
    ((0, nil) :: nil, nil, call, halt))
--[ABST]->
run(((λx.x), nil) :: nil,
    nil,
    (λf.λx.f x) :: call,
    ((0, nil) :: nil, nil, call, halt))
--[ABST]->
run(((λf.λx.f x), nil) :: ((λx.x), nil) :: nil,
    nil,
    call,
    ((0, nil) :: nil, nil, call, halt))
--[APPLY]->
run(nil,
    (f, ((λx.x), nil)) :: nil,
    (λx.f x) :: ret,
    ((0, nil) :: nil, nil, call, halt))
--[ABST]->
run(((λx.f x), (f, ((λx.x), nil)) :: nil) :: nil,
    (f, ((λx.x), nil)) :: nil,
    ret,
    ((0, nil) :: nil, nil, call, halt))
--[POP]->
run(((λx.f x), (f, ((λx.x), nil)) :: nil) :: (0, nil) :: nil,
    nil,
    call,
    halt)
--[APPLY]->
run(nil,
    (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil,
    (f x) :: ret,
    halt)
--[CALL]->
run(nil,
    (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil,
    x :: f :: call,
    halt)
--[VAR]->
run(lookup(x, (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil) :: nil,
    (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil,
    f :: call,
    halt)
=
run((0, nil) :: nil,
    (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil,
    f :: call,
    halt)
--[VAR]->
run(lookup(f, (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil) :: (0, nil) :: nil,
    (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil,
    call,
    halt)
=
run(((λx.x), nil) :: (0, nil) :: nil,
    (x, (0, nil)) :: (f, ((λx.x), nil)) :: nil,
    call,
    halt)
--[APPLY]->
run(nil,
    (x, (0, nil)) :: nil,
    x :: ret,
    halt)
--[VAR]->
run(lookup(x, (x, (0, nil)) :: nil) :: nil,
    (x, (0, nil)) :: nil,
    ret,
    halt)
=
run((0, nil) :: nil,
    (x, (0, nil)) :: nil,
    ret,
    halt)
= real (0, nil)
= 0
```

## References
[The Tail-Recursive SECD Machine](http://www.ccs.neu.edu/home/ramsdell/papers/trsecd.pdf)
