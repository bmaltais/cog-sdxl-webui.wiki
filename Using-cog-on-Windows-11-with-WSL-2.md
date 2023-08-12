- [0. Prerequisites](#0-prerequisites)
- [1. Install the GPU driver](#1-install-the-gpu-driver)
- [2. Install WSL 2](#2-Install-WSL-2)
- [3. Configure CUDA WSL-Ubuntu Toolkit](#3-configure-cuda-wsl-ubuntu-toolkit)
- [4. Install Docker](#4-install-docker)
- [5. Install `cog` and pull an image](#5-install-cog-and-pull-an-image)


Running cog on Windows is now possible thanks to WSL 2. Follow this guide to enable WSL 2 and GPU passthrough on Windows 11.

## 0. Prerequisites

Before beginning installation, make sure you have:

- Windows 11.
- NVIDIA GPU.
  - RTX 2000/3000 series
  - Kesler/Tesla/Volta/Ampere series
  - Other configurations are not guaranteed to work.

## 1. Install the GPU driver

Per NVIDIA, the first order of business is to install the latest Game Ready drivers for you NVIDIA GPU.

<https://www.nvidia.com/download/index.aspx>

I have an NVIDIA RTX 3090, so filled out the form as such:

![Alt text of the image](https://raw.githubusercontent.com/bmaltais/cog-sdxl-webui/main/images/Screenshot%202023-08-12%20063805.png)

Click "search", and follow the dialogue to download and install the driver.

Restart your computer once the driver has finished installation.


## 2. Install WSL 2

Open a terminal window and type:

```
wsl --install
```
You may need to reboot as part of the installation process.

Ubuntu 22.04 will be installed.

Enter the desired username and password.

![image](https://raw.githubusercontent.com/bmaltais/cog-sdxl-webui/main/images/Screenshot%202023-08-12%20064417.png)

Once WSL 2 is installed and running proceed with the next steps.

Make sure you are running Ubuntu 22.04.2 LTS. Open the Microsoft Store and search for ubuntu:

![image](https://raw.githubusercontent.com/bmaltais/cog-sdxl-webui/main/images/Screenshot%202023-08-12%20070210.png)

If not already installed, install it. If already installed, congratulation. Open it.

![image](https://raw.githubusercontent.com/bmaltais/cog-sdxl-webui/main/images/Screenshot%202023-08-12%20070444.png)

## 3. Configure CUDA WSL-Ubuntu Toolkit

By default, a shimmed version of the CUDA tooling is provided by your Windows GPU drivers.

Important: you should _never_ use instructions for installing CUDA-toolkit in a generic linux fashion. in WSL 2, you _always_ want to use the provided `CUDA Toolkit using WSL-Ubuntu Package`.

First, open the new WSL 2 Ubuntu in the Windows terminal application:

![image](https://raw.githubusercontent.com/bmaltais/cog-sdxl-webui/main/images/Screenshot%202023-08-12%20065103.png)

This should drop you into your running linux VM. Now you can run the following bash commands to install the correct version of cuda-toolkit for WSL-Ubuntu. Note that the version of CUDA used below may not be the version of CUDA your GPU supports. You can look at the available cuda toolkit versions available at: https://developer.nvidia.com/cuda-toolkit-archive

I suggest installing 11.8.0 from here: https://developer.nvidia.com/cuda-11-8-0-download-archive?target_os=Linux&target_arch=x86_64&Distribution=WSL-Ubuntu&target_version=2.0&target_type=deb_local

```sh
wget https://developer.download.nvidia.com/compute/cuda/repos/wsl-ubuntu/x86_64/cuda-wsl-ubuntu.pin
sudo mv cuda-wsl-ubuntu.pin /etc/apt/preferences.d/cuda-repository-pin-600
wget https://developer.download.nvidia.com/compute/cuda/11.8.0/local_installers/cuda-repo-wsl-ubuntu-11-8-local_11.8.0-1_amd64.deb
sudo dpkg -i cuda-repo-wsl-ubuntu-11-8-local_11.8.0-1_amd64.deb
sudo cp /var/cuda-repo-wsl-ubuntu-11-8-local/cuda-*-keyring.gpg /usr/share/keyrings/
sudo apt-get update
sudo apt-get -y install cuda
```

## 4. Install Docker

Download and install [Docker Desktop for Windows](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe). It has WSL 2 support built in by default.

Once installed, run `Docker Desktop`, you can ignore the first-run tutorial. Go to **Settings → General** and ensure **Use the WSL 2 based engine** has a checkmark next to it. Click **Apply & Restart**.

!["Use the WSL 2 based engine" is checked in this interface](images/Screenshot%202023-08-12%20065938.png)

Reboot your computer one more time.

## 5. Setup WSL 2 docker and Install `cog` and pull an image

Open the new WSL 2 Ubuntu in the Windows terminal application.

Run:

```bash
sudo usermod -aG docker $USER
wsl.exe --shutdown
```

This will shutdown WSL2 and will force a restart. This is all good. Once WSL 2 restart (you may need to hit the enter key inside the Terminal window) type:

```bash
docker ps
```

You should see something like `CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES`

If not, troubleshoot untilrunning the command gives the output above.

Download and install `cog` inside the VM:

```bash
sudo curl -o /usr/local/bin/cog -L https://github.com/replicate/cog/releases/latest/download/cog_`uname -s`_`uname -m`
sudo chmod +x /usr/local/bin/cog
```

Make sure it's available by typing:

```bash
which cog # should output /usr/local/bin/cog
cog --version # should output the cog version number.
```
