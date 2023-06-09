# How to identify different types of biological pathways
```mermaid
graph LR
A[因素A] --> B(因素B) --> C[因素C]
```

通常情况下，如果一个因素A和B对于C的影响在同一条通路上，那么如何通过统计学方法去检验这样的通路呢。方法之一是通过叉生分析[[Chow-test]]，我们可以生成因素A和B的叉生变量，最后生成这样一个表格

| A                 | B   | OR (95% CI) |
| ----------------- | --- | ----------- |
| -                 | -   |             |
| -                 | +   |             |
| +                 | -   |             |
| +                 | +   |             |
| P for interaction |     | Negative    |


如果是上图所示通路，则无法检验出交互效应,因为如果存在协同作用，则AB应当在不同通路上。