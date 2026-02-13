Updating the drivers to use your GPU for LLM use.

# Update the NVIDIA drivers for Linux Mint

### Check system OS details:
```
cat /etc/os-release | sed -n '1,6p'
```

Output:
```
NAME="Linux Mint"
VERSION="22.1 (Xia)"
ID=linuxmint
ID_LIKE="ubuntu debian"
PRETTY_NAME="Linux Mint 22.1"
VERSION_ID="22.1"
```

### See current NVIDIA drivers
```
nvidia-smi
```

### Get the recommended driver
```
sudo apt update
sudo apt install -y ubuntu-drivers-common
```

Show the recommended driver version if interested
```
ubuntu-drivers devices
```

### Install exactly what it recommends (or auto)
```
sudo ubuntu-drivers autoinstall
```

### Ensure kernel bits for DKMS module builds
```
sudo apt install -y dkms linux-headers-$(uname -r)
```

### Reboot to load the kernel module
```
sudo reboot
```

If you don't reboot and try to run ```nvidia-smi``` you'll probably get a version mismatch.

### Confirm drivers updated
```
nvidia-smi
```

# Install NVIDIA CUDA Toolkit

### Delete old versions of the CUDA Toolkit and clean up the purged packages
```
sudo apt purge -y nvidia-cuda-toolkit nvidia-cuda-toolkit-doc
sudo apt autoremove -y
```

### Find out which version of Ubuntu your Linux Mint OS corresponds to
```
grep -E 'UBUNTU_CODENAME|NAME=|VERSION=' /etc/os-release
```

Look up the ```UBUNTU_CODENAME``` online to find out which version of Ubuntu this is.

### Navigate to the proper keyring file to download
See all files here: [NVIDIA Downloads](https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/)

I think there should be just one "cuda-keyring..." file.

#### Side Note:
*Why cuda-keyring_1.1-1_all.deb?*

ChatGPT:  
"NVIDIA’s official install guide says: for network repo installation, first install cuda-keyring, then apt update, then install cuda-toolkit. That keyring package adds NVIDIA’s GPG key and apt source; you don’t hand-pick dozens of .deb files from that directory. 
[NVIDIA Docs](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/)

You can also see cuda-keyring_1.1-1_all.deb in the Ubuntu 24.04 repo index itself (it’s tiny—just the key and repo metadata)."

### Download and install the keyring file
```
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update

sudo apt install -y cuda-toolkit-13-0
```

### Update system to point to NVCC
```
sudo update-alternatives --install /usr/local/cuda cuda /usr/local/cuda-13.0 130
sudo update-alternatives --config cuda
```

### Add CUDA to the path
```
echo 'export PATH=/usr/local/cuda/bin:$PATH' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc
source ~/.bashrc
```

### Confirm install successful
```
nvcc --version
```