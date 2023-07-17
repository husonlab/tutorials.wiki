* [Background](#background)
* [Minimum requirements to run full tutorial](#minimum-requirements-to-run-full-tutorial)
* [Installation](#installation)
  * [DIAMOND](#DIAMOND)
    * [By downloading pre-complied binaries](#DIAMOND)
    * [Install with Conda](#Install-with-Conda)
  * [MEGAN](MEGAN)
* [Tutorial dataset](#tutorial-dataset)
  * [Download data](#download-data)
  * [Data pre-processing](#data-pre-processing)
* [DIAMOND+MEGAN pipeline](#DIAMOND+MEGAN-pipeline)
  * [DIAMOND step](#DIAMOND-step)
    * [Index generation](#Index-generation)
    * [Files alignment](#Files-alignment)
  * [MEGAN step](#MEGAN-step)
    * [meganization](#meganization)
* [MEGAN interactive analysis](#MEGAN-interactive-analysis)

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
One can download and install DIAMOND as follows:

#### Install with Conda
If [CONDA](https://docs.conda.io/en/latest/)  installed on your system or virtual environment, you can easily install DIAMOND by using the following command:

```
conda create -n diamond -c conda-forge -c bioconda diamond=2.1.7
conda activate diamond
```
This command will fetch and install DIAMOND from the Bioconda channel, which provides a collection of bioinformatics software packages.

#### Install a pre-complied executable

A Linux binary can be downloaded as follows:
```
wget http://github.com/bbuchfink/diamond/releases/download/v2.1.7/diamond-linux64.tar.gz
tar xzf diamond-linux64.tar.gz
```

After installing DIAMOND, you can verify the installation by running the following command:

If you installed DIAMOND using Conda, use the following command:
```
conda activate diamond
diamond help
```

For binaries based installation:
```
./diamond help
```

Both commands will display the help information for DIAMOND, confirming that the installation was successful.

For additional installation methods and options, please see the [DIAMOND installation wiki page](https://github.com/bbuchfink/diamond/wiki/2.-Installation). 


### MEGAN
MEGAN is written in Java and contains its own Java runtime environment
(so a separate installation of Java is either required nor useful).

MEGAN is installed using an installer program that can be download from [MEGAN6 Download Page](https://software-ab.cs.uni-tuebingen.de/download/megan6/welcome.html)

MEGAN is available in two editions: In this tutorial we will use the open source Community Edition.
There is also a more feature-rich and better-supported Ultimate Edition that is built upon the Community Edition and
is licensed by Computomics GmbH.


Please select and use the installer that is appropriate for your system:
```
MEGAN_Community_unix_6_24_23.sh - Linux 
MEGAN_Community_macos_6_24_23.dmg - MacOS
MEGAN_Community_windows-x64_6_24_23.exe - Window
```

This tutorial is specifically designed with Linux or Mac OS X-based systems in mind. To complete the installation process, follow these steps:

For **Linux**-based systems, open your terminal and paste the command provided below.
```
wget https://software-ab.cs.uni-tuebingen.de/download/megan6/MEGAN_Community_unix_6_24_23.sh
chmod +x MEGAN_Community_unix_6_24_23.sh
./MEGAN_Community_unix_6_24_23.sh
```
This will open the installer dialog, and then follow the required steps to install MEGAN6.

For **Mac OS X**-based systems, download the installer file with the extension ```.dmg.``` Double-click on the downloaded file to open the installer dialog, and then follow the required steps to install MEGAN6. This will install MEGAN in your Applications folder.

The installer will ask you how much memory to allow MEGAN to use. The more you allow, the faster the program will run. Ideally, allow 16G, but 8G should also work ok. For smaller values, the program might become unresponsive when faced with large data files.

## Tutorial dataset

To begin with: 

### Download data
The tutorial data is available here: https://software-ab.cs.uni-tuebingen.de/download/megan6/tutorial/tutorial.zip
You can download it in a terminal window like this:

```
wget https://software-ab.cs.uni-tuebingen.de/download/megan6/tutorial/tutorial.zip
```

The provided command will download the file named ```tutorial.zip```. To extract the contents of this file, you can use the following command:

```
unzip  tutorial.zip
```
After extracting the "tutorial.zip" file, you will find a folder named ```ISMB-tutorial/```. This folder contains the following subdirectories:

1. ```data/```: This directory contains the data files that will be used for the alignment with DIAMOND.
2. ```tutorial-nr.gz```: This file is a database file that will be used by DIAMOND for the alignment of the files in the "data" folder.
3. ```megan-map-tutorial.db```: This file is a mapping file required by MEGAN for the meganization of the files generated by DIAMOND.
These files and directories are essential for the tutorial and will be used in the subsequent steps of the tutorial. Please ensure that you have downloaded and extracted the "tutorial.zip" file correctly to have access to these resources.

```
ISMB-tutorial/
├── data
│    ├── Alice00-1mio.fa.gz
│    ├── Alice01-1mio.fa.gz
│    ├── Alice03-1mio.fa.gz
│    ├── Alice06-1mio.fa.gz
│    ├── Alice08-1mio.fa.gz
│    ├── Alice34-1mio.fa.gz
│    ├── Bob00-1mio.fa.gz
│    ├── Bob01-1mio.fa.gz
│    ├── Bob03-1mio.fa.gz
│    ├── Bob06-1mio.fa.gz
│    ├── Bob08-1mio.fa.gz
│    └── Bob34-1mio.fa.gz
├── tutorial-nr.gz
└── megan-map-tutorial.db
```

Next, navigate into the "ISMB-tutorial" directory:

```
cd ISMB-tutorial
```

### Data pre-processing
<div align="justify">

If you are using your own dataset for analysis (.fastq or FastA files), it is important to perform quality control (QC) checks to ensure the reliability of your data. Tools such as [Trimmomatic](http://www.usadellab.org/cms/?page=trimmomatic) or other QC software can be utilized to assess the quality of your sequencing reads and perform necessary trimming or filtering steps. QC checks help identify and remove low-quality or unreliable data, improving the accuracy and reliability of downstream analysis. It is recommended to carefully evaluate the quality of your data and apply appropriate QC measures before proceeding with further analysis.
<br>
Since the tutorial files provided have already undergone quality control (QC) measures, there is no need to perform additional QC on these files. The data you have downloaded for the tutorial session has been carefully checked and prepared to ensure its reliability and suitability for the intended purpose. You can proceed with the tutorial knowing that the data is already QC controlled and ready for analysis.
</div>

## DIAMOND+MEGAN pipeline

### DIAMOND step

#### Index generation
To begin the DIAMOND + MEGAN pipeline, the first step is to generate an index for the database file using DIAMOND. Activate the conda environment in which you have installed DIAMOND. If you have downloaded the DIAMOND binary directly, use the absolute path to the executable.

If you have installed DIAMOND within a conda environment and have already activated that environment, you can proceed with the following steps:

```
diamond makedb --in tutorial-nr.gz --db tutorial-nr
```

Alternatively, if you are using the binary version of DIAMOND, you can use the following command. Replace ```$PATH/``` with the absolute path to your DIAMOND installation binary.

```
$PATH/diamond makedb --in tutorial-nr.gz --db tutorial-nr
```

We are using `makedb` mode of DIAMOND. Input file is specified using the ```--in``` flag and provide the name of the index file you want to generate using the ```--db``` option.

Running this command will generate the file "tutorial-nr.dmnd" in your SMB2023-tutorial directory. 

#### Files alignment 

First, create an output directory ```out```. We will use this directory to store the DIAMOND-generated alignment files.
```
mkdir out
```

To align a single file using DIAMOND installed via conda, follow the steps below:
 
```
diamond blastx --db tutorial-nr -q data/Alice00-1mio.fa.gz -o out/Alice00-1mio.daa -f 100 --masking 0 
```

If you are using the binary version of DIAMOND, you can use the following command. Replace ```$PATH/``` with the absolute path to your DIAMOND installation binary.

```
$PATH/diamond blastx --db tutorial-nr -q data/Alice00-1mio.fa.gz -o out/Alice00-1mio.daa -f 100 --masking 0 
```

We will utilize the `blastx` mode of DIAMOND to perform translated alignment. To specify the index file generated in the previous step, use the `--db` option. For the alignment, we will specify the query file "Alice00-1mio.fa.gz" by using the `-q` option. The output file can be specified with the `-o` option. To ensure the output format is suitable for further use by MEGAN, we will set the `-f` option to 100, which corresponds to the DIAMOND Alignment Archive format. It took approximately two minutes to complete the alignment for this file. (We set masking to 0 to speed-up the calculation. Usually, do not do this.)

To align all files, we can iterate over them using a loop.

```
for file in data/*.fa.gz
do
ofile="out/$(basename "${file%.*.*}").daa"
diamond blastx --db tutorial-nr -q $file -o $ofile -f 100 --masking 0
done
```

If you failed to run DIAMOND on the data, you can download the resulting files here:
https://software-ab.cs.uni-tuebingen.de/download/megan6/tutorial/diamond-out.zip

### MEGANization step

MEGAN allows users to map and assign taxonomic and functional labels to sequences based on their alignment against a reference database. The output of DIAMOND alignment can be used as input for MEGAN, enabling the annotation of the sequences with taxonomic information. We call this process `meganization`.

MEGAN software includes a useful tool called `daa-meganizer`, which is located in the `tools` directory of MEGAN This tool is specifically designed for the meganization of DAA files. By utilizing the `daa-meganizer`, researchers can easily annotate and interpret their DAA files within the MEGAN software, enabling comprehensive taxonomic and functional analysis.
Note that the `tools` directory is only available on Linux and MacOS. 

For Linux, by default, MEGAN will be installed in a directory called `megan` in your home directory.
In this case, type the following command to reference the location:

```
export MEGAN=~/megan
```


For MacOS, by default, the program will be installed under `/Applications/MEGAN`. In this case, type:

```
export MEGAN=/Applications/MEGAN
```



To perform `meganization` on a single file, you can use the following command:

```
$MEGAN/tools/daa-meganizer -i out/Alice00-1mio.daa -mdb megan-map-tutorial.db
```
Here, we assume that you have installed MEGAN in your `home` directory under a folder named `megan`. If not, please adjust the folder path accordingly based on your installation. The `-i` flag is used to specify the input file (DAA), and the `-mdb` flag is used to specify the mapping file. 


To perform  `meganization`  of all files, do this:

```
$MEGAN/tools/daa-meganizer -i out/*.daa -mdb megan-map-tutorial.db
```

If you failed to meganize the 12 files, you can download the meganized files here:
https://software-ab.cs.uni-tuebingen.de/download/megan6/tutorial/meganizer-out.zip

## MEGAN interactive analysis

Now that we have completed the general steps for the DIAMOND+MEGAN pipeline, let's move on to the interactive analysis using the MEGAN GUI. 

### Launching MEGAN

Once MEGAN has been installed on your system, the easiest way to launch it in interactive mode
is to search for MEGAN on your system and then to click on ``megan.app'' or ``MEGAN'', 
or this icon:
<img width="32" alt="image" src="https://github.com/husonlab/tutorials/assets/6740594/3427128d-a398-4a30-9602-f2ad71efe7e4">

At startup, the program will display a window like this:

<img width="801" alt="startup window" src="https://github.com/husonlab/tutorials/assets/6740594/bafc9db3-2e0d-4671-b9c7-25361c128095">
