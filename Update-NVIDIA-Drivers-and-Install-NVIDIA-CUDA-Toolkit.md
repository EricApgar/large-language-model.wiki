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