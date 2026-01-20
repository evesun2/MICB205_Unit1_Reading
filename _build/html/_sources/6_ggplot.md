# 6. Graphing in R using ggplot2
Graphing your data to help summarize your findings is one of the most important steps in data analysis. Everyone loves a good visual! However, you need to take in consideration (1) the type of graph you want to generate and (2) the "grammar" of your graph. 

## Selecting the right graph type
There are so many different ways to visualize data. Here is a great resource that summarizes the types of graphs you can generate in R: https://r-graph-gallery.com/. Choosing the appropriate graph type is the most important factor here. It will depend on your research question, the type of data you are working with, and your audience. 

For this unit, we will focus on two types of graphs: the boxplot and the line graph. We will focus on these two types because they align well with the research questions we want to answer in class and with the type of data microbiologist often work with.


### Boxplot
The boxplot is really advantages because it not only shows you the median of your data (line in the middle of the box) but also the distribution of your data. The box itself represents where most of your data points fall. The whiskers represent the predicted range of your data. Anything that falls outside of the whiskers is considered an outlier.

```{figure} https://r-graph-gallery.com/img/other/boxplot_explanation.png
:height: 300px
```

### Line graph
The traditional best fit line graph is a great way to visualize **correlation** between a continuous response to a continuous predictor. A positive correlation represents a reciprocal relationship where one variable increasing causes the other variable to also increase. A negative correlation, on the other hand, represents a inverse relationship where the increase in one variable causes the other variable to decrease. 

```{figure} https://r-graph-gallery.com/50-51-52-scatter-plot-with-ggplot2_files/figure-html/unnamed-chunk-3-1.png
:height: 300px
```

## Grammar of graphing using ggplot2
In this course, we will often draw on the ggplot2 package for assistance in graphing data. Below you will find code to structure a graph. We will go over customization of graphs in class. 

```
# Creating a boxplot using ggplot2
# First line involves defining your predictor (x) and response (y) from your data
ggplot(data, aes(x = x_variable, y = y_variable)) +
# second line involves calling on the type of graph you want to make
  geom_boxplot() +
# The labs options allows you to customize your graph as needed, here we relabel the x and y axes
  labs(x = "X-axis Label", y = "Y-axis Label")
```