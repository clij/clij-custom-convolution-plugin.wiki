Welcome to the clij-custom-convolution-plugin wiki!

Notes on usage:
---------------------------
Please be aware: this isn't going to work well (yet) with larger source and especially large kernel images, only smaller ones.
The limit depends on your GPU and the driver timeout registry settings (see below).

Crashes:
----------------------------
see https://github.com/clij/clij#troubleshooting
If it crashes on windows 10 with an openCL error or errors in the imageJ console window,
it is probably because you are using a large source image and/or most likely a large convolution kernel image:
The default timeout setting for the openCL driver for your (nvidia) graphics card / GPU is too short, 
and the job is interrupted to avoid having your computer appear to hang up. 
This timeout can be set to larger values in the windows 10 registry, by editing or creating 2 key values
See above link.  
We didn't see this issue yet with integrated graphics on eg. laptops with modern intel processors with the GPU on the same chip. 


Speed:
-------------------------------
For a 400x400x25 source image (a reasonable, common size in microscopy) and a 128x128x64 convolution kernel (very large), the computation can be made to work, uses about 1 GB GPU memory, but takes tens of min for only a few iterations. This is not practical. For 2D images and kernels, and smaller 3D images and especially kernels, its ok, and tens of iterations can be run in seconds to minutes, depending on the power of the GPU used. 

The Custom Convolution and Richardson Lucy Deconvolution here use real space convolution, not the now standard "FFT then multiplication in frequency space" trick, used to accelerate (de)convolution on CPU and also now sometimes also GPU.

Real space convolution is both very memory and very compute expensive. The trick of doing the convolution as a multiplication in frequency space works because the FFT method only needs to do a single multiplication for directly corresponding pixels in the FFTs of the input and kernel images, not all the possible input image vs. kernel pixel combinations as in real space.

Memory:
-------------------------------
Whatever way you do it, for an "out of place" convolution, you need at least as much memory as the twice image size (input and output images) plus the convolution kernel image size. GPUs still don't often have as much memory as the main system RAM, so larger images and kernels become problematic in a real space GPU method. For GPUs with access to many GB of fast memory, this isn't the current bottleneck in most cases. 

Compute:
--------------------------------
The FFT method reduces the complexity to a single multiplication operation between each pixel in the FT of the image and kernel. So this is good on a CPU with access to large RAM, so long as the FFT operation is fast. The FFT method reduces the complexity in operations and memory accesses to a multiplication operation between each corresponding pixel in the transformed image and the transformed kernel.
When doing a real space "out of place" convolution in series on a single or few CPUs, it takes as many multiplication operations and memory accesses as there are total combinations of input and kernel pixel locations - much more complex than in the FFT method. Multi-threading on a modern multi-core CPU will make a real space "out of place" convolution a few times more efficient, but on a GPU with enough compute cores, it could be more efficient than the FFT method, but it would a need huge number of compute cores. In 2019, the sizes of biological 3D images commonly acquired on modern microscopes, are too large for the real space "out of place" convolution on a GPU in terms of the number of cores being able to do it in a single chunk all at once. For small images and kernels, its all good. Maybe there is a clever way around this limitation?

Compute-memory bandwidth:
-------------------------------------------
All the above is complicated by the fact that as well as the potential memory limitation, there is also a memory to compute bandwidth (transfer speed) bottleneck and other overheads. The speed of data transfer between the GPU and the rest of the system is very dependent on the performance of the GPU and it's components: A laptop with integrated GPU on the motherboard's chip is likely to be weak compared to a powerful GPU card in a workstation that has more memory, more cores and higher bandwidth. Things might take a long time, and the driver/OS might timeout to prevent the computer becoming unresponsive (see above).
