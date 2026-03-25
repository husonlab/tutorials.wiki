# DIAMOND + MEGAN Tutorial (Windows – Downloads Folder)

I performed this tutorial on Windows 11. Please note that some steps may differ slightly depending on your Windows version.

This is a **Windows-specific version** of the tutorial from:
[download-data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

Before starting, it is recommended to read the full tutorial (or at least the sections covered here):
[Tutorial](https://github.com/husonlab/tutorials/wiki/Tutorial)

**Note:** All files are assumed to be in the **Downloads** folder by default.

---

## 1. Download DIAMOND

Download DIAMOND for Windows:
[diamond-windows.zip](https://github.com/bbuchfink/diamond/releases/download/v2.1.6/diamond-windows.zip)

This version (v2.1.6) worked best for me. If it does not work for you, try another version from the DIAMOND releases page:
[releases](https://github.com/bbuchfink/diamond/releases)

Download the Windows `.zip` file (e.g., `diamond-windows.zip`). It will be saved in your Downloads folder.

### Steps

1. Download the `.zip` file (saved in `Downloads`)
2. Right-click → **Extract All**
3. Open the extracted folder — you should see:
   `diamond.exe`

<img width="801" alt="WindownsExtractDiamond" src="img/WindownsExtractDiamond.png">

---

## 2. Download Tutorial Data

Download the tutorial data:
[download-data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

By default, files will be located in:
`C:\Users\<YourUsername>\Downloads\`

(Example: my username is `bioinfo`)

<img width="801" alt="WindowsTutorialDataset" src="img/WindowsTutorialDataset.png">

### Steps

1. Download the `.zip` file (saved in `Downloads`)
2. Right-click → **Extract All**
3. Open the extracted folder

### Folder structure

```
tutorial-DM
│
├── megan-map-tutorial.mdb
├── tutorial-nr.gz
├── data
```

For more details about the dataset, see:
[Tutorial dataset](https://github.com/husonlab/tutorials/wiki/Tutorial#tutorial-dataset)

In the address bar, you should be inside:
`Downloads > tutorial-DM > tutorial-DM`

<img width="801" alt="WindowsTutorialdatasetStructure" src="img/WindowsTutorialdatasetStructure.png">

---

## 3. Open Command Prompt

Make sure you are inside:
`Downloads > tutorial-DM > tutorial-DM`

### Steps

1. Click in the address bar and type: `cmd`
2. Press **Enter**

<img width="801" alt="WindowsAddressbar" src="img/WindowsAddressbar.png">

Your terminal will now be at:
`C:\Users\<YourUsername>\Downloads\tutorial-DM\tutorial-DM>`

Example (from image):
`C:\Users\bioinfo\Downloads\tutorial-DM\tutorial-DM>`

Your path will differ depending on your username.

<img width="801" alt="WindowsOpenCommandPrompt" src="img/WindowsOpenCommandPrompt.png">

---

## 4. Run DIAMOND

### Copy `diamond.exe` into the working folder

You need to copy `diamond.exe` into:
`tutorial-DM\tutorial-DM`

#### Option 1 (recommended)

* Right-click `diamond.exe`
* Copy and paste it into the current folder

#### Option 2 (command line)

```
copy C:\Users\bioinfo\Downloads\diamond-windows\diamond.exe .
```

Replace `bioinfo` with your username.

<img width="801" alt="WindowsDiamondCopy" src="img/WindowsDiamondCopy.png">

---

### Create DIAMOND database

```
diamond.exe makedb --in tutorial-nr.gz --db tutorial-nr
```

<img width="801" alt="WindowsDiamondMakedb" src="img/WindowsDiamondMakedb.png">

---

### Create output folder

```
mkdir out
```

---

### Run for a single file

```
diamond.exe blastx --db tutorial-nr -q data\Alice00-1mio.fq.gz -o out\Alice00-1mio.daa -f 100 --masking 0
```

---

### Run for all files (loop)

```
for %f in (data\*.fq.gz) do diamond.exe blastx --db tutorial-nr -q "%f" -o "out\%~nf.daa" -f 100 --masking 0
```

---

## 5. Download and Open MEGAN

Download MEGAN Community Edition (Windows):
[MEGAN Download Page](https://software-ab.cs.uni-tuebingen.de/download/megan6/welcome.html)

Download the Windows installer (e.g., `MEGAN_Community_windows-x64_6_25_10.exe`) and follow the installation steps.

After installation, open MEGAN. You should see a window similar to the image below:

<img width="801" alt="WindowsMegan" src="img/WindowsMegan.png">

---

### Meganization (Important)

There is **no command-line meganization on Windows** — you must use the GUI.

#### Steps

1. Go to: **File → Meganize DAA File**
2. Click the open button (file icon)
3. Navigate to the `out` folder
4. Select all `.daa` files (use **Ctrl + A**)

<img width="801" alt="WindowsMeganization" src="img/WindowsMeganization.png">

<img width="801" alt="WindowsMeganizationSelectFile" src="img/WindowsMeganizationSelectFile.png">

After selection, it will look like this:

<img width="801" alt="WindowsMeganizationSelectFile2" src="img/WindowsMeganizationSelectFile2.png">

---

### Load mapping file

1. In the same dialog, go to the **Taxonomy** tab
2. Click **Load MeganMapDB mapping file**
3. Select the file: `megan-map-tutorial.mdb`

<img width="801" alt="WindowsMeganizationMappingDB" src="img/WindowsMeganizationMappingDB.png">

---

### Final step

Click **Apply** to start meganization.

It will take some time to finish. You can monitor progress using the progress bar and message window.

<img width="801" alt="WindowsMeganizationProgress" src="img/WindowsMeganizationProgress.png">

---

## Explore one dataset

Once the process is finished:

1. Go to **File → Open**
2. Select one of the generated files you want to explore

<img width="801" alt="WindowsMeganExplore" src="img/WindowsMeganExplore.png">

Select the sample and click **Open** in the dialog box:

<img width="801" alt="WindowsMeganExplore2" src="img/WindowsMeganExplore2.png">

<img width="801" alt="WindowsMeganExplore3" src="img/WindowsMeganExplore3.png">

---

## 6. Continue Tutorial

After meganization, continue with the original tutorial:
[Third step: MEGAN interactive analysis](https://github.com/husonlab/tutorials/wiki/Tutorial#third-step-megan-interactive-analysis)

---

