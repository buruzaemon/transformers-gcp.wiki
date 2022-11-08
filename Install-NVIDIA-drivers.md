## Install NVIDIA drivers in your new Virtual Machine instance

1. If you haven't already done so, go to Compute Engine > VM instances, and start up your virtual machine instance.
2. Open up a new SSH shell. In the shell, you will see the ea

> <code>======================================</code>
> <code>Welcome to the Google Deep Learning VM</code>
> <code>======================================</code>

> Version: common-cu113.m99
> Based on: Debian GNU/Linux 10 (buster) (GNU/Linux 4.19.0-22-cloud-amd64 x86_64\n)

> Resources:
>  * Google Deep Learning Platform StackOverflow: https://stackoverflow.com/questions/tagged/google-dl-platform
>  * Google Cloud Documentation: https://cloud.google.com/deep-learning-vm
>  * Google Group: https://groups.google.com/forum/#!forum/google-dl-platform

> To reinstall Nvidia driver (if needed) run:
> sudo /opt/deeplearning/install-driver.sh
> Linux instance-1 4.19.0-22-cloud-amd64 #1 SMP Debian 4.19.260-1 (2022-09-29) x86_64

> The programs included with the Debian GNU/Linux system are free software;
> the exact distribution terms for each program are described in the
> individual files in /usr/share/doc/*/copyright.

> Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
> permitted by applicable law.
> Last login: Tue Nov  8 02:49:57 2022 from 35.235.241.65
> </code>


        #  lock issues: https://itsfoss.com/could-not-get-lock-error/
	? ps aux | grep -i apt
    1. https://cloud.google.com/compute/docs/gpus/install-drivers-gpu
    2. $ curl https://raw.githubusercontent.com/GoogleCloudPlatform/compute-gpu-installation/main/linux/install_gpu_driver.py --output install_gpu_driver.py
    3. $ sudo python3 install_gpu_driver.py