## Labeling Outliers
In Seminar 04, we talked about a number of different types of geoms that are available with `ggplot2`. One of those was the `geom_boxplot`. Unlike in base `R`, `ggplot2` will identify outliers visually. Here is the example from the seminar:

```r
> library(ggplot2)

> ggplot(mpg, aes(class,hwy)) +
+  geom_boxplot()
```

![fig3](https://raw.githubusercontent.com/slu-data-science-seminar/fall-2016-core-documents/master/images/fig3.png)

A question was asked about whether it was possible to label the values of the outliers. In `R`, this is actually pretty easy. It involves a two-step process. The first step is to define a function that can identify outliers:

```r
is_outlier <- function(x) {
  return(x < quantile(x, 0.25) - 1.5 * IQR(x) | x > quantile(x, 0.75) + 1.5 * IQR(x))
}
```

This uses the formula that `ggplot2` uses to identify outliers. These are defined as the first quartile minus 1.5 times the inter-quartile range (`x < quantile(x, 0.25) - 1.5 * IQR(x)`) and, similarly, the third quartile plus 1.5 times the inter-quartile range (`x > quantile(x, 0.75) + 1.5 * IQR(x)`). This function can then be applied below to select outliers and graph their values.

The second step involves using the `dplyr` package and the pipe (`%>%`). The pipe is a relatively new addition to `R` - it was introduced in the `magrittr` package in 2014. Pipes allow independent functions, which would otherwise be executed one at a time, to be nested and executed together. They eliminate the need for creating temporary variables that exist only to produce a single plot, for example. The developer of `magrittr` has described pipes as being like recipes that lay out a complex data analysis process. 

```r
mpg %>%
  group_by(class) %>%
  mutate(outlier = ifelse(is_outlier(hwy), hwy, as.numeric(NA))) %>%
  ggplot(., aes(class,hwy)) +
    geom_boxplot() +
    geom_text(aes(label = outlier), na.rm = TRUE, hjust = -0.5)
```

This process:
  1. takes the `mpg` data, then
  2. groups it by type of car (`class`), then
  3. identifiers outliers and stores only their values, then
  4. creates a plot based on the variables `class` and `hwy`, that has 
  5. a layer based on a boxplot geom, and
  6. a layer based on a text geom using the outlier text defined in step 3.

Each time we say "then" above, we insert a pipe to nest our functions together into a single "recipie".

Note that in the `ggplot` call, we *do not* specifiy the data frame's name. Instead, since the data is defined in the first step, we simply place a period where the data frame name's would be.

Executing both of these steps will create this plot:

![fig4](https://raw.githubusercontent.com/slu-data-science-seminar/fall-2016-core-documents/master/images/fig4.png)
