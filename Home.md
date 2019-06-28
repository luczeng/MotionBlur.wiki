## Problem statement:
We want to deblur images degraded by motion blur:
![blurred lena](https://github.com/TheToadAlly/MotionBlur/blob/master/utils/imgs/blurred_lena.jpg)

Knowing the kernel blur, we can deconvole the algorithm using a classical algorithm such as the Wiener filter:

![deconv lena](https://github.com/TheToadAlly/MotionBlur/blob/master/utils/imgs/deconv_lena.jpg)

## Results:

Here are the results on some randomly samples angles of the rotation kernel:

![results](https://github.com/TheToadAlly/MotionBlur/blob/master/utils/imgs/results.jpg)