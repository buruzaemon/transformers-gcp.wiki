## Install NVIDIA drivers in your new Virtual Machine instance
        #  lock issues: https://itsfoss.com/could-not-get-lock-error/
	? ps aux | grep -i apt
    1. https://cloud.google.com/compute/docs/gpus/install-drivers-gpu
    2. $ curl https://raw.githubusercontent.com/GoogleCloudPlatform/compute-gpu-installation/main/linux/install_gpu_driver.py --output install_gpu_driver.py
    3. $ sudo python3 install_gpu_driver.py