## Install NVIDIA drivers in your new Virtual Machine instance

1. If you haven't already done so, go to Compute Engine > VM instances, and start up your virtual machine instance.
2. Open up a new SSH shell. In the shell, you will see the following message:

<pre>
======================================
Welcome to the Google Deep Learning VM
======================================

Version: common-cu113.m99
Based on: Debian GNU/Linux 10 (buster) (GNU/Linux 4.19.0-22-cloud-amd64 x86_64\n)

Resources:
 * Google Deep Learning Platform StackOverflow: https://stackoverflow.com/questions/tagged/google-dl-platform
 * Google Cloud Documentation: https://cloud.google.com/deep-learning-vm
 * Google Group: https://groups.google.com/forum/#!forum/google-dl-platform

To reinstall Nvidia driver (if needed) run:
sudo /opt/deeplearning/install-driver.sh
Linux instance-1 4.19.0-22-cloud-amd64 #1 SMP Debian 4.19.260-1 (2022-09-29) x86_64
...
</pre>

3. BEFORE ANY FURTHER ACTIONS, please check to see if anything / any other user has got a lock on `apt`.

    ps aux | grep -i apt

The NVIDIA driver install appears to wait for any such `apt` locks to be released, but I have found that if, say root user is doing some automatically scheduled update using `apt` when you are trying to install the NVIDIA driver, the whole installation will likely fail. Please see this blogpost, [How to Fix ‘E: Could not get lock /var/lib/dpkg/lock’ Error in Ubuntu Linux](https://itsfoss.com/could-not-get-lock-error/).

        #  lock issues: 
	? 
    1. https://cloud.google.com/compute/docs/gpus/install-drivers-gpu
    2. $ curl https://raw.githubusercontent.com/GoogleCloudPlatform/compute-gpu-installation/main/linux/install_gpu_driver.py --output install_gpu_driver.py
    3. $ sudo python3 install_gpu_driver.py