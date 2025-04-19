# Update Drivers for your GPU
```
nvidia-smi
``` 
OR
```
Nvidia Control Panel > Help > System Information > Details Driver Installation
```
OR
```
Task Manager > Performance > see listed GPU devices
```

## Linux
```
lspci | grep -i nvidia
```

# Update Drivers

1. Use Nvidia's Manual Driver Search to find the latest drivers for your device.
    * Download and install.

# Install Nvidia Toolkit
1. Install Visual Studio.
    * When prompted, limit the install packages to this subset required by CUDA:
        a. Windows SDK (appropriate version for your OS).
        b. MSVC v[x] - VS 20[XX] C++ x64/x86 build tools (latest version).
        c. .NET Framework 4.8 Targeting Pack.
        d. .NET Framework 4.8 SDK.
        e. C++ CMake tools for Windows.
        f. C++/CLI support for v[X] build tools.
2. Install Nvidia CUDA Toolkit.
    * When prompted, select Custom Installation.
    * Uncheck "Nsight VSE (Visual Studio Edition)".

```
pip install ninja
pip install flash-attn --no-build-isloation
```