# The SECD Machine

## The Lambda Value Calculus

### λ項の定義
```
M -> V | (M M)
V -> A | N
A -> K | λM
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
(Environments) E -> nil | L :: E
(Code)         C -> ret | call | M :: C
(Dumps)        D -> halt | (S, E, C, D)
```

### TR-SECD の計算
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

## References
[The Tail-Recursive SECD Machine](http://www.ccs.neu.edu/home/ramsdell/papers/trsecd.pdf)