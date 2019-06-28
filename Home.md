## Problem statement:
We want to deblur images degraded by a _linear_ motion blur such as this one:
![blurred lena](https://github.com/TheToadAlly/MotionBlur/blob/master/utils/imgs/blurred_lena.jpg)

Knowing the kernel blur, we can deconvole the algorithm using a classical algorithm such as the Wiener filter (see below). Note the ringing effects, typical of the Wiener filter. In the future, we can replace the Wiener filter by a TV deconvolution, which yields better results.

![deconv lena](https://github.com/TheToadAlly/MotionBlur/blob/master/utils/imgs/deconv_lena.jpg)

## Results:

Here are the results on some randomly samples angles of the rotation kernel:

![results](https://github.com/TheToadAlly/MotionBlur/blob/master/utils/imgs/results.jpg)