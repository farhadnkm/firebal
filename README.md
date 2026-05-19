# FIREBAL

This repository contains test data and tutorial for testing FIREBAL web application.

## Input Files

In the file tab, click on the "image tiff" button to open a file browser window, or drag and drop your TIFF file on the button

If you have a PSF tiff file, you can optionally do the same using the "PSF tiff" button.

In the "Stack layout" section, choose the right axis order. 

If leaving as default TZCYX, the program will choose one of the axis orders below:

* If the input array is 2-dimensional, the order will be assumed YX.
* If the input array is 3-dimensional, the order will be assumed ZYX.
* If the input array is 4-dimensional, the order will be assumed ZCYX.
* If the input array is 5-dimensional, the order will be assumed TZCYX.

## PSF

If the PSF input file is left empty, it can be generated in the PSF tab.

Choose imaging modality (widefield or confocal), then assign pixel size and z-steps, and finally assign the PSF size. For performance considerations, choose the PSF size to be the same or smaller than the image size.

Choose PSF normalization to the maximum.

Input microscope parameters: Numerical aperture (NA), excitation (for confocal only) and emission wavelengths, aperture size (confocal only), and immersion medium refractive index.

## Algorithm

Margin determines the number of pixels to blend between tiles when tiled reconstruction is selected.

Pad determines the number of pixels to pad around the image.

In this section, you can adjust reconstruction parameters, maximum iteration counts, the Wiener parameter $\Delta$, the background regularization parameter $\alpha$, and the Wiener adaptation parameter $\gamma$. 

Adjust the upsample rate for upsampling and high-resolution reconstruction. 1.0 means the output has the same size as the input. 2.0 means the output has double the size of the input.

## Execution

click on "submit job" botton. This places your job in a queue. Once a worker on the server is available, your data will be uploaded, and the task will be executed. You will receive the result to download in the left panel at the top.
