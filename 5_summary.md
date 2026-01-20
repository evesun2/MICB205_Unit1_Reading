# 5. Data Summarization
Combing through rows and rows of data to determine how one response differences between your predictor groups isn't the most effective way to compare your groups. Instead, it more effective to summarize the average response of each predictor group in order to determine how they differ. In this section, let's look at three ways to summarize data: mean, median and standard deviation. In Unit 2 of MICB 205, you will explore different statistical tests to then determine whether these differences are actually significant or not. 

## Mean
The **mean** basically refers to the average which is the sum of all the measures divided by the sample size. This value is affected by the extremes meaning that making your maximum value bigger will increase your mean and making your minimum value smaller will decrease the mean. The distribution of your data is going to affect the mean value. 

## Median
Different from the mean, the **median** represents the middle value. If you arrange all of your values in ascending order, the value that sits right at the middle position is your median. The median is not affected by extremes (ie. if you make your maximum value bigger or minimum value smaller, the median stays the same). 
```{figure} https://learn.weatherstem.com/modules/learn/lessons/104/img/example-median-vs-mean.png
:height: 300px
```

## Standard deviation
The **standard deviation** often represents the distribution of your data and is affect by the difference between the largest and smallest value in your data. A larger standard deviation often means that there is a wider distribution in your data (ie. wider range). A smaller standard deviation represents a more narrow data range. 

```{figure} https://www.statisticshowto.com/wp-content/uploads/2012/11/standard-deviation-examples1.png
:height: 250px
```

## Summarizing your data in R
```
# Using the dplyr package which is also part of tidyverse, you can summarize your data with the summarise() function
your_data |>
  summarise(
    mean_value = mean(ColumnName, na.rm = TRUE),
    median_value = median(ColumnName, na.rm = TRUE),
    sd_value = sd(ColumnName, na.rm = TRUE)
  )
# When na.rm is TRUE, it will omit NAs by itself
```
