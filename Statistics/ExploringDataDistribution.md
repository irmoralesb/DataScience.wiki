# Exploring Data Distribution

## Common Quartiles

25th, 50th, and 75th

## Common Deciles

10th, 20th,...,90th

> Percentiles are specially valuable or summarizing the tails of the distribution.

| 5%  | 25% | 50% | 75% | 95% |
| --- | --- | --- | --- | --- |
| 1.5 | 2.4 | 4.0 | 5.5 | 6.5 |

This can be represented as Boxplot.

## Boxplot

![Boxplot](../images/boxplot.png)

The plot sections are:

* The circles are the outliers.
* The box range is from 25% - 75% (bottom - top)
* Black line in the middle of the box is the median (50 percentile)
* Whiskers extend from the top and bottom of the box
  * The range is the furthest point beyond the box that is not beyond 1.5 the IQR distance

### How to create a Boxplot step by step 

* [Instructions to create a boxplot](http://www.oswego.edu/~srp/stats/bp_con.htm)

## Frequency Tables

Frequency table of a variable divides up the variable range into equally spaced segments and tells us how many values fall within each segment.

![Frequency Table](../images/frequencytable.png)

So it is easy to have an idea about the data distribution.

## Histograms

* Empty bins are includede in the graph
* Bins are of equal width
* The number of bins is up to the user
* Bars are continous (no space between two bars)

![Histogram](../images/histogram.png)

### More information

* [Histograms](https://www.r-bloggers.com/2012/12/basics-of-histograms/)

## Density Plots

* Shows the distribution of data values as a continuous line
* Computed from the data through a *kernel density estimate* 

![Density Plots](../images/densityplots.png)

## Kernel Density Estimation

> aka **KDE**

* Technique that let's you create a smooth curve given a set of data.
* Useful if you want to visualize just the shape of some data
* Bandwidth parameter let you smooth the curve 0.0 - 0.1
* The KDE is calculated by weighting the distances of all the data points we’ve seen for each location on the blue line. If we’ve seen more points nearby, the estimate is higher, indicating that probability of seeing a point at that location.
* Changing the bandwidth changes the shape of the kernel: a lower bandwidth means only points very close to the current position are given any weight, which leads to the estimate looking squiggly; a higher bandwidth means a shallow kernel where distant points can contribute.
* Formula:

<!-- $\hat{f}(x)=\sum K(\frac{x-observation}{bandwidth})$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/d4nnTfpjiZ.svg"/>


### More information

* [Introduction to Kernel Density Estimation](https://oreil.ly/Z5A7W)
* [Kernel Density Estimation](https://mathisonian.github.io/kde/)
