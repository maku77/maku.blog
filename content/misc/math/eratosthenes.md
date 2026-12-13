---
title: "数学メモ: エラトステネスの篩の Python 実装"
url: "p/wrapj4r/"
date: "2013-05-05"
tags: ["数学", "素数"]
---

1〜n の範囲の素数を列挙する
----

**エラトステネスの篩** は、ある範囲の素数の一覧を求めるアルゴリズムです（参考: [Wikipedia](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)）。
すべての数値の表を作成し、素数でない数値を順番に消していくことで、残った数値が素数になるという理屈です。
具体的には、2 の倍数を消す、次に 3 の倍数を消す、ということを繰り返すと最終的に残った数値が素数になります。

{{< code lang="python" >}}
import math

def create_primes(max_num):
    """
    Create prime number list up to max_num.

    This algorithm is based on Sieve of Eratosthenes.
    http://en.wikipedia.org/wiki/Sieve_of_Eratosthenes
    """

    if max_num < 2:
        return []

    sieve = [True] * (max_num + 1)  # True means it is prime
    sieve[0] = False  # 0 is not prime
    sieve[1] = False  # 1 is not prime

    root = int(math.sqrt(max_num))
    for p in range(2, root + 1):
        if not sieve[p]:
            continue  # p is not prime
        for x in range(p * p, max_num + 1, p):
            sieve[x] = False  # p is prime, but multiples of p are not prime.

    # rake prime numbers from the sieve
    return [i for i, x in enumerate(sieve) if x == True]

if __name__ == '__main__':
    print(create_primes(1))   #=> []
    print(create_primes(2))   #=> [2]
    print(create_primes(10))  #=> [2, 3, 5, 7]
    print(create_primes(20))  #=> [2, 3, 5, 7, 11, 13, 17, 19]
{{< /code >}}

篩にかけるときに、`2*p` からではなく `p*p` からループを始めているのは、その前のループで `p*p` までの `p` の倍数はすでに篩にかけられているからです。


m〜n の範囲の素数を列挙する
----

素数リストを求めるときに、指定する範囲を [1, max_num] ではなく、[min_num, max_num] のように最小の数まで指定する場合は、ちょっと工夫が必要です。
ここでは、

* 篩にかける乗算の元となる数値 `p` の配列 `multiplies` [0, √max_num]
* 最終的な答えとなるフラグを保持する配列 `sieve` [min_num, max_num]

の 2 つの配列に分けて管理するようにしています。
こうすることで `sieve` 配列のサイズを max_num - min_num + 1 に押さえることができます。
下記のプログラムでは、[1000000000, 1000100000] の範囲の素数リストも一瞬で求められます。

{{< code lang="python" >}}
import math

def create_primes2(min_num, max_num):
    """
    Create prime number list in [min_num, max_num].
    """

    # Create base numbers to multiply.
    # 'True' mean it is prime.
    root = int(math.sqrt(max_num))
    multiplies = [True] * root

    # Create an array for [min_num, max_num].
    array_size = max_num - min_num + 1
    sieve = [True] * array_size

    # Less than 2 cannot be prime, such as 0, 1.
    for i in range(min_num, 2):
        sieve[i - min_num] = False

    for p in range(2, root + 1):
        if not multiplies[p - 1]:
            continue  # p is not prime

        # p is prime, but multiples of p are not prime.
        for i in range(2 * p, root, p):
            multiplies[i - 1] = False

        start = max(2 * p, ((min_num - 1) // p + 1) * p)
        for i in range(start, max_num + 1, p):
            sieve[i - min_num] = False

    # Rake prime numbers from the sieve
    return [i + min_num for i in range(array_size) if sieve[i]]

if __name__ == '__main__':
    print(create_primes2(0, 1))    #=> []
    print(create_primes2(1, 1))    #=> []
    print(create_primes2(2, 2))    #=> [2]
    print(create_primes2(2, 3))    #=> [2, 3]
    print(create_primes2(1, 10))   #=> [2, 3, 5, 7]
    print(create_primes2(11, 20))  #=> [11, 13, 17, 19]
    print(create_primes2(10**7, 10**7 + 100))  #=> [10000019, 10000079]
{{< /code >}}

