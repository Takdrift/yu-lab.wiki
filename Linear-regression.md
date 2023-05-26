# 什么是线性回归


# 线性回归适用条件








## 线性

## 独立性








# 批量单变量线性回归
```R
data <- youdata
covariate <- your vector




```
# High influence factor detection
```R
# 余老师经常说需要一个变量一个变量放进去观察协变量对目标变量的影响，这段代码就是为了实现这个功能
library(tidyverse)
outcome <- "TZ.xse" # 结局变量
target <- "physical_exam_n" # 目标变量
covar <- c( #协变量向量
  "YFNL",
  "Education.3f",
  "BMI.4f.CHN",
  "RISK_ASSESS",
  "preg.2f",
  "TBRQ2_year.4f",
  "location",
  "NYHJ_cln",
  "alc_cig",
  "TBYZ",
  "FMYZ"
)
form1 <- lapply(covar, function(x){
  rightPart <- paste(target,x, sep = "+")
  Total <- paste0(outcome, "~", rightPart)
  return(Total)
}) %>% 
  unlist()
form2 <- paste0(outcome, "~", target)
form <- list(form2, form1) %>% unlist() 

lapply(form, function(x){
	fit <- lm(x,data) %>%
	
})



write.clip(res, col.names = T)
```

# 回归诊断