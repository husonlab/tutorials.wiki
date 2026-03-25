# DIAMOND + MEGAN Tutorial (Windows – Downloads Folder)

I performed this tutorial on Windows 11. Please be aware that some steps may differ slightly depending on your Windows version.

This is a **Windows-specific version** of the tutorial from:
[https://github.com/husonlab/tutorials/wiki/Tutorial#download-data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

All files are assumed to be in the **Downloads** folder by default.

---

## 1. Download DIAMOND

Download DIAMOND for Windows:
[https://github.com/bbuchfink/diamond/releases/download/v2.1.6/diamond-windows.zip](https://github.com/bbuchfink/diamond/releases/download/v2.1.6/diamond-windows.zip)

This version worked best for me. If it does not work for you, try another version from the DIAMOND releases page:
[https://github.com/bbuchfink/diamond/releases](https://github.com/bbuchfink/diamond/releases)

You need to download the Windows `.zip` file (e.g., `diamond-windows.zip`), which will be saved in your Downloads folder.

### Steps

1. Download the `.zip` file (saved in `Downloads`)
2. Right-click → **Extract All**
3. Open the extracted folder — you should see:
   `diamond.exe`

<img width="801" alt="WindownsExtractDiamond" src="img/WindownsExtractDiamond.png">

---

## 2. Download Tutorial Data

Download the tutorial data:
[https://github.com/husonlab/tutorials/wiki/Tutorial#download-data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

By default, files will be located in:
`C:\Users\<YourUsername>\Downloads\`

(Example: my username is `bioinfo`)

<img width="801" alt="WindowsTutorialdataset" src="img/WindowsTutorialdataset.png">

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

In the address bar, you should be inside:
`Downloads > tutorial-DM > tutorial-DM`

<img width="801" alt="WindowsTutorialdatasetStructure" src="img/WindowsTutorialdatasetStructure.png">

---

## 3. Open Command Prompt

As shown in the images above, make sure you are in:
`Downloads > tutorial-DM > tutorial-DM`

### Steps

1. Click in the address bar and type: `cmd`
2. Press **Enter**

<img width="801" alt="WindowsAddressbar" src="img/WindowsAddressbar.png">

Your terminal will now be at:
`C:\Users\<YourUsername>\Downloads\tutorial-DM\tutorial-DM>`

In the example image, it shows:
`C:\Users\bioinfo\Downloads\tutorial-DM\tutorial-DM>`
Your path will be different depending on your username.

<img width="801" alt="WindowsOpenCommandPrompt" src="img/WindowsOpenCommandPrompt.png">

---

## 4. Run DIAMOND

First, copy `diamond.exe` into this folder.

There are two ways to do this:

### Option 1 (recommended)

* Right-click on `diamond.exe`
* Copy and paste it into the current folder (`tutorial-DM\tutorial-DM`)

### Option 2 (command line)

```
copy C:\Users\bioinfo\Downloads\diamond-windows\diamond.exe .
```

Make sure to replace `bioinfo` with your own username.
<img width="801" alt="WindowsDiamondCopy" src="img/WindowsDiamondCopy.png">
---

### Run for a single file

```
diamond.exe blastx --db tutorial-nr -q tutorial-DM\data\Alice00-1mio.fq.gz -o tutorial-DM\out\Alice00-1mio.daa -f 100 --masking 0
```

### Run for all files (loop)

```
for %f in (tutorial-DM\data\*.fq.gz) do diamond.exe blastx --db tutorial-nr -q "%f" -o "tutorial-DM\out\%~nf.daa" -f 100 --masking 0
```

*[Insert screenshot of command prompt running DIAMOND]*

---

## 5. Open MEGAN

1. Open **MEGAN**

### Important (Windows)

There is **no command-line meganization** on Windows — you must use the GUI:

* Go to: **File → Meganize DAA File**
* Select the `.daa` file, for example:
  `tutorial-DM\out\Alice00-1mio.daa`
* Follow the prompts (default settings usually work)

*[Insert screenshot of MEGAN menu: File → Meganize DAA File]*

---

## 6. Continue Tutorial

After meganization, continue with the original tutorial:
[https://github.com/husonlab/tutorials/wiki/Tutorial#download-data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

---

