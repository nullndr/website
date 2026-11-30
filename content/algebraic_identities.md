---
title: Algebraic Identities
date: 2026-09-01
description: Simple notes for algebraic identities
author: nullndr
tags:
  - math
  - notes
extra:
  math: true
---

Once we consider a [commutative ring](./basic-algebraic-structures.html#commutative-rings), several algebraic identities can be derived from the properties of its operations.

Algebraic identities are equations that are true for all values of their variables. Unlike ordinary equations, which are satisfied only by specific values of their variables, an identity expresses a relation that holds universally.

Algebraic identities are particularly useful for expanding and factoring expressions, simplifying computations, and recognizing common algebraic structures. Many familiar formulas, such as the difference of squares or the square of a binomial, are instances of these identities.

The following sections collect some of the most common algebraic identities and their factorizations.

## Product of binomials

The product of two binomials with a common term can be expanded by applying the distributive property:

$$
(x + a)(x + b) = x^2 + (a + b)x + ab
$$

## Square of binomial

The square of a binomial is obtained by multiplying the binomial by itself:

$$
(a + b)^2 = a^2 + 2ab + b^2\\
$$

$$
(a - b)^2 = a^2 - 2ab + b^2
$$

## Square of trinomial

The same idea extends to three terms. The square contains the squares of each term together with twice each pairwise product:

$$
(a + b + c)^2 = a^2 + b^2 + c^2 + 2ab + 2ac + 2bc
$$

## Cube of a binomial

Cubing a binomial gives:

$$
(a + b)^3 = a^3 + 3a^2b + 3ab^2 + b^3
$$

$$
(a - b)^3 = a^3 - 3a^2b + 3ab^2 - b^3
$$

## Cube of a trinomial

The cube of a trinomial gives:

$$
(a + b + c)^3 = a^3 + b^3 + c^3 + 3a^2b + 3a^2c + 3ab^2 + 3b^2c + 3ac^2 + 3bc^2 + 6abc
$$

## Sum and difference of squares

The difference of two squares can always be factored as:

$$
a^2 - b^2 = (a - b)(a + b)
$$

The sum of two squares can't be factored into linear factors over $\mathbb{R}$. However, we can extend the number system to $\mathbb{C}$, where the factorization becomes possible:

$$
a^2 + b^2 = (a - ib)(a + ib)
$$

This is possible because $i^2 = -1$.

## Sum and difference of cubes

Unlike the sum of two squares over the real numbers, both the sum and the difference of two cubes admit factorizations in $\mathbb{R}$:

$$
a^3 + b^3 = (a + b)(a^2 − ab + b^2)\\
$$

$$
a^3 - b^3 = (a - b)(a^2 + ab + b^2)
$$

## Difference of powers

We have seen that both $a^2 - b^2$ and $a^3 - b^3$ can be factored by $(a - b)(\cdots)$, we would like to ask now if there is a more general rule for this.

The answer is positive, for every positive integer $n$, the difference $a^n - b^n$ is always divisible by $a - b$:

$$
a^n - b^n = (a - b)(a^{n - 1} + a^{n - 2}b + a^{n - 3}b^2 + \cdots + ab^{n - 2} + b^{n - 1})
$$

The [difference of squares](#sum-and-difference-of-squares) and the [difference of cubes](#sum-and-difference-of-cubes) are thus the special case with $n = 2$ and $n = 3$.

## Sum of odd powers

We now know that $a^n - b^n$ has $a - b$ as a factor for every positive integer $n$. What happens instead with $a^n+b^n$?

In a non-zero commutative ring with identity and $char(R) \ne 2$, the polynomial $a^n + b^n$ is divisible by $a + b$ if and only if $n$ is odd, with $char(R) = 2$, however, addition and subtraction coincide, so $a^n + b^n$ is divisible by $a + b$ for every positive integer $n$.

We have already encountered two cases. The expression $a^2+b^2$ does not have $a+b$ as a factor, while

$$
a^3 + b^3 = (a + b)(a^2 - ab + b^2)
$$

This is not a coincidence. The expression $a^n + b^n$ is divisible by $a + b$ if and only if $n = 2k + 1$ for some non-negative integer $k$.

In this case,

$$
a^n + b^n = (a + b)(a^{n - 1} - a^{n - 2}b + a^{n - 3}b^2 - \cdots - ab^{n - 2} + b^{n - 1})
$$

<details>
<summary>Proof</summary>

This can be seen directly by setting $a=-b$. If $n$ is odd, then

$$
(-b)^n + b^n = -b^n + b^n=0
$$

so $a = -b$ is a root and therefore $a + b$ is a factor. If $n = 2k$ then

$$
(-b)^n + b^n = 2b^n
$$

which is not zero in general, so $a+b$ is not a factor.

</details>

## Binomial theorem

All previous formulas for the square and cube of a binomial are special cases of the binomial theorem:

$$
(a+b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k}b^k 
$$

where

$$
\binom{n}{k} = \frac{n!}{k!(n-k)!}.
$$

## Sophie Germain's identity

Although the [sum of two squares cannot generally be factored over the real numbers](#sum-and-difference-of-squares), certain sums of fourth powers admit non-trivial factorizations.

Sophie Germain's identity states that

$$
a^4 + 4b^4 = (a^2 + 2ab + 2b^2)(a^2 - 2ab + 2b^2)
$$

<details>
<summary>Proof</summary>

By adding and subtracting $4a^2b^2$, we obtain

$$
a^4 + 4b^4 = a^4 + 4a^2b^2 + 4b^4 - 4a^2b^2
$$

The first three terms form the square of a binomial:

$$
= (a^2 + 2b^2)^2 - (2ab)^2
$$

Applying the difference of squares identity, we obtain

$$
= (a^2 + 2ab + 2b^2)(a^2 - 2ab + 2b^2)
$$

</details>

This identity can be generalized by replacing $a$ and $b$ with $a^n$ and $b^n$, respectively:

$$
a^{4n} + 4b^{4n} = (a^{2n} + 2a^nb^n + 2b^{2n})(a^{2n} - 2a^nb^n + 2b^{2n})
$$

For example, the polynomial $x^4 + 4$ can be factored as

$$
x^4 + 4 = (x^2 + 2x + 2)(x^2 - 2x + 2)
$$

This shows that a polynomial may be reducible over $\mathbb{Q}$ even if it has no rational roots.

## Quartic factorization

Similarly to the previous identity, the expression $a^4 + a^2b^2 + b^4$ can be factored by completing a square:

$$
a^4 + a^2b^2 + b^4 = (a^2 + ab + b^2)(a^2 - ab + b^2)
$$

<details>
<summary>Proof</summary>

By adding and subtracting $a^2b^2$, we obtain

$$
a^4 + a^2b^2 + b^4 = a^4 + 2a^2b^2 + b^4 - a^2b^2
$$

Therefore,

$$
= (a^2 + b^2)^2 - (ab)^2
$$

Applying the difference of squares identity gives

$$
= (a^2 + ab + b^2)(a^2 - ab + b^2)
$$

</details>

For example,

$$
x^4 + x^2 + 1 = (x^2 + x + 1)(x^2 - x + 1)
$$

## Sum of three cubes

The sum of three cubes admits the following identity:

$$
a^3 + b^3 + c^3 - 3abc = (a + b + c)(a^2 + b^2 + c^2 - ab - ac - bc)
$$

<details>
<summary>Proof</summary>

By applying the distributive property, we obtain

$$
(a + b + c)(a^2 + b^2 + c^2)
$$

$$
= a^3 + b^3 + c^3 + a^2b + a^2c + ab^2 + b^2c + ac^2 + bc^2
$$

Similarly,

$$
(a + b + c)(ab + ac + bc)
$$

$$
= a^2b + a^2c + ab^2 + b^2c + ac^2 + bc^2 + 3abc
$$

Subtracting the second expression from the first gives

$$
a^3 + b^3 + c^3 - 3abc
$$

</details>

An immediate consequence is that if $a + b + c = 0$, then

$$
a^3 + b^3 + c^3 = 3abc
$$

Over the real numbers, the second factor can also be expressed as

$$
a^2 + b^2 + c^2 - ab - ac - bc = \frac{(a-b)^2 + (a-c)^2 + (b-c)^2}{2}
$$

## Brahmagupta-Fibonacci identity

The Brahmagupta-Fibonacci identity states that the product of two sums of two squares can itself be expressed as a sum of two squares:

$$
(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2
$$

An equivalent form is

$$
(a^2 + b^2)(c^2 + d^2) = (ac + bd)^2 + (ad - bc)^2
$$

<details>
<summary>Proof</summary>

Expanding the right-hand side, we obtain

$$
(ac-bd)^2 + (ad+bc)^2
$$

$$
= a^2c^2 - 2abcd + b^2d^2 + a^2d^2 + 2abcd + b^2c^2
$$

The mixed terms cancel, giving

$$
= a^2(c^2+d^2) + b^2(c^2+d^2)
$$

$$
= (a^2+b^2)(c^2+d^2)
$$

</details>

This identity is closely related to the multiplicativity of the norm of complex numbers.

If $z = a + bi$ and $w = c + di$, where
$a,b,c,d \in \mathbb{R}$, and we define

$$
N(z) = z\overline{z} = a^2 + b^2
$$

then

$$
N(zw) = N(z)N(w)
$$

In particular, this property holds in the ring of Gaussian integers $\mathbb{Z}[i]$.

## Cyclotomic factorization

The difference of powers can be generalized through cyclotomic polynomials.

The $n$-th cyclotomic polynomial $\Phi_n(x)$ is the monic polynomial whose roots are precisely the primitive $n$-th roots of unity:

$$
\Phi_n(x) = \prod_{\substack{1 \leq k \leq n \\ \gcd(k,n)=1}}\left(x-e^{\frac{2\pi ik}{n}}\right)
$$

Every cyclotomic polynomial belongs to $\mathbb{Z}[x]$ and is irreducible over $\mathbb{Q}$.

For every positive integer $n$, we have

$$
x^n - 1 = \prod_{d \mid n}\Phi_d(x)
$$

where the product is taken over all positive divisors of $n$.

<details>
<summary>Proof</summary>

Every $n$-th root of unity has a multiplicative order $d$ dividing $n$.

Conversely, every primitive $d$-th root of unity, with $d \mid n$, is also an $n$-th root of unity.

Therefore, the roots of $x^n-1$ can be partitioned according to their multiplicative orders, giving

$$
x^n - 1 = \prod_{d \mid n}\Phi_d(x)
$$

</details>

For example, since the positive divisors of $6$ are $1,2,3,6$, we obtain

$$
x^6 - 1 = \Phi_1(x)\Phi_2(x)\Phi_3(x)\Phi_6(x)
$$

$$
= (x-1)(x+1)(x^2+x+1)(x^2-x+1)
$$

We can also obtain a factorization for the sum of powers.
Since

$$
x^{2n}-1 = (x^n-1)(x^n+1)
$$

we have

$$
x^n+1 = \frac{\prod_{d\mid 2n}\Phi_d(x)}{\prod_{d\mid n}\Phi_d(x)}
$$

After cancellation, we obtain

$$
x^n+1 = \prod_{\substack{d\mid 2n \\ d\nmid n}}\Phi_d(x)
$$

For example,

$$
x^6+1 = \Phi_4(x)\Phi_{12}(x)
$$

$$
= (x^2+1)(x^4-x^2+1)
$$