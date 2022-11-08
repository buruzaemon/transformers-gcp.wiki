## Create a new VM instance

1. Go to Compute Engine > VM Instance
2. Click the Create Instance button
3. Enter appropriate values for
   * Name
   * Labels
   * Region ... us-central1 (Iowa), because it is energy efficient?
   * Zone ... us-central1-a, because this Zone is in us-central1?
   * Machine configuration: GPU
      * GPU type: NVIDIA Tesla T4
      * Number of GPUs: 1
   * Machine type: n1-standard-8 (8 vCPU, 30 GB memory); 30 GB for whisper!
   * Boot disk
      * In order to install the NVIDIA CUDA, click CHANGE to switch boot disk to 
         1. Operating System: Deep Learning on Linux
         2. Version: Debian 10 based Deep Learning VM (with Intel MK) M99; Base CUDA 11.3, Deep Learning VM with CUDA 11.3 preinstalled
         3. Boot disk type: Balanced persistent disk
         4. Size (GB): let's raise size to 100 GB
   * Firewall
     * Allow HTTP traffic
     * Allow HTTPS traffic
4. Click the CREATE button

## Install NVIDIA drivers
        #  lock issues: https://itsfoss.com/could-not-get-lock-error/
	? ps aux | grep -i apt
    1. https://cloud.google.com/compute/docs/gpus/install-drivers-gpu
    2. $ curl https://raw.githubusercontent.com/GoogleCloudPlatform/compute-gpu-installation/main/linux/install_gpu_driver.py --output install_gpu_driver.py
    3. $ sudo python3 install_gpu_driver.py
