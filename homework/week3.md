# week3

## 习题 2-6 (平方根法与改进平方根法)

分别用平方根法和改进平方根法求解方程组

$$
\begin{pmatrix}1&2&1&-3\\2&5&0&-5\\1&0&14&1\\-3&-5&1&15\end{pmatrix}\begin{pmatrix}x_1\\x_2\\x_3\\x_4\end{pmatrix}=\begin{pmatrix}1\\2\\16\\8\end{pmatrix}.
$$

## 习题 2-8 (追赶法)

用追赶法解下列方程组:

(1) $\begin{pmatrix}2&-1&0&0\\-1&2&-1&0\\0&-1&2&-1\\0&0&-1&2\end{pmatrix}\begin{pmatrix}x_1\\x_2\\x_3\\x_4\end{pmatrix}=\begin{pmatrix}0\\1\\0\\2.5\end{pmatrix}$;

(2) $\begin{pmatrix}136.01&90.860&0&0\\90.860&98.810&-67.590&0\\0&-67.590&132.01&46.260\\0&0&46.260&177.17\end{pmatrix}\begin{pmatrix}x_1\\x_2\\x_3\\x_4\end{pmatrix}=\begin{pmatrix}-33.254\\49.709\\28.067\\-7.3244\end{pmatrix}$.

## 习题 2-10 (求 $\operatorname{cond}_1$ 与 $\operatorname{cond}_\infty$)

已知

$$
A=\begin{pmatrix}6&13&-17\\13&29&-38\\-17&-38&50\end{pmatrix},
$$

求 $\operatorname{cond}\left(A\right)_1$ 及 $\operatorname{cond}\left(A\right)_\infty$, 并说明方程组 $Ax=b$ 是否病态.

## 习题 3-3 (Jacobi 与 Gauss-Seidel 迭代四次比较)

用 Jacobi 迭代法和 Gauss-Seidel 迭代法求解方程组

$$
\begin{cases}x_1+2x_2-2x_3=1,\\x_1+x_2+x_3=1,\\2x_1+2x_2+x_3=1,\end{cases}
$$

取初值 $x^{\left(0\right)}=\left(0,0,0\right)^{\mathrm{T}}$, 迭代 $4$ 次, 并比较它们的计算结果.
