On Mi-laptop, Ubuntu16.04(64bit), GTX1060(notebook)

## How to install Nvidia driver?
- First, pick up the corresponding version of driver file(.run) from the [official webpage](https://www.nvidia.com/Download/index.aspx?lang=en-us). For me it's 430.14.
- Switch to tty1.
- $ sudo apt-get purge nvidia* <p> 
  (for .run installed driver) $ sudo sh ./xxx.run --uninstall
- $ sudo service lightdm stop
- (optional maybe) $ sudo init 3
- $ sudo sh ./xxx.run -no-x-check -no-nouveau-check -no-opengl-files<p>
  (ignore the first warning page by clicking Yes, and choose No for the X configuration modification question.)
- $ sudo service lightdm start
- reboot
- $ nvidia-smi

## How to set up docker?
Follow the [official instructions](https://docs.docker.com).

## How to install nvidia-docker?
Follow the [official instructions](https://github.com/NVIDIA/nvidia-docker) 

## Tensorflow dockers
[tensorflow dockers](https://hub.docker.com/r/tensorflow/tensorflow)
