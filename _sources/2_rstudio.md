# 2. Getting started in R and RStudio

There are several different data science languages out there (as shown in the figure below). A "data science language" basically refers to syntax used to talk to your computer in order to make the data science software you are using perform complex tasks on your data. Although as humans we are pretty good at identifying patterns and making comparisons, we are generally not as efficient at repetitive tasks. This is where we complement our pattern recognition skills with our computer's ability to run repetitive tasks very quickly (or as bioinformaticians like to say "high-throughput").

```{figure} https://miro.medium.com/v2/resize:fit:1400/format:webp/0*H91j5kaPS7cwh9mx.jpg
:height: 300px
```

In this course, we are going to be coding in the language known as R because it is the most predominant programming language used in the field of microbiology. To interface with R, we are going to be using a graphical user interface (GUI) known as RStudio. A GUI is a more user-friendly way of coding that involves graphical buttons and panels. Although you can code in a text-based format only using just R, it's much harder to see what you are generating and how your data is transforming without the GUI. 

```{figure} https://sahirbhatnagar.com/EPIB607/inst/figures/Figure%205.1.png
:height: 300px
```

## RStudio
Using the RStudio GUI, as shown below, you can code in R while using a panel-style format (compared to Jupyter Notebook which is more linear). The organization of the panels may not necessarily look like the default RStudio format in the figure but these 4 panels are the basic ones you will encounter: 

1. The **source** panel is where you document your script but this is purely for documentation, the code does not actually run or execute on its own here. 
2. The code is only actually executed in the **console** panel. This is where the computer is actually awaiting your commands in order to perform tasks. By clicking on the "Run" button in the source panel, you can transfer your documented code to the console to execute those commands.
3. The **environment** panel is helpful if you want to see which variables you have stored and to get a historical record of the code that you have executed. 
4. The **output** panel on the bottom right-hand corner is where you can access files, see the graphs you generate, access a manual and all of the packages you install into R. 

```{figure} https://bookdown.org/ndphillips/YaRrr/images/RStudio_Screenshot_Labels.png
:height: 500px
```

## Sharing your scripts with R project folders
Documentation, reproducibility, and collaboration are all things that are highly valued in data science so most tools built for data scientists have features that allow for those things. In R, it is our ability to create a **R project**. Creating a R project will allow you to archive all the relevant scripts, data files, and outputs into a single, sharable folder. 

Here is a good resource on this: https://rfortherestofus.com/2022/10/rstudio-projects. 
We will cover this in class including providing a demo. 
