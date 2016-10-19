### Packages and Dependencies
This week, we installed the `ggplot2` package using the `install.packages()` function:

```r
install.packages("ggplot2")
```

Packages are collections of `R` code (as well as code from other, higher level programming languages) that execute a particular set of functions. These are what give `R` its power - with packages, `R` is endlessly customizeable. In RStudio, you can see the packages that you have installed by switching to the "Packages" tab in the lower righthand part of the window. 

To use a package, include it with the `library()` function:

```r
library("ggplot2")
```

In RStudio, you can also check the checkbox next to a package name to load it and make it available for use during your session.

When you install packages, you will also notice that `R` sometimes installs other packages called "dependencies". This is normal! These are packages that the package you are interested in relies on to function.

### Working Directories
R (and most programming languages) will assume that everything you want to open from the command line is stored in a specific place that is called the "working directory". To see where R's working directory is set to, you can use the `getwd()` function. To change the working direcotry, you can use the `setwd(filePath)` function where you replace `filePath` with the relevant folder path on your computer:

```r
setwd("/Users/jdoe/Desktop")
```

This will work on a computer running macOS. On a Windows computer, you would need to begin with the drive letter (e.g. `C:\`).

Alternatively, you can use RStudio's GUI to set the working directory:
![fig1](https://raw.githubusercontent.com/slu-data-science-seminar/fall-2016-core-documents/master/images/fig1.png)

### Opening CSV Files 
One of the most portable forms of data is the `.csv` file. It has some drawbacks, but it can be opened by many different types of applications across a wide variety of operating systems. To open data saved in a `.csv` file, use the `read.csv(fileName)` command:

```r
read.csv("fileName.csv")
```

To make these data into a dataframe (the primary way we interact with data in `R`), you need to assign these data to an object:

```r
dataFrame <- read.csv("fileName.csv")
```

### Base `R` Plots
Basic `R` offers a number of different types of plots that you can make quickly and easily:
  - `hist(df$objectName)` - histogram (where object is continuous)
  - `plot(df$objectName)` - bar char (where object is a factor)
  - `plot(df$objectName)` - scatter plot of object against index
  - `plot(df$objectName1, df$objectName2)` - scatter plot (where both objects are continuous)
  - `plot($objectName1, df$objectName2)` - box plots (where one object is continuous and one is a factor)

### Quick Plot
`ggplot2` offers a set of easy to use plots called "quick plots":

  - `qplot(df$objectName)` - bar chart (where object is a factor)
  - `qplot(df$objectName, binwidth=50)` - histogram (where object is continuous)
  - `qplot(df$objectName, binwidth=75)` - histogram (where object is continuous)
  - `qplot(df$objectName1, df$objectName2)` - scatterplot (where both objects are continuous)

Remember to replace `df` with your data frame's name and `objectName` with the variable you want to graph.