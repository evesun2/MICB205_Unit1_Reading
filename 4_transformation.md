# 4. Data Transformations

When you start to consider how to address a research question using your dataset, you may realize that the data is not necessarily in a format where you can directly answer the research question right away. There may be things that need to be considered such as filtering (do you keep all the samples or just focus on the relevant ones), dealing with missing values (also called NAs), pivoting your table so the data flows in a longer or wider format, creating a new column based on data from other columns, etc. In this section, we will explore some common transformation activities; but how you transform the data is hugely dependent on the data you have and your research question(s).

```{note}
Missing values or NAs are treated as special objects in R. There are often specialized functions to identify and remove them (eg. isna(), na.rm()). We'll look at different ways to deal with NAs in class.
```

## Filtering or subsetting your data

One of the first things that we often have to think about with data is whether or not we need the whole dataset or just a part of it. Recall the MS data from section 1:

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

Recall that this data has duplicates in the form of technical replicates. If we don't correct for this, our analysis would *falsely* seem like it has double the number of samples than it really does. So, to account for this, we will need to filter the data to include only one unique entry per patient. 

In other situations, there may just be "irrelevant" groups or data points that you need to remove. For example, let's consider this HIV data below. If researchers wanted to know if a particular treatment (in this case, antiretroviral treatment (ART)) is working, they don't actually need the HIV Negative cohort because they do not and will not need the treatment. 

| HIV_Status | Age | CD4_Count | Viral_Load | ART_Start |
|------------|-----|-----------|------------|-----------|
| Positive   | 37  | 176       | 3662       | 2018      |
| Negative   | 36  | NA        | NA         | NA        |
| Positive   | 24  | 251       | 28986      | 2018      |
| Negative   | 47  | NA        | NA         | NA        |
| Positive   | 40  | 303       | 738        | 2012      |
| Negative   | 26  | NA        | NA         | NA        |
| Positive   | 41  | 66        | 520542     | NA        |
| Positive   | 59  | 389       | ND         | 2008      |
| Positive   | 44  | 120       | 2747       | 2018      |
| Positive   | 44  | 575       | ND         | 2008      |
| Positive   | 48  | 10        | 15795      | 2018      |

In order to filter out the HIV Negative patients, you can use the following code:

```
# Use the base R function subset()
# Assume data is the table above
subset(data, data$HIV_Status == "Positive")

# Alternatively use the tidyverse function, filter()
filter(data, HIV_Status == "Positive")
```

### Confounding variables
When analyzing your data in the context of a research question, you often have to consider **confounding variable(s)** in your analysis. Confounding variables are often variables not directly relevant to your research question that could affect the outcome. For example, if you knew already that patients over 40 years old do not respond well to ART, your responses to the treatment (likely looking at CD4_Count and Viral_Load) would be biased by the effects of patients over 40. In this situation, it may be best to consider patients under 40 separately from those over 40 since you know that age can affect the treatment. Combining all age groups together would make it unclear whether the outcome (improved CD4 count and viral load) that you are observing is truly because of the treatment alone or discrepancies with age. 

## Pivoting your data
Often times, it is more intuitive to collect data in a way where we separate our experimental groups per column than our samples per rows. For example, when we measure the minimum inhibitory concentrations (MIC) of different bacterial species to an antibiotic to see which species is more resistant, we collect it like this:

| Sample    | Pseudomonas | E_coli | Salmonella | Listeria |
|-----------|-------------|--------|------------|----------|
| Sample_1  | 32          | 12     | 48         | 24       |
| Sample_2  | 32          | 8      | 48         | 12       |
| Sample_3  | 48          | 12     | 12         | 24       |

But the above table, although it is fine as it is for collecting data, is not in a **tidy data** format. *Untidy* data doesn't mean that the data is not clean, but it basically means that it is not in a format that works well for R or other data science tools. In order for you to effectively work with this data in R, it needs to be *tidy* meaning that each column is a different variable and each row is an observation where each cell basically shows one unique observation. In this case, all columns actually show the same measurement (ie. MIC). In order to *tidy* the data, we need to pivot this table longer. 

```
# Use these functions from the tidyverse package
# Create the table shown above as wide data
wide_data <- data.frame(
  Sample = c("Sample_1", "Sample_2", "Sample_3"),
  Pseudomonas = c(32, 32, 48),
  E_coli = c(12, 8, 12),
  Salmonella = c(48, 48, 12),
  Listeria = c(24, 12, 24)
)

# Pivot longer
long_data <- wide_data |>
  pivot_longer(
    cols = -Sample,
    names_to = "Bacteria",
    values_to = "Count"
  )

# Here is the code for pivoting the table back to a wider format
pivot_wider(names_from = Bacteria, values_from = Count)
```

After pivoting it longer, you will get a table that looks more like this. This isn't really a more intuitive way to collect the data but it does work better in R. 

| Sample    | Bacteria    | Count |
| --------- | ----------- | ----- |
| Sample\_1 | Pseudomonas | 32    |
| Sample\_1 | E\_coli     | 12    |
| Sample\_1 | Salmonella  | 48    |
| Sample\_1 | Listeria    | 24    |
| ...       | ...         | ...   |


## Dealing with missing values
Missing values may arise in a dataset for various reasons. It could be that there was an issue with the collection of the data itself or how it was measured. Some patients may not have filled out a survey correctly or followed up on a visit to the clinic or the data is irrelevant to that particular biological sample. In the HIV data table above, you see that under the ART_Start column, there is a NA for all the HIV negative patients. This makes sense since an HIV negative patient is not eligible for ART treatment; therefore, a start date would be irrelevant to them. 

Many R functions and operations will take in account that NAs exist in your data, so when it comes to transforming or summarizing your data, it will naturally ignore those values. However, you can take a more proactive approach to removing NAs in your data if needed.

```
# Summarizes the total number of NAs per column
colSums(is.na(data))

# Remove all NAs in your data
na.rm(data)

# Remove NAs from a particular column
filter(data, !is.name(column))
```

```{note}
Normal conditional operations in R don't work the same with NAs. As with the filter example above, NAs need specific functions to identify them. Using the typical "== NA" operation does not work on NAs. 
```

## Mutating data
The last form of transformation that we will cover here in this textbook is mutating data. This is often done to create a new column in the data table based on conditions or values in the existing columns. For example, in the HIV data table shown above, instead of an ART_Start column, it might just be more meaningful to create a column that is in a logical format (ie. TRUE or FALSE) to define whether or not an HIV patient has received ART in the past. Note that there are some HIV positive patient with an NA listed under ART_Start while others have a year listed. This means that we have some HIV positive patients that have received ART in the past and some that have never received ART (hence the NA). See the code below on how we would *mutate* the data to create this new column after we filter out the HIV negative patients.

```
# Filter HIV data for positives only then mutate ART status
# This uses the dplyr package
hiv_data |>
  filter(HIV_Status == "Positive") |>
  mutate(ART_Status = !is.na(ART_Start))
# This will create a new column called ART_Status as TRUE or FALSE based on whether there is a year or not in the ART_Start column
```

The above code would generate a new table that looks like this:

| HIV\_Status | Age | CD4\_Count | Viral\_Load | ART\_Start | ART\_Status |
| ----------- | --- | ---------- | ----------- | ---------- | ----------- |
| Positive    | 37  | 176        | 3662        | 2018       | TRUE        |
| Positive    | 24  | 251        | 28986       | 2018       | TRUE        |
| Positive    | 40  | 303        | 738         | 2012       | TRUE        |
| Positive    | 41  | 66         | 520542      | NA         | FALSE       |
| Positive    | 59  | 389        | ND          | 2008       | TRUE        |
| Positive    | 44  | 120        | 2747        | 2018       | TRUE        |
| Positive    | 44  | 575        | ND          | 2008       | TRUE        |
| Positive    | 48  | 10         | 15795       | 2018       | TRUE        |

