# 什么是多分类logistic回归




# 多分类logistic需要满足什么条件



# 回归诊断
```R
library(nnet)

multi_mo <- multinom(prog2 ~ ses + math + science + math*science, data = hsb,model=TRUE)



chisq.test(hsb$prog2,predict(multi_mo)) # 拟合优度检验



library("DescTools")
Calculate the R Square
PseudoR2(multi_mo, which = c("CoxSnell","Nagelkerke","McFadden"))



```

-   These are three pseudo R squared values. Logistic regression does not have an equivalent to the R squared that is found in OLS regression; however, many people have tried to come up with one. These statistics do not mean exactly what R squared means in OLS regression (the proportion of variance of the response variable explained by the predictors), we suggest interpreting them with great caution.
    
-   Cox and Snell’s R-Square imitates multiple R-Square based on ‘likelihood’, but its maximum can be (and usually is) less than 1.0, making it difficult to interpret. Here it is indicating that there is the relationship of 31% between the dependent variable and the independent variables. Or it is indicating that 31% of the variation in the dependent variable is explained by the logistic model.
    
-   The Nagelkerke modification that does range from 0 to 1 is a more reliable measure of the relationship. Nagelkerke’s R2 will normally be higher than the Cox and Snell measure. In our case it is 0.357, indicating a relationship of 35.7% between the predictors and the prediction.
    
-   McFadden = {LL(null) – LL(full)} / LL(null). In our case it is 0.182, indicating a relationship of 18.2% between the predictors and the prediction.

```R

library(lmtest)
lrtest(multi_mo, "ses") # Chi-Square=12.922,p=0.01166* # 似然比检验

lrtest(multi_mo, "math") # Chi-Square=10.613,p=0.004959*

lrtest(multi_mo, "science") # Chi-Square=5.3874,p=0.06763 


lrtest(multi_mo, "math:science") # Chi-Square=5.249,p=0.072

```














> 内容摘自
> https://bookdown.org/chua/ber642_advanced_regression/multinomial-logistic-regression.html