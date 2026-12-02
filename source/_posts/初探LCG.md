---
title: 初探LCG
date: 2026-12-02 21:15:50
tags: [crypto, 学习笔记, 数学]
categories: [学习笔记]
description: "LCG"
mathjax: true
---

主要跟着dexterjie大佬的博客学习的，膜拜膜拜！

线性同余发生器（Linear congruential generator），简称LCG，是一种能产生具有不连续计算的伪随机序列的分段线性方程的算法，它代表了最古老和最知名的伪随机序列生成器算法之一，其理论相对容易理解，并且易于实现和快速，特别是在可以通过存储位截断提供模运算的计算机硬件上。

生成器由循环关系定义：
$$
X_{n+1} = (aX_{n}+b) \bmod{m}
$$
其中 m 是模数，a 是乘数，b 是增量，$X_0$ 是初始值，也叫做种子（seed）。

## 已知 a、b、m、seed

在已知 a、b、m、seed 的情况下，可以直接进行递推即可。

## 已知 a、b、m 和后项，求 seed

我们有 $X_{n+1} = aX_{n} + b \bmod{m}$。

若 $(a, m) = 1$，则可以通过逆元来求解：
$$
X_{n} = (X_{n+1} - b) \cdot a^{-1} \bmod{m}
$$
若 $(a, m) \ne 1$，则需要转化，$aX_n = X_{n+1} - b \bmod{m}$ ，$d = (a, m) \neq 1$ ，

当 $d \nmid X_{n + 1} - b$ ，则该方程无解，无法求出 $X_n$ 。

当 $d \mid X_{n + 1} - b$ ，方程可转化为：
$$
\frac{a}{d}X_{n} = \frac{X_{n+1} - b}{d} \bmod{\frac{m}{d}}
$$
此时 $(\frac{a}{d}, \frac{m}{d}) = 1$，则可以进行逆元：
$$
\begin{gathered}
X_n = \frac{X_{n+1} - b}{d} \cdot (\frac{a}{d})^{-1} \bmod{\frac{m}{d}}\\
X_n = \frac{X_{n+1} - b}{d} \cdot (\frac{a}{d})^{-1} + k \cdot \frac{m}{d}\\
\end{gathered}
$$
然后转化为模 $m$ 的形式，这样可能会有多个解。

## 已知 a、m 和部分连续项，求增量

有 $X_{n+1} = aX_n + b \bmod{m}$ ，已知 $X_{n+1}, X_{n}$ ，则可得：
$$
b = (X_{n + 1} - aX_n) \bmod{m}
$$

## a、b 未知

已知 $m, X_{n}, X_{n + 1}, X_{n - 1}$ ，有
$$
(X_{n +1} - X_n) = a(X_n - X_{n - 1}) \bmod{m}
$$
当 $\left(X_{n} - X_{n - 1}, m\right) = 1$ 时，有
$$
a = (X_{n + 1} - X_n) (X_{n} - X_{n - 1})^{-1} \bmod{m}
$$
若 $\left(X_{n} - X_{n - 1}, m\right) \neq 1$ 时，按照求线性同余方程的方法来做，此时 $a$ 可能有多个解。

得到 a 后，便转化为了求增量的情况，可以求出 $b$ 。

## a、b、m 未知

有 $X_{n + 1} = aX_{n} + b \bmod{m}, X_n = aX_{n - 1} + b \bmod{m}$，则我们设 $t_n = X_{n + 1} - X_{n} \bmod{m}$，有
$$
\begin{gathered}
t_n = a(X_{n} - X_{n - 1}) = at_{n-1} \bmod{m}\\
t_n = a^2t_{n - 2} \bmod{m}\\
t_n t_{n - 2} = a^2t_{n-2}^2 = (at_{n-2})^2 = t_{n - 1}^2 \bmod{m}\\
\end{gathered}
$$
此时我们只需要在找一组类似 $t_n t_{n - 2} = t_{n - 1}^2 \bmod{m}$ 的等式即可，如 $t_{n - 1}t_{n - 3} = t_{n - 2}^2 \bmod{m}$ ，此时我们可以通过取 $(t_n t_{n - 2} - t_{n - 1}^2, t_{n - 1}t_{n - 3} - t_{n - 2}^2)$ 来得到 m。

得到 m 后，就转化为了未知 a、b 的情况，利用前面的方法来求解即可。

## 给出的 X 不连续

当我们只知 $X_2, X_4, X_6, X_8, X_{10}$ 时
$$
\begin{gathered}
X_4 = aX_3 + b = a(aX_2 + b) + b = a^2X_2 + ab + b \bmod{m}\\
X_6 = aX_5 + b = a(aX_4 + b) + b = a^2X_4 + ab + b \bmod{m}\\
设 t_i = X_{2(i+1)} - X_{2i}, 则有 \\
t_2 = a^2(X_4 - X_2) = a^2t_1 \bmod{m}\\
t_3 = a^2t_2 \bmod{m}\\
t_3t_1 = a^4t_1^2 = (a^2t_1)^2 = t_2^2 \bmod{m}\\
再找一组类似的等式，则\\
(t_3t_1 - t_2^{2}, t_4t_2 - t_3^{2}) = m\\
\end{gathered}
$$
得到 m 后，若 $(t_1, m) = 1$，则有 $t_2 \cdot t_1^{-1} = a^2 \bmod{n}$ ，此时可以求解二次同余式来求出 a，继而求出增量 b 。

若 $(t_1, m) \neq 1$，则有 $d = (t_1, m)$，如果 $d \nmid t_2$ 则无解，无法求出 $a$ 。

若 $a | t_2$，则方程可转化为 $\frac{t_2}{d} = a^2\frac{t_1}{d} \bmod{n}$ ，此时 $(\frac{t_1}{d}, n) = 1$，可利用逆元得到 $\frac{t_2}{d}(\frac{t_1}{d})^{-1} = a^2 \bmod{n}$ ，然后求解二次同余式即可。

---

泄露 seed 高位低位需要用到格的知识，后面再补……
