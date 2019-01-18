Welcome to the clij-custom-convolution-plugin wiki!

Notes on usage:

The Custom Convolution and Richardson Lucy Deconvolution here here use real space convolution, not the now standard FFT and multiplication in frequency space trick, used to accelerate convolution on CPU and also now sometimes GPU. 
That trick works because real space convolution is very memory and compute expensive: You have to have as many memory addresses as the image size multiplied by the kernel size, if you do it all in one go on a GPU. Doing it in series on a single or few CPUs, it takes that many multiplication operations. As images and convolution kernels get bigger this quickly spirals way out of control. So the FFT method reduces the complexity to a single multiplication operation between each pixel in the FT of the image and kernel. Then back transform it and we have the result. So long as the expensive FFT is faster than the real space convolution, the FFT method is faster. For large images and kernals this has always historically been the case, even with modern computers. 
However, if you had a GPU with terabytes of RAM, and many thousands of parallel compute units, the real space convolution could be faster then the FFT trick, even for reasonably large sized images as we get in biology. 
Right now this implementation can handle 2D images and small 3D image sizes with small kernels before you hit the memory limit of the GPU.    
Perhaps there is a clever way around this limitation? 
