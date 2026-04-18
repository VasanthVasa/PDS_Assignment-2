# Assignment 2 - Q2 Findings Report

## a) Glucose - Sample (n=25) vs Population

The population mean Glucose is 120.89 while the sample mean is 116.64, a difference of 4.25 units.
This gap exists because a small sample of only 25 observations cannot fully represent the entire
population of 768 patients. Similarly, the population maximum Glucose is 199 while the sample
maximum is only 183, meaning the sample missed the extreme high values present in the population.
This shows that small samples tend to underestimate both the average and the range of the population.

## b) BMI - 98th Percentile

The population 98th percentile of BMI is 47.53 while the sample 98th percentile is 40.25,
a notable difference of 7.28 units. This large gap is again due to the small sample size of 25.
Percentiles at the extremes (like 98th) are highly sensitive to sample size because they depend
on the tail of the distribution. With only 25 observations, the sample is very unlikely to capture
the extreme high BMI values that exist in the full population of 768 patients. This highlights
the limitation of using small samples for estimating extreme percentiles.

## c) BloodPressure - Bootstrap (500 samples, n=150)

The bootstrap average mean (69.18) is nearly identical to the population mean (69.11), with a
difference of only 0.07. This confirms that bootstrap resampling is a very reliable method for
estimating the population mean. The bootstrap average standard deviation (19.07) is also very
close to the population standard deviation (19.36), with a small difference of 0.29, showing
that bootstrap captures population variability well. The bootstrap average median (71.50) is
slightly below the population median (72.00), a minor difference of 0.50 which is expected
with discrete integer data. Overall, bootstrap resampling with 500 samples of size 150
produces statistics that closely mirror the true population values, demonstrating that
larger sample sizes and repeated resampling significantly reduce estimation error compared
to a single small sample of 25 used in parts a and b.
