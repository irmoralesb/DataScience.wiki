# Estimates of Location

## Mean

* A.K.A Average.
* Simbol: <!-- $\bar{x}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/MBC2YwIW4D.svg"/>, pronounced "x-bar"
* Formula
  
<!-- $Mean = \bar{x} = \frac{1}{n}\sum_{i=1}^nx_i$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/MdbBlE7L0I.svg"/>
  
## Trimmed Mean

Used to remove a fixed number of sorted values at each end, and taking the average of remaining values, so we remove the influence of extreme values (i.e. ourliers)

* Simbol:<!-- $\bar{x}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/MBC2YwIW4D.svg"/>, pronounced "x-bar"
* Formula

<!-- $Mean = \bar{x} = \frac{1}{n-2p}\sum_{i=p+1}^{n-p}x_i$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/sIn655BlwX.svg"/>

## Weighted Mean

From [Math is fun](https://www.mathsisfun.com/data/weighted-mean.html)

We may have situations where there are some features that are more important than others, so we may want to give them greater weight, so it can represent that weight.

* weight: represented by **w**, is a user-specific value
* Simbol: <!-- $\bar{x}_w$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/vjzL719F7o.svg"/>

* Formula

<!-- $Weighted Mean = \bar{x}_w = \frac{\sum_{i=1}^nw_ix_i}{\sum_{i=1}^nw_i}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/TOamgMlBJ6.svg"/>


## Median
It is the middle value on a sorted list of the data. If the list is an even number of values, the median value is the average of the two numbers at the center. It is not influenced by outliers as the **Mean**, so it is called a **Robust Estimate**

* Simbols: M, Med, <!-- $\tilde{x}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/7yBTFgC4v2.svg"/>


## Outliers

It is a value that is a very distant from the other values in a data set. It may be or not a valid value, we need to investigate, for instance if it is a measurement, than the result may be stored using a different metric than the others values, but in other cases they may be valid ones.


[Elements of structured data](ElementsOfStructuredData.md)