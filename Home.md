This project implemented many functions from the [Scikit-Image](https://scikit-image.org/) python module, also known as Skimage, developed for different types of image processing techniques. This project implemented two types of these techniques, transformations and filtering. 
#### What was used:
Here is an original image that will be transformed and filtered to demonstrate the purpose of using them. 
  * ![Neuron Image](https://github.com/dsp-uga/team-hopper-p3/blob/master/images/img.png)
  * Transformations:
    * **Mean centering** the pixels to control the range of pixel values of the image by taking the mean and subtracting each pixel. This was to bring out similarly colored sections of the image, ideally the neurons. 
    * These next two are implemented in the sup-package [exposure](http://scikit-image.org/docs/stable/api/skimage.exposure.html):
      * **Histogram Equalization**: Takes an image and adjust it's intensities dependent on the image's histogram to improve the contrast by bringing emphasis on the darker areas. 
      * ![Histogram Equalization Image](https://github.com/dsp-uga/team-hopper-p3/blob/master/images/hist_img.png)
      * **Adaptive Histogram Equalization**: Is similar to Histogram Equalization such that it also adjust the image's intensities, but it adjust them according to the many histograms. This allows for local areas of the image to be adjusted according to the intensities around it. 
      * ![Histogram Equalization Image](https://github.com/dsp-uga/team-hopper-p3/blob/master/images/adapthist_img.png)
  * [Filters](http://scikit-image.org/docs/stable/api/skimage.filters.html):
    * **Gaussian**: A noise reducing filter that returns an image based on the gaussian function
    * **Median**: Also a noise reducing by returning the median of the image
      * ![Histogram Equalization Image](https://github.com/dsp-uga/team-hopper-p3/blob/master/images/median_img.png)

#### Why use it? 
The goal of preprocessing is to help bring out the important features, in this case the neurons, to make it easier for the model to predict the correct regions. The transformations that were used were used to bring out similarly shaded regions and or increase the contrast by adjusting the intensities. With doing this, you will notice that it brings out areas of the image which are not relevant. The added noise to the image could affect the model's performance, thus the use of the noise reducing filters. The image below was first fed into the histogram equalization function and then the median filter function to reduce some of the noise provided by the transformations. 

![Histogram Equalization Image](https://github.com/dsp-uga/team-hopper-p3/blob/master/images/hist_median_img.png)
#### Using preprocessing in the program
There are 3 command line arguments we implemented that deal with preprocessing: preprocess, transform, and filter. 
  1. The `preprocess` argument is a boolean to tell the program if this run will contain preprocessing. 
  2. The `transform` argument takes a string that signals which transformation to apply to the images before running it through the UNet and NMF. 
     - `mean`: Apply mean centering to each image
     - `hist`: Apply histogram equalization to each image 
     - `adapthist`: Apply adaptive histogram equalization to each image
     - `mean_hist`: Apply mean centering and then histogram equalization
     - `mean_adapthist`: Apply mean centering and then adaptive histogram equalization
  3. The `filter` parameter takes a string to signal which filter to apply 
     - `gaus`: Apply the gaussian filter to the images
     - `median`: Apply the median filter to the images