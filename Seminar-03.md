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

Similar functions - `is.factor()`, `is.ordered()`, `is.logical()`, and `is.character()` - can be used to confirm various other data formats.

### Working with Categorical Data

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

Note that both the levels and labels are assigned using the combine function - `c()`. This is used widely throughout `R` when working with a number of different values. Both the levels and labels must specified in identical order. 

### Working with Ordinal Data

A similar process, with slightly altered functions, can be used to work with data that are ordinal. Two variables, `preAtt1` and `preAtt2`, are imported as integer data. The `as.ordered()` function can be used to quickly re-encode an interger as an ordered factor (i.e. ordinal) variable:

```r
df$preAtt1 <- as.ordered(df$preAtt1)
```

As with factors, there is a more involved process for associating value labels with different levels in an ordered factor variable with the `ordered()` function:

```r
df$preAtt2 <- ordered(df$preAtt2, 
                        levels = c(1,2,3,4), 
                        labels = c("none", "low", "moderate", "high"))
```

The overall process is quite similar to the process for adding value labels to a factor. Levels and labels are assigned using the combine function. As before, both levels and labels must be assigned in identical order.

### Recoding Continuous Variables to Binary

Another common task is taking continuous variables and turning them into binary variables. `R` uses a special data type called a logical vector that contains 'TRUE' and 'FALSE' values. Using the `dplyr` package, it is easy to take a continuous variable and turn it into a logical vector. 

For example, the mean of the variable `baseHeart` is:

```r
> mean(df$baseHeart)
[1] 71.95
```

If we wanted a binary variable that indicated observations where the respondent had a higher than average heartrate, we could do that using the `mutate()` and `ifelse()` functions. `mutate()` is a `dplyr` function for creating new variables. `ifelse()` is a base-`R` function that evaluates a logical condition (one that it is either true or false) and assigns values accordingly. To create a binary variable out of `baseHeart`, we evaluate each observation based on how it compares to the mean heartrate.

```r
meanBHR <- mean(df$baseHeart)
df <- mutate(df, highHeart = ifelse(baseHeart > meanBHR, TRUE, FALSE))
```

The `mean()` function on the first line is used to store the average of the variable `baseHeart`. On the second line, a new variable named `highHeart` is assigned to the data frame. `highHeart` is a logical variable that is `TRUE` when `baseHeart` is greater than its mean and `FALSE` when `baseHeart` is less than or equal. Note that `df` appears in the command twice - once on the lefhand side of the assignment (where the *new* variable is placed) and once on the righthand side of the assignment (where the *source* data is). This flexiblity allows data to be mixed from different data frames.

### Splitting Un-Tidy Strings

The variable `site` contains character (e.g. string) data. To be useful for graphing and analyses, these data need to be recoded as numeric. One problem with `site` is that it contains two pieces of data, who owns a facility (a state or a private entity) and what the facility itself is (clinc or hospital):

```r
> table(df$site)

Private Hospital    Public Clinic  Public Hospital 
              20               20               20 
```

The `tidyr` package makes splitting these data easy since they are very clean and uniformally structured using the `separate()` function:

```r
df <- separate(df, site, c("type", "facility"), sep = " ", remove = FALSE)
```

Two new variables - `type` and `facility` - are assigned to the data frame. The function splits the existing variable `site` at the space - this is defined by `sep = " "`. Everything to the left of the space is assigned to `type`. Everything to the right of the space is assigned to `facility`. This assignment occurs (once again!) by using the combine function (`c()`). We retain the original variable `site` with `remove = FALSE`. If you do not want the original variable `site`, you can switch that option to `TRUE`. Similar to the `mutate()` function above, the data frame is specified on both sides of the assignment to provide you with the maximum amount of flexibility.

The split variables `type` and `facility` both contain character data, so there is a second step that needs to be completed. This involves converting them from character to factor:

```r
df$type <- as.factor(df$type)
df$facility <- as.factor(df$facility)
```

We now have two appropriately structured factor variables that represent whether a facility is public or private, and whether it is a hospital or clinic.

### Recoding String Variables to Binary

The last example included in the script is collapsing the `site` variable into a single, binary measure that represents one of the three sites. We've selected 'PRIVATE HOSPITAL' for this example. As we did in the heart reate example above, we'll use the `dplyr` package's `mutate()` function along with an `ifelse()`.

```r
df <- mutate(df, pvtHosp = ifelse(site == "Private Hospital", TRUE, FALSE))
```

This command assigns a new variable named `pvtHosp` to the data frame. This variable is coded `TRUE` if the observation is a private hospital and `FALSE` if it is another facility. 