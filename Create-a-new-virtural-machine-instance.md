1. Create a new VM instance
    1. Go to Compute Engine > VM Instance
    2. Click the Create Instance button
    3. Name?
    4. Labels? dunno
    5. Region: us-central1 (Iowa) … energy efficient?
    6. Zone: us-central1-a
    7. Machine configuration: GPU
        1. GPU type: NVIDIA Tesla T4
        2. Number of GPUs: 1
    8. Machine type: n1-standard-8 (8 vCPU, 30 GB memory); 30 GB for whisper!
    9. Boot disk
        1. In order to have the NVIDAI CUDA stack installed for us, click CHANGE to switch boot disk to 
            1. Operating System: Deep Learning on Linux
            2. Version: Debian 10 based Deep Learning VM (with Intel MK) M99; Base CUDA 11.3, Deep Learning VM with CUDA 11.3 preinstalled
            3. Boot disk type: Balanced persistent disk
            4. Size (GB): 100
    10. Firewall:
        1. Allow HTTP traffic
        2. Allow HTTPS traffic
    11. Click the CREATE button!
2. Install NVIDIA drivers
        #  lock issues: https://itsfoss.com/could-not-get-lock-error/
	? ps aux | grep -i apt
    1. https://cloud.google.com/compute/docs/gpus/install-drivers-gpu
    2. $ curl https://raw.githubusercontent.com/GoogleCloudPlatform/compute-gpu-installation/main/linux/install_gpu_driver.py --output install_gpu_driver.py
    3. $ sudo python3 install_gpu_driver.py
