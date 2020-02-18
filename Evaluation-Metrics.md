## Overview of Common Approaches

Modeling problems that involve time series of varying scales present a difficult challenge regarding model evaluation. In this section we review two classes of commonly used metrics and justify reasons for avoiding them in our use case.

1. **Scale-dependent measures** 
* Examples: MSE, RMSE, MAE, and MAE 
* Advantage: These metrics are highly interpretable as they emphasize the difference between actual and fitted values.
* Disadvantages: The difference between actual and fitted values is highly influenced by the scale of any particular time series. For example, river flows in a small creek will always be smaller than a major river, therefore the scale of residual errors will depend on the particular time series in question. This means these metrics lose any meaningful interpretation once results from multiple time series are aggregated together.
* **Recommendation**: Should not be used to evaluate such problems as the scale of the errors is dependent on the scale of the time series, so 

2. **Percentage based measures** 
* Examples: MAPE, MdAPE, RMSPE, RMdSPE, sMAPE, and sMdAPE 
* Advantage: Being scale-independent, these are frequently used to compare forecast performance across data sets. 
* Disadvantages: Can be infinite or undefined if observed values can be 0. Additionally, they follow a dramatically skewed distribution when observed values are close to 0. This skewness can be stabilized using transformations (such as logarithms) but 
* **Recommendation**: If observations of 0 occur frequently it is impossible to use these measures without artificially restricting the training data to positive data. 

3. **Benchmark Approaches**
* Examples: R-squared, Nash-Sutcliffe Efficiency (NSE)
* Advantages: These are both well known in statistical literature / hydrology specifically.
* Review: 
The coefficient of determination (or R-squared) is a classical evaluation method that can be understood as the ratio between how good our model is versus a simple model that always predicts the average of all values. (Basically, it is comparing the fit of the chosen model with that of a horizontal straight line equal to the mean). A value close to 1 indicates our model has nearly zero error, a value close to 0 means our model is about as good as the mean baseline, and a value less than 0 indicates our model is worse than the straight horizontal line at modeling the data. 


**Disadvantages of R-squared:**
* Problem 1: This measure is intended for use in evaluation performance of a linear model, and is meant to be considered in conjunction with residual plots. 
* Problem 2: R-squared can be close to 1 even when the model is completely wrong
* Problem 3:  R-squared can be arbitrarily low even when the model is well-calibrated
* Problem 4: R-squared cannot be compared across datasets. It can be shown that the exact same model can have radically different R-squared values on different data.

**Disadvantages of NSE:**

As stated by Alexmex on [stack exchange](https://stats.stackexchange.com/questions/185898/difference-between-nash-sutcliffe-efficiency-and-coefficient-of-determination/230002), the largest disadvantage of NSE is the fact that the differences between the observed and predicted values are calculated as squared values. As a result larger values in a time series are strongly overestimated whereas lower values are neglected (Legates and McCabe, 1999). For the quantification of runoff predictions this leads to an overestimation of the model performance during peak flows and an underestimation during low flow conditions. Similar to r2, the Nash-Sutcliffe is not very sensitive to systematic model over or underprediction especially during low flow periods.

NSE criterion consists of three components: correlation, bias and a
measure of variability. In order to maximize NSE the variability has to be underestimated. Further, the bias is scaled by the standard deviation in the observed values, which complicates a comparison between basins.

**Recommendation**: Due to the inherent shortcomings outlined above it appears that neither of these metrics will be the optimal choice for evaluating model flow forecast performance. For additional information regarding the drawbacks of R-squared specifically we can refer to these  [lecture notes](http://www.stat.cmu.edu/~cshalizi/mreg/15/lectures/10/lecture-10.pdf) contain additional details. See page 17 for the section on R-squared.


## Proposed Alternatives

In this section we propose an alternative metric that can be used to evaluate river flow forecasts.

### **1. MASE**

### Summary
In the quintessential time series book [Forecasting: Principles & Practice](https://otexts.com/fpp2/accuracy.html) Hyndman defines Mean Absolute Scaled Error (MASE) in section 3.4 Evaluating Forecast Accuracy. In simplest terms, MASE can be understood as the ratio of MAE from the desired model over MAE of the benchmark model. Then, MASE < 1 would verify that the neural network is outperforming the naive baseline, MASE > 1 would imply errors from the naive baseline are smaller than the network. 

### Advantages: 
* Symmetrical and resistant to outliers
* Because the numerator and denominator both involve values on the scale of the original data, the quotient is by design independent of the scale of the data. 
* We can aggregate MASE statistics across thousands of rivers and still maintain a meaningful interpretation of model performance, in aggregate.

### Disadvantages
* Requires the establishing of a naive baseline ( a random walk or mean forecast)
* Division by zero occurs in the trivial case where all input time series are equal (i.e constant)
* Assumes MAE is a relevant foundation on which to compute performance

![](https://www.google.com/url?sa=i&url=https%3A%2F%2Fstats.stackexchange.com%2Fquestions%2F371498%2Finterpreting-root-mean-square-error-rmse-when-dependent-variable-is-log-transf&psig=AOvVaw3nBeZyCRC0R_MgZu-FmdqR&ust=1581476772751000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCNiX5ZzCyOcCFQAAAAAdAAAAABAD)

### **2. KGE** ###

### Summary

KGE stands for Kling Gupta Efficiency and is easily formulated by computing the Euclidian distance of the three NSE components from the ideal point. This avoids the problems associated with NSE (but also introduces
new problems).

[KGE Case Study in Journal of Hydrology](http://www.meteo.mcgill.ca/~huardda/articles/gupta09.pdf)


### Advantages: 

### Disadvantages

### Formula

