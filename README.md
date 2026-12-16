# ECG Hypothesis Testing

This work has been done as a part of the Wireless Sensor Networks course at my university.

ECG (electrocardiogram) data (LL-LA or left leg - left arm) for four human subjects in the form of CSV files is provided while sitting and walking.

## Purpose

The purpose of this project is to determine:

    1.​ Whether there is a significant difference in cardiac activities when subjects engage in
    different physical activities.
    
    2.​ Whether correlation can be established between electrocardiogram measurements
    and inertial measurements, i.e., the linear and angular acceleration the body
    undergoes.
    
    3.​ Whether the change in cardiac exertion is comparable between subjects.
    
## Workflow

1. Bandpass filter the ECG data with the following cut-off frequencies: 0.5 Hz and 80 Hz.
2. Normalise all the data using min-max normalization:
    y = (x - min(x))/(max(x) - min(x)
3. Segment (1000 samples per segment) the raw data using overlapping windows. An overlapping coefficient of 0.4 is used.
4. Establish a matrix for each time series by putting the segments together.
5. Collapse the matrices row-wise by taking the mean and variance of all the rows for each column.
6. Compare the histograms for the means and variances of the different activities for each person.
7. Using Welch t-distribution and hypothesis testing, compare the means and variances of sitting vs walking for each subject.
8. Apply hypothesis testing to determine whether the mean of walking is significantly different from the mean of sitting for each person.
