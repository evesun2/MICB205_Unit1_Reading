# 3. Basics of R (Review from DSCI 100)

Before you can start coding in R, let's review some R basics (as covered in DSCI 100): 

## R variable types and structures
R classifies different objects or data points into types as shown in the figure below. 
```{figure} https://sydney-informatics-hub.github.io/lessonbmc/fig/Rvariablesdata.jpg
:height: 300px
```
Individual objects are classified into:
- **Numeric** ("integer" or "double"): number-based object, R does distinguish types of numbers into two groups called integer and double. In this course, the difference between them is irrelevant. 
- **Character**: word or string-based object, often by default organized alphabetically.  
- **Logical**: This refers to TRUE and FALSE objects; also called boolean. 
- **Factor**: Character-based object but ones that have a particular order to them besides alphabetical order. 

```{note}
Weirdly, R treats TRUE and FALSE objects as numeric as well, which means that mathematical operations work on logical objects. TRUE =1 and FALSE =0. So, if you add up two TRUE objects, you get a sum of 2. 
```

More complex objects in R which involve multiples of variables together include:
- **Vector**: a list of objects of the same type (ie. all numeric or all character)
- **Data frame**: a combination of vectors which make up each column, basically a data table. 
- **Matrix**: like a data frame but the entire table is made up of the same variable type (eg. entirely numeric)

In class, we will explore how R treats the different types of objects. How it classifies them limits how it can work with those objects. 

## Assigning objects to a variable
In R, instead of having to reload the same data table every single time, it has a feature that allows you to save each object (simple or complex) to a variable whose name is arbitrarily assigned by you. This will allow you to make different versions of that object and more easily transform the object as needed. You can save a variable using the backwards arrow (<-) or equal sign (=).

```{note}
Although the variable name is arbitrarily set, there are best practices around how you name your variables. They still have to be somewhat descriptive of what object you are saving but also succinct enough that it's not daunting to keep calling on it. 
```

```
# Assign a number object to your variable
num_students_205 <- 150

# Print out the number of students in 205
num_students_205

# Assign a vector of names to a variable
205_teaching_team = c("Maddy","Donald","Evelyn")

# Print out the names
205_teaching_team
```

## R Functions
Because R has been extensively used for years, many have developed packages of tools to work with different types of data. Each package comes with a set of **functions** which allow you to perform complex or simplex tasks on your data. Note that R does have its own basic functions as well called base R functions. Each R function is normally organized such that:

R_function_name(input)

For example, the function, typeof(), is used to determine what type your object is where the input is your object. R will print out what variable type it has classified it as.

```
# Determine what object type the word "MICB_205" is
typeof("MICB 205")

# You can save an object into a variable then use that in the typeof() function
num_students_205 <- 150
typeof(num_students_205)

# Can you predict what the outputs for the above code are?

```