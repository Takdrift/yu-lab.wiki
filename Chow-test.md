.
# 什么是叉生分析 
叉生分析（Chow test）是由计量经济学家Gregory Chow[^1]在1960年提出的，是对不同数据集的两个线性回归中的真是系数是否相等的测试。在计量经济学中，它最常用于时间序列分析，以检验在一个可以假定为先验的时期（例如，一个重大的历史事件，如战争）是否存在结构性中断。在项目评估中，Chow检验经常被用来确定独立变量是否对不同的人口亚群有不同的影响。


# 叉生分析对于回归系数的检验

## 组间回归系数差异检验/同质性检验
### R 
```r
library(emmeans) # 方案1
m <- lm(Sepal.Width ~ Species*Sepal.Length, iris)
pairs(emtrends(m, ~Species, var="Sepal.Length")) # from https://stats.stackexchange.com/questions/398737/pairwise-comparisons-of-regression-coefficients

fit2 <- aov(outcome ~ continuousVariable * factorVariable) # 可追加调整变量
summary(fit2) # 若交互项显著，则说明至少有两层间的目标系数有显著差异 
# 代码来自于R语言实战中文版209页代码清单9-5处的代码
# 上面代码的好处是即便是因子变量，也可以最后只返回一个P


fit3 <- lm(outcome ~ A*B)
summary(fit3) # 直接看交互项 谭起龙师兄做法

```
>
[R语言检验两个模型斜率是否存在显著性 (qq.com)](https://mp.weixin.qq.com/s?__biz=MzAwNTgwMDMzNw==&mid=2650418520&idx=1&sn=af94cbfd249b3ea7bb847f499db9e320&chksm=8319a5a6b46e2cb0c821f44f59c47efc607feed7e66b36eb5b55c2c7ad9b80c6b1e4a10283bd&mpshare=1&scene=1&srcid=0308xJBxijw3EJgy0AmuTvGG&sharer_sharetime=1678256912697&sharer_shareid=61ec09fdf9fb8f94aebc54036f8653d5#rd) 这里也提到了直接检验交互项这种做法

```R

# 回归系数的非参数检验
sm::sm.ancova
```


### stata
```stata
use https://stats.idre.ucla.edu/stat/stata/faq/compreg3, clear
sort age
by age: regress weight height 

generate age1 = 0
generate age2 = 0
replace age1 = 1 if age==1
replace age2 = 1 if age==2
generate age1ht = age1*height
generate age2ht = age2*height

test age1ht age2ht # 如果P<0.05则表示组间差异显著

```


[^1]: Chow GC. Tests of equality between sets of coefficients in two linear regressions. _Econometrica: Journal of the Econometric Society_. Published online 1960:591-605.
