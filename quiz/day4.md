## 小テスト：Pythonの基礎3

**問1（関数の基本）**
関数とは何のために使うものですか。関数の定義のしかたと呼び出し方を、次のコードを例に説明してください。

```python
def say_hello():
    print("Hello world!")

say_hello()
```

**問2（引数）**
引数とは何ですか。次のコードを実行すると何が表示されるか、値がどのように関数へ渡されるかを含めて説明してください。

```python
def add(a, b, c):
    d = a + b + c
    print(d)

add(3, 4, 5)
```

**問3（返り値）**
返り値とは何ですか。次のコードで `return` がどのような働きをしているか、表示される結果とあわせて説明してください。

```python
def add(a, b):
    c = a + b
    return c

result1 = add(3, 4)
print(result1)
```

**問4（printとreturnの違い）**
問2の `add` 関数は結果を `print` で表示し、問3の `add` 関数は結果を `return` で返しています。この2つの違いを説明してください。

**問5（変数のスコープ）**
ローカル変数とグローバル変数の違いを説明してください。また、次のコードを実行するとどうなるか、理由とともに答えてください。

```python
glob_2 = 123

def setNum():
    loc_2 = 456

setNum()
print(glob_2, loc_2)
```

**問6（クラスとメソッド）**
クラス、メソッド、インスタンスとはそれぞれ何ですか。次のコードを例に、3つの関係がわかるように説明してください。

```python
class Calc:
    def add(self, a, b):
        print(a + b)

    def multiply(self, a, b):
        print(a * b)

cl = Calc()
cl.add(2, 3)
cl.multiply(4, 5)
```

**問7（selfとインスタンス変数）**
メソッドを定義するとき、関数と異なる点は何ですか。また、インスタンス変数とは何かを、次のコードの表示結果とあわせて説明してください。

```python
class Box:
    def set_number(self, n1, n2):
        self.num1 = n1
        self.num2 = n2

bx = Box()
bx.set_number(123, 456)
print(bx.num1)

bx.num1 = 999
print(bx.num1)
```

**問8（複数のインスタンス）**
次のコードを実行すると何が表示されますか。インスタンス変数の特徴に触れながら、処理の流れを説明してください。

```python
class Dog:
    def set_dog(self, n, a):
        self.name = n
        self.age = a

dog1 = Dog()
dog1.set_dog("Pochi", 5)

dog2 = Dog()
dog2.set_dog("Hachi", 12)

dogs = [dog1, dog2]
for d in dogs:
    print(d.name, d.age)
```

**問9（ファイルの保存と読み込み）**
文字列をファイルに保存する方法と、保存したファイルを読み込んで表示する方法を、with構文を使った書き方で説明してください。`"w"` と `"r"` の違いにも触れてください。
