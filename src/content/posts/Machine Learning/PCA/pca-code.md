---
title: "PCA 代码篇：Python 实现与 Hi-C 复现"
published: 2026-11-30
updated: 2026-12-16
draft: false
pinned: false
description: "Hi-C 通过高通量测序构建起全基因组水平的接触矩阵，本文将复现原文献中数据分析的完整流程，通过 PCA 算法对矩阵进行降维，就足以找到三维基因组学中的一个重要结论. "
image: "images/title2.png"
tags: ["机器学习", "生物信息", "三维基因组学", "无监督学习", "PCA", "代码实现"]
category: "机器学习"
series: "从零开始机器学习"
seriesOrder: 1
slug: pca-code
---

**PCA** 算法的基本思想、参数及实现过程的完整数学推导，请见

[[pca-math]]

> [!Tip]
> 在数学推导时，我们习惯于把向量视作列向量. 
>
> 但对于大多数机器学习的标准代码库，向量以行向量形式保存. 此时数据矩阵每一行是一个样本，每一列是一个特征，这使得原有的结论会以转置的形式再现. 本文将把样本视作行向量，希望读者不会为此感到困惑. 

-*-

# 引言

我们知道，染色质必须以复杂而精巧的方式进行压缩，才能被储存在微小的细胞核内. 今天，**三维基因组学**将染色质的高级结构细分为以下四层：

1. **染色质疆域 (Chromosome Territory)**：染色质在细胞中并非随机分布（平衡球模型），而是以分形结构各自聚集（分形球模型）；
2. **染色质区室 A/B (Compartment A/B)**：在核纤层和细胞核之间，靠近细胞核的一侧为 Compartment A，这里的染色质开放、可及，且活跃转录；靠近核纤层的一侧为 Compartment B，这里的染色质相对保守，接触频率低，转录水平低；
3. **拓扑结构域 (Topologically Associating Domains, TADs)**：进一步细分 compartment，发现染色质被 CTCF 分割，边界位染色质接触少，而 TAD 内部染色质接触多. 此外还发现了边界位置处特殊元件的富集，比如:tip[启动子]{info="而非增强子，原文献检验的增强子信号不突出"}，:tip[TSS]{info="转录起始位点"}，:tip[GRO-seq 信号峰]{info="Global Run-On sequencing，测量正在合成的 RNA"}；
4. **染色质环 (Chromatin Loops)**：在 CTCF 和 Cohesin 辅助下，染色质会发生:tip[**环挤出 (Loop extrusion)**]{info="环挤出是单向的，会在接触矩阵上留下 Strips"}，这种挤出可以使增强子和启动子实现长程接触. （我之前讲这个内容的时候做过一个示例文件，可供参考：[单向环挤出](https://xshun37.github.io/Genetic-Discussion/Loop_Extrusion.html)）

![染色质高级结构](images/structure.png)


[Lieberman-Aiden 等（2009）](https://pubmed.ncbi.nlm.nih.gov/19815776/)提出的 **Hi-C** 技术继承了前人所提出的 3C，4C 及 5C 技术，通过高通量测序获得全基因组水平上，细胞中的染色质接触图谱，这些数据为我们发现和验证染色质高级结构提供了可能. 

在本文中，我们将复现该文献处理 Hi-C 接触矩阵的方式，并以其为示例从代码层面上实现 PCA. 

-*-

# 背景

## 接触矩阵与 O/E 归一化

通过生物化学方法，作者得到了每条染色质的接触图谱，结果以矩阵的形式给出. 这里，我们取14号染色体 (chr14) 完成接下来的分析任务. 

> [!INFO]
> 具体的方法参见原文 [Lieberman-Aiden 等（2009）](https://pubmed.ncbi.nlm.nih.gov/19815776/)；
>  
> 原文的数据可在 [GSE18199](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE18199) 获取，本文使用其提供的以下内容：
>  
> 1. chr14 的 obs，exp，obsexp 和 pearson 矩阵数据；
> 2. chr14 PCA 结果的 PC1 数据. 

对于 chr 14，作者以 1 Mb 进行 :tip[**分箱 (binning)**]{info="把染色质按一定规则切分成若干个连续、互不重叠的区间，每个区间称为一个“箱” (bin). 分箱可以是固定长度（如每 10 kb、100 kb 或 1 Mb 为一段），也可以根据数据特征或分析目的采用可变长度. 分箱后，通常把 reads、覆盖度、GC 含量、重复序列、变异位点等特征归入对应区间，并在每个箱内进行汇总、统计、比较或可视化，从而把高分辨率、离散的基因组数据转化为较粗粒度、便于分析和展示的单元. "}，共得到 107 个位点. 打碎大量细胞，并将双端测序的结果和染色质序列信息进行比对，可以得到一对交联信息 $(A, B)$. 随后把该读段映射到对应的 bin，就记作两个 bin 之间的一次连接信号. 统计高通量测序得到的所有读段对 (read pairs)，就构建出整个接触矩阵. 

![14号染色体接触矩阵测量值](images/obs.png){width=50%}

现在，我们可以尝试把这个接触矩阵解读为我们所喜欢的那种样本矩阵的格式. 沿行向量方向把每个 bin 视作样本的一个特征（即107个特征），沿列方向同理得到 107 个样本. 

> [!Important]
> 样本矩阵具有对称性，这是数据自身结构所导致的. 这种“对称性”的来源与后面经过处理的 **Pearson 相关系数矩阵** / **协方差矩阵**的对称性的来源是不同的，但这些矩阵在图像上显示出类似的结构. 
>
> 下文中，还会尝试给出对应的解释. 

从接触矩阵中可以看出，越靠近对角线，接触的频率就越高. 这是容易理解的，因为距离近的染色质当然会有很高的接触频率. 但我们关心的是染色质的长程接触，因此我们需要做 :tip[**O/E 归一化**]{info = "算 $\chi^2$ 的时候可能接触过，总之我们希望得到一个观测值相对基准值的偏移值，这能更好的反应出数据生成层面的异常"}. 

> [!info]
> 作者期望矩阵是这样得到的：
> 
> 1. 先对所有染色质进行 1 Mb 分箱. 每条染色质上，第 $i$ 个 bin 和 第 $j$ 个 bin 的距离为 $|i-j|$ ；
> 2. 接着求所有距离为 $|i-j|$ 的分箱的接触频率均值（也可以理解为沿着所有对角线求均值），得到全基因组水平上，仅受线性距离影响的染色质接触频率；
> 3. 将该矩阵应用到特定染色质上时，需要乘上一个系数，使得特定染色质上的矩阵读数之和与该矩阵相当，就得到了最终的期望矩阵. 期望矩阵对称，且沿对角线相等. 
>
> ![14号染色体接触矩阵期望值](images/exp.png){width=50%}
 
将接触矩阵进行 O/E 归一化，在 $[0.2, 5]$ 的范围内染色，得到了一张特征更明显的结果图

[grid]
![chr14 O 矩阵](images/obs.png)
![chr14 O/E 矩阵](images/O-E.png)
[/grid]

现在的 O/E 矩阵把原先矩阵的格纹显现的更明显了. 想一想一个格子说明了什么. 

> [!Tip]
> 横着看坐标矩阵，一个连续的蓝色色块代表这个 bin 与染色质上的一长段都不接触；此时再竖着看，即染色质上的两个长段间接触频率低. 同理红色色块代表染色体上两个长段接触频率高. 

-*-

## Pearson 相关系数矩阵与 PCA

一个重要的假设是：**如果染色质上的两段接触模式类似，说明他们可能处于空间上相近的位置**. 

比如，第 1 个 bin 和 2-20 号 bin 接触频率高，和 20-40 号 bin 接触频率低，而 41 号 bin 和他的接触模式相同，这说明二者可能就是在同一个位置. 

应用这个假设，我们可以做下一步数据分析：衡量接触模式的相似性. 这里我们可以走两个思路：

1. 计算 Pearson 相关系数

   在统计学上，定义 Pearson 相关系数为：

	$$
	\begin{align*}
	\rho_{X_1,X_2}
	  &= \frac{\operatorname{Cov}(X_1,X_2)}{\sigma_{X_1}\sigma_{X_2}}\\
	  &= \frac{\mathbb{E}\left[(X_1-\mu_{X_1})(X_2-\mu_{X_2})\right]}{\sqrt{\mathbb{E}\left[(X_1-\mu_{X_1})^2\right]}\,\sqrt{\mathbb{E}\left[(X_2-\mu_{X_2})^2\right]}}
	\end{align*}
	$$

	从几何的意义上来讲，Pearson 相关系数衡量的是中心化后的两个向量在方向上的接近程度，也就是我们所说的相关性. 另一方面，统计学知识还告诉我们，Pearson 系数反映了**数据的线性相关性**. 

	总之，对我们而言，Pearson 相关系数反映的就是样本的接触模式**有多相似**. 这也就是为什么原文计算了这个矩阵，来“让接触矩阵更锐利”. 

2. 计算标准化的协方差矩阵
  
   事实上，我们可以从数学上证明，计算 Pearson 相关系数矩阵，就是在计算标准化数据的协方差矩阵. 

   $$
	\begin{align*}
	\rho_{ij}
	&= \frac{\text{Cov}(x_i,x_j)}{\sqrt{\text{Var}(x_i)}\,\sqrt{\text{Var}(x_j)}} \\[1ex]
	&= \frac{\text{Cov}(x_i,x_j)}{\sigma_{x_i}\,\sigma_{x_j}} \\[1ex]
	&= \mathbb{E}\!\left[\frac{\bigl(x_i-\mathbb{E}[x_i]\bigr)\bigl(x_j-\mathbb{E}[x_j]\bigr)}{\sigma_{x_i}\,\sigma_{x_j}}\right] \\[1ex]
	&= \mathbb{E}\!\left[\frac{x_i-\mathbb{E}(x_i)}{\sigma_{x_i}}\cdot\frac{x_j-\mathbb{E}(x_j)}{\sigma_{x_j}}\right] \\[1ex]
	&= \sigma_{ij}
	\end{align*}
   $$

   这是因为协方差本身反应的就是数据的相关性，他刻画了两个样本点联合波动的情况. Pearson 只是额外将样本对应的向量进行了缩放. 

   说这个矩阵是协方差矩阵，对于我们已有的 PCA 知识来说十分和谐；但说他是 Pearson 相关系数矩阵，对生物学解释更加友好. 

按照原文，我们计算 Pearson 相关系数矩阵，该矩阵是对称的，因为协方差具有对称性. 在 $[-1, 1]$ 上染色，就得到了一张格纹分明的矩阵. 

[grid]
![chr14 O 矩阵](images/obs.png)
![chr14 O/E 矩阵](images/O-E.png)
![chr14 Pearson 矩阵](images/Pearson.png)
[/grid]

> [!important]
> 尽管样本矩阵和相关系数矩阵的对称性来源不同（前者是因问题而异的，后者是必然的），他们的格纹位置竟然如此相似！虽然不知道我会对此产生困惑是否仅仅因为我未能理解统计学，但我还是想到了合理的生物学解释. 
> 
> 前面我们说，样本矩阵的格纹反映的是两段染色质彼此接近/远离. 用相同的方法思考，则 Pearson 相关矩阵的格纹的意思是，两段染色质接触模式的相关性很高/很低. 显然，染色质接近 = 空间距离接近 = 接触模式类似 = 接触模式相关性高，反之亦然. 所以格纹显示出了相同的模式，Amazing！

其实到此为止，我们连 PCA 都不用做，结论就浮现了. 因为这个图的格纹模式实在是太突出了. 这种突出就体现在相邻格子之间的相关系数几乎是**跳变的**. 我们说过，相关系数反映的是两段染色体空间距离接近，而跳变就说明染色质的这些区段甚至没有逐渐远离的过程（可以理解为均匀地散布），而是**完全分在两个区域内**. 

> [!Tip]
> 你可能会想问，为什么不能是完全分在三个区域内，或者更多呢？
>
> 这是因为整个相关系数矩阵几乎是二值化（并且正好是 $\pm 1$，当然这只是我们的理想化假设）的，任意两段之间要么极接近，要么极远离，只会被归到两个区域中. 但也可能产生一个质疑. 万一分成了 $k$ 个两两等距的区块呢. 线性代数告诉我们这是不可能的. 严格的数学证明表述如下：
> 
> > [!NOTE] Derivation
> > 假设我们可以将区块分成等距的 $k$ 类，命名为 $B_k$ 应用相同的假设，我们声明：
> > 
> > 1. 如果两个 bin 在同一类，则 $\rho_{ij} = 1$
> > 2. 如果两个 bin 不在同一类，则 $\rho_{ij} = \rho$
> >
> > 显然，矩阵一定可以重排成 $k\times k$ 的分块矩阵. 具体而言，可以先通过数次初等合同变换，把属于相同 $B_k$ 的 bin 聚到一起. 此时，$B_i$ 与 $B_j$ 对应的块必然是 $\rho J$，对角线上的必然是 $J$，即：
> >
> > $$
> > \begin{bmatrix}
> > J & \rho J & \cdots & \rho J \\
> > \rho J & J & \cdots & \rho J \\
> > \vdots & \vdots & \ddots & \vdots \\
> > \rho J & \rho J & \cdots & J
> > \end{bmatrix}_{kn\times kn}
> > $$
> >
> > 相关系数矩阵一定是半正定的. 因为他的每个特征值都是:tip[矩阵在特征方向上投影的方差]{info="详见 PCA 算法数学原理"}. 而半正定矩阵的 :tip[主子式]{info="删去相同行和列的子矩阵"}一定也是半正定的，我们可以任意删去这个矩阵相同的行和列，保留每个 $B_k$ 中的一个代表值，最终得到一个 $k$ 阶主子式，形如
> >
> > $$
> > M=
> > \begin{bmatrix}
> > 1 & \rho & \cdots & \rho \\
> > \rho & 1 & \cdots & \rho \\
> > \vdots & \vdots & \ddots & \vdots \\
> > \rho & \rho & \cdots & 1
> > \end{bmatrix}_{k\times k}
> > $$
> >
> > 线性代数解决这类问题时有一个经典的方法，注意到
> >
> > $$
> > M = (1-\rho)I_k+\rho J_k
> > $$
> >
> > 因此，$M$ 的特征值为 $1-\rho+k\rho$，由半正定性，我们得到：
> >
> > $$
> > \rho \ge -\frac{1}{k-1},\quad k\ge 2
> > $$
> >
> > 如果 $k\ge3$，则 $\rho \ge \frac{1}{2}$，因此 $k = 2$.
> >
> > 于是，我们证明了：
> >
> > $$
> > \forall i,j,\ \ |\rho_{ij}|=1\Leftrightarrow k=2
> > $$
> >
> > 也就是说，对于我们这个格纹明显的相关系数矩阵，染色质的每一段只能被归到两类. 
>
> 当然，值得补充的是，后来同一位作者使用 in-situ Hi-C 技术实现了 1 kb 分辨率下的测量，在 100 kb 分辨率下的分箱暴露出更细致的分区：A1/A2、B1–B4. 这就是因为我们为了合理的生物学解释，暂时磨平了小的差异导致的. 好吧，为了应对复杂的生物世界，做出这些牺牲是必要的. 

现在我们来做 PCA，看一看主成分是如何量化这种结构特征的. 这种量化信息也有助于我们做进一步的数据分析. 

![PC1 与 chr14 Pearson 矩阵](images/with-eigen.png)

PC1 也体现出二值化倾向，这意味着“染色质分箱”的107个特征可以被投影到一个单一的维度上，在这里，每个 bin 要么非常接近最大值，要么非常接近最小值. 在 PC1 所对应的这个主成分上，染色质的所有区段确实被大体归入了两个类别. 这也说明，导致染色体不同位点接触模式有差异的主要原因就是因为这种区室的分隔（PC1 解释了 46.48% 的方差，PC2 解释了 22.00% 的方差），我们找到了染色质疆域下第一个高级结构：染色质区室，Compartment A/B. 

> [!SUCCESS]
> めでたし、めでたし. 

在同一篇文章中，作者还给出了其他生物学信号与 PC1 的相关系数，结果表明，PC1 与染色质可及性、基因高表达、基因密度、激活性组蛋白修饰信号都高度相关. 即染色质区室与染色质开放程度相关. 作者据此给出结论：

> [!Quote]
> On the basis of these results we concluded that compartment A is more closely associated with open, accessible, actively transcribed chromatin.
>
> ...
>
> Our results demonstrate that open and closed chromatin domains throughout the genome occupy different spatial compartments in the nucleus.

-*-

# 代码复现

利用 Python 的 **scikit-learn (sklearn)** 库可以简单地实现 PCA 分析. 

作者的结果矩阵数据（[GSE18199](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE18199)）从第二行开始以表格的形式给出，直接用 pandas 读入即可. 

```python wrap
import pandas as pd

def read_hic_matrix(kind):	#定义一个读数据用的函数
    return pd.read_csv(
        f"data/HIC_gm06690_chr14_chr14_1000000_{kind}.txt",
        sep="\t",
        skiprows=1,
        index_col=0,
    ).dropna(axis=1, how="all") # 笑点解析：数据最后多了一个\t，需要drop掉

observed = read_hic_matrix("obs")
expected = read_hic_matrix("exp")
observed_expected = observed / expected
```

接下来我们需要按照原文献方法对数据进行特殊处理. 

由于有一些 bin 与其它 bin 的接触是全零的，因此样本矩阵会产生全零的行和列. 原文献在标准化时把他们排除，随后在对矩阵补零对齐大小. 

```python wrap
keep_cols = observed_expected.ne(0).any(axis=0)
features = observed_expected.columns[keep_cols]
X = observed_expected.loc[keep_cols, keep_cols].to_numpy()
```

## 标准 PCA 流程

接下来先演示标准 PCA 流程，后面还会按照原文的 Pearson 矩阵流程演示. 首先取 PCA 类和 StandardScaler 类. 

机器学习库普遍使用这种做法，即先从库中导入需要的类（模块），然后创建类的实例，并在这一步指定参数，随后用该实例处理数据. 

```python wrap
import numpy as np
# .decomposition 提供了多种矩阵分解工具
from sklearn.decomposition import PCA
# .preprocessing 提供了多种数据预处理工具
from sklearn.preprocessing import StandardScaler

# 对数据执行逐列（默认按列）标准化
Z = StandardScaler().fit_transform(X)
# 创建 PCA 实例
pca = PCA(n_components=1, svd_solver="full", whiten=False)
```

上述代码中我们创建了两个实例，一个是标准化类的临时实例，一个是用于后续降维的 PCA 实例. 二者都有 fit_transform 方法，它是 fit 和 transform 的结合，求出样本参数并进行变换. 

哦对了，sklearn 的 PCA 实例会自动对数据进行中心化. 

> [!tip]
> 可以抽象地理解这种命名的逻辑：fit 负责学习数据特征，对于标准化而言就是求均值和方差，同理对于 PCA 而言就是学习我们后面要用到的各种参数；transform 负责对数据进行变换，对标准化而言就是对每一个点减均值再除以标准差，对 PCA 而言就是将样本从全空间投影到子空间. 
> 
> fit 后会把所有结果参数存进实例中，transform 实际上是取出“变换结果”. 

这里用到的 PCA 实例的各项参数意义如下，

|参数|意义|
|---|---|
|`n_components=1`| 保留的第一主成分|
|`svd_solver="full"`| 表示用完整 **SVD** 求这根轴，先完全分解再截断|
|`whiten=False`| 不进行**白化**，保留投影坐标的方差尺度|

<details class="rounded-xl border border-(--primary)/25 bg-(--primary)/[0.06] px-4 py-3">
<summary class="cursor-pointer text-(--primary)"><strong>详细介绍</strong></summary>


| 参数 | 可选项 / 取值 |
| :--- | :--- |
| `n_components` | `None` · `int` · `float` · `'mle'` |
| `svd_solver` | `'auto'` · `'full'` · `'arpack'` · `'randomized'` · `'covariance_eigh'` |
| `whiten` | `True` · `False` |

1. **n_components**

	**意义**：保留几个主成分，也就是降维后的维数. `int` 为固定个数；`float` 为「保留至少该比例的累计方差」；`'mle'` 由 Minka 最大似然自动定维；`None` 全保留（等于 $\text{min}(n_{samples}, n_{features})$）. 

	**选用建议**：要固定维数用 `int`（如 `1` 只取第一主成分）；要保留 95% 信息用 `0.95`；`float` / `'mle'` 仅支持 `svd_solver='full'` 或 `'covariance_eigh'`. 

2. **svd_solver**

	**意义**：用哪种算法求奇异值分解. 

	- `'full'`：完整 SVD 全分解后再截断，精确但最慢
	- `'arpack'`：迭代求前 k 个
	- `'randomized'`：随机化近似 SVD，大规模时快
	- `'covariance_eigh'`：先算协方差再特征分解，特征数远小于样本数时高效
	- `'auto'`：按数据形状自动选择

	**选用建议**：数据小、要精确结果 → `'full'`；只取少数维的大数据 → `'randomized'`；稀疏或中等规模 → `'arpack'`；只想默认 → `'auto'`. 

3. **whiten**

	**意义**：是否白化. 把每个主成分除以对应奇异值，使投影后各维方差都为 1、彼此不相关；`False` 时保留投影坐标的原始方差尺度. 

	**选用建议**：下游是 KMeans / GMM / ICA 等假设各向同性的模型 → `True`；只想降维保留信息、或后面还要再标准化 → `False`. 

</details>

随后，我们对数据进行 PCA 降维，并从实例中得到矩阵变换后的结果和方差贡献率. 

```python
scores = pca.fit_transform(Z)
ratio = pca.explained_variance_ratio_

# 将 pca 的结果转置输出
weights = pd.DataFrame(pca.components_.T, index=features, columns=["PC1"])   
weights = weights.reindex(observed_expected.columns, fill_value=0.0) # 补零
```

结果显示，PC1 解释了 46.48% 的方差. 

## 相关系数矩阵和特征值分解

我们也可以先算 Pearson 相关系数矩阵，再进行:tip[特征值分解]{info="而不是奇异值分解，因为我们现在操作的是协方差矩阵"}. 

```python wrap
# DataFrame实例自带的corr方法可以实现Pearson矩阵计算，随后将结果转化成 numpy 多维数组
X_p = observed_expected.loc[keep_cols, keep_cols].corr().to_numpy()

# 调用 numpy 线性代数子模块的 eigh 函数，对 X_p 进行分解
eigenvalues, eigenvectors = np.linalg.eigh(X_p)

#取第一主成分并列出
weights_p = pd.DataFrame(
    {"PC1": eigenvectors[:, -1]},
    index=features
)
weights_p = weights_p.reindex(observed_expected.columns, fill_value=0.0) # 补零
```

两种方法计算得到的 PC1 只差一个负号，说明结果完全相同. 将结果与作者发布的 PC1 轨道进行比较，结果也完全一致. 

<details class="rounded-xl border border-(--primary)/25 bg-(--primary)/[0.06] px-4 py-3">
  <summary class="cursor-pointer text-(--primary)"><strong>绘图代码</strong></summary>


```python
import matplotlib.pyplot as plt

reference = pd.read_csv(
    "data/GM-combined.ctg14.ctg14.1000000bp.hm.eigenvector.tab",
    sep="\t",
    header=None,
    names=["chromosome", "bin", "PC1"],
)  # 读入作者给的 PC1 数据

positions_mb = range(len(observed))  # 生成坐标轴
reference_pc1 = reference["PC1"]
reference_pc1.index = observed.index

track = weights_p["PC1"]

fig, ax = plt.subplots(figsize=(9, 3), layout="constrained")
ax.plot(
    positions_mb,
    track,
    color="#2F5FA8",
    linewidth=1.4,
    label="Computed PC1",
    zorder=2,
)
ax.plot(
    positions_mb,
    reference_pc1,
    color="#C0392B",
    linewidth=1.3,
    linestyle=(0, (8, 5)),
    label="Published PC1",
    zorder=3,
)
ax.axhline(0, color="0.65", linewidth=0.8, zorder=1)
ax.set(xlabel="chr14 bin start (Mb)", ylabel="PC1 coefficient")
ax.legend(frameon=False)

for s in ax.spines.values():
    s.set_visible(False)
ax.tick_params(length=0, colors="0.35")

plt.show()
```

</details>

![PC1结果对比](images/PC1.png)

并且我们也有能力直接复现作者原文中的三张图，结果如下：

<details class="rounded-xl border border-(--primary)/25 bg-(--primary)/[0.06] px-4 py-3">
  <summary class="cursor-pointer text-(--primary)"><strong>绘图代码</strong></summary>

```python wrap
from matplotlib.colors import LinearSegmentedColormap, LogNorm, Normalize, TwoSlopeNorm
from matplotlib.ticker import MultipleLocator

# 只显示有效 bin 覆盖的区间，横纵坐标仍以 chr14 的起点为准. 
first_bin, last_bin = np.flatnonzero(keep_cols.to_numpy())[[0, -1]]
plot_region = slice(first_bin, last_bin + 1)
extent = (first_bin, last_bin + 1, last_bin + 1, first_bin)

observed_plot = observed.iloc[plot_region, plot_region].to_numpy()
oe_plot = observed_expected.iloc[plot_region, plot_region].to_numpy()
pearson = pd.DataFrame(X_p, index=features, columns=features)
pearson_plot = (
    pearson.reindex(index=observed.index, columns=observed.columns)
    .iloc[plot_region, plot_region]
    .to_numpy()
)

white_red = LinearSegmentedColormap.from_list("hic_white_red", ["white", "red"])
blue_red = LinearSegmentedColormap.from_list(
    "hic_blue_red", ["#2860ce", "#171322", "#ef3b35"]
)
fig, axes = plt.subplots(
    1, 3, figsize=(11.4, 4.4), sharex=True, sharey=True, layout="constrained"
)
panels = [
    (
        "A  Observed", observed_plot, white_red, Normalize(vmin=0, vmax=200),
        "Contact count", "max", [0, 50, 100, 150, 200],
    ),
    (
        "B  Observed/Expected", oe_plot, blue_red,
        LogNorm(vmin=0.2, vmax=5, clip=True),
        "O/E ratio", "both", [0.2, 0.5, 1, 2, 5],
    ),
    (
        "C  Pearson correlation", pearson_plot, blue_red,
        TwoSlopeNorm(vmin=-1, vcenter=0, vmax=1),
        "Pearson r", "neither", [-1, -0.5, 0, 0.5, 1],
    ),
]

for ax, (title, matrix, cmap, norm, label, extend, ticks) in zip(axes, panels):
    image = ax.imshow(
        matrix, cmap=cmap, norm=norm, origin="upper",
        extent=extent, interpolation="nearest",
    )
    ax.set_title(title, loc="left", fontweight="bold")
    ax.set_xlabel("chr14 position (Mb)")
    colorbar = fig.colorbar(
        image, ax=ax, orientation="horizontal", pad=0.13,
        fraction=0.055, extend=extend, label=label, ticks=ticks, format="%g",
    )
    colorbar.minorticks_off()

axes[0].xaxis.set_major_locator(MultipleLocator(10))
axes[0].yaxis.set_major_locator(MultipleLocator(10))
axes[0].set_ylabel("chr14 position (Mb)")
plt.show()
```

</details>

![chr14 复现结果](images/Reproduce.png)

## 如何分析 PCA 的参数

前面我们创建的 PCA 实例中可以取出许多我们关心的参数：

```python wrap
print("解释方差:", pca.explained_variance_)
print("贡献率  :", pca.explained_variance_ratio_)
print("噪声方差:", round(pca.noise_variance_))
print("重构 MSE:", np.mean((Z - pca.inverse_transform(pca.transform(Z)))**2))

loadings = pd.DataFrame(
    pca.components_.T * np.sqrt(pca.explained_variance_),
    index=features,
    columns=[f"PC{i+1}" for i in range(pca.n_components_)],
)
print("载荷矩阵:\n", loadings.round(3))
```

1. **解释方差**

   PCA 底层的原理是找协方差矩阵的秩 $k$ 最优逼近. 具体可以理解为，我们把总方差投影到了每一个方差方向上. 数学上可以证明，每个主成分方向上找到的方差最大值对应的就是一个特征值，可见另一篇文章的[协方差矩阵的秩 k 最优逼近](../pca-math/#协方差矩阵的秩-k-最优逼近). 

   这里计算的解释方差就是投影到该主成分方向上的投影方差 / 特征值大小，他指出了该方向贡献了多大的样本差异. 

2. **贡献率**
	
   原始数据的总方差在数值上等于各投影方差之和，因此贡献率即该主成分的解释方差与总方差之比，用以刻画该主成分**对原始数据方差的解释程度**. 贡献率越高说明该 PC 越重要，一般设定一个阈值，保留超过该百分比时，已选定的主成分. 

3. **噪声方差**

   未被解释的方差除以被抛弃的主成分个数. 在结合概率模型的 PCA 中有大用，感觉是个大坑，等我:[日后研究明白再说吧]{info="一直写 PCA 写的好烦."}. 

4. **重构 MSE**

   MSE 是逐元素平均均方误差 (Mean Squared Error)，在对样本平均的基础上，对特征也做了平均。在保留全部主成分的情况下 MSE 必然为 0，参考价值其实不大，但可以像贡献率一样设定一个阈值，保留低于该阈值时已选的主成分. 

   > [!warning]
   > 注意，Python 的 scikit-learn 库考虑了方差的无偏估计，这意味着重构 MSE 并不精确地等同于 $\frac {\Sigma_{i=k+1}^d \lambda_i} d$，而是相差了一个系数，即
   > 
   > $$
   > \text{MSE} = \frac{n-1}{n} \frac {\Sigma_{i=k+1}^d \lambda_i} d
   > $$
   >
   > 其中，$d$ 为特征数. 详细可见 [无偏方差](../pca-math/#无偏方差)

5. **载荷矩阵 (loading matrix) 与白化 (Whiten)**

   在样本特征有意义的情况下，分析主成分如何:tip[配比]{info="主成分是所有特征的线性组合，这里说的就是特征对应的系数"}这些特征可以让我们对样本分布本身有更深刻的理解. 

   事实上，如果我们从方差的角度考虑这种贡献，就需要用到载荷矩阵，载荷矩阵在系数矩阵的基础上乘以 $\Lambda^\frac{1}{2}$，每一项称为载荷 $l$，$l^2$ 就是“对于每一个主成分而言，当前特征所贡献的方差值”. 详细的推导请见另一篇文章的[白化与载荷矩阵](../pca-math/#白化与载荷矩阵).

	下面的图示可能帮助您理解载荷与方差贡献率：

	<figure style="margin:1.5rem 0;text-align:center;line-height:1.5;">
	<div style="display:inline-block;padding:.55rem 1.3rem;border:1px solid #8492a6;border-radius:8px;background:rgba(132,146,166,.12);">
		<strong>总方差 16</strong>
	</div>
	<div aria-hidden="true" style="height:.8rem;border-left:1px solid #8492a6;width:0;margin:auto;"></div>
	<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));">
		<div>
			<div aria-hidden="true" style="height:.8rem;width:50%;margin-left:auto;box-sizing:border-box;border-top:1px solid #8492a6;border-left:1px solid #8492a6;"></div>
			<div style="margin:0 .2rem;padding:.45rem .2rem;border:1px solid #6285b4;border-radius:8px;background:rgba(98,133,180,.12);">
			<strong>PC1</strong><br>解释方差 12 · 方差贡献率 75%
			</div>
			<div aria-hidden="true" style="height:.8rem;border-left:1px solid #8492a6;width:0;margin:auto;"></div>
			<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));">
			<div>
				<div aria-hidden="true" style="height:.8rem;width:50%;margin-left:auto;box-sizing:border-box;border-top:1px solid #8492a6;border-left:1px solid #8492a6;"></div>
				<div style="margin:0 .2rem;padding:.35rem .1rem;border:1px solid #8492a6;border-radius:6px;">特征 <i>x</i><sub>1</sub><br><strong>载荷²: 3² = 9</strong></div>
			</div>
			<div>
				<div aria-hidden="true" style="height:.8rem;width:50%;box-sizing:border-box;border-top:1px solid #8492a6;border-right:1px solid #8492a6;"></div>
				<div style="margin:0 .2rem;padding:.35rem .1rem;border:1px solid #8492a6;border-radius:6px;">特征 <i>x</i><sub>2</sub><br><strong>载荷²: (√3)² = 3</strong></div>
			</div>
			</div>
		</div>
		<div>
			<div aria-hidden="true" style="height:.8rem;width:50%;box-sizing:border-box;border-top:1px solid #8492a6;border-right:1px solid #8492a6;"></div>
			<div style="margin:0 .2rem;padding:.45rem .2rem;border:1px solid #9880b8;border-radius:8px;background:rgba(152,128,184,.12);">
			<strong>PC2</strong><br>解释方差 4 · 方差贡献率 25%
			</div>
			<div aria-hidden="true" style="height:.8rem;border-left:1px solid #8492a6;width:0;margin:auto;"></div>
			<div style="display:grid;grid-template-columns:repeat(2,minmax(0,1fr));">
			<div>
				<div aria-hidden="true" style="height:.8rem;width:50%;margin-left:auto;box-sizing:border-box;border-top:1px solid #8492a6;border-left:1px solid #8492a6;"></div>
				<div style="margin:0 .2rem;padding:.35rem .1rem;border:1px solid #8492a6;border-radius:6px;">特征 <i>x</i><sub>1</sub><br><strong>载荷²: (−1)² = 1</strong></div>
			</div>
			<div>
				<div aria-hidden="true" style="height:.8rem;width:50%;box-sizing:border-box;border-top:1px solid #8492a6;border-right:1px solid #8492a6;"></div>
				<div style="margin:0 .2rem;padding:.35rem .1rem;border:1px solid #8492a6;border-radius:6px;">特征 <i>x</i><sub>2</sub><br><strong>载荷²: (√3)² = 3</strong></div>
			</div>
			</div>
		</div>
	</div>
	</figure>

# 提问回复

本文起因是北京大学必修课程 =生物信息综合实验，课程要求同学要提问，补充一下提问回复

## 问题 1

> [!QUESTION]
> PPT第28页用PC1的正负值区分A/B compartment。但特征向量整体乘以-1仍是同一个数学解，PC1的符号本身并不固定。请问实际分析中如何确定哪一边是A、哪一边是B?是依据GC含量、染色质开放度、H3K27me3/H3K36me3等独立标记，还是根据已发表PC1的符号进行翻转?如果是后者，如何避免循环论证?

这个现象在代码中也有体现。执行sklearn的标准PCA函数，以及对协方差矩阵（皮尔森相关系数矩阵）进行EVD所得的特征向量刚好差一个符号。而很容易理解，符号反转不会影响我们的分类结果。

在原文献中，按照作者的说法是“positive values defining one set, negative values the other”，具体的关联是通过相关系数确定，原文段的中文翻译如下：

> [!QUOTE]
> 为了探究这两个空间区室是否对应于基因组中已知的特征，我们将基于 1 Mb 相关性图谱鉴定出的区室与已知的遗传学和表观遗传学特征进行了比较。区室 A 与基因的存在呈强相关（Spearman's $\rho$=0.431，p<10⁻¹³⁷），与更高的表达水平相关（基于全基因组 mRNA 表达数据，Spearman's $\rho$=0.476，p<10⁻¹⁴⁵），并与染色质可及性相关（以 DNAseI 敏感性衡量，Spearman's $\rho$=0.651，p 值可忽略）。区室 A 还富集激活型（H3K36 三甲基化，Spearman's $\rho$=0.601，p<10⁻²⁹⁶）和抑制型（H3K27 三甲基化，Spearman's $\rho$=0.282，p<10⁻⁵⁶）染色质标记。

简单理解，就是算染色质开放性、表达量等数据与 PC1 的相关性，即可确定哪一组的更开放，然后约定更开放的是A，反之为B。

---

## 问题 2

> [!QUESTION]
> PPT第26页先计算Pearson相关系数矩阵，再做特征值分解得到PC1。从线性代数上看，Pearson相关矩阵相当于对每个bin的O/E向量做标准化后的协方差矩阵，会去掉bin的均值和尺度。请问这种处理与直接对O/E矩阵做PCA有什么区别?它改变了PCA所关注的数据特征吗?是否可能放大低覆盖bin的噪声?

与直接做 PCA 唯一的区别是，PCA 不要求我们**必须**对初始数据进行标准化。而算相关系数矩阵的过程是在算**标准化**后的协方差矩阵。

“标准化”意味着我们并不关心不同位点与其他所有位点间接触频率的绝对大小。这是因为，我们在研究的是位点与整条染色质接触的“模式”，而不是“强烈程度”。一个位点可以非常活跃，贡献大量的 read-pairs，但我们真正关心的不是一个位点的接触频率相对于均值有多大，而是相对于其他位点间的接触有多显著，这样我们就可以构造出一种“接触模式”。

> [!Tip]
> 举个例子，假设三个 bin 与相同四个位点的 O/E 分别为
>
> $$
> x_1=(0,1,0,1),\quad x_2=(1,0,1,0),\quad x_3=(0,10,0,10).
> $$
>
> 第 1 和第 2 个 bin 的高低位置恰好相反，相关系数为 $-1$。第 3 个 bin 的方差是第 1 个的 100 倍，但两者接触偏高的位置完全相同，相关系数为 $1$。这就是这里说的“接触模式”。

总之，我认为标准化操作确实改变了 PCA 关注的数据特征，如果不做标准化，PC1 可能会受到单一位点极端活跃，产生大量 read-pairs 导致的影响，导致数据特征的主导因素从“高于均值”变成了“绝对数值”。标准化后，我们在意的就是全基因组的接触模式了。

然后是关于噪声放大的问题：

首先，**低覆盖 bin 的噪声确实可能获得更大的相对权重。** 一个 bin 只有少量接触记录时，几个偶然出现的非零值就可能决定整列的形状。即使这列原本方差很小，标准化后它也具有与高覆盖列相同的方差。作者的处理目前看就是排除全零 bin，计算后在原位置补零，仍保留低覆盖的非零 bin。我从三方面解释一下这个问题：

**第一，单列噪声的相对权重增加，并不意味着它会主导 PC1。** 区室信号表现为许多 bin 的接触模式共同变化。分散在不同方向上的随机波动较难形成这样的共同模式。以直接做 EVD 为例，假设在所分析的特征空间里，噪声与信号不相关，且各维噪声互不相关、方差相同。此时噪声对总体协方差矩阵的贡献为 $\sigma^2 I$。若信号协方差矩阵满足 $S_{\mathrm{signal}}v_i=\lambda_i v_i$，则

$$
(S_{\mathrm{signal}}+\sigma^2 I)v_i=(\lambda_i+\sigma^2)v_i.
$$

那么在这个理想模型中，噪声只改变特征值，主方向保持不变。

**第二，仅凭覆盖度很难区分技术噪声和真实的接触差异。** 接触计数偏低可能与测序深度、序列可比对性有关，也可能反映该位点本身的接触特征。仅凭现有的汇总矩阵，我们很难可靠估计每个 bin 有多少波动来自测量误差。按覆盖度一刀切也可能系统性地删掉某些基因组区域。我认为我们只需要对合法的输入负责。

**第三，我们检查了低覆盖 bin 的实际表现。** 以 100 kb 原始接触矩阵的列和衡量覆盖度，在 884 个有效 bin 中，将覆盖度处于最低约 10% 的 89 个 bin 单独列出。下表使用对 Pearson 矩阵做中心化 PCA 得到的复算轨道。

| 指标                          | 低覆盖组        | 其余组            |
| ----------------------------- | ---------------:| -----------------:|
| 有效 bin 数                   | 89              | 795               |
| 占全部有效 bin 的比例         | 10.07%          | 89.93%            |
| PC1 系数平方和占比            | 10.98%          | 89.02%            |
| 与所属 1 Mb 区间的 PC1 同号率 | 85/89（95.51%） | 723/795（90.94%） |

低覆盖组占全部有效 bin 的 10.07%，其 PC1 系数平方和占比为 10.98%，两者接近。该组与 1 Mb 轨道的同号率也没有降低。**从这两项指标看，未见低覆盖组在第一主方向上占据过大的权重，也未见其跨分辨率一致性较差。** 

## 问题 3

> [!QUESTION]
> PPT第29页引用原文100kb分辨率的A/B结论，但仓库中的矩阵和复现使用的是1Mb数据。请问在1Mb下，AB边界和PC1轨迹是否仍与100kb的结论一致?你们是否做过多分辨率的一致性检查

解释一下这里的情况：

1. 首先，测序的 pair-reads 总数是固定的，分箱分辨率过高只会影响每个 bin 分得的 reads 数；

2. 作者用 1Mb 数据对所有染色体进行了分析，结果均在补充文件里；

3. 作者同时提供了他们在 100kb 分辨率中得到的计算结果。在文献中，这部分结果的核心作用即 Fig3G，用于证明 A 区室与表观遗传特征的相关性。

首先指出我之前复现过程中的一个错误：

我一直以为作者是对相关系数矩阵做的 EVD，这样得到的是样本矩阵的 PCA 结果。然而在补做 100 kb 实验的时候，复现的精度变低了，assert 死活过不去。

最终发现的原因是，作者 PCA 的对象就是相关系数矩阵。也就是说把原始数据矩阵做了个标准化，算了个协方差矩阵之后，又把这个协方差矩阵中心化了一遍。

> [!INFO]
> 这个过程中发现了一个很有趣的事情：
>
> 我们记 $R$ 是相关系数矩阵，中心化矩阵为 $H=I-\mathbf J/n$。实际上我们通过三种方法计算主成分 / 特征向量，也就是说
>
> 1. EVD：全部的 $Rx = \lambda x$
>
> 2. 不中心化，直接 PCA，此时求得的是 $R^\top R$ 的特征向量，而
>
>    $$
>    R^\top Rx=R^2x=\lambda^2x
>    $$
>
>    可见 EVD 的特征向量就是直接算 PCA 得到的特征向量，二者一致
>
> 3. 中心化，此时求的是 $R^\top H R$ 的特征向量，展开发现
>
>    $$
>    R^\top H Rx = \lambda^2x-\lambda R^\top Jx
>    $$
>
>    我们记 $J=uu^\top$，其中 $u$ 是全 1 向量，那么只需要令
>
>    $$
>    u^\top x =\sum_{i=1}^n x_i = 0
>    $$
>
>    即便中心化之后，特征向量还是完全一致的。而什么情况下该式成立呢，也就是某个主成分的所有系数之和为 0 即可。
>
>    OK，检验一下吧，发现：
>
>    | 指标                      | 100 kb     | 1 Mb       |
>    | ------------------------- | ----------:| ----------:|
>    | 有效 bin 数               | 884        | 89         |
>    | 第一特征值 $\lambda_1$    | 41.080     | 41.368     |
>    | 第二特征值 $\lambda_2$    | 17.218     | 19.584     |
>    | $\lvert u^\top v_1\rvert$ | 0.019945   | 0.000931   |
>    | $\lvert u^\top v_2\rvert$ | 0.897354   | 0.830294   |
>    | 两种算法所得 PC1 的夹角   | **0.446°** | **0.023°** |
>
>    可以看到第一主成分在两个分辨率下确实非常逼近我们需要的条件，两种算法得到的夹角也很小；而第二主成分受到的影响就很大了。
>
>    这也就是为什么我竟然，在 1Mb 的情况下完全没发现这个问题，因为差距确实很小很小啊

好吧，毕竟你的相关系数矩阵一定程度上就是接触模式这个抽象概念的矩阵，直接分析它也差不多。

那么下面是我们复现的结果（懒得放了）

可以看到不同分辨率下的一致性还是非常高的，但 100 kb 下由于分的更细了，1 Mb 的 bin 内部会出现小的反转。我们用下面的方法检测了一下分界线的一致性：

| 比较方法                                                               | Pearson $r$ | Spearman $\rho$ | A/B 同号率        |
| ---------------------------------------------------------------------- | -----------:| ---------------:| -----------------:|
| 将每个 1 Mb 区间内有效的 100 kb PC1 取均值，与独立计算的 1 Mb PC1 比较 | 0.989762    | 0.982618        | 89/89（100.00%）  |
| 将每个 100 kb PC1 与其所属区间的 1 Mb PC1 比较                         | 0.928406    | 0.908385        | 808/884（91.40%） |

从这两个视角量化，也能发现一致性也是非常高的。

-*-

最后还要补充一点，我认为这对工程应用有非常大的借鉴意义：

我们大幅放大分辨率后，特征也增加了很多。1 Mb 下，第一主成分可以解释高达 46.5% 的方差，但扩大了 10 倍后，解释率只剩下了 4.65%。这是可以预见的，毕竟我们拆的更细了。

然而，假设每个因素都均等地贡献方差，每个方向只能分到 0.113%，但第一主成分比这高出了41倍，也愿高出后者。

| 主成分 | 特征值 | 方差贡献率 |
|---|---:|---:|
| PC1 | 41.080 | 4.65% |
| PC2 | 17.218 | 1.95% |
| PC3 | 5.429 | 0.61% |
| PC4 | 4.974 | 0.56% |
| PC5 | 4.810 | 0.54% |
| 平均水平 | 1.000 | 0.113% |

这说明某些时候我们并不应该用方差累积贡献率来限制特征选取，有时也需要关注贡献率的差距。
    
全文完.

-*-