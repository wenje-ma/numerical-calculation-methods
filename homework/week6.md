# week6

## 习题 5-7 (插值基函数的两条恒等式)

设 $x_0,x_1,\ldots,x_n$ 为 $n+1$ 个互异节点, $l_j\left(x\right)$ ($j=0,1,\ldots,n$) 为这组节点上的 $n$ 次 Lagrange 插值基函数, 试证:

(1) $\sum_{j=0}^{n}\left(x_j-x\right)^{k}l_j\left(x\right)\equiv0$ ($k=1,2,\ldots,n$);

(2) 设 $P\left(x\right)$ 是任意一个最高次项系数为 $1$ 的 $n+1$ 次多项式, 则

$$
P\left(x\right)-\sum_{j=0}^{n}P\left(x_j\right)l_j\left(x\right)=\omega_{n+1}\left(x\right)=\prod_{j=0}^{n}\left(x-x_j\right).
$$

## 习题 5-8 (三阶 Newton 插值多项式)

已知函数表

| $x_i$ | $1.615$ | $1.634$ | $1.702$ | $1.828$ |
|---|---|---|---|---|
| $f\left(x_i\right)$ | $2.41450$ | $2.46259$ | $2.65271$ | $3.03035$ |

试求其三阶 Newton 插值多项式, 并以此计算 $f\left(1.682\right)$ 的近似值.

## 习题 5-10 (Newton 向前 与 向后插值公式)

已知函数表

| $x_i$ | $1$ | $2$ | $3$ | $4$ |
|---|---|---|---|---|
| $f\left(x_i\right)$ | $3$ | $5$ | $9$ | $15$ |

分别用 Newton 向前 与 向后插值公式计算 $f\left(1.5\right)$, $f\left(3.7\right)$ 的近似值.

## 习题 5-12 (插值步长的选取)

在 $\left[0,\pi/2\right]$ 上给出 $f\left(x\right)=\sin{}x$ 的等距节点函数表, 为保证用分段线性插值求非节点处的正弦值时截断误差不超过 $10^{-6}$, 函数表的步长至多应取多大? 若改用分段二次插值, 步长至多应取多大?

## 习题 5-16 (四次 Hermite 插值与余项)

给定函数表

| $x_i$ | $0$ | $1$ | $2$ |
|---|---|---|---|
| $f\left(x_i\right)$ | $1$ | $2$ | $1$ |
| $f'\left(x_i\right)$ | $0$ | | $-1$ |

且已知 $f\left(x\right)$ 在 $\left[0,2\right]$ 上五阶连续可导, 求 $f\left(x\right)$ 的四次 Hermite 插值多项式 $H_4\left(x\right)$, 并写出余项 $f\left(x\right)-H_4\left(x\right)$ 的表示式.
