# 1. Features of Data

The field of data science was born in response to our increasing capability to collect large amounts of data. Before you start using data science skills, you first need to have a fundamental understanding of the nature of data, specially pertaining to biological data as it is relevant to the field of microbiology. 

One thing you need to keep in mind as you start your data science journey is that the way we **collect data** is driven by the way we plan to **analyze data**. So, how we plan to work with the data using our data science skills does inform the way we want to collect the data but due to the limitations of how we work with data using data science languages like R or Python, we often need to **transform** the data first before analyzing it. Data that we input into our data science software is often collected data that we refer to as *raw data*.

## Shape of Data
Let's first consider that data has a **shape**. The shape of data refers to the number of columns that it has which represent the **variables**, and the number of rows which represent the **observations**. For example, let's consider the following table below (which is a subset of a larger dataset): 

| Weight (kg) | Height (cm) | BMI        | Year of Onset | Disease | Disease Course |
|-------------|-------------|------------|----------------|---------|----------------|
| 83          | 177.8       | 26.2551546 | 2012           | MS      | RRMS           |
| 83          | 177.8       | 26.2551546 | 2012           | MS      | RRMS           |
| 93.9        | 177.8       | 29.7031206 | 2010           | MS      | PPMS           |
| 93.9        | 177.8       | 29.7031206 | 2010           | MS      | PPMS           |
| 71.7        | 162.2       | 27.253197  | 2016           | MS      | RRMS           |
| 71.7        | 162.2       | 27.253197  | 2016           | MS      | RRMS           |
| 62.6        | 157.5       | 25.2355757 | 2006           | MS      | PPMS           |
| 62.6        | 157.5       | 25.2355757 | 2006           | MS      | PPMS           |

In the table, variables such as weight, height and BMI were collect per patient. Each unique measurement is separate into its own column. Each row, on the other hand, represents an individual patient and all the data associated with that patient (eg. whether or not they have multiple sclerosis (MS) or what year they developed the disease).

## Sample Size and Replicates
The second consideration around data is the **sample size**. The sample size refers to the number of *unique observations* made. In the table above, we have a sample size of 8 (can also say a n=8) or do we? Strangely, it seems like some measures are duplicates. Notice how in rows 1 and 2, the patient has the same age, height, BMI, year of onset, etc. Does this mean that there were two patients with the exact same data? Although not impossible, it's very unlikely. Instead, what those two measurements represent are **technical replicates**. In this study, the researchers collected the data twice for each patient to ensure that the measurement methods or tools used were accurate. This is a common practice to ensure accuracy in the way they are measuring their observations. Each unique patient, however, represents a **biological replicate** and when we talk about sample size, we are often referring to how many biological replicates we have in the study. So, our true sample size here is 4 (n=4).

```{note}
Consider for a second what a "good sample size" is. Do we normally want a larger sample size or a smaller one? What does the sample size represent about your data? We will discuss this further in class. 
```

## Variable Types
Notice how each column of a table normally has only 1 type of data, either numeric or descriptive. As researchers, we often classify data variables as **continuous**, **categorical**, or **discrete**.

- Continuous: numeric data that can change (ie. increase or decrease)
- Categorical: descriptive or character-based data
- Discrete: numeric data that does NOT change (ie. your student number)

```{note}
Later on, when we start working with R, it has its own ways of classifying data types. Although as humans, we know that a discrete variable isn't continuous, R will not know this, so keep this in mind when working with discrete variables in R. 
```

## Predictor and Response

When a researcher asks a research question, they are often investigating how a **response** is affected by a **predictor**. A response (in the context of this course) is always a continuous variable. The predictor, on the other hand, can be continuous or categorical and represents a variable that we are comparing across. For example, consider that the above table is a very small subset of a much larger dataset with over 1,000 observations and 50 variables. A core question that the researchers who collected that data were trying to answer was how multiple sclerosis (MS) patients different from healthy patients in regards to many factors like their BMI. In this case, the Disease column represents the predictor variable. This is the fixed grouping of categories that we want to compare across. BMI, on the other hand, is the response. A researcher can look at the average BMI, for example, of MS patients compared to the healthy patients. We will explore summarizing data later on in section 5.

In the same example as above, there is a **treatment** group which are the MS patients and there is a **control** group. A control group is normally included in a study to define a baseline. That baseline can either be something where we expect the response to be absent or "normal", we sometimes call this a **negative control** or we expect it trigger the response or increased levels of the response which we can call the **positive control**. Not all experimental designs need a control but many have them.  

```{figure} https://causal-wizard-app.s3.amazonaws.com/static/images/separate-cohorts.png
:height: 300px
```