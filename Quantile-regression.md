### 什么是分位数回归
对一个随机变量 $`X`$ 和任意一个 $0$ 到 $1$ 之间的数 $\Gamma$， 如果 $X$ 的取值 $x$ 满足 $prob(X\le)=\Gamma$ ，则 $x$ 是 $X$ 的 $\Gamma$ 分位数。上述过程语言表述为，在某个样本集中，从小至大排列之后，小于某值的样本子集占总样本集的比例。

$$
d(\mu)=\sum_{i=1}^k\left(y_i-\mu\right)^2
$$

$$
d(\mu)=k \mu^2-2 \mu \sum_{i=1}^k\left(y_i\right)+\sum_{i=1}^k\left(y_i^2\right)
$$

线性回归最后计算出来的是条件期望均值，相应的，分位数回归计算的是期望分位数值（中位数，上四分位数，下四分位数等），分位数回归是线性回归的延伸。
### 何时可以考虑使用分位数回归

- 结局变量分布不符合正态分布时
- 当关注条件分位数结果的时候，比如劳动经济学家想要探究高收入女性是否更难获得升职机会，就需要关注女性群体收入的90%分位数的水平。
- 不同中心趋势和统计离散度的测量方法可以帮助获得对变量之间关系更全面的分析
- 画成长曲线[^2]

### 优缺点

- 不容易受到极端值的影响
- 可以发现更细致的关联，比如变量在结局的不同范围内有不同的影响

### stata 代码

```stata
net from http://www.stata.com/data/jwooldridge/
net describe eacsap
net get eacsap

ssc install  grqreg, replace
qreg tz_xse physical_exam_n # 拟合线性回归
grqreg, ci title(Fig.1a) # 作分位数回归图

webuse womenwk,clear
qreg wage age education i.married children i.county # 先拟合线性回归图
qregplot age education i.married children, q(5(2.5)95) ols # 这里一定要记住，不要比因变量写进去，如果写进去就会报错

```




### R代码


```R
library(quantreg)
data(mtcars)
rqfit <- rq(mpg ~ wt, data = mtcars)
summary(rqfit)

multi_rqfit <- rq(mpg ~ wt, data = mtcars, tau = seq(0, 1, by = 0.1))

plot(sumQR)

```
R语言可能的报错

>
Error in base::backsolve(r, x, k = k, upper.tri = upper.tri, transpose = transpose,  : 
  singular matrix in 'backsolve'. First zero in diagonal [1]
In addition: Warning message:
In summary.rq(xi, U = U, ...) : 2216 non-positive fis


这里的报错应该是涉及到矩阵求解的问题，我查阅了奇异矩阵（singular matrix）相关资料，以下为百度百科提供的奇异矩阵的相关词条。

首先，看这个矩阵是不是方阵（即行数和列数相等的矩阵。若行数和列数不相等，那就谈不上奇异矩阵和[非奇异矩阵](https://baike.baidu.com/item/%E9%9D%9E%E5%A5%87%E5%BC%82%E7%9F%A9%E9%98%B5?fromModule=lemma_inlink)）。 然后，再看此矩阵的行列式|A|是否等于0，若等于0，称矩阵A为奇异矩阵；若不等于0，称矩阵A为非奇异矩阵。 同时，由|A|≠0可知矩阵A可逆，这样可以得出另外一个重要结论:[可逆矩阵](https://baike.baidu.com/item/%E5%8F%AF%E9%80%86%E7%9F%A9%E9%98%B5?fromModule=lemma_inlink)就是非奇异矩阵，非奇异矩阵也是可逆矩阵。　如果A为奇异矩阵，则AX=0有无穷解，AX=b有无穷解或者无解。如果A为非奇异矩阵，则AX=0有且只有唯一[零解](https://baike.baidu.com/item/%E9%9B%B6%E8%A7%A3?fromModule=lemma_inlink)，AX=b有唯一解。
而在线性回归中如果自变量数目大于样本数，也会出现奇异矩阵导致无法求解。[^3]
