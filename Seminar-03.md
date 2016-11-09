## What if I don't have any data?
That's ok! We've uploaded a dataset created by [Jenny Bryan](https://github.com/jennybc) called `gapminder.csv` to [this week's GitHub repo](). The dataset contains information by country for median life expectancy, population, and GDP per capita as well as data on the continent for each country. These have been collapsed so that they take the median values over the time series contained in the original dataset.  

Use the `read.csv()` function to import these data:

```r
df <- read.csv("gapminderCollapsed.csv") 
```

## Common Issues with Importing Data
A number of you who brought data had some issues with getting it up and running in RStudio. Nicole, one of the seminar participants, was kind enough to share her data with us. We added a string variable to her original data and dropped some of the variables to make it easier to work with. These data and a replication file can be found in the [`fall-2016-seminar-03`](https://github.com/slu-data-science-seminar/fall-2016-seminar-03) repository in the `cleaningData` directory. All of the examples below use this donated and modified data.

### The Tidyverse
The `ggplot2` package is part of [Hadley Wickham's](http://hadley.nz) [`tidyverse`](https://blog.rstudio.org/2016/09/15/tidyverse-1-0-0/). This is a group of packages designed to ease data manipulation and visualization in `R`. You can install all of these at once using `install.packages("tidyverse")` or install them one at a time (i.e. `install.packages("tidyr")`). You will need the `tidyr` and `dplyr` packages for the examples below.

### Importing Data
If you have data that are *character* or *string* data in another stats package, `R` will try to import these data as *factor* variables. In `R`-lingo, *factor* variables are what we call categorical variables. When you execute the `read.csv` command, there is an option that can be specified that controls this behavior:

```r
df <- read.csv("clinicData.csv", stringsAsFactors = TRUE)
```

If you do not specify the `stringsAsFactors` option at all, `R` will assume that you want strings imported as factor data. 

You can also set it to `FALSE` if you want string data imported as strings rather than factors:

```r
df <- read.csv("clinicData.csv", stringsAsFactors = FALSE)
```

This is a "one size fits all" solution that is often not very satisfying. You may need to retain some string data while work with other string data once it is converted to numeric values. We recommend always setting `stringsAsFactors = FALSE`, and then recoding variables from string to numeric as needed. 

### Working with Numeric Data
Two variables, `condition` and `gender`, are imported as integer data (i.e. they contain only whole numbers like '1' and '2'). You can see this by looking in the **Environment** tab:
![fig2](https://raw.githubusercontent.com/slu-data-science-seminar/fall-2016-core-documents/master/images/fig2.png)

The **int** next to both of those variables in the data frame indicates that these variabiles are stored as integers.

If you want to confirm that data are integer, you can use the `is.integer()` function:

```r
> is.integer(df$condition)
[1] TRUE
> is.integer(df$gender)
[1] TRUE
```

If these data were *not* integer data, the output will read `FALSE`. You can see this if you use the `is.integer()` function on the variable `site`, which contains character/string data:

```r
> is.integer(df$site)
[1] FALSE
```

Similar functions - `is.factor()`, `is.ordered()`, and `is.character()` - can be used to confirm various other data formats.

For both `condition` and `gender`, the essential issue is that these are factor (i.e. categorical) variables:

```r
> table(df$condition)

 1  2 
30 30 
> table(df$gender)

 1  2 
30 30
```

Without properly coding these as factors, we will have trouble graphing them with `ggplot2`. A quick-and-dirty way to convert these integers to factors is to use the `as.factor()` function:

```r
df$condition <- as.factor(df$condition)
```

This will properly encode `condition` but it won't change the variable otherwise. Note that you must reassign the factored version of `condition` to itself. Changing the left side of this command would allow you to assigned the factored data to a new object. Just as in the table output above, the variable still appears without any value labels. 

Adding value labels is a more complicated task. Instead of using `as.factor`, you use the `factor` function. This gives you some additional control over the levels (i.e. values) as well as the label text:

```r
df$gender <- factor(df$gender, 
                    levels = c(1,2), 
                    labels = c("male", "female"))
```

Note that both the levels and labels are assigned using the combine function - `c()`. This is used widely throughout `R` when working with a number of different values.


