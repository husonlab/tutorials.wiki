* [Background](#background)
* [Minimum requirements to run full tutorial](#minimum-requirements-to-run-full-tutorial)
* [Installation](#installation)
  * [DIAMOND](#DIAMOND)
    * [By using pre-complied binaries](#DIAMOND)
    * [Install with Conda](#Install-with-Conda)
  * [MEGAN](MEGAN)
* [Tutorial dataset](#tutorial-dataset)
  * [Download data](#download-data)
  * [Data pre-processing](#data-pre-processing)
* [DIAMOND+MEGAN pipeline](#DIAMOND+MEGAN-pipeline)



## Background



## Minimum requirements to run full tutorial

<div align="justify">
Although the DIAMOND+MEGAN pipeline is designed to be platform-independent, for the purpose of this tutorial, we highly recommend utilizing Mac OS X or Linux-based systems for the initial steps of the analysis. This preference is due to the common practice in metagenomic studies where the initial steps are typically carried out on a server environment. Subsequently, the resulting data is further analyzed using a variety of tools such as graphical user-based software, R, Python, and more. By following this approach, you can ensure seamless compatibility and optimal performance throughout the analysis process.<br><br>

If you are utilizing a Windows-based system or laptop, it is recommended to run a Linux emulator for optimal compatibility. One approach is to set up a Virtual Machine with a Linux distribution such as Ubuntu. To accomplish this, you can explore the usage of[VirtualBox](https://www.virtualbox.org/), a widely-used virtualization software. VirtualBox allows you to create and manage virtual machines on your Windows operating system. For more information and to download VirtualBox, please visit their official website at [VirtualBox](https://www.virtualbox.org/). 

Moreover, it's worth mentioning that Ubuntu is also available as [Windows Subsystem for Linux (WSL)](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview). WSL allows you to install a complete Ubuntu terminal environment on your Windows machine, enabling you to seamlessly develop and run cross-platform applications without leaving the Windows environment. Installing WSL is a breeze, whether you opt for PowerShell or the Windows Store app. As of November 2022, WSL is now available as a Windows Store app for both Windows 10 and Windows 11. This means you have multiple convenient options to set up Ubuntu on your Windows system for an enhanced and hassle-free experience.

Please note that the availability of Ubuntu as WSL provides you with flexibility and ease of use, eliminating the need for previous tutorials related to installing WSL as a Windows feature.

So, whether you choose VirtualBox or WSL, integrating Linux into your Windows environment will enable you to seamlessly carry out the DIAMOND+MEGAN pipeline and ensure a smooth and efficient analysis process. </div>

## Installation
### DIAMOND
One can obtain DIAMOND by any of the below mentioned ways:

1. **Official DIAMOND website**: Visit the official DIAMOND website at [https://github.com/bbuchfink/diamond](https://github.com/bbuchfink/diamond) to access the latest version of DIAMOND. You can download the source code and compile it according to the provided instructions.

2. **Package managers**: DIAMOND is available in various package managers, which simplifies the installation process. For example:
   - On Linux, you can use package managers like `apt-get` (for Ubuntu/Debian) or `yum` (for CentOS/RHEL) to install DIAMOND directly from the repositories.
   - On macOS, you can use package managers like Homebrew (`brew`) or MacPorts (`port`) to install DIAMOND.

3. **Bioconda**: Bioconda is a popular package management system for bioinformatics software. You can use it to install DIAMOND by following the instructions provided on the Bioconda website ([https://bioconda.github.io/](https://bioconda.github.io/)).

4. **Docker**: If you prefer working with Docker, you can search for a pre-built DIAMOND Docker image on the Docker Hub ([https://hub.docker.com/](https://hub.docker.com/)) and pull it to your local machine.

Choose the method that best suits your requirements and platform, and you will be able to obtain DIAMOND for your analyses.
---
#### By using pre-complied binaries



