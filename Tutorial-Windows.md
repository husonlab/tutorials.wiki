# 🧬 DIAMOND + MEGAN Tutorial (Windows – Downloads Folder)

This is a **Windows-specific version** of the tutorial from  
:contentReference[oaicite:0]{index=0}:  
[Husonlab Tutorial](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

All files are assumed to be in the **Downloads** folder by default.

---

## 📥 1. Download DIAMOND

Download DIAMOND for Windows:

[diamond-windows.zip](https://github.com/bbuchfink/diamond/releases/download/v2.1.6/diamond-windows.zip)

**Steps:**

1. Download the `.zip` file (it goes to `Downloads`)  
2. Right-click → **Extract All**  
3. Open the extracted folder — you should see:



---

## 📁 2. Download Tutorial Data

Download the tutorial data from the tutorial page:  
[Download Data](https://github.com/husonlab/tutorials/wiki/Tutorial#download-data)

By default, all files will be in:



Inside, you should have:
tutorial-DM
│
├── data
├── out
├── tutorial-nr.dmnd


---

## ⚙️ 3. Open Command Prompt

1. Open the **Downloads** folder  
2. Click in the address bar and type:



3. Press **Enter** — now your terminal is at:



---

## ▶️ 4. Run DIAMOND

Run DIAMOND for a single file:

```bat
diamond.exe blastx --db tutorial-nr -q tutorial-DM\data\Alice00-1mio.fq.gz -o tutorial-DM\out\Alice00-1mio.daa -f 100 --masking 0

for %f in (tutorial-DM\data\*.fq.gz) do diamond.exe blastx --db tutorial-nr -q "%f" -o "tutorial-DM\out\%~nf.daa" -f 100 --masking 0

📊 5. Open MEGAN

Open MEGAN.

Important (Windows):

There is no command-line meganization. Use the GUI:

In the menu bar:
File → Meganize DAA File
Select the .daa file, e.g.:
tutorial-DM\out\Alice00-1mio.daa
Follow the prompts (default settings work for most tutorials).
🖼️ Screenshot Placeholder

Insert screenshot of MEGAN menu: File → Meganize DAA File

🔬 6. Continue Tutorial

After meganization, follow the original tutorial:

Husonlab Tutorial