# week12

## 习题 8-8 (迭代序列收敛到 $\sqrt{2}$ 且二阶收敛)

证明由迭代格式

$$
x_{n+1}=\frac{x_n}{2}+\frac{1}{x_n}\quad\left(n=0,1,2,\ldots\right)
$$

产生的迭代序列 $\left\{x_n\right\}$, 对任意 $x_0>1$ 均收敛到 $\sqrt{2}$, 且是二阶收敛的.

## 习题 8-10 (用 Newton 法解三个方程)

用 Newton 法求解下列方程, 要求 $\left|x_{n+1}-x_n\right|<10^{-6}$: (1) $x-\ln{}x=2$; (2) $xe^{x}-1=0$; (3) $x+\sin{}x=1$.

## 习题 8-12 (Newton 法求 $x^{3}-x-1=0$ 的根)

证明方程 $f\left(x\right)=x^{3}-x-1=0$ 在区间 $\left[1,2\right]$ 内仅有一个根. 取 $x_0=1.5$ 用 Newton 法求此根, 要求精确到 $5$ 位有效数字, 并说明其收敛阶数为 $2$.

## 习题 8-13 (重根时 Newton 法的收敛性)

若 $x^{*}$ 是方程 $f\left(x\right)=0$ 的 $r$ 重根, 即 $f\left(x\right)=\left(x-x^{*}\right)^{r}\varphi\left(x\right)$, 其中 $\varphi\left(x^{*}\right)\ne0$, 试证明: (1) Newton 法在 $x^{*}$ 邻近是线性收敛的; (2) **公式 (8.17) (重根情形的改进 Newton 格式)** 所产生的序列是二阶收敛的.

## 习题 8-16(1) (用割线法解 $x-\ln{}x=2$)

试用割线法求解方程 $x-\ln{}x=2$, 要求 $\left|x_{n+1}-x_n\right|<10^{-5}$.
