# 其他技巧
```R
# 如果在R里面想要弄出自己想要的变量的向量，并且是需要输出到控制台，最后黏贴到脚本里面使用，可以这样，我们以R自带的数据框iris为例,正常用这句代码
names(iris)
# 控制台只会返回这个
```
>[1] "Sepal.Length" "Sepal.Width"  "Petal.Length" "Petal.Width"  "Species"
```R
# 如果想要黏贴到脚本里面使用可以用这个函数
dput(names(iris))
# 返回这个
```
>c("Sepal.Length", "Sepal.Width", "Petal.Length", "Petal.Width", 
"Species")

# 线性回归
## 连续变量暴露
```R
df <- data # your data set
target <- "Your variable" 
covar <- c( # 这里是你的协变量向量，如果你是三组模型，以此类推追加covar2协变量列，仿照36行的代码进一步生成模型3公式即可
	"a",
	"b"
) 

# 如果你的目标暴露是连续性变量，就运行下面这一段代码
form <- paste0(outcome, "~", target) # 生成模型的公式此处为单因素模型
res1 <- lm(formula = form, data = df) %>% # 线性回归
  broom::tidy(x = ., conf.int = T) %>% # 生成需要的结果
  dplyr::mutate( # 对结果进行整理
    beta = sprintf("%.2f", estimate), # 生成beta，小数位数为2位，如果需要修改，就修改%.2f的2为任意你需要的小数位数，下面同理
    up = sprintf("%.2f", conf.high), # 生成95%上限
    low = sprintf("%.2f", conf.low), # 生成95%下限
    # or95 = paste0(or, " (", low, ", ", up, ")"),
    se = sprintf("%.2f", std.error), # 生成se
    betase.s1 = paste0(beta, " (", se, ")") # 生成论文常见的beta (se)格式
  ) %>% 
  dplyr::mutate(
    betase = case_when( # 此处是为了根据P值大小生成对应的95%置信区间，当然，如果有其他想要的格式只要对应生成betase列就可以
      p.value < 0.05 & p.value >= 0.01 ~ paste0(betase.s1, "*"),
      p.value < 0.01 & p.value >=0.001 ~ paste0(betase.s1, "$"),
      p.value < 0.001 ~ paste0(betase.s1, "#"),
      TRUE ~ betase.s1
    )
  ) %>% 
  dplyr::select(term, betase) %>% # 选取变量名称和需要的beta se列
  # pivot_wider(data = ., id_cols = term, names_from = y.level, values_from = -c(y.level, term)) %>% 
  dplyr::slice(2) # 因为默认把target放在自变量第一个，因此选取第二行，第一行是intercept

form <- paste0(outcome, "~", target, "+", paste0(covar, collapse = "+")) # 此处是多因素调整模型，如果需要进一步调整模型3，可以使用类似于此处公式的逻辑
res2 <- lm(formula = form, data = df) %>% 
  broom::tidy(x = ., conf.int = T) %>% 
  dplyr::mutate(
    beta = sprintf("%.2f", estimate),
    up = sprintf("%.2f", conf.high),
    low = sprintf("%.2f", conf.low),
    # or95 = paste0(or, " (", low, ", ", up, ")"),
    se = sprintf("%.2f", std.error),
    betase.s1 = paste0(beta, " (", se, ")")
  ) %>% 
  dplyr::mutate(
    betase = case_when(
      p.value < 0.05 & p.value >= 0.01 ~ paste0(betase.s1, "*"),
      p.value < 0.01 & p.value >=0.001 ~ paste0(betase.s1, "$"),
      p.value < 0.001 ~ paste0(betase.s1, "#"),
      TRUE ~ betase.s1
    )
  ) %>% 
  dplyr::select(term, betase) %>% 
  # pivot_wider(data = ., id_cols = term, names_from = y.level, values_from = -c(y.level, term)) %>% 
  dplyr::slice(1:4)

res <- cbind(res1, res2) # 这里可以根据自己的实际情况修改，以使得结果符合论文出版需要

write.table(x = res, # 你的结果
			file = "clipboard",  # 将结果写入剪切板
			quote = F, # 写入剪切版的字符串取消引号
			sep = "\t", # 每个元素的间隔使用tab，方便直接黏贴到excel
			row.names = T # 数据框行名是否添加，看情况修改
			col.names = T # 数据框列名是否添加，看情况修改
			)




```

## 分类变量暴露

```R
# 如果你的目标暴露是分类变量，运行下面这一段代码

df <- data # your data set
target <- "Your variable" 
covar <- c( # 这里是你的协变量向量，如果你是三组模型，以此类推追加covar2协变量列，仿照36行的代码进一步生成模型3公式即可
	"a",
	"b"
)
n <- length(table(df[[target]]))

form <- paste0(outcome, "~", target) # 生成模型的公式此处为单因素模型
res1 <- lm(formula = form, data = df) %>% # 线性回归
  broom::tidy(x = ., conf.int = T) %>% # 生成需要的结果
  dplyr::mutate( # 对结果进行整理
    beta = sprintf("%.2f", estimate), # 生成beta，小数位数为2位，如果需要修改，就修改%.2f的2为任意你需要的小数位数，下面同理
    up = sprintf("%.2f", conf.high), # 生成95%上限
    low = sprintf("%.2f", conf.low), # 生成95%下限
    # or95 = paste0(or, " (", low, ", ", up, ")"),
    se = sprintf("%.2f", std.error), # 生成se
    betase.s1 = paste0(beta, " (", se, ")") # 生成论文常见的beta (se)格式
  ) %>% 
  dplyr::mutate(
    betase = case_when( # 此处是为了根据P值大小生成对应的95%置信区间，当然，如果有其他想要的格式只要对应生成betase列就可以
      p.value < 0.05 & p.value >= 0.01 ~ paste0(betase.s1, "*"),
      p.value < 0.01 & p.value >=0.001 ~ paste0(betase.s1, "$"),
      p.value < 0.001 ~ paste0(betase.s1, "#"),
      TRUE ~ betase.s1
    )
  ) %>% 
  dplyr::select(term, betase) %>% # 选取变量名称和需要的beta se列
  # pivot_wider(data = ., id_cols = term, names_from = y.level, values_from = -c(y.level, term)) %>% 
  dplyr::slice(1:n) # 因为默认把target放在自变量第一个，因此选取第二行，第一行是intercept
res1 <- "Ref."
form <- paste0(outcome, "~", target, "+", paste0(covar, collapse = "+")) # 此处是多因素调整模型，如果需要进一步调整模型3，可以使用类似于此处公式的逻辑
res2 <- lm(formula = form, data = df) %>% 
  broom::tidy(x = ., conf.int = T) %>% 
  dplyr::mutate(
    beta = sprintf("%.2f", estimate),
    up = sprintf("%.2f", conf.high),
    low = sprintf("%.2f", conf.low),
    # or95 = paste0(or, " (", low, ", ", up, ")"),
    se = sprintf("%.2f", std.error),
    betase.s1 = paste0(beta, " (", se, ")")
  ) %>% 
  dplyr::mutate(
    betase = case_when(
      p.value < 0.05 & p.value >= 0.01 ~ paste0(betase.s1, "*"),
      p.value < 0.01 & p.value >=0.001 ~ paste0(betase.s1, "$"),
      p.value < 0.001 ~ paste0(betase.s1, "#"),
      TRUE ~ betase.s1
    )
  ) %>% 
  dplyr::select(term, betase) %>% 
  # pivot_wider(data = ., id_cols = term, names_from = y.level, values_from = -c(y.level, term)) %>% 
  dplyr::slice(1:n)
res2 <- "Ref."
res <- cbind(res1, res2) # 这里可以根据自己的实际情况修改，以使得结果符合论文出版需要

write.table(x = res, # 你的结果
			file = "clipboard",  # 将结果写入剪切板
			quote = F, # 写入剪切版的字符串取消引号
			sep = "\t", # 每个元素的间隔使用tab，方便直接黏贴到excel
			row.names = T # 数据框行名是否添加，看情况修改
			col.names = T # 数据框列名是否添加，看情况修改
			)

```


# logistic回归

## 分类变量暴露
```R
data <- df # 你的数据集
outcome <- "Your outcome" # 你的结局
target <- "Your exposure" # 你的暴露
covar <- c( # 这里是你的协变量向量，如果你是三组模型，以此类推追加covar2协变量列，仿照36行的代码进一步生成模型3公式即可
  "YFNL",
  "Education.3f",
  "BMI.4f.CHN",
  "RISK_ASSESS",
  "preg.2f",
  "TBRQ2_year.4f",
  # "location",
  #"NYHJ_cln",
  "alc_cig",
  "TBYZ"
  # "FMYZ"
)
n <- length(table(df[[target]])) # 自动识别暴露的因子数
form <- paste0(outcome, "~", target) # 生成单因素模型公式
res1 <- glm(formula = form, family = "binomial", data = df) %>% 
  broom::tidy(x = ., exponentiate = T, conf.int = T) %>% 
  dplyr::mutate(
    beta = sprintf("%.2f", estimate),
    up = sprintf("%.2f", conf.high),
    low = sprintf("%.2f", conf.low),
    or = sprintf("%.2f", estimate),
    or95.s1 = paste0(or, " (", low, ", ", up, ")"),
    se = sprintf("%.2f", std.error),
    betase.s1 = paste0(beta, " (", se, ")"),
    p.value4d = ifelse(sprintf("%.4f",  p.value) == "0.0000", "< 0.0001", sprintf("%.4f",  p.value))
    
  ) %>% 
  dplyr::mutate(
    # betase = case_when(
    # p.value < 0.05 & p.value >= 0.01 ~ paste0(betase.s1, "*"),
    # p.value < 0.01 & p.value >=0.001 ~ paste0(betase.s1, "$"),
    # p.value < 0.001 ~ paste0(betase.s1, "#"),
    # TRUE ~ betase.s1
    # ),
    or95 = case_when(
      p.value < 0.05 & p.value >= 0.01 ~ paste0(or95.s1, "*"),
      p.value < 0.01 & p.value >=0.001 ~ paste0(or95.s1, "$"),
      p.value < 0.001 ~ paste0(or95.s1, "#"),
      TRUE ~ or95.s1
    )
  ) %>% 
  dplyr::select(term, or95) %>% 
  # pivot_wider(data = ., id_cols = term, names_from = y.level, values_from = -c(y.level, term)) %>%
  dplyr::slice(1:n)
# res1[1,] <- "Ref."
form <- paste0(outcome, "~", target, "+", paste0(covar, collapse = "+"))
res2 <- glm(formula = form, family = "binomial", data = df) %>% 
  broom::tidy(x = ., exponentiate = T, conf.int = T) %>%
  dplyr::mutate(
    beta = sprintf("%.2f", estimate),
    up = sprintf("%.2f", conf.high),
    low = sprintf("%.2f", conf.low),
    or = sprintf("%.2f", estimate),
    or95.s1 = paste0(or, " (", low, ", ", up, ")"),
    se = sprintf("%.2f", std.error),
    betase.s1 = paste0(beta, " (", se, ")"),
    p.value4d = ifelse(sprintf("%.4f",  p.value) == "0.0000", "< 0.0001", sprintf("%.4f",  p.value))
  ) %>% 
  dplyr::mutate(
    # betase = case_when(
    # p.value < 0.05 & p.value >= 0.01 ~ paste0(betase.s1, "*"),
    # p.value < 0.01 & p.value >=0.001 ~ paste0(betase.s1, "$"),
    # p.value < 0.001 ~ paste0(betase.s1, "#"),
    # TRUE ~ betase.s1
    # ),
    or95 = case_when(
      p.value < 0.05 & p.value >= 0.01 ~ paste0(or95.s1, "*"),
      p.value < 0.01 & p.value >=0.001 ~ paste0(or95.s1, "$"),
      p.value < 0.001 ~ paste0(or95.s1, "#"),
      TRUE ~ or95.s1
    )
  ) %>% 
  dplyr::select(term, or95) %>% 
  # pivot_wider(data = ., id_cols = term, names_from = y.level, values_from = -c(y.level, term)) %>%
  dplyr::slice(1:n)










```

# multinom回归
```R

```


# 关于代码简洁性
python中有这样一条代码的原则，就是不要重复，我们可以看到如果在跑代码的时候每次都要黏贴一大坨进去显然是不太合适的，因此，下面以线性回归为例，我们对函数进行封装，并且我会在下面示范如何进行分层回归。此外，我还会在下面示范如何快速生成所要运行的模型的公式。

```R
df <- data # your data set
target <- "Your variable" 
covar <- c( # 这里是你的协变量向量，如果你是三组模型，以此类推追加covar2协变量列，仿照36行的代码进一步生成模型3公式即可
	"a",
	"b"
) 
generateFormula <- 
# 如果你的目标暴露是连续性变量，就运行下面这一段代码
form <- paste0(outcome, "~", target) # 生成模型的公式此处为单因素模型
res1 <- lm(formula = form, data = df) %>% # 线性回归
  broom::tidy(x = ., conf.int = T) %>% # 生成需要的结果
  dplyr::mutate( # 对结果进行整理
    beta = sprintf("%.2f", estimate), # 生成beta，小数位数为2位，如果需要修改，就修改%.2f的2为任意你需要的小数位数，下面同理
    up = sprintf("%.2f", conf.high), # 生成95%上限
    low = sprintf("%.2f", conf.low), # 生成95%下限
    # or95 = paste0(or, " (", low, ", ", up, ")"),
    se = sprintf("%.2f", std.error), # 生成se
    betase.s1 = paste0(beta, " (", se, ")") # 生成论文常见的beta (se)格式
  ) %>% 
  dplyr::mutate(
    betase = case_when( # 此处是为了根据P值大小生成对应的95%置信区间，当然，如果有其他想要的格式只要对应生成betase列就可以
      p.value < 0.05 & p.value >= 0.01 ~ paste0(betase.s1, "*"),
      p.value < 0.01 & p.value >=0.001 ~ paste0(betase.s1, "$"),
      p.value < 0.001 ~ paste0(betase.s1, "#"),
      TRUE ~ betase.s1
    )
  ) %>% 
  dplyr::select(term, betase) %>% # 选取变量名称和需要的beta se列
  # pivot_wider(data = ., id_cols = term, names_from = y.level, values_from = -c(y.level, term)) %>% 
  dplyr::slice(2) # 因为默认把target放在自变量第一个，因此选取第二行，第一行是intercept
```




