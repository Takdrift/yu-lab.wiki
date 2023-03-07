# 什么是叉生分析 
叉生分析（Chow test）是由计量经济学家Gregory Chow[^1]在1960年提出的，是对不同数据集的两个线性回归中的真是系数是否相等的测试。在计量经济学中，它最常用于时间序列分析，以检验在一个可以假定为先验的时期（例如，一个重大的历史事件，如战争）是否存在结构性中断。在项目评估中，Chow检验经常被用来确定独立变量是否对不同的人口亚群有不同的影响。


# 叉生分析对于回归系数的检验
## R 
```r
library(emmeans) # 方案1
m <- lm(Sepal.Width ~ Species*Sepal.Length, iris)
pairs(emtrends(m, ~Species, var="Sepal.Length")) # from https://stats.stackexchange.com/questions/398737/pairwise-comparisons-of-regression-coefficients

m <- lm(Sepal.Width ~ Species*Sepal.Length, iris) # 同方案1
slopes <- emtrends(m1, 'Species', var = 'Sepal.Length') 
pairs(slopes)



```


## stata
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
