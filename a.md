
# イケてる開発言語チートシート

2018年版のイケてる開発言語チートシートです。
C/C++, C#, JavaScript(js), Java, Kotlin(kt), Rust, Go, Swift, Python(py) の差分について説明しています。

このエントリでは、C言語とJavaScriptについてある程度マスターしている方を読者として想定しています。


## code block lang id

markdown のコードブロックでシンタックスハイライトを指定する際に指定する言語IDです。

|         | C   | C++ | C#     | js | Java | kt     | Rust | Go | Swift | py     |
|---------|-----|-----|--------|----|------|--------|------|----|-------|--------|
| lang id | c   | cpp | csharp | js | java | kotlin | rust | go | swift | python |

トリプルバッククォート( &#x60;&#x60;&#x60; )に続けて言語ID を指定すると、Syntax Highlight を設定できます。

> &#x60;&#x60;&#x60;go  
> func () {  
> }  
> &#x60;&#x60;&#x60;


## source code file extension

ソースコードの拡張子です。

|           | C      | C++        | C#  | js         | Java  | kt     | Rust | Go  | Swift  | Python |
|-----------|--------|------------|-----|------------|-------|--------|------|-----|--------|--------|
| extension | .c, .h | .cpp, .cxx | .cs | .js (.mjs) | .java | .kt    | .rs  | .go | .swift | .py    |

- Node.js (JavaScript ランタイムの1つ)では、下位互換性を維持するためにモジュールとして記述され import/export で読み込むファイルの拡張子を .js ではなく .mjs にする必要があります。

## コメント

コメントには一行コメントと複数行コメント、プリプロセッサなどの処理系で特別に扱われる特殊コメントがあります。

### 一行コメント

|      | C   | C++ | C# | js | Java | kt | Rust | Go | Swift | Python |
|------|-----|-----|----|----|------|--------|------|----|-------|--------|
| `//` | C99 | OK  | OK | OK | OK   |        |      |    |       |        |
| `#`  |     |     |    |    |      |        |      |    |       | OK     |

### 複数行コメント

複数行コメントは、コメントの開始を意味する記号(` /* `) から終了を意味する記号(` */ `) をコメントとして扱います。
複数行コメントは通常ネストできませんが、ネスト可能な言語も存在します。

|               | C   | C++ | C# | js | Java | kt | Rust | Go | Swift | Python |
|---------------|-----|-----|----|----|------|--------|------|----|-------|--------|
| `/* ... */`   | OK  | OK  | OK | OK | OK   | OK(ネスト可能) |      |    |       |        |
| here document |     |     |    |    |      |        |      |    |       | here document |

Python は複数行コメントが存在しないため、慣例としてトリプルクォート(`"""` または `'''`)を使ったヒアドキュメントで複数行コメントを記述するスタイルが主流です。代入先の存在しない文字列として読み飛ばされます。

```python
# python

"""
this
is
comments
"""
```

### documentation comment (java doc)

あるフォーマットに従って複数行コメント(ドキュメンテーションコメント)を書いておくと、
簡素なドキュメントを生成するツールのサポートを得られる場合があります。
いわゆる JavaDoc です。

|          | C   | C++ | C# | js | Java | kt | Rust | Go | Swift | Python |
|----------|-----|-----|----|----|------|--------|------|----|-------|--------|
| java doc |     |     |    |    |      | [KDoc](https://dogwood008.github.io/kotlin-web-site-ja/docs/reference/kotlin-doc.html) |      |    |       |        |

## マクロ


```C
// C
__FILE__ // 現在のファイル名を示す文字列
__LINE__ // 現在の行数を示す文字列
__func__ // 現在の関数名を示す文字列(C99)
```

## 予約語と型

```C
// C
const,
void,
char,
short, int, long, long long, long long int,
int{8|16|32|64}_t,        // C99 #include <stdint.h>
uint{8|16|32|64}_t,       // C99 #include <stdint.h>
int_least{8|16|32|64}_t,  // C99 #include <stdint.h>
uint_least{8|16|32|64}_t, // C99 #include <stdint.h>
int_fast{8|16|32|64}_t,   // C99 #include <stdint.h>
uint_fast{8|16|32|64}_t,  // C99 #include <stdint.h>
intptr_t, uintptr_t,      // C99 #include <stdint.h>
intmax_t, uintmax_t       // C99 #include <stdint.h>
_Bool, bool, true, false, // C99 #include <stdbool.h>
size_t,
rsize_t,                  // C11 #include <stddef.h>
struct,
typedef,
enum,
sizeof,
if, else, for, while, do, switch, case, default, return, goto,
inline, _Noreturn,        // C11
static,
extern,
```


## 変数

- C
  - ANSI-C までは変数は関数の先頭で宣言する必要があった
  - C99 からは変数はブロックスコープのどこでも宣言が可能になり、for文で宣言された変数はfor文のスコープを持つようになった




## 数値

## 数値リテラル

言語によっては、2進数, 8進数, 10進数, 16進数, 浮動小数点(IEEE754表現), 64ビット以上の値を扱えるBigIntの数値表現が使用できます。

```js
// JavaScript
const a = 0b100100; // 2進数リテラル
const b = 0100100; // 8進数リテラル
const c = 100100; // 10進数リテラル
const d = 0x100100; // 16進数リテラル
const e = 0.100100; // IEEE754
const f = new Uint64Array

```

### 数値リテラルの区切り文字

一部の言語では、数値を見やすく区切る事ができます。


```python
# python 3.6+
# アンダースコアを区切り文字として使用可能です

dec = 10_000_000
hex = 0x10_000_000
bin = 0b_10_000_000
```

## 演算子

`+-/*` 演算子による四則演算や、丸カッコ(`( )`)による優先度の設定は、以下のどの言語もC言語と同様に扱えます。

```c
// c
int a = 3;
int b = 2;
float c = a / b; // 1.5
int d = a / b;   // 1
int e = a % b;   // 1
```

JavaScript では数値は Number 型になります。数値の切り下げは Math.floor() を使います。

```js
// js
const a = 3;
const b = 2;
const c = 3 / 2;  // 1.5
const d = Math.floor(3 / 2); // 1
const e = 3 % 2;  // 1
const f = 3 ** 2; // 9
```


Python では演算の結果が整数ならint型、小数ならfloat型になります。
除算(`/`)は常にfloat型を返します。
切り下げ除算演算子(`//`)という他の言語に存在しないユニークな演算子も存在します。

```python
# python
a = 3
b = 2
c = 3 / 2  # 1.5 float
d = 3 // 2 # 1
e = 3 % 2
f = 3 ** 2 # 9
```


## 文字列

文字列は シングルクォート または ダブルクォート で定義します。一部の言語では ヒアドキュメントや式と変数の埋め込みが利用できます。

文字列内にエスケープシーケンスを使ってクォート文字や特殊な文字を埋め込む事もできます。エスケープシーケンスにはバックスラッシュ(`\`)を利用できます。

| lang | "" | '' | escape | here document | 式/変数の展開 | 記号 | UNICODE  |
|------|----|----|--------|---------------|---------------|------|----------|
| C    | OK | OK | `\`    |               |               |      |          |
| js   | OK | OK | `\`    | \`\`          | \`${式}\`     |      | "\u3042" |
-


```js
// js
const a = "string";
const b = 'string';
const c = "'string'";
const d = "'st\'ring'";
const e = `${a}`;
```

```python
# python
a = "string";
b = 'string';
c = "'string'";
d = "'st\'ring'";
e = f"{a}";
```

```kotlin
// kotlin

a = "string";
b = 'string';
c = "'string'";
d = "'st\'ring'";
e = "${a}";
```

```ruby
# ruby

e = "#{value}"
```

### 文字列演算子

文字列に対して以下の演算子を適用可能です。


|      | C | C++ | js | Rust | Go | Python | Swift | kt | C# |
|------|---|-----|----|------|----|--------|-------|--------|----|

### here document

ヒアドキュメントを使うと、複数の行を改行コードを維持したまま簡単に記述できます。

```js
// js
const a = `
  this is here document.
`;
```

```kotlin
// kotlin
val a = """
  this is here document.
"""
```

```swift
// Swift
e = """
  this is here document
###
```

### 書式指定

コンパクトに文字列の書式を指定できます。


- Python3
    - [Syntax](https://docs.python.jp/3/library/string.html#formatstrings)
    - [Examples](https://qiita.com/QUANON/items/77ce3a9e7e33dbed489b)

## 非同期

### async/await

async/await 構文を使った非同期な式や文を記述できます。


- Python 3.5+
    - [Syntax](https://www.python.org/dev/peps/pep-0492/)
    - [Examples](https://www.python.org/dev/peps/pep-0492/#examples-of-await-expressions)





