# week5

## 习题 4-2 (带 Aitken 加速的幂法)

用带 Aitken 加速的幂法计算第 $1$ 题中矩阵的最大模特征值及相应的特征向量, 要求结果有 $4$ 位有效数字. 两个矩阵为

$$
A_1=\begin{pmatrix}-4&14&0\\-5&13&0\\-1&0&2\end{pmatrix},\quad{}A_2=\begin{pmatrix}4&-1&1\\-1&3&-2\\1&-2&3\end{pmatrix},
$$

均取 $x^{\left(0\right)}=\left(1,0,0\right)^{\mathrm{T}}$.

## 习题 4-4 (反幂法求指定特征值对应的特征向量)

用反幂法计算矩阵

$$
A=\begin{pmatrix}2&1&0\\1&3&1\\0&1&4\end{pmatrix}
$$

相应于特征值 $1.2679$ 的特征向量.

## 习题 4-7 (Rayleigh 商的两个极值性质)

设 $A$ 为 $n$ 阶实对称矩阵, 对任意非零向量 $x\in\mathbb{R}^{n}$, 称 $\dfrac{\left\lang{}Ax,x\right\rang}{\left\lang{}x,x\right\rang}=\dfrac{x^{\mathrm{T}}Ax}{x^{\mathrm{T}}x}$ 为 $A$ 的 Rayleigh 商, 求证

$$
\min_{x\ne0}\frac{\left\lang{}Ax,x\right\rang}{\left\lang{}x,x\right\rang}=\min\lambda\left(A\right),\quad\max_{x\ne0}\frac{\left\lang{}Ax,x\right\rang}{\left\lang{}x,x\right\rang}=\max\lambda\left(A\right).
$$

## 习题 4-8(2) (Jacobi 方法求全部特征值)

用 Jacobi 方法求矩阵

$$
A=\begin{pmatrix}2&-1&0\\-1&-2&-1\\0&-1&2\end{pmatrix}
$$

的全部特征值.

## 习题 5-3 (三阶 Lagrange 插值多项式)

已知函数表

| $x_i$ | $1$ | $3$ | $4$ | $6$ |
|---|---|---|---|---|
| $f\left(x_i\right)$ | $-7$ | $5$ | $8$ | $14$ |

试求其三阶 Lagrange 插值多项式, 并以此计算 $f\left(2\right)$ 的近似值.
