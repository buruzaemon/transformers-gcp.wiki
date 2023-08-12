## Create a new VM instance

1. Go to Compute Engine > VM Instance
2. Click the Create Instance button
3. Enter appropriate values for
   * Name
   * Labels
   * Region ... us-east1 (South Carolina), because it has V100s available
   * Zone ... us-east1-c 
   * Machine configuration: GPU
      * GPU type: NVIDIA V100
      * Number of GPUs: 1
   * Machine type: n1-highmem-8 (8 vCPU, 52 GB memory)
   * Boot disk
      * In order to install the NVIDIA CUDA, click CHANGE to switch boot disk to 
         1. Operating System: Deep Learning on Linux
         2. Version: Deep Learning VM with CUDA 11.3 M110 (Debian 10, Python 3.7 with CUDA 11.3 preinstalled)
         3. Boot disk type: Balanced persistent disk
         4. Size (GB): let's raise size to 245 GB (under the maximum 500GB limit)
   * Firewall
     * Allow HTTP traffic
     * Allow HTTPS traffic
4. Click the CREATE button


NOTE that you might want to create another virtual machine instance in a completely different region and timezone, just in case. For example, a 2nd VM might be in region asia-east1 (Taiwan), zone asia-east1-c if you want to continue using a V100 GPU.
