# Estimates of Variability

The most used estimates of variations are based on the differences, or deviations, between the estimate of location and the observed data.

## Mean Absolut Deviation

* Not as popular as Standard Deviation or Variance
* Not robust to outliers and extreme values
* Simple deviation mean 
* Formula: 
<!-- $\frac{\sum_{i=1}^n|x_i-\bar{x}|}{n}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/ZDrGAESsnC.svg"/>


## Variance

* It is based on **squared deviations**
* Not robust to outliers and extreme values
* Formula for population variance:
  <!-- $\sigma^2=\frac{\sum_{i=1}^n(x_i-\bar{\mu})^2)}{N}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/OQuVDFoMbZ.svg"/>
   

* Formula for sample variance:
  <!-- $s^2=\frac{\sum_{i=1}^n(x_i-\bar{x})^2)}{n-1}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/w9ZrK7VAyL.svg"/>

## Standard Deviation

* Same scale as the original data
* Not robust to outliers and extreme values
* Formula population standard deviation:
  <!-- $\sigma=\sqrt{SamplePopulation}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/ag7VVdwHUn.svg"/>
* Formula sample standard deviation:
  <!-- $s=\sqrt{SampleVariance}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/H2twb5ZVFh.svg"/> 

## Median Absolute Deviation

* Robust to outliers
* aka MAD
* Formula:
  <!-- $MedianAbsoluteDeviation=Median(|x_1-m|,|x_2-m|,...,|x_N-m|)$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/nQdNc5ofzL.svg"/>

>*m is the median*


## Range
* Based on sorted/ranked data 
* It's the differentce between the smallest and largest numbers in the data
* Extremly sensitive to ourliers

## Percentiles

* Based on sorted/ranked data
* The *P*th percentile is a value such that at least P percent of the values take on this value or less and at least (100 – P) percent of the values
take on this value or more.
* The **median** is the 50th percentile
* It's similar a **quartile**, but expressed as fractions, i.e.  0.5 quartile = 50th percentile
* Interquartile Range (**IQR**) = 75th percentile - 25th percentile
* For calculating percentiles in large data sets special algorithms can be used, like *Zhang-Wang-2007*
* Formula:

  <!-- $Percentile(P)=(1-w)x_{(j)}+wx_{(j+1)}$ --> <img style="transform: translateY(0.25em);" src="https://raw.githubusercontent.com/irmoralesb/DataScience/master/images/svg/H1SnHDducB.svg"/>
> for some weight w between 0 and 1.

> R function has 9 ways to calculate the quantiles and Python only 1 (linear interpolation)
