## Labeling Outliers
In Seminar 04, we talked about a number of different types of geoms that are available with `ggplot2`. One of those was the `geom_boxplot`. Unlike in base `R`, `ggplot2` will identify outliers visually. Here is the example from the seminar:

```r
> library(ggplot2)

> ggplot(mpg, aes(class,hwy)) +
+  geom_boxplot()
```

![fig3](https://raw.githubusercontent.com/slu-data-science-seminar/fall-2016-core-documents/master/images/fig3.png)