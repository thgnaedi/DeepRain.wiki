## General conditions
The radar data given from [DWD](ftp-cdc.dwd.de) can be downloaded and extracted with our [Crawler](https://github.com/thgnaedi/DeepRain/tree/master/DWD_Crawler). 
The downloaded radar data contains precipitation with a step size of **0.01**.
This Information should be converted and stored as PNG. An 8-bit gray scale image is calculated for this. All data must therefore be converted into numbers between 0 and 255.

### Solution 1)

The original idea was to scale all Values between 0 and max.rainfall into the values 0-255. The rainfall distribution is right-skewed, so the most data points are close to 0, and only a few points resulting into big numbers. The result was only a black image, which was due to the very high and rarely occurring heavy rain fields. Maybe also incorrect measurements lead to incorrect maximum values. 
Here the first mistake was done. By converting all data points of the distribution with a linear transformation most of the data points will fall into the first bin (value = 0). A lot of information is lost here. To increase the gray values of the rainfall in the images we multiplied all values with a factor (4 turned out to be good). This results in the second mistake. By just scaling the values **after** binning was done, we just dispersed the distribution and created empty bins in between. Additionally some points getting bigger than the maximum value of 255. So again we lost information. Even with this calculations we could reach promising results.
To increase the information in the images a better transformation has to be used...

### Solution 2) Linear transformation with clipping.

First of all we had to analyze the distribution. 92% of all data points have the value 0.0. To get an easier insight into the rest of the distribution this bin is simply removed. The resulting distribution. The following table shows a rough section of the distribution (Juli 2017):
| value (rainfall) | quantile | containing data points | total data points |
|---|---|---|---|
|  0.01 | 13.34%  |  56 M | 421 M |
|  0.03 | 29.97%  | 126 M | 421 M |
|  0.05 | 40.75%  | 171 M | 421 M |
|  0.08 | 51.09%  | 215 M | 421 M |
|  0.12 | 62.11%  | 261 M | 421 M |
|  0.19 | 72.54%  | 305 M | 421 M |
|  0.29 | 82.07%  | 345 M | 421 M |
|  0.52 | 92.09%  | 388 M | 421 M |
|  0.64 | 95.03%  | 400 M | 421 M |
|  1.29 | 99.00%  | 417 M | 421 M |

Most of the data points are below a value of 1.3, so clipping all values to 1.3 and scale them into values between 0 and 255 looks like a good solution. In case that the resolution of the original data is just in steps of 0.01, we would have many empty bins. To fill all bins we could simply just multiply each value by 10 and get values between 0 and WhatEver, those values have to be clipped to 255 to fit in our 8 bit images. now we can map all values between 0.00 and 2.55 without any loss of any information. Those values are 99.75% of all values in the Data of Juli 2017. That means only 0.25% of all data points are clipped to the maximum value of 255. This problem could be solved in further steps by changing the linear transformation to something non-linear with lower resolution for higher values.
The results of this linear transformation can be seen in the images below.

Solution 1:           |  Solution 2:
:-------------------------:|:-------------------------:
![Image_old_transformation](https://github.com/thgnaedi/DeepRain/blob/master/Examples/scaled_1707251910.png)  |  ![Image_linear_transformation](https://github.com/thgnaedi/DeepRain/blob/master/Docs/DWDtoPNG/scaled_1707251910_LinearWithClipping.png)


The increase of details can be seen directly, especially in the lower right corner. Hopefully this will increase the performance of the precipitation prediction by our U-Net.

### Solution 3) Non-linear transformation

Not implemented Yet 