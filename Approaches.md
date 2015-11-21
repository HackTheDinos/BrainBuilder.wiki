From what I've read online, we have a few choices to isolate the brain (feel free to add to this list)

## Possible Approaches 
* Thresholding (Very Naive. Good Benchmark)
* Canny Edge Detection + Morphological "Fill in" (Subject to discontinuous boundaries)
* Sobel Filter + Markers + Watershed Transform (Seems like the best option so far -- without empirical validation)

There are many choices of filters that will pick out edges. Both Sobel and Canny use a convolution kernel which essentially calculates derivatives of gray scale values in the 8 cardinal directions. 

Preprocessing we might want to think about:

* Denoising
* Smoothing with a Gaussian or "Disk Median"
* morphological opening