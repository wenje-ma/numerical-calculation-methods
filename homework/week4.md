# week4

## 习题 3-5 (Jacobi 迭代收敛性与参数 $a$ 的关系)

若用 Jacobi 迭代法求解方程组

$$
\begin{pmatrix}a&-1&-3\\-1&a&-2\\3&-2&a\end{pmatrix}\begin{pmatrix}x_1\\x_2\\x_3\end{pmatrix}=\begin{pmatrix}b_1\\b_2\\b_3\end{pmatrix},
$$

讨论实数 $a$ 与收敛性的关系.

## 习题 3-7 (三种迭代法的公式与迭代矩阵与收敛性)

设有方程组

$$
\begin{cases}10x_1+4x_2+4x_3=13,\\ 4x_1+10x_2+8x_3=11,\\ 4x_1+8x_2+10x_3=25.\end{cases}
$$

(1) 分别写出 Jacobi 迭代法, Gauss-Seidel 迭代法及 SOR 法 ($\omega=1.35$) 的计算公式及迭代矩阵;

(2) 对任意初值, 各迭代法是否收敛? 说明理由.

## 习题 3-8 (构造收敛的迭代式)

设有方程组

$$
\begin{pmatrix}1.2&-3.6&-12\\-10&9&0.5\\1&-4&2\end{pmatrix}\begin{pmatrix}x_1\\x_2\\x_3\end{pmatrix}=\begin{pmatrix}1\\2\\3\end{pmatrix},
$$

试写出收敛的迭代式, 并说明理由.

## 习题 4-1(2) (幂法求按模最大特征值)

用幂法计算矩阵

$$
A=\begin{pmatrix}4&-1&1\\-1&3&-2\\1&-2&3\end{pmatrix}
$$

的按模最大的特征值及相应的特征向量, 取 $x^{\left(0\right)}=\left(1,0,0\right)^{\mathrm{T}}$.
