# KScript2_v0.2

## Unityとの連携
本ノベルシステムを動作させるため、Unity側ではバックエンドでVMを動作させておく。
イベントシステムの要求に応じてコンパイル済みのスクリプトを読み込み、実行できる環境にしておく。

キモとしては、今回イベントデータはexcelなどで管理せず、スクリプトとして記述してしまうことで、
条件分岐の複雑さに柔軟に対応できるようになっていること。
できるだけ統一的なバックエンドとして作成し、C#側に関しては使い回せるようにしたい。
そのため、ランタイム側での処理は、シンプルに該当イベントのスクリプトをコールする機能だけ実装し、実際にどのスクリプトを選ぶかはイベントデータの方に委ねる。
ただし、度のタイミングでスクリプトを呼ぶかはc#のゲームロジックの方に書く。

例えば、今作では、
・領地の占領
・降伏イベント
・関係改善のキャラシナリオ
・特定時間で発生するイベント
・ゲーム開始時、ゲーム終了時に入るイベント

といった種類が存在するが、これらはイベントの発生タイミングでゲームロジックの方から、
特定のイベントデータを呼び出す方式をとる。
スクリプトの呼び出しには、任意の引数を渡せるようにしておき、その引数に応じて、
イベントデータスクリプト側で、特定のスクリプトを呼び出すようにする。

## ルーチン部
### コメント
``` go
/*
複数行コメント
*/

//単行コメント
```
### 変数
``` go
// 宣言
// var <identifier> <type>
var a int

// 宣言＋初期化
// var <identifier> <type> '=' <expr>
var b int = 0

// 型推論つき宣言
var c = 123

// 代入（左辺）
// <identifier> ('='|"+="|"-="|"*="|"/=") <expr>
a = 0
```
### 演算
``` go

// 四則演算
a = 1+2-3*4+5/5 //result:4
b = 3*(4+5) //result:27
c = pow(2,3)+1 //result:10

// 条件文
d = a == b //aとbが等しいときtrue(1)
e = a != b //aとbが等しくないときtrue(1)
f = a < b //aよりbが大きいときtrue(1)
g = a > b //aがbより大きいときtrue(1)
h = a <= b //aがb以下のときtrue(1)
i = a >= b //aがb以上のときtrue(1)

// 単項演算
a = -a //符号反転
a++ //a=a+1 後処理
a-- //a=a-1　後処理
++a //a=a+1 先処理
--a //a=a-1 先処理

// 条件論理演算
a = a == b && b == c //a=b=cのときtrue(1)
a = a == b || b == c //a=b もしくは a=cのときtrue(1)

```

### 制御文

``` go

// if <expr> <statement>* else <statement>*
if a==b
{
    print("a equals b")
}
else if a<=b
{
    print("a less than b")
}
else
{
    print("a greater than b")
}

/*
switch <identifier>
{
    case <constant> : <statement>*
    default : <statement>*
}
*/
switch a
{
    case APPLE : print("a is apple")
    case ORANGE : print("a is orange")
    case GRAPE : print("a is grape")
    case _NUM : fallthrough //fall throughする
    default print("a is unknown")
}

/*
２変数のマトリックス図に特化した条件式
<identifier> = matrix <column-variable>,<row-variable>
{
    column 1, 2, 3, ...
    row 1: <expr>, <expr>, ...
    row 2: <expr>, <expr>, ...
    default: <expr>
}
*/
a = matrix x, y
{
    APPLE, ORANGE, GRAPE
    1: "11", "12", "13"
    2: "21", "22", "23"
    3: "31", "32", "33"
}
print(a)

```

### ループ文

``` go
// for-loop
// for <for-init> ; <for-condition> ; <for-iteration> { <statement>* }
for i=0; i<10; i++
{
    print(i)
}

// for-loop like while
// for <expr> { <statement>* }
for a<10
{
    a++
    print(a)
}

//break, continueキーワード
for 1
{
    x++
    if x>100
    {
        break //forを脱出
    }
    else if x%2
    {
        continue //forの先頭から
    }
    print(x) //xが奇数のときだけ出力
}

```

### 関数
KScript2では、すべてのステートメントは関数の中に記述する必要があります。
mainと名付けられた関数がエントリポイントとなります

```
// 定義
/*
func <identifier> ( <argument>* ) <return-type>
{
    <statement>*
}
*/
func Add(a int, b int) int
{
    return a+b
}
```

### モジュール
import命令を使うことで、サブモジュールをインポートできます。
インポートされるサブモジュールには、エントリポイントが含まれてはなりません。

``` golang:io.ks

func printlog(msg string) void
{
    print(msg)
    __syscall("DebugLog",msg)
}

```

``` golang:main.ks
import io

func main() void
{
    printlog("this message outputs to unity debugger")
}
```

### 型
KScript2では次の値型をサポートします
| 型名   | 説明         | 例         | サイズ                                    |
| ------ | ------------ | ---------- | ----------------------------------------- |
| int    | 整数         | 100        | 32bit                                     |
| float  | 浮動小数点数 | 10.1       | 32bit                                     |
| string | 文字列       | "hogehoge" | 文字数に寄る(デフォルトエンコードはUTF-8) |

### 構造体
```golang

//　定義
type User struct
{
    name string
    age int
}

func main() void
{
    // 宣言
    var user User
    
    // メンバーアクセス
    user.name = "Alice Willket"
    user.age = 19
}

```

### 配列
```golang
// 宣言
// 配列の宣言は初期値を代入できない
var array[3] int

// 代入
// インデックスは0スタート
array[0] = 10
array[1] = 20
array[2] = 30

```

## ノベル部
### ステートメント

#novelキーワードと#で挟まれた箇所は、ノベル命令として解釈されます。
ノベル部はトランスパイルで一旦ルーチン部に変換され、コンパイルによってバイナリへと変換されるプロセスをたどります。
#novelキーワードにはオプションでタイトルを付けることができ、
これは、後述のjump命令と合わせてラベルとして機能します。

``` md
// # "novel" (<novel_label>)
#novel "script2-1"

// ここにノベル命令

#
```

### コメント
ルーチン部と同様のコメント方式が使えます

### セリフ文
```md
#novel

こんにちは、ここがノベル文です。
<b>ここは太字表示なります</b>
ここは、[かんじ|漢字]がルビ[ひょうじ|表示]になります。
ルビは工夫することで、[・|強][・|調][・|表][・|示][・|も][・|可][・|能]です。

文末に鉤括弧をつけると改ページになります」
改行するだけだと、
次の行につづきます」
多言語対応のため、タグで改ページも可能です。<p>

改ページなしのクリック待ちも可能です。<cw>
この行は、クリック後に２行目として表示されます。」

パーセントで囲むと変数を埋め込むことができます。
例：りんごの値段は、%price%円です。
変数は型に関わらず、文字列に変換されて表示されます。」

#
```
### 名前表示

```md
#novel

- アリス
ハイフンから始まる行は名前として解釈されます。」

#
```

### ボイス再生

```md
#novel

- アリス
+ vo10001
プラスマークで始まる行は、ボイス再生マークとして解釈されます。」

#
```

### 関数呼び出し
ルーチン部で定義した関数を呼び出すことができます。
関数呼び出しは@から始まる行に、関数名と引数をスペース区切りで書きます。
立ち絵表示や、立ち絵の移動などの演出は、わざわざnovel部を抜けなくても、
関数呼び出しを使うことで、簡易的に記述できます。

```golang

// キャラの立ち絵を表示
func ST(img_handle int, position Vector2, int layer) void
{
    __syscall("ShowImg", img_handle, position.x, position.y, position.z, 0.2, layer)
}

// キャラの立ち絵を消去
func CLR(int layer) void
{
    __syscall("ClearImg", layer)
}

func main() void
{
    var ih_alice int
    ih_alice = LoadImage("alice")
    
    var pos1 Vector2
    pos1.x = 200.0
    pos1.y = 0.0

#novel

@ST ih_alice pos1 1
- アリス
立ち絵が表示されます」

@CLR 1
- null
立ち絵が消去されました」

#
}

```

### 選択肢
選択肢などの複雑な処理は、ルーチン部とのコンビネーションで実現します。

```golang
#novel
- null
選択肢のテストです。」
#

AddChoice("選択肢1")
AddChoice("選択肢2")
AddChoice("選択肢3")
var result int = ShowChoice()

switch result
{
    case 0: //選択肢１
    #novel
    - null
    選択肢１が選ばれました。」
    #

    case 1: //選択肢２
    #novel
    - null
    選択肢2が選ばれました。」
    #

    case 2: //選択肢３
    #novel
    - null
    選択肢3が選ばれました。」
    #

}

```

## コンパイラ仕様
KScript2Compilerは次の手順でコンパイルを実行する。

::: drawio
1VjbcpswEP0avWYAcRGPvpC0k7TNjDPT9lEGGZQIxMjyrV9fAQKMIYknduLkxZaOVmZ19uxqMYCTdHsjcJ784BFhwDKiLYBTYFmmbZjqq0B2FeLZGogFjbRRC8zoP6JBQ6MrGpFlx1ByziTNu2DIs4yEsoNhIfima7bgrPvUHMekB8xCzProbxrJpEKR5bX4N0LjpH6y6frVSoprY32SZYIjvtmDYADgRHAuq1G6nRBWkFfzUu27fma1cUyQTB6zQXu8xmylz6b9krv6sCRSZ9dTLmTCY55hFrToWPBVFpHiFw01a23uOM8VaCrwkUi504HEK8kVlMiU6dW+1/ogS74SofZDeyaxiIm2ghVUeLi3TZ/0hvCUSLFTBoIwLOm6Gz2sRRA3di1PaqCpGqbN6tH2IFbZMqeMCGC5TPk3nhejuBj95OsyAR64+ridfb/rm6gcWSkuD7nvMrtJqCSzHJeMbFRqHcnimghJti8ypFdhrUudmLDOuE0rc7O2SfYk7hqnk2o6l9CeIkvs/hT7rwwD1cDfEnBNrwamW/2Iarbbn90TQdVpVegr8Cg5w76cnUvJGfarQGCDMQKjKQh84LvAhyCAAEHgO+XAAiOzHth6aTTu6/rqaUnZabJeUMYmnHFR7oURJmgRKnwpBX8ieytuiMh88T6JYBsfmAj2QDgcMAqAfw0CVDCPJm8OB58/njUeCxSScDAec+TYzov5cHw8XO+ChQl9nUvS6VcV+1JVxUSXrefdWu68UskHWXoL36b3Qfw6PVlOePpMC1J1HXUH8quoAZ+0BXGMS7Yg7qdI9dM0/Ipk/b5krXOXCL31nlPlSHupmgehtQ9CVvmkdx1ErXHjqED6A1doeT2O/fqevK7vyVF9l3p6gNCbb9cveLWaziUTzuwF6nYWCprLAm3r2QGryw1NGc7IeRiw/C4DltdnoNHqPgPNa/xJFAy8gwdu0XQjr+z7pqUynUKWrURdPRg3naD7sjIjLM8qzsghKLKHxImsOXTdJjS9OAxE6/i+D72fONW0/eOlqjnt31cw+A8=
:::

KScript2は大まかに、ノベルを書きやすくするためのノベル構文と、
ロジックを書くためのルーチンに大別される。
２つは大きく異る言語仕様となっているため、
一旦トランスパイラでノベル構文からルーチンに変換し、
すべてがルーチンになった状態で、ルーチンだけをコンパイルするモジュールに通すことで、
一連のコンパイル作業が完了する。

トランスパイラは、変換時にKSILという中間言語を書き出す。
これはKScript2のルーチンのみで構成される言語である。
トランスパイラさえ実装できれば、KSILから実行ファイルに変換する過程は、
KSIL to KSObjモジュールが担当してくれるので、
再度複雑な構文解析器を設計する必要はない。

将来的には、例えばyamlからルーチンに変換するトランスパイラを設計し、
ノベルデータはksで、イベントデータはyamlで記述し、
管理はksobjのみで行うといった応用を考えている。
思想的には.netに近い

コンパイル結果として、コンパイラは実行ファイル本体である.ksobjと、
スクリプト内に記述された文字リテラルを外部ファイルとして出力した、文字列テーブル.ksdatを書き出す。
文字列テーブルは、本来実行ファイル内に埋め込まれるものであるが、
あえて外出しにすることで、ローカライズに対応しやすくしている。
.ksdatは単純なcsv形式であり、Excelなどの一般的なツールで開けるため、
第三者が編集に介入できる作りになっている。

## 実行マシン仕様

スタックマシンでの実装とする


### 実装命令一覧

```
pushint
pushfloat
pushstring
pushvalue
pusharray
pushlocal
poplocal
popvalue
poparray
pop

cast_int_to_float
cast_float_to_int

int_neg
int_equ
int_neq
int_gt
int_ge
int_lt
int_le
int_add
int_sub
int_mul
int_div
int_mod
log_and
log_or

float_neg
float_equ
float_neq
float_gt
float_ge
float_lt
float_le
float_add
float_sub
float_mul
float_div

str_eq
str_ne
str_add

jmp
jmp_zero
jmp_not_zero
return
return_v
call
system_call
novel_msg
novel_name

halt


```
