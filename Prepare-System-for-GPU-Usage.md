# This Page is Obsolete

To enable a smooth running of the LLM on your device, be sure to update the GPU drivers before installing the appropriate version of CUDA required by the LLM. This page is for Nvidia drivers but the process should be similar for any other GPU maker.

# Update Nvidia Drivers

## Check the Current Driver Version
On your device: 
```
Nvidia Control Panel > Help > System Information
```
See "Driver Version" under Details after selecting the appropriate device.

## Compare to Most Recent Version
Go to the [Nvidia Drivers](https://www.nvidia.com/en-us/drivers/) page and enter in your device information to see if there is a more recent version of driver.

## Download and Install
If you are out of date, download and install the most recent version.

## Check Installation
Check that the drivers have updated by running:
```
nvidia-smi
```
or by navigating to the control panel as previously mentioned.

# Install Nvidia Toolkit

[Nvidia Toolkit](https://developer.nvidia.com/cuda-toolkit)