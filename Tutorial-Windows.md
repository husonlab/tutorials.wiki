

# DIAMOND + MEGAN Tutorial (Windows – Downloads Folder)

This is a **Windows-specific version** of the tutorial from:
[https://github.com/husonlab/tutorials/wiki/Tutorial#download-data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

All files are assumed to be in the **Downloads** folder by default.

---

## 1. Download DIAMOND

Download DIAMOND for Windows:
[https://github.com/bbuchfink/diamond/releases/download/v2.1.6/diamond-windows.zip](https://github.com/bbuchfink/diamond/releases/download/v2.1.6/diamond-windows.zip)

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


<img width="801" alt="WindowsTutorialdataset" src="img/WindowsTutorialdataset.png">

### Folder structure

```
tutorial-DM
│
├── data
├── out
├── tutorial-nr.dmnd
```

<img width="801" alt="WindowsTutorialdatasetStructure" src="img/WindowsTutorialdatasetStructure.png">


---

## 3. Open Command Prompt

1. Open the **Downloads** folder
2. Click in the address bar and type: `cmd`
3. Press **Enter**

Your terminal will now be at:
`C:\Users\<YourUsername>\Downloads>`
<img width="801" alt="WindowsAddressbar" src="img/WindowsAddressbar.png">
<img width="801" alt="WindowsOpenCommandPrompt" src="img/WindowsOpenCommandPrompt.png">

---

## 4. Run DIAMOND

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

There is **no command-line meganization** — use the GUI:

* Go to: **File → Meganize DAA File**
* Select the `.daa` file, e.g.:
  `tutorial-DM\out\Alice00-1mio.daa`
* Follow the prompts (default settings usually work)

*[Insert screenshot of MEGAN menu: File → Meganize DAA File]*

---

## 6. Continue Tutorial

After meganization, continue with the original tutorial:
[https://github.com/husonlab/tutorials/wiki/Tutorial#download-data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)


