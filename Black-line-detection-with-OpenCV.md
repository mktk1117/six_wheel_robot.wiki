In this page, a line detection algorithm is considered.  
The objective is to recognize where is the black line in the image like this.

![src](images/src.jpg)

##1. Extract the black part
###1. Calculate the distance between RGB
First, calculate the distance between RGB because the black color's value of R, B and G seems to be equal.
The distance can be calculated by

![](http://mathurl.com/jormrsw.png)

If this value is small, the pixel is considered to be similar to black.
Then, define the black_ratio as below.

![](http://mathurl.com/j5utl83.png)

###2. Make filtered grayscale picture
Then, first calculate the grayscale value

_grayscale_ = 0.3R + 0.59G + 0.11B

and, calculate the each pixel value with the equation below

_pixel_ = (255 - _grayscale_) x *black_ratio*

### Result
The result of the extracting black part is like below.

![black](images/black.jpg)

##2. Apply sobel filter
Then apply sobel filter to the black image.
The result is like below.

![sobel](images/sobel_filtered.jpg)

##3. Detect the horizon
After applying the sobel filter, we want to use Hough transform to detect the line.  
But, the problem is there are many lines above the horizon line.
So, before applying the hough transform, detecting the horizon line is needed.

To detect, I calculated the variance along the x axis.

Scan from the bottom, and if the variance is higher than a certain threshold, that position can be detected as the horizon line.

The result is like below.

![horizon](images/horizon.jpg)

##4. Apply hough transform
Then the last step is applying Hough transform to the image below the horizon line.
Before applying I binarized the image.

The result is like below.

![blackline_detection](images/blackline_detection.jpg)

## The result

![result](images/result.jpg)