# 缺失情况检验









# 分布情况检验
 
```R

confi_VS_sciscore <- cbind(class_example$confidence,class_example$ScienceScore)
plot(confi_VS_sciscore, main="The Scatterplot of ScineceScore VS Confidence",xlab="Sum of confidence",ylab="Science Score")

# 循环


```




# 相关系数
## 连续变量和连续变量


## 连续变量和二分类变量


## 连续变量和多分类变量


## 偏相关系数

```R
# We can use the package 'ppcor' to calculate the partial and semi-partial correlation
library(ppcor)
# Both the calculation of the partial and semi-partial correlation are not allow the Missing Value, so we need prepare a clean data set without all the missing value.
uncleaned_data <- cbind(class_example$ScienceScore,class_example$engagement,class_example$learning)
cleaned_data <- na.omit(uncleaned_data)
names <- c("ScienceScore","Engagement","Learning")
colnames(cleaned_data) <- names
cleaned_data <- as.data.frame(cleaned_data)
# Calculate the correlation between science score and engagement while controlling the variable learning
pcor.test(cleaned_data$ScienceScore,cleaned_data$Engagement,cleaned_data$Learning,method="pearson")
# 改进代码
library(ppcor)
df <- your data frame
df_clean <- na.omit(df)
vct_cor <- c() # 你需要比较的相关系数的字符串向量
vct_cov <- c() # 你需要控制的变量的字符串向量
for (i in 1:length(vct_cov)){
	paste0("pcor.test(, df_clean[[vct_cor[1]]], df_clean[[vct_cor[2]]],",paste0() )
}



```




# VIF

