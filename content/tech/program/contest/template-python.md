---
title: "プロコンメモ: Python 用テンプレート（標準入力からの読み込み）"
url: "p/7hxnmiw/"
date: "2013-04-13"
tags: ["プロコン"]
---

Google Code Jam 用テンプレート
----

標準入力から問題の数 (T) を読み込み、各問題ごとの入力を読み込んで結果を出力するまでのテンプレートコードです。

{{< code lang="python" >}}
#!/usr/bin/env python
import sys
def read_line(): return sys.stdin.readline().strip()
def read_int(): return int(sys.stdin.readline())
def read_ints(): return [int(x) for x in sys.stdin.readline().split()]
def arr2d(y,x,init=0): return [[init] * x for _ in range(y)]

def solve():
    # Read a problem
    a = read_int()
    b = read_int()
    c, d, e = read_ints()

    # Result should be returned as tuple or list
    return (1, 2, 3)

if __name__ == '__main__':
    T = read_int()
    for i in range(T):
        print('Case #{}: '.format(i+1) + ' '.join(map(str, solve())))
{{< /code >}}

`read_line()` では `strip()` を使って前後の空白と改行を削除してます。

{{< code lang="python" title="使用例" >}}
a = read_int()    # 1 行に数字が 1 つの場合
(a,) = read_ints()    # 同上
a, b, c = read_ints()    # 1 行に数字が 3 つの場合
arr = read_ints()   # 複数の数値を list で受け取る場合
{{< /code >}}

