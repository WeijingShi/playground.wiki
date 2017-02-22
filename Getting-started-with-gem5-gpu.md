Official [site](https://gem5-gpu.cs.wisc.edu/wiki/Main_Page) offers a real good Getting [Started page](https://gem5-gpu.cs.wisc.edu/wiki/start).

Here I just want to log some of my experience.

Objective: Running gem5-gpu on Ubuntu without cuda GPU device

1. Install CUDA. 

According the [sheet](https://docs.google.com/spreadsheets/d/1dPpw6M7U71SIo94wOY9axlAA6FCt4_I76NW2foZsfi4/edit#gid=3) provided by gem5-gpu team. So far, only CUDA 3.1 or [3.2](https://developer.nvidia.com/cuda-toolkit-32-downloads) is supported. 

Both  CUDA Toolkit and GPU Computing SDK are needed. You can download them [here](https://developer.nvidia.com/cuda-toolkit-32-downloads). Install both:

    $sudo sh cudatoolkit_3.2.16_linux_64_ubuntu10.04.run
    $sh gpucomputingsdk_3.2.16_linux.run



 