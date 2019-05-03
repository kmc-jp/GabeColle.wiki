# Definition of Lisp
このレポジトリで扱うLispを定義する。

## Lisp Layer0
pure Lispになっていて、TR-SECDマシン上で実行される。

### Syntax of Lisp Layer0
以下のEBNFで定義される。

```bnf
symbol
    : "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I"
    | "J" | "K" | "L" | "M" | "N" | "O" | "P" | "Q" | "R"
    | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z"
    ;
sexp
    : "(" sexp* ")"
    | "ATOM"
    | "EQ"
    | "CONS"
    | "CAR"
    | "CDR"
    | "IF"
    | "QUOTE"
    | "LAMBDA"
    | symbol
    ;
```
- Lisp Layer1のevalさえ定義できればよいので、使えるシンボルは1文字だけにしてある
- 古のLispに倣って全部大文字にしてある

### Semantics of Lisp Layer0
以下では `(QUOTE T)` を `true` と書き、 `(QUOTE ())` を `nil` と書く。
また、 `X` の値とは、 `X` を評価して得られる結果を意味する。

- ATOM
	- `(ATOM X)`
		- `X` の値がアトムのとき `true` を返す
			- シンボルやラムダはアトムである
		- `X` の値が対のとき `nil` を返す
- EQ
	- `(EQ X Y)`
		- `X` の値と `Y` の値が同じシンボルのとき `true` を返す
		- そうでないとき `nil` を返す
- CONS
	- `(CONS X Y)`
		- `X` の値と `Y` の値からなる対を返す
- CAR
	- `(CAR X)`
		- `X` が対のときその左側を返す
		- そうでないとき `nil` を返す
- CDR
	- `(CDR X)`
		- `X` が対のときその右側を返す
		- そうでないとき `nil` を返す
- IF
	- `(IF X Y Z)`
		- `X` の値が `nil` のとき、 `Y` を評価せずに `Z` の値を返す
		- `X` の値が `nil` でないとき、 `Z` を評価せずに `Y` の値を返す
- QUOTE
	- `(QUOTE X)`
		- `X` を評価せずに `X` を返す
- LAMBDA
	- `((LAMBDA () <body>))`
		- `<body>` の値を返す
	- `((LAMBDA (X <params>) <body>) A <args>)`
		- `((LAMBDA (<params>) <body>[X := A]) <args>)` の値を返す
		- ただし、 `<body>[X := A]` は `<body>` 中の自由な `X` の出現を `A` の値で置き換えたもの

