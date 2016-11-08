## What if I don't have any data?
That's ok! We've uploaded a dataset created by [Jenny Bryan](https://github.com/jennybc) called `gapminder.csv` to [this week's GitHub repo](). The dataset contains information by country for median life expectancy, population, and GDP per capita as well as data on the continent for each country. These have been collapsed so that they take the median values over the time series contained in the original dataset.  

Use the `read.csv()` function to import these data:

```r
df <- read.csv("gapminderCollapsed.csv") 
```

## Common Issues with Importing Data
A number of you who brought data had some issues with getting it up and running in RStudio. Nicole, one of the seminar participants, was kind enough to share her data with us. We added a string variable to her original data and dropped some of the variables to make it easier to work with. 

### String Data
If you have data that are *character* or *string* data in another stats package, `R` will try to import these data as *factor* variables. In `R`-lingo, *factor* variables are what we call categorical variables. When you execute the `read.csv` command, there is an option that can be specified that controls this behavior:

```r
df <- read.csv("Example_Dataset_NMS.csv", stringsAsFactors = TRUE)
```

If you do not specify the `stringsAsFactors` option at all, `R` will assume that you want strings imported as factor data. You can set it to `FALSE` if you want string data imported as strings rather than factors.

```r
df <- read.csv("Example_Dataset_NMS.csv", stringsAsFactors = FALSE)
```

This is a "one size fits all" solution that is often not satisfying.