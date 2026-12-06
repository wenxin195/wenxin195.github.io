---
key: randomization-causal-inference
title: "A/B 测试(3) 随机化因果推断"
lang: zh-CN
permalink: "/zh/randomization-causal-inference"
tags:
  - A/B 测试
  - 因果推断
  - 实验设计
author: Wenxin Zhong
layout: article
mathjax: true
mermaid: true
components: true
modify_date: "2026-10-19 00:00:00"
---

随机分配提供已知的分配机制，使组间差异的因果解释与不确定性分析有了明确依据。本文以新手关卡实验为例，区分目标人群与已入组研究单元的平均处理效应，说明一致性、正值性和可交换性如何支持因果识别，并推导完全随机分配下均值差的无偏性、随机化方差与保守区间估计。在此基础上，讨论 Bernoulli 分配、分层随机化和 Fisher 随机化检验，再将分析扩展到多臂实验的效应估计与联合推断。

<!--more-->

## 实验设定与符号回顾

本文继续沿用 [上篇《A/B 测试(2) 反事实与因果效应》](/zh/counterfactual-randomization)中的新手关卡实验，讨论随机分组如何帮助我们识别和估计因果效应，以及如何衡量估计结果的不确定性。先考虑一个理想情形：系统按预定规则将用户分配至方案 A 或 B，且用户实际体验的方案与分组结果一致。

用 $Z_i$ 表示研究单元 $i$（本例为一名新用户）的分组结果，$Z_i=1$ 表示进入方案 B，$Z_i=0$ 则表示进入方案 A；$Y_i(1)$ 和 $Y_i(0)$ 分别表示该研究单元分配到 B 和 A 时的潜在 D1 结果，取值为 $0$ 或 $1$。记 $\tau_i=Y_i(1)-Y_i(0)$ 为方案 B 相对于方案 A 对该研究单元 D1 留存结果的个体因果效应。

同一研究单元在一次实验中只能分配到其中一个方案，因此只能观察到一个潜在结果。记实际观测到的结果为 $Y_i^{\mathrm{obs}}$，则有

$$
\begin{equation}\label{eq:观测结果方程}
Y_i^{\mathrm{obs}}=Z_iY_i(1)+(1-Z_i)Y_i(0)
\end{equation}
$$

上式称为 **观测结果方程**（Observed Outcome Equation）。如果关注从目标人群中产生的研究单元，记其处理前特征与潜在结果的联合分布为 $P$，则目标人群的平均效应

$$
\begin{equation}\label{eq:超总体平均处理效应}
\tau_P=\mathbb E_P[Y(1)-Y(0)]  
\end{equation}
$$

如果只关注已经入组的 $N$ 个研究单元，记其编号集合为 $\mathcal I_N=\\{1,\ldots,N\\}$，研究单元 $i$ 的处理前特征为 $X_i$，这批研究单元的完整信息记为 $\mathcal U_N=\\{(i,X_i,Y_i(0),Y_i(1))\\}(i\in\mathcal I_N)$。此时有限总体平均效应为

$$
\begin{equation}\label{eq:有限总体平均处理效应}
\tau_N=\frac1N\sum_{i=1}^N[Y_i(1)-Y_i(0)]
\end{equation}
$$

## 随机化与因果识别

### 因果识别的定义

记分组、处理前特征和事实结果等可观测变量的联合分布为 $P_{\mathrm{obs}}$。**因果识别**（Causal Identification）讨论的是在给定研究假设下，$P_{\mathrm{obs}}$ 能否唯一确定 $\tau_P$。

这一要求可以用数据生成机制之间的关系表述。设 $\mathcal M$ 为所有满足研究假设的机制，若任意两个机制 $M_1,M_2\in\mathcal M$，只要 $P_{\mathrm{obs}}^{M_1}=P_{\mathrm{obs}}^{M_2}$，有 $\tau_P^{M_1}=\tau_P^{M_2}$，则称 $\tau_P$ 在假设集合 $\mathcal M$ 下是可识别的（Identifiable）。

等价地，在这些假设允许的观测分布上，如果存在一个只依赖 $P_{\mathrm{obs}}$ 的泛函 $\Psi$，使得

$$
\begin{equation}
\tau_P=\Psi(P_{\mathrm{obs}})  
\end{equation}
$$

那么 $\tau_P$ 也是可识别的。这个定义要求唯一确定的是目标效应，不要求从观测数据中推导出潜在结果的完整联合分布。反过来，如果两种符合研究假设的机制产生完全相同的 $P_{\mathrm{obs}}$，却给出不同的 $\tau_P$，那么即使能够准确地掌握观测分布，也无法从中得到目标效应的唯一数值。

这一困难来自潜在结果的缺失。观测分布可以确定 $\mathbb E[Y^{\mathrm{obs}}\mid Z=1]$ 和 $\mathbb E[Y^{\mathrm{obs}}\mid Z=0]$，但这两个观测组均值是否分别等于 $\mathbb E_P[Y(1)]$ 和 $\mathbb E_P[Y(0)]$，仍取决于分配机制及其他识别条件。

### 观测差异与因果效应的分解

由观测结果方程 \eqref{eq:观测结果方程} 可知，在方案分配与实际接受一致时，两组的观测结果均值分别为

$$
\begin{align}
\mathbb E[Y^{\mathrm{obs}}\mid Z=1]=\mathbb E[Y(1)\mid Z=1]\\
\mathbb E[Y^{\mathrm{obs}}\mid Z=0]=\mathbb E[Y(0)\mid Z=0]  
\end{align}
$$

因此，观测组间均值差为

$$
\begin{equation}\label{eq:观测组间均值差}
\begin{aligned}
\Delta_{\mathrm{obs}}
&=\mathbb E[Y^{\mathrm{obs}}\mid Z=1]-\mathbb E[Y^{\mathrm{obs}}\mid Z=0]\\
&=\mathbb E[Y(1)\mid Z=1]-\mathbb E[Y(0)\mid Z=0]
\end{aligned}
\end{equation}
$$

用 \eqref{eq:观测组间均值差} 式 $-$ \eqref{eq:超总体平均处理效应} 式得到

$$
\Delta_{\mathrm{obs}}-\tau_P
=\left\{\mathbb E[Y(1)\mid Z=1]-\mathbb E_P[Y(1)]\right\}
-\left\{\mathbb E[Y(0)\mid Z=0]-\mathbb E_P[Y(0)]\right\}
$$

将上式右侧记为 $B_P$，则有

$$
\begin{equation}
\Delta_{\mathrm{obs}}=\tau_P+B_P
\end{equation}
$$

$\Delta_{\mathrm{obs}}=\tau_P$ 当且仅当 $B_P=0$。其中 $B_P$ 表示观测组间均值差相对于目标因果效应的偏离，可以理解为总体层面的选择偏差。

$B_P=0$ 只要求上式中的两项偏离相等，并不要求它们分别为零，也不要求两组研究单元在所有特征上完全相同。若目标人群就是实验覆盖人群，正确实施的随机分配可使两项偏离分别为零；在非随机分配下，两项偏离也可能相互抵消。

若 $B_P\neq0$，增加样本量通常可以降低组间均值差估计的随机误差，但不能消除 $B_P$ 所表示的系统性偏差。

### 识别条件与随机化的作用

下面假设实验覆盖人群为目标人群，$P$ 表示该人群处理前特征与潜在结果的联合分布。在这一范围内，以下三个条件足以保证 $\Delta_{\mathrm{obs}}=\tau_P$。

#### 一致性

若研究单元在实际接受方案 $z$ 时，满足 $Y^{\mathrm{obs}}=Y(z)$，则称其观测结果与该方案对应的潜在结果二者之间具有 **一致性**（Consistency）。

在本文讨论的分配与实际接受一致的情形下，一致性使我们能够将组内观测结果与相应的潜在结果联系起来。它要求实际实施的方案符合干预定义。例如，若方案 B 定义为降低第一关难度，实验中的 B 不能加入其他可能影响 D1 留存的调整。

这一表述还依赖潜在结果本身有明确含义。同一方案不能包含未加区分、却可能影响结果的多个版本；若研究单元之间存在处理干扰，仅用 $Y_i(0)$ 和 $Y_i(1)$ 也可能不足以描述其结果。无隐藏处理版本与无干扰通常由稳定单元处理值假设（SUTVA）概括。随机分配本身不能保证这些要求成立。

#### 正值性

对于二元处理，目标人群中的两种方案都必须有正的分配概率，即

$$
0<\Pr(Z=1)<1
$$

正值性保证 A、B 两组的条件均值都有定义。如果某个方案从未分配，就无法直接利用该方案下的观测结果确定其平均潜在结果。随机化设计需要明确为两种方案保留正的分配概率。

#### 无条件可交换性

对于二元处理，若

$$
\begin{equation}
(Y(0),Y(1))\perp\!\!\!\perp Z
\end{equation}
$$

则称处理分配与潜在结果满足 **无条件可交换性**（Unconditional exchangeability），这意味着在分配前，进入 A 组或 B 组的研究单元具有相同的潜在结果分布。结合正值性，对于 $z\in\\{0,1\\}$ 有

$$
\begin{equation}
\mathbb E[Y(z)\mid Z=z]=\mathbb E_P[Y(z)]  
\end{equation}
$$

由于随机分配机制不依赖研究单元的潜在结果，因此在实验覆盖人群中正确实施的随机分配支持这一条件。这是分配机制所保证的概率关系，并不要求一次具体实验的两组研究单元在所有特征上严格平衡。

若只要求上式的均值等式对 $z=\\{0,1\\}$ 分别成立，而不要求潜在结果的整个联合分布与 $Z$ 独立，即

$$
\begin{equation}\label{eq:条件可交换性}
\mathbb E[Y(z)\mid Z=1]=\mathbb E[Y(z)\mid Z=0]
\end{equation}
$$

则称为 **均值可交换性**。

于是对于 $z\in\\{0,1\\}$，就有

$$
\begin{equation}
\mathbb E[Y^{\mathrm{obs}}\mid Z=z]
=\mathbb E[Y(z)\mid Z=z]
=\mathbb E_P[Y(z)]
\end{equation}
$$

从而

$$
\begin{aligned}
\Delta_{\mathrm{obs}}
&=\mathbb E[Y^{\mathrm{obs}}\mid Z=1]
-\mathbb E[Y^{\mathrm{obs}}\mid Z=0]\\
&=\mathbb E_P[Y(1)]-\mathbb E_P[Y(0)]\\
&=\tau_P
\end{aligned}
$$

需要指出的是，这三个条件为 $\Delta_{\mathrm{obs}}=\tau_P$ **充分条件**。若只关注平均效应，即使潜在结果的均值可交换性比无条件可交换性的条件更弱，也可使上式成立。这是由于全期望公式

$$
\mathbb E_P[Y(1)]
= P(Z=1)\mathbb E[Y(1)\mid Z=1]
+ P(Z=0)\mathbb E[Y(1)\mid Z=0]
$$

将条件可交换性 \eqref{eq:条件可交换性} 即可得

$$
\mathbb E_P[Y(1)] = \mathbb E[Y(1)\mid Z=1]
$$

同理可得 $\mathbb E_P[Y(0)]=\mathbb E[Y(0)\mid Z=0]$。

### 有限总体下的随机化识别

对已入组的 $N$ 个研究单元，本文考察其有限总体平均效应 $\tau_N$。在随机化分析中，将这批研究单元及其潜在结果组成的 $\mathcal U_N$ 视为固定值，因此随机性仅来自处理分配。下文用 $\mathbb E_Z$ 表示在给定 $\mathcal U_N$ 时对分配机制取期望。将潜在结果视为固定值只是分析设定，并不意味着研究者能够同时观察同一研究单元的两种潜在结果。

设每个研究单元进入方案 A 和 B 的概率均大于零，由观测结果方程 \eqref{eq:观测结果方程} 可知 $[Y^{\mathrm{obs}}\mid Z_i=z]=Y_i(z)$。于是对 $\forall i\in\mathcal I_N$ 和 $z\in\\{0,1\\}$，都有

$$
\begin{equation}
\mathbb E_Z[Y_i^{\mathrm{obs}}\mid Z_i=z,\ \mathcal U_N]=Y_i(z)
\end{equation}
$$

这里的条件期望是在所有满足 $Z_i=z$ 的可能分配上计算的。固定 $\mathcal U_N$ 后，观测结果方程保证研究单元 $i$ 在每一种这样的分配下都呈现同一个结果 $Y_i(z)$，因此对这些分配取平均仍得到 $Y_i(z)$。其他研究单元的分配可以与 $Z_i$ 相关。例如，完全随机分配固定了两组人数，研究单元之间的分配并不独立，但这种相关性不会改变上述等式。

将上式代入 \eqref{eq:有限总体平均处理效应} 式，得到

$$
\begin{equation}
\tau_N
=\frac1N\sum_{i=1}^{N}
\left\{
\mathbb E_Z[Y_i^{\mathrm{obs}}\mid Z_i=1,\mathcal U_N]
-
\mathbb E_Z[Y_i^{\mathrm{obs}}\mid Z_i=0,\mathcal U_N]
\right\}
\end{equation}
$$

这个等式把固定的因果参数 $\tau_N$ 表示为随机分配所诱导的观测结果分布中的条件期望。每个研究单元进入两种方案的概率都必须大于零，两个条件期望才都有定义。如果研究单元 $i$ 不可能进入方案 B，那么无论怎样改变其 $Y_i(1)$，所有可能分配下的观测结果都保持不变，但 $\tau_N$ 会随之改变。因此，在没有额外假设时，观测结果分布无法唯一确定 $\tau_N$。

## 随机化推断

在前面的讨论中，我们已经建立了随机化与因果识别之间的联系。然而因果参数能够由观测分布识别，并不意味着一次实际实验就能够准确获得其真实数值。

在有限总体框架下，研究单元及其潜在结果被视为固定，实验者通过随机机制决定每个研究单元接受何种处理。不同的随机分配可能产生不同的观测结果，从而使同一个估计量具有不同的取值。因此即使研究对象保持不变，随机化本身也足以为统计推断提供概率基础。

### 完全随机分配设计

设固定的 $N$ 个研究单元中，有 $N_1$ 个分配至方案 B，另外 $N_0=N-N_1$ 个分配至方案 A，其中 $N_1,N_0>0$。令 $Z_i$ 为研究单元 $i$ 的分配指标，$Z_i=1$ 表示分配至方案 B，$Z_i=0$ 则表示分配至方案 A。设分配向量为

$$
\boldsymbol{Z}=(Z_1,\cdots,Z_N),
\qquad Z_i\in\{0,1\}
$$

于是分配空间就为

$$
\begin{equation}
\mathcal{Z}_{N_1}
=\left\{\boldsymbol{z}\in\{0,1\}^{N}:
\sum_{i=1}^{N}z_i=N_1\right\}
\end{equation}
$$

令 $\widetilde Z_i\overset{\mathrm{i.i.d.}}{\sim}\operatorname{Bernoulli}(p)(0<p<1)$，并记 $\widetilde N_1=\sum\limits_{i=1}^{N}\widetilde Z_i\sim\operatorname{Binomial}(N,p)$。对 $\forall\boldsymbol z\in\mathcal Z_{N_1}$，都有 $\Pr(\widetilde{\boldsymbol Z}=\boldsymbol z)=p^{N_1}(1-p)^{N_0}$，故

$$
\begin{equation}
\Pr_Z(\boldsymbol Z=\boldsymbol z)
=\Pr\left(
\widetilde{\boldsymbol Z}=\boldsymbol z
\;\middle|\;
\sum_i\widetilde Z_i=N_1
\right)
=\binom{N}{N_1}^{-1},
\qquad \boldsymbol z\in\mathcal Z_{N_1}
\end{equation}
$$

因此，完全随机分配在 $\mathcal Z_{N_1}$ 上均匀，且上述条件分布与 $p$ 的取值无关。下标 $Z$ 表示概率、期望、方差及协方差均针对这一分配机制计算，并以有限总体为条件。

对任意研究单元 $i$，包含 $Z_i=1$ 的可行向量有 $\binom{N-1}{N_1-1}$ 个，因而

$$
\begin{equation}
\Pr_Z(Z_i=1)
=\frac{\binom{N-1}{N_1-1}}{\binom{N}{N_1}}
=\frac{N_1}{N},
\qquad
\Pr_Z(Z_i=0)
=\frac{N_0}{N}
\end{equation}
$$

从而有

$$
\begin{equation}
\mathbb E_Z[Z_i]=\frac{N_1}{N},
\qquad
\mathbb E_Z[1-Z_i]=\frac{N_0}{N},
\qquad
\operatorname{Var}_Z(Z_i)=\frac{N_1N_0}{N^2}
\end{equation}
$$

对不同研究单元 $i\ne j$，给定 $Z_i=1$ 后，其余 $N-1$ 个研究单元中仍有 $N_1-1$ 个进入 B 组。于是

$$
\begin{equation}
\mathbb E_Z[Z_iZ_j]
=\Pr_Z(Z_i=1)\Pr_Z(Z_j=1\mid Z_i=1)
=\frac{N_1(N_1-1)}{N(N-1)}
\end{equation}
$$

并且有

$$
\begin{equation}
\operatorname{Cov}_Z(Z_i,Z_j)
=\mathbb E_Z[Z_iZ_j]
-\mathbb E_Z[Z_i]\mathbb E_Z[Z_j]
=-\frac{N_1N_0}{N^2(N-1)},
\qquad i\ne j
\end{equation}
$$

以及

$$
\begin{equation}
\operatorname{Corr}_Z(Z_i,Z_j)
=\frac{\operatorname{Cov}_Z(Z_i,Z_j)}
{\sqrt{\operatorname{Var}_Z(Z_i)\operatorname{Var}_Z(Z_j)}}
=-\frac{1}{N-1},
\qquad i\ne j
\end{equation}
$$

这一结果说明，在固定实验组人数的完全随机分配下，任意两个不同研究单元的分配指示变量并不独立，且具有相同的负相关系数。这是由于实验组人数固定，一个研究单元进入实验组，就意味着其他研究单元进入实验组的机会略微降低。

需要指出的是，完全随机分配与独立 Bernoulli 随机分配不是同一种分配机制。前者固定 $N_1$，因此 $Z_i$ 之间存在负相关；独立 Bernoulli 随机分配则让每个研究单元独立地以概率 $p$ 进入实验组，实验组最终人数是随机的。

### 平均处理效应的估计量

在固定组人数的完全随机分配下，方案 B 与方案 A 的观测结果均值分别为

$$
\begin{equation}
\widehat\mu_1=\frac1{N_1}\sum_{i=1}^N Z_iY_i^{\mathrm{obs}},
\qquad
\widehat\mu_0=\frac1{N_0}\sum_{i=1}^N(1-Z_i)Y_i^{\mathrm{obs}}  
\end{equation}
$$

由观测结果方程 \eqref{eq:观测结果方程} 可知，当 $Z_i=1$ 时 $Y_i^{\mathrm{obs}}=Y_i(1)$，当 $Z_i=0$ 时 $Y_i^{\mathrm{obs}}=Y_i(0)$。于是

$$
Z_iY_i^{\mathrm{obs}}=Z_iY_i(1),
\qquad
(1-Z_i)Y_i^{\mathrm{obs}}=(1-Z_i)Y_i(0)
$$

从而有限总体平均处理效应的估计量可表示为

$$
\begin{equation}\label{eq:有限总体平均处理效应估计量}
\begin{aligned}
\widehat\tau_N
&=\widehat\mu_1-\widehat\mu_0\\
&=\frac1{N_1}\sum_{i=1}^N Z_iY_i^{\mathrm{obs}}
-\frac1{N_0}\sum_{i=1}^N(1-Z_i)Y_i^{\mathrm{obs}}\\
&=\frac1{N_1}\sum_{i=1}^N Z_iY_i(1)
-\frac1{N_0}\sum_{i=1}^N(1-Z_i)Y_i(0)
\end{aligned}
\end{equation}
$$

记潜在结果的有限总体均值为

$$
\begin{equation}
\overline Y_N(z)=\frac{1}{N}\sum_{i=1}^N Y_i(z),
\qquad i\in\{0,1\}
\end{equation}
$$

由于 $\tau_N=\overline Y_N(1)-\overline Y_N(0)$，估计误差可以精确分解为

$$
\begin{equation}
\widehat\tau_N-\tau_N
=
\bigl[\widehat\mu_1-\overline Y_N(1)\bigr]
-
\bigl[\widehat\mu_0-\overline Y_N(0)\bigr]
\end{equation}
$$

这表明误差来自两个随机形成的组对各自潜在结果总体均值的偏离。B 组和 A 组由同一次固定组人数的分配共同决定。

### 均值差估计量的随机化性质

#### 随机化无偏性与精确方差

对均值差估计量 \eqref{eq:有限总体平均处理效应估计量} 取随机化期望，可得

$$
\begin{equation}
\begin{aligned}
\mathbb E_Z[\widehat\tau_N]
&=\frac1{N_1}\sum_{i=1}^N\mathbb E_Z[Z_i]Y_i(1)
-\frac1{N_0}\sum_{i=1}^N\mathbb E_Z[1-Z_i]Y_i(0)\\
&=\frac1N\sum_{i=1}^N\bigl[Y_i(1)-Y_i(0)\bigr]\\
&=\tau_N
\end{aligned}
\end{equation}
$$

因此，$\widehat\tau_N$ 对有限总体平均处理效应随机化无偏。该结论只用到各研究单元的一阶分配概率，不要求潜在结果独立同分布。

估计量在不同分配下的波动还取决于研究单元之间的联合分配概率。记潜在结果的有限总体方差为

$$
\begin{equation}
S_z^2=\frac1{N-1}\sum_{i=1}^N
\bigl[Y_i(z)-\overline Y_N(z)\bigr]^2,
\qquad i\in\{0,1\}
\end{equation}
$$

并记它们的有限总体协方差为

$$
\begin{equation}
S_{10}
=\frac1{N-1}\sum_{i=1}^N
\bigl[Y_i(1)-\overline Y_N(1)\bigr]
\bigl[Y_i(0)-\overline Y_N(0)\bigr]
\end{equation}
$$

在固定组人数的完全随机分配下，有

$$
\begin{equation}
\operatorname{Var}_Z(\widehat\mu_1)
=\left(\frac1{N_1}-\frac1N\right)S_1^2,
\qquad
\operatorname{Var}_Z(\widehat\mu_0)
=\left(\frac1{N_0}-\frac1N\right)S_0^2,
\qquad
\operatorname{Cov}_Z(\widehat\mu_1,\widehat\mu_0)
=-\frac{S_{10}}N
\end{equation}
$$

于是有

$$
\begin{aligned}
\operatorname{Var}_Z(\widehat\tau_N)
&=\operatorname{Var}_Z(\widehat\mu_1)
+\operatorname{Var}_Z(\widehat\mu_0)
-2\operatorname{Cov}_Z(\widehat\mu_1,\widehat\mu_0)\\
&=\frac{S_1^2}{N_1}+\frac{S_0^2}{N_0}
-\frac{S_1^2+S_0^2-2S_{10}}N
\end{aligned}
$$

记个体处理效应 $\tau_i$ 的有限总体方差为

$$
\begin{equation}
S_\tau^2
=\frac1{N-1}\sum_{i=1}^N(\tau_i-\tau_N)^2
\end{equation}
$$

由于 $S_\tau^2=S_1^2+S_0^2-2S_{10}$，精确随机化方差可写为

$$
\begin{equation}\label{eq:随机化方差公式}
\operatorname{Var}_Z(\widehat\tau_N)
=\frac{S_1^2}{N_1}+\frac{S_0^2}{N_0}
-\frac{S_\tau^2}{N}
\end{equation}
$$

$S_\tau^2$ 描述这批研究单元的处理效应异质性。不能仅凭公式中的负项断言异质性越强，估计量方差就越小，因为 $S_\tau^2$、$S_1^2$ 和 $S_0^2$ 由同一组潜在结果共同决定。每个研究单元又只能呈现一种潜在结果，因此精确随机化方差中的 $S_\tau^2$ 通常无法从一次实验中直接确定。

#### 估计误差与设计相合性

记 $V_N=\operatorname{Var}_Z(\widehat\tau_N)$。由于估计量随机化无偏，其均方误差等于随机化方差，即

$$
\begin{equation}
\mathbb E_Z[(\widehat\tau_N-\tau_N)^2]=V_N
\end{equation}
$$

无偏性描述的是所有可能分配下估计量的平均表现，不保证一次分配所得的估计值恰好接近 $\tau_N$。

考虑一列规模增大的有限总体。若 $N_1/N$ 始终远离 $0$ 和 $1$，且两种潜在结果的有限总体方差有界，则由 \eqref{eq:随机化方差公式} 可得 $V_N=O(N^{-1})$。对 $\forall\varepsilon>0$，由 Chebyshev 不等式可得

$$
\begin{equation}
\Pr_Z\!\left(|\widehat\tau_N-\tau_N|>\varepsilon\right)
\leq\frac{V_N}{\varepsilon^2}\longrightarrow0
\end{equation}
$$

这表明 $\widehat\tau_N$ 对相应有限总体的平均处理效应具有设计相合性。这里考察的是实验规模增长时的一列有限总体；对同一批固定研究单元重复模拟分配，只能更准确地描述既有设计分布，不能降低原实验的估计误差。

#### Neyman 保守方差估计

为从观测数据评估估计量的不确定性，定义两组的观测结果样本方差

$$
\begin{equation}
s_1^2=\frac1{N_1-1}\sum_{i:Z_i=1}
(Y_i^{\mathrm{obs}}-\widehat\mu_1)^2,
\qquad
s_0^2=\frac1{N_0-1}\sum_{i:Z_i=0}
(Y_i^{\mathrm{obs}}-\widehat\mu_0)^2
\end{equation}
$$

其中 $N_1,N_0\geq2$。固定组人数的完全随机分配使组内样本方差对相应的有限总体方差无偏，即

$$
\begin{equation}
\mathbb E_Z[s_1^2]=S_1^2,
\qquad
\mathbb E_Z[s_0^2]=S_0^2
\end{equation}
$$

由于精确方差中的 $S_\tau^2/N$ 非负，可以用其余两项构造 Neyman 保守方差估计量

$$
\begin{equation}
\widehat V_{\mathrm{Neyman}}
=\frac{s_1^2}{N_1}+\frac{s_0^2}{N_0}
\end{equation}
$$

它与精确随机化方差之间满足

$$
\begin{equation}
\mathbb E_Z[\widehat V_{\mathrm{Neyman}}]
-\operatorname{Var}_Z(\widehat\tau_N)
=\frac{S_\tau^2}{N}\geq0
\end{equation}
$$

因此，$\widehat V_{\mathrm{Neyman}}$ 在随机化期望意义下是保守的。若所有研究单元的处理效应相同，$S_\tau^2=0$，它对精确方差无偏；若存在处理效应异质性，其期望高于精确方差。这一结论并不保证某次实验算出的 $\widehat V_{\mathrm{Neyman}}$ 必然高于精确方差。

#### 渐近正态性与区间估计

设计相合性说明估计误差随实验规模增长而趋于零，但要用正态分布近似误差，还需要有限总体中心极限定理的条件。沿着一列规模增大的有限总体，若两组分配比例趋于 $(0,1)$ 内的常数、极端潜在结果的贡献受到控制，并满足方差非退化等条件，则

$$
\frac{
\widehat\tau_N-\tau_N
}{
\sqrt{\operatorname{Var}_Z(\widehat\tau_N)}
}
\xrightarrow{d}\mathcal N(0,1)
$$

这里的分布收敛来自随机分配；有限总体的潜在结果及目标效应在每个实验规模下均视为固定。

精确方差 $V_N$ 通常不可直接计算。若组内样本方差在相应渐近条件下相合，可用前述 Neyman 保守方差估计量构造近似置信区间

$$
\widehat\tau_N
\pm
z_{1-\alpha/2}
\sqrt{\widehat V_{\mathrm{Neyman}}}
$$

其中 $z_{1-\alpha/2}$ 为标准正态分布的相应分位数。该区间在所述条件下具有不低于名义水平 $1-\alpha$ 的渐近覆盖率。若处理效应异质性持续存在，$\widehat V_{\mathrm{Neyman}}/V_N$ 不一定趋于 $1$；区间的保守性不等于精确方差获得了一致估计。

### Bernoulli 分配与分层随机化

前述均值差估计量的无偏性和 Neyman 方差公式，针对的是全体研究单元中固定 $N_1$ 个进入 B 组、$N_0$ 个进入 A 组的完全随机分配。
下面介绍两种分配方式，以及它们的平均处理效应处理及以及随机化性质。

#### 独立 Bernoulli 分配

设研究单元 $i$ 独立地以已知概率 $p_i\in(0,1)$ 进入 B 组。此时 $N_1=\sum\limits_i Z_i$ 随分配结果变化，直接以实际组人数为分母计算观测均值，会形成随机分母；当某组无人入组时，均值差甚至没有定义。若各研究单元的 $p_i$ 不同，进入同一组的机会也不同，不能再将该组观测结果的简单平均直接视为有限总体均值的无偏估计。

为估计 $\tau_N$，可以按潜在结果被观测到的概率加权。$Y_i(1)$ 以概率 $p_i$ 被观测到，$Y_i(0)$ 以概率 $1-p_i$ 被观测到，因此采用 Horvitz–Thompson 估计量

$$
\begin{equation}
\widehat\tau_{\mathrm{HT}}
=\frac1N\sum_{i=1}^{N}
\left[
\frac{Z_iY_i^{\mathrm{obs}}}{p_i}
-\frac{(1-Z_i)Y_i^{\mathrm{obs}}}{1-p_i}
\right]
\end{equation}
$$

由观测结果方程可得

$$
\begin{equation}
\mathbb E_Z\!\left[\frac{Z_iY_i^{\mathrm{obs}}}{p_i}\right]=Y_i(1),
\qquad
\mathbb E_Z\!\left[\frac{(1-Z_i)Y_i^{\mathrm{obs}}}{1-p_i}\right]=Y_i(0)
\end{equation}
$$

对全部研究单元求和，即有 $\mathbb E_Z[\widehat\tau_{\mathrm{HT}}]=\tau_N$。这里的无偏性来自逆概率加权，并不要求各研究单元具有相同的分配概率。

由于分配相互独立，$\widehat\tau_{\mathrm{HT}}$ 的精确随机化方差为

$$
\begin{equation}
\operatorname{Var}_Z(\widehat\tau_{\mathrm{HT}})
=\frac1{N^2}\sum_{i=1}^{N}
\left[
\frac{Y_i(1)^2}{p_i}
+\frac{Y_i(0)^2}{1-p_i}
-\{Y_i(1)-Y_i(0)\}^2
\right]
\end{equation}
$$

同一研究单元的两个潜在结果不能同时观测，因此其中的个体处理效应平方无法从一次实验中直接计算。略去这一非负项，可以得到可估计的方差上界。相应的保守方差估计量为

$$
\begin{equation}
\widehat V_{\mathrm{HT}}^{+}
=\frac1{N^2}\sum_{i=1}^{N}
\left[
\frac{Z_i(Y_i^{\mathrm{obs}})^2}{p_i^2}
+\frac{(1-Z_i)(Y_i^{\mathrm{obs}})^2}{(1-p_i)^2}
\right]
\end{equation}
$$

每项都只涉及已观测结果和已知分配概率。它的随机化期望与精确方差之差为

$$
\begin{equation}
\mathbb E_Z[\widehat V_{\mathrm{HT}}^{+}]
-\operatorname{Var}_Z(\widehat\tau_{\mathrm{HT}})
=\frac1{N^2}\sum_{i=1}^{N}
\{Y_i(1)-Y_i(0)\}^2
\geq 0
\end{equation}
$$

因此，$\widehat V_{\mathrm{HT}}^{+}$ 在随机化期望意义下是保守的，但单次实验中算出的值不一定大于精确方差。它与前述 Neyman 保守方差估计量的保守程度也不同：这里被略去的是个体处理效应的平方和，即使所有研究单元的处理效应相同，只要效应不为零，保守差额仍然存在。

HT 估计量并不是 Bernoulli 分配下唯一可用的估计量。如果所有 $p_i$ 相同，且两组均非空，普通观测均值差在此条件下也无偏；但其方差仍需依据该条件分配机制分析，不能直接套用固定组人数设计的公式。

在一列规模增大的有限总体上，若分配概率一致地远离 $0$ 和 $1$，潜在结果有界，且 $\operatorname{Var}\nolimits_{Z}(\widehat\tau_{\mathrm{HT}})$ 非退化并满足相应的中心极限定理条件，则独立分配的各研究单元对估计误差的贡献满足

$$
\begin{equation}
\frac{\widehat\tau_{\mathrm{HT}}-\tau_N}
{\sqrt{\operatorname{Var}_Z(\widehat\tau_{\mathrm{HT}})}}
\xrightarrow{d}\mathcal N(0,1)
\end{equation}
$$

对于本文的二元留存结果，潜在结果有界这一要求自然成立；仍需防止分配概率过于接近 $0$ 或 $1$，并检查方差的非退化条件。若 $\widehat V_{\mathrm{HT}}^{+}$ 对前述方差上界渐近相合，可据此构造区间

$$
\widehat\tau_{\mathrm{HT}}
\pm z_{1-\alpha/2}\sqrt{\widehat V_{\mathrm{HT}}^{+}}
$$

该区间具有不低于名义水平 $1-\alpha$ 的渐近覆盖率。由于上界与精确方差的差额包含个体处理效应的平方和，$\widehat V_{\mathrm{HT}}^{+}$ 一般不与精确方差渐近等价；因此这里不能把使用保守方差估计量标准化后的统计量直接写成收敛于标准正态分布。

#### 分层随机化

设根据处理前特征将有限总体划分为 $H$ 个互不重叠的层。第 $h$ 层有 $N_h$ 个研究单元，其中固定 $N_{1h}$ 个进入 B 组、$N_{0h}$ 个进入 A 组，并在层内随机分配。记该层的有限总体平均处理效应为 $\tau_h$，观测均值差为 $\widehat\tau_h$。

由于总体平均处理效应满足

$$
\begin{equation}
\tau_{\mathrm{str}}
=\sum_h\frac{N_h}{N}\tau_h
\end{equation}
$$

估计 $\tau_N$ 时也应按层人数占比汇总层内均值差，

$$
\begin{equation}
\widehat\tau_{\mathrm{str}}
=\sum_h\frac{N_h}{N}\widehat\tau_h
\end{equation}
$$

每层两组均非空时，层内固定组人数的随机分配使 $\mathbb E_Z[\widehat\tau_h]=\tau_h$，因此 $\mathbb E_Z[\widehat\tau_{\mathrm{str}}]=\tau_N$。若各层独立实施随机分配，层间估计量的协方差为零，精确随机化方差为

$$
\begin{equation}
\operatorname{Var}_Z(\widehat\tau_{\mathrm{str}})
=\sum_{h=1}^{H}\left(\frac{N_h}{N}\right)^2
\left(
\frac{S_{1h}^2}{N_{1h}}
+\frac{S_{0h}^2}{N_{0h}}
-\frac{S_{\tau h}^2}{N_h}
\right)
\end{equation}
$$

这里的 $S_{1h}^2$、$S_{0h}^2$ 和 $S_{\tau h}^2$，分别是按前述定义在第 $h$ 层计算的潜在结果方差与处理效应方差。由于 $S_{\tau h}^2$ 无法从一次实验中直接识别，可以用层内两组的观测样本方差 $s_{1h}^2$、$s_{0h}^2$ 构造 Neyman 保守方差估计量

$$
\begin{equation}
\widehat V_{\mathrm{str}}
=\sum_{h=1}^{H}\left(\frac{N_h}{N}\right)^2
\left(
\frac{s_{1h}^2}{N_{1h}}
+\frac{s_{0h}^2}{N_{0h}}
\right)
\end{equation}
$$

计算层内样本方差要求每层两组分别至少有两个研究单元。由于 $\mathbb E_Z[s_{1h}^2]=S_{1h}^2$、$\mathbb E_Z[s_{0h}^2]=S_{0h}^2$，有

$$
\begin{equation}
\mathbb E_Z[\widehat V_{\mathrm{str}}]
-\operatorname{Var}_Z(\widehat\tau_{\mathrm{str}})
=\sum_{h=1}^{H}
\left(\frac{N_h}{N}\right)^2\frac{S_{\tau h}^2}{N_h}
\geq 0
\end{equation}
$$

因此，$\widehat V_{\mathrm{str}}$ 在随机化期望意义下是保守的；其保守差额取决于各层内部的处理效应变异。按 $N_h/N$ 加权对应的是全部研究单元的平均处理效应；若使用其他层权重，估计目标也随之改变。

分层设计的渐近分析还需要说明各层如何随总体规模增长。一种情形是层数 $H$ 固定，各层人数占比趋于正的常数，且每层两组的分配比例均远离 $0$ 和 $1$。若潜在结果满足相应的有限总体中心极限定理条件，整体随机化方差非退化，则各层独立分配所得的加权均值差满足

$$
\begin{equation}
\frac{\widehat\tau_{\mathrm{str}}-\tau_N}
{\sqrt{\operatorname{Var}_Z(\widehat\tau_{\mathrm{str}})}}
\xrightarrow{d}\mathcal N(0,1)
\end{equation}
$$

若层内样本方差在上述渐近过程中相合，可使用前述 $\widehat V_{\mathrm{str}}$ 构造区间

$$
\begin{equation}
\widehat\tau_{\mathrm{str}}
\pm z_{1-\alpha/2}\sqrt{\widehat V_{\mathrm{str}}}
\end{equation}
$$

该区间具有不低于名义水平 $1-\alpha$ 的渐近覆盖率。其保守程度由各层内部的处理效应变异决定；层与层之间平均效应不同，本身不会产生前述保守差额。这些条件针对固定层数且各层人数增长的情形；若层数也随总体规模增长、部分层始终很小，则需要另行检验适用于该分层方案的渐近条件。

另外，现有分层段落把 $\sum_h(N_h/N)\tau_h$ 写作 $\tau_{\mathrm{str}}$，下一句却说估计 $\tau_N$。这两个符号应统一为 $\tau_N=\sum_h(N_h/N)\tau_h$；它们描述的是同一个总体目标效应。

### Fisher 随机化检验与尖锐零假设

Fisher 尖锐零假设（Sharp Null Hypothesis）认为，处理对有限总体中的每个研究单元均无影响，即

$$
\begin{equation}
H_0^{\mathrm F}:\quad
Y_i(1)=Y_i(0),\qquad \forall i\in\mathcal I_N
\end{equation}
$$

在这一假设下，有 $Y_i(1)=Y_i(0)=Y_i^{\mathrm{obs}}$。因此虽然每个研究单元实际上只接受一种处理，但是未观测到的潜在结果仍可由已观测到观测结果填补。保持这批研究单元的结果不变，便能对实验设计允许的每一个分配向量重新计算检验统计量。这正是该假设被称为“尖锐”的原因。

记原设计允许的分配集合为 $\mathcal Z$，分配向量 $\boldsymbol z$ 的概率为 $\pi(\boldsymbol z)$。在检验前选定统计量 $T$，并记实际观察到的值为 $T_{\mathrm{obs}}$。双侧检验的随机化 $p$ 值为

$$
\begin{equation}
p_{\mathrm F}
=\sum_{\boldsymbol z\in\mathcal Z}
\pi(\boldsymbol z)\,
\mathbf 1\!\left\{
\left|T(\boldsymbol z,\boldsymbol Y^{\mathrm{obs}})\right|
\geq |T_{\mathrm{obs}}|
\right\}
\end{equation}
$$

这里将 $\boldsymbol Y^{\mathrm{obs}}$ 用于所有候选分配，仅在尖锐零假设下才成立。若原设计是固定组人数的完全随机分配，则 $\mathcal Z=\mathcal Z_{N_1}$，各候选分配等概率；若采用独立 Bernoulli 分配或分层随机化，则必须使用各自设计规定的分配概率与约束，不能把所有分配一律视为等概率。

在尖锐零假设成立且实际分配确实遵循原设计时，观察到的分配本身也是从 $\pi$ 中产生的。因此，上式计算的是同一随机化机制下，检验统计量至少与实际值一样极端的概率。其有限样本性质为

$$
\begin{equation}
\Pr_Z(p_{\mathrm F}\leq\alpha\mid H_0^{\mathrm F})\leq\alpha
\end{equation}
$$

不等号允许随机化分布离散造成的保守性。这一有效性不依赖正态近似，但依赖实际分配机制与计算 $p$ 值时采用的机制一致。候选分配数量过大时，可以按原设计模拟 $M$ 次分配，以

$$
\begin{equation}
\widehat p_{\mathrm F}
=\frac{
1+\sum\limits_{m=1}^{M}
\mathbf 1\!\left\{|T_m^*|\geq|T_{\mathrm{obs}}|\right\}
}{M+1}
\end{equation}
$$

进行蒙特卡洛计算，其中 $T_m^*$ 是第 $m$ 次模拟分配对应的统计量。

这一检验针对的是所有个体处理效应同时为零的命题。它比平均效应零假设 $H_0^{\mathrm N}:\tau_N=0$ 更强，因为 $\tau_N=0$ 并不能确定每个研究单元缺失的潜在结果，也就不能仅凭该假设填补结果、构造上述精确随机化分布。检验统计量的选择影响发现不同类型处理效应的能力，却不改变尖锐零假设下随机化检验的有限样本有效性。

## 从双臂扩展到多臂

前文以方案 A、B 的比较建立了潜在结果、识别和随机化推断的基本关系。现在只在这一节扩展方案数，前文的双臂推导仍成立。多臂实验沿用同一逻辑，但首先要说明 **比较哪两个方案，或比较哪一种预先定义的方案组合**；“多个方案的效果”本身不是一个单独的因果参数。

### 多臂潜在结果与因果参数

一般地，设共有 $K\geq2$ 个方案，记方案集合为 $\mathcal A=\\{0,1,\ldots,K-1\\}$，其中 $0$ 为对照方案。研究单元 $i$ 的随机分配为 $Z_i\in\mathcal A$，在方案 $a$ 下的潜在结果为 $Y_i(a)$。下文以 A、B、C 三臂为例，分别用 $0,1,2$ 表示三个方案。此时每个研究单元有 $Y_i(0),Y_i(1),Y_i(2)$ 三个潜在结果，一次实验只能呈现其中一个。

多臂实验需要明确比较的方向。对任意两个不同方案 $a,b\in\mathcal A$，定义研究单元 $i$ 的个体效应为 $\tau_i(a,b)=Y_i(a)-Y_i(b)$，表示方案 $a$ 相对于方案 $b$ 的效应。相应的目标人群平均效应与有限总体平均效应分别为

$$
\begin{equation}
\tau_P(a,b)=\mathbb E_P[Y(a)-Y(b)],
\qquad
\tau_N(a,b)=\frac1N\sum_{i=1}^N[Y_i(a)-Y_i(b)]
\end{equation}
$$

若研究问题涉及多个方案的组合，可以在实验前指定权重 $\boldsymbol c=(c_0,\ldots,c_{K-1})$，其中 $\sum\limits_{a\in\mathcal A}c_a=0$，并定义线性对比

$$
\begin{equation}
\theta_P(\boldsymbol c)=\sum_{a\in\mathcal A}c_a\mu_P(a),
\qquad
\theta_N(\boldsymbol c)=\sum_{a\in\mathcal A}c_a\overline Y_N(a).
\end{equation}
$$

三臂设计中，设 $\boldsymbol c=\left(-1,\frac{1}{2},\frac{1}{2}\right)$ 比较 B、C 两个方案各占一半时的平均潜在结果与 A 的平均潜在结果。它回答的是一个预先指定的组合比较，不能代替 B 对 A、C 对 A 或 C 对 B 的单独比较。改变权重，也就改变了目标因果参数。

### 多臂因果识别

多臂识别首先需要将观测结果与相应方案下的潜在结果联系起来。在方案定义明确、实际接受与分配一致，且研究单元之间不存在处理干扰时，由一致性可得多臂实验的观测结果方程为

$$
\begin{equation}
Y_i^{\mathrm{obs}}
=\sum_{a\in\mathcal A}\mathbf1\{Z_i=a\}Y_i(a)
=Y_i(Z_i)
\end{equation}
$$

对于目标人群中的任意方案 $a$，要求 $\Pr(Z=a)>0$。若分配与整组潜在结果满足无条件可交换性

$$
\begin{equation}
Z\perp\!\!\!\perp(Y(0),\ldots,Y(K-1))
\end{equation}
$$

则由一致性可得

$$
\begin{equation}
\mathbb E_P[Y(a)]
=\mathbb E[Y(a)\mid Z=a]
=\mathbb E[Y^{\mathrm{obs}}\mid Z=a]
\end{equation}
$$

因此，对任意具有正分配概率的 $a,b\in\mathcal A$，有

$$
\begin{equation}
\tau_P(a,b)
=\mathbb E[Y^{\mathrm{obs}}\mid Z=a]
-\mathbb E[Y^{\mathrm{obs}}\mid Z=b]
\end{equation}
$$

识别平均效应并不要求整组潜在结果与分配完全独立。若对所比较的每个方案仅有均值可交换性

$$
\mathbb E[Y(a)\mid Z=a]=\mathbb E_P[Y(a)]
$$

上述等式仍成立。对预先指定的线性对比，同理有 $\theta_P(\boldsymbol c)=\sum\limits_{a\in\mathcal A}c_a\mathbb E[Y^{\mathrm{obs}}\mid Z=a]$，其中每个权重非零的方案都须具有正分配概率。

有限总体下，将 $\mathcal U_N$ 及所有 $Y_i(a)$ 固定，仅对分配机制取期望。若研究单元 $i$ 进入方案 $a$ 的概率为正，一致性使其在所有满足 $Z_i=a$ 的可能分配下都呈现 $Y_i(a)$，故

$$
\begin{equation}
\mathbb E_Z[Y_i^{\mathrm{obs}}\mid Z_i=a,\mathcal U_N]=Y_i(a)
\end{equation}
$$

若每个研究单元进入所比较的两个方案均有正概率，便可将 $\tau_N(a,b)$ 写为

$$
\begin{equation}
\tau_N(a,b)=\frac1N\sum_{i=1}^{N}
\left\{
\mathbb E_Z[Y_i^{\mathrm{obs}}\mid Z_i=a,\mathcal U_N]
-\mathbb E_Z[Y_i^{\mathrm{obs}}\mid Z_i=b,\mathcal U_N]
\right\}
\end{equation}
$$

这里利用的是所有可能分配所诱导的观测结果分布，不意味着一次实验能够同时观察各方案下的结果。若某研究单元不可能进入方案 $a$，其 $Y_i(a)$ 可以变化而观测结果分布保持不变；没有额外假设时，涉及该结果的有限总体效应便不能由分配机制识别。

### 多臂随机化推断

#### 完全随机分配设计

规定每臂人数 $N_a>0$，并满足 $\sum\limits_{a\in\mathcal A}N_a=N$。令 $\boldsymbol N=(N_0,\ldots,N_{K-1})$，分配向量 $\boldsymbol Z=(Z_1,\ldots,Z_N)$ 的可行集合为

$$
\begin{equation}
\mathcal Z_{\boldsymbol N}
=\left\{\boldsymbol z\in\mathcal A^N:\sum_{i=1}^N\mathbf1\{z_i=a\}=N_a\ \text{对所有 }a\in\mathcal A\right\}
\end{equation}
$$

多臂完全随机分配在这一集合上均匀抽取。由于可行向量的数量为

$$
\begin{equation}
\begin{aligned}
\lvert\mathcal Z_{\boldsymbol N}\rvert
&=\prod_{a=0}^{K-1}
\binom{N-\sum\limits_{b=0}^{a-1}N_b}{N_a}\\
&=\frac{N!}{\prod\limits_{a\in\mathcal A}N_a!}
\end{aligned}
\end{equation}
$$

其中每个可行向量只对应上述逐臂选择过程中的一种结果，于是每个可行向量的分配概率为

$$
\begin{equation}
\Pr_Z(\boldsymbol Z=\boldsymbol z)
=\frac1{\lvert\mathcal Z_{\boldsymbol N}\rvert}
=\frac{\prod\limits_{a\in\mathcal A}N_a!}{N!},
\qquad \boldsymbol z\in\mathcal Z_{\boldsymbol N}.
\end{equation}
$$

当 $K=2$ 时，这退化为双臂实验的分配概率 $\binom N{N_1}^{-1}$。

记 $I_{ia}=\mathbf1\{Z_i=a\}$。由于每个研究单元恰好进入一个方案，因此 $\sum\limits_aI_{ia}=1$。对任意不同研究单元 $i\ne j$，由分配机制可得

$$
\mathbb E_Z[I_{ia}]=\Pr_Z(Z_i=a)=\frac{N_a}{N},
\qquad
\Pr_Z(Z_i=a,Z_j=b)
=\frac{N_a}{N}\frac{N_b-\mathbf1\{a=b\}}{N-1}
$$

由上述联合概率，对 $i\ne j$ 有

$$
\operatorname{Cov}_Z(I_{ia},I_{jb})
=\begin{cases}
-\frac{N_a(N-N_a)}{N^2(N-1)},&a=b,\\
\frac{N_aN_b}{N^2(N-1)},&a\ne b
\end{cases}
$$

#### 平均处理效应的估计量

第 $a$ 臂的观测均值，以及方案 $a$ 相对方案 $b$ 的均值差估计量分别为

$$
\begin{equation}
\widehat\mu_a
=\frac1{N_a}\sum_{i=1}^N\mathbf1\{Z_i=a\}Y_i^{\mathrm{obs}},
\qquad
\widehat\tau_N(a,b)=\widehat\mu_a-\widehat\mu_b
\end{equation}
$$

由观测结果方程，有 $I_{ia}Y_i^{\mathrm{obs}}=I_{ia}Y_i(a)$，从而

$$
\begin{equation}
\mathbb E_Z[\widehat\mu_a]
=\frac1{N_a}\sum_i\mathbb E_Z[I_{ia}]Y_i(a)
=\overline Y_N(a),
\qquad
\mathbb E_Z[\widehat\tau_N(a,b)]=\tau_N(a,b)
\end{equation}
$$

上述无偏性只使用研究单元进入各臂的一阶分配概率。一般线性对比可由 $\widehat\theta_N(\boldsymbol c)=\sum\limits_a c_a\widehat\mu_a$ 估计，由期望的线性性质同样有 $\mathbb E_Z[\widehat\theta_N(\boldsymbol c)]=\theta_N(\boldsymbol c)$。

在三臂实验中，B 对 A、C 对 A 与 C 对 B 的估计量满足

$$
\begin{equation}
\widehat\tau_N(2,1)
=\widehat\tau_N(2,0)-\widehat\tau_N(1,0)
\end{equation}
$$

这一等式对每一次分配都成立。三个比较值只有两个可以独立变化；报告第三个比较不会增加一项独立的实验信息。它们的共同波动还需通过后面的协方差公式刻画。

#### 均值差估计量的随机化性质

记各方案潜在结果的有限总体方差及两个方案潜在结果的协方差为

$$
\begin{equation}
S_a^2=\frac1{N-1}\sum_i[Y_i(a)-\overline Y_N(a)]^2,
\qquad
S_{ab}=\frac1{N-1}\sum_i[Y_i(a)-\overline Y_N(a)][Y_i(b)-\overline Y_N(b)]
\end{equation}
$$

由完全随机分配的联合概率可得

$$
\begin{equation}
\operatorname{Var}_Z(\widehat\mu_a)
=\left(\frac1{N_a}-\frac1N\right)S_a^2,
\qquad
\operatorname{Cov}_Z(\widehat\mu_a,\widehat\mu_b)
=-\frac{S_{ab}}N\quad(a\ne b)
\end{equation}
$$

两个臂互斥，并不意味着它们的观测均值独立。上式的 $S_{ab}$ 涉及同一研究单元在不同方案下的两个潜在结果。记 $S_{a-b}^2$ 为个体效应 $Y_i(a)-Y_i(b)$ 的有限总体方差，则 $S_{a-b}^2=S_a^2+S_b^2-2S_{ab}$，从而

$$
\begin{equation}
\operatorname{Var}_Z\{\widehat\tau_N(a,b)\}
=\frac{S_a^2}{N_a}+\frac{S_b^2}{N_b}-\frac{S_{a-b}^2}{N}
\end{equation}
$$

由于一次实验不能同时观测同一研究单元在 $a,b$ 下的结果，$S_{a-b}^2$ 通常无法直接计算。若 $N_a,N_b\geq2$，以两臂观测结果的样本方差 $s_a^2,s_b^2$ 定义

$$
\begin{equation}
\widehat V_{ab}=\frac{s_a^2}{N_a}+\frac{s_b^2}{N_b}
\end{equation}
$$

于是

$$
\begin{equation}
\mathbb E_Z[\widehat V_{ab}]
-\operatorname{Var}_Z\{\widehat\tau_N(a,b)\}
=\frac{S_{a-b}^2}{N}\geq0
\end{equation}
$$

因此 $\widehat V_{ab}$ 在随机化期望意义下是保守的。在各臂人数随 $N$ 增长、臂比例远离零且满足有限总体中心极限定理及样本方差相合条件时，可用 $\widehat\tau_N(a,b)\pm z_{1-\alpha/2}\sqrt{\widehat V_{ab}}$ 构造渐近保守的单项置信区间；处理效应异质性持续存在时，$\widehat V_{ab}$ 不一定与精确方差渐近等价。

多个对比共同报告时，还需要刻画估计量之间的相关性。以 B 对 A 和 C 对 A 为例，记相应个体效应的有限总体协方差为 $S_{(1-0),(2-0)}$，则

$$
\begin{equation}
\operatorname{Cov}_Z\{\widehat\tau_N(1,0),\widehat\tau_N(2,0)\}
=\frac{S_0^2}{N_0}-\frac{S_{(1-0),(2-0)}}N
\end{equation}
$$

第一项来自共享的 A 组观测均值，第二项涉及不可同时观测的个体效应，故不能仅凭共享对照组断言两个估计量的协方差必为正。更一般地，令 $\theta_i(\boldsymbol c)=\sum\limits_a c_aY_i(a)$，并以 $S_{\boldsymbol c,\boldsymbol d}$ 记 $\theta_i(\boldsymbol c)$ 与 $\theta_i(\boldsymbol d)$ 的有限总体协方差，则

$$
\begin{equation}
\operatorname{Cov}_Z\{\widehat\theta_N(\boldsymbol c),\widehat\theta_N(\boldsymbol d)\}
=\sum_a\frac{c_ad_aS_a^2}{N_a}-\frac{S_{\boldsymbol c,\boldsymbol d}}N
\end{equation}
$$

对预先指定的第 $r,s$ 个对比，用臂内样本方差估计可观测的方差项，得到

$$
\begin{equation}
\widehat\Sigma_{rs}=\sum_a\frac{c_a^{(r)}c_a^{(s)}s_a^2}{N_a}
\end{equation}
$$

将各元素组成 $\widehat{\boldsymbol\Sigma}$ 后，其随机化期望减去真实协方差矩阵，等于个体对比向量的有限总体协方差矩阵除以 $N$，因而是半正定矩阵。这里的保守性属于矩阵意义，不表示每个非对角元素都偏大。

#### 联合推断与多重比较

若三臂实验的主要问题是 B、C 是否分别优于 A。提前确定比较向量为

$$
\begin{equation}
\widehat{\boldsymbol\tau}
=\begin{pmatrix}
\widehat\tau_N(1,0)\\
\widehat\tau_N(2,0)
\end{pmatrix},
\qquad
\boldsymbol\tau
=\begin{pmatrix}
\tau_N(1,0)\\
\tau_N(2,0)
\end{pmatrix}
\end{equation}
$$

两个分量共用 A 组观测均值，其协方差已由前述公式给出。设 $\boldsymbol\Sigma_N=\operatorname{Cov}_Z(\widehat{\boldsymbol\tau})$。在各臂分配比例趋于正的常数、满足相应有限总体中心极限定理且协方差矩阵非退化时，若 $N\boldsymbol\Sigma_N\to\boldsymbol\Omega$，那么则有

$$
\begin{equation}
\sqrt N\,(\widehat{\boldsymbol\tau}-\boldsymbol\tau)
\xrightarrow{d}\mathcal N_2(\boldsymbol0,\boldsymbol\Omega)
\end{equation}
$$

因此，联合推断需要考虑两个估计误差的共同分布。若还报告 C 对 B，则 $\widehat\tau_N(2,1)=\widehat\tau_N(2,0)-\widehat\tau_N(1,0)$ 对每次分配都成立；三个对比的联合协方差矩阵必然奇异。

假设预先指定 $m$ 个比较，目标效应依次记为 $\theta_1,\ldots,\theta_m$，并分别构造区间 $C_1,\ldots,C_m$。单项区间各有约 $1-\alpha$ 的覆盖率，并不保证它们同时覆盖所有目标效应的概率达到 $1-\alpha$。一种不要求比较之间独立的做法，是把每个区间的名义错误率设为 $\alpha/m$。由并集界，

$$
\begin{equation}
\begin{aligned}
\Pr_Z\!\left(\theta_r\in C_r\ \text{对所有 }r\right)
&=1-\Pr_Z\!\left(\bigcup_{r=1}^{m}\{\theta_r\notin C_r\}\right)\\
&\geq 1-\sum_{r=1}^{m}\Pr_Z(\theta_r\notin C_r)
\end{aligned}
\end{equation}
$$

若每个单项区间的渐近覆盖率不低于 $1-\alpha/m$，同时覆盖率的下极限便不低于 $1-\alpha$。对于采用 Neyman 保守方差估计的双侧正态区间，记第 $r$ 个对比的估计量与保守方差估计量为 $\widehat\theta_r,\widehat V_r$，可取

$$
\begin{equation}
C_r=\left[
\widehat\theta_r-z_{1-\alpha/(2m)}\sqrt{\widehat V_r},
\widehat\theta_r+z_{1-\alpha/(2m)}\sqrt{\widehat V_r}
\right]
\end{equation}
$$

例如只将 B 对 A、C 对 A 列为两个主要比较，目标同时覆盖率为 $95\%$ 时，分别构造名义覆盖率 $97.5\%$ 的区间。相应的单项检验阈值为 $0.025$。Bonferroni 的保证来自上面的并集界，即使两个比较相关也成立。

若报告的是多个零假设检验，还可使用 Holm 方法，将 $m$ 个有效的单项 $p$ 值从小到大记为 $p_{(1)},\ldots,p_{(m)}$，依次检验

$$
\begin{equation}
p_{(j)}\leq\frac{\alpha}{m-j+1},
\qquad j=1,\ldots,m
\end{equation}
$$

并在首次不满足不等式时停止拒绝。该程序控制预定检验族的总体第一类错误率，不要求各检验独立。

比较集合及主要判定规则应在查看结果前确定。事后挑选观测留存率最高的方案，再对所选方案使用未经调整的单项区间，会遗漏选择带来的不确定性。此外，“B 对 A 显著而 C 对 A 不显著”不能推出 B 与 C 之间存在显著差异；若要回答这一问题，应直接将 C 对 B 纳入比较计划并进行相应推断。

#### Fisher 随机化检验与尖锐零假设

多臂 Fisher 检验可以先检验所有方案对每个研究单元都无影响的总体尖锐零假设

$$
H_0^{\mathrm{F,all}}:
Y_i(a)=Y_i(0),\qquad
\forall i\in\mathcal I_N,\ \forall a\in\mathcal A.
$$

在该假设下，所有未观测的潜在结果均可由事实结果填补。事先选定一个反映多臂差异的统计量，例如 B 对 A、C 对 A 两个均值差绝对值的最大值，再按原设计遍历 $\mathcal Z_{\boldsymbol N}$ 并重新计算统计量，便得到尖锐零假设下的精确随机化分布。分配数过大时可按原设计模拟分配进行蒙特卡洛计算。拒绝总体零假设只表明“所有方案对所有研究单元都无影响”这一命题不成立，不能由此指定哪一臂更好。

若只检验 B 对 A 的尖锐零假设 $Y_i(1)=Y_i(0)$，则 $Y_i(2)$ 未被指定，不能将研究单元在 A、B、C 三臂间任意重排后计算完整的检验统计量。一种有效做法是条件于实际进入 A、B 两臂的研究单元集合及其他臂的分配，只在该集合内依据原设计的条件分配机制重新分配 A、B。若同时报告多个两臂检验，还须处理多重比较；两臂尖锐零假设与平均效应零假设 $\tau_N(a,b)=0$ 也仍是不同命题。
