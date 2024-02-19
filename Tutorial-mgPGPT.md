**Tutorial: Using DIAMOND and MEGAN to carry out PGPT analysis**

**Introduction:**
In this tutorial, we will learn how to utilize DIAMOND and MEGAN for sequence alignment and PGPT analysis. We'll download necessary files and go through setup and execution steps.

**Step 1: Installation and Downloading Files:**
- Ensure DIAMOND and MEGAN are installed. If not, download and install them from official websites.
- For further details, please refer to the installation section of the comprehensive tutorial on [DIAMOND and MEGAN](https://github.com/husonlab/tutorials/wiki/Tutorial#minimum-requirements-to-run-full-tutorial).
- Download the database file and Megan-mapping file from: [Download File Page](https://plabase.cs.uni-tuebingen.de/pb/download.php)
--For this tutorial, I utilized the PGPT\_BASE\_nr\_Aug2021n\_ul\_1.fasta.gz file, which is also employed in the backend of the PLaBAse server. While you have the option to use other files available on the download page, be aware that they may incur increased computational time and complexity. Additionally, they are more suitable in terms of metagenomics.
--- Download  PGPT\_BASE\_nr\_Aug2021n\_ul\_1.fasta.gz:

```
wget https://plabase.cs.uni-tuebingen.de/pb/tools/PGPTblhm/data/factors/PGPT_BASE_nr_Aug2021n_ul_1.fasta.gz
```
-Download and unzip mapping file:
```
wget https://plabase.cs.uni-tuebingen.de/pb/tools/PGPTblhm/data/factors/mgPGPT/megan-map-mgpgpt-FEB2022.db.zip
unzip megan-map-mgpgpt-FEB2022.db.zip
```
**Step 2: Setting up DIAMOND:**
- Extract DIAMOND executable to your chosen directory.
- Add DIAMOND executable path to system's PATH variable for easy access.

**Step 3: Creating a PGPT Index:**
- Generate a PGPT index for sequences using downloaded database file. DIAMOND will utilize this index for faster alignment.

```
diamond makedb --in PGPT_BASE_nr_Aug2021n_ul_1.fasta.gz --db PGPT_BASE
```

**Step 4: Running DIAMOND:**
- Use DIAMOND with BlastP mode to align sequences against PGPT index.
- Example command:
  ```
  diamond blastp -d PGPT_BASE.dmnd -q input_sequences.fasta -o output_alignment.daa -f 100
  ```

**Step 5: Meganize the DAA file:**
- Employ MEGAN daa-meganizer tool to meganize the generated DAA file.
- Command:
  ```
  megan/tools/daa-meganizer -i test.daa -mdb megan-map-mgpgpt-FEB2022-1.db
  ```

**Step 6: Analyzing Alignment Results with MEGAN:**
- Import Meganized file (`output_alignment.daa`) into MEGAN.
- Utilize PGPT viewer for required results as shown in figure below.
![image](img/pgpt.png)


**Conclusion:**
This tutorial covered utilizing DIAMOND for sequence alignment with BlastP and a PGPT index, followed by taxonomic analysis using MEGAN. These steps enable efficient analysis of large sequence datasets, providing valuable taxonomic insights.

This concludes our tutorial on using DIAMOND and MEGAN with BlastP and PGPT index. Happy analyzing! 🧬🔍 #DIAMOND #MEGAN #BlastP #PGPT #bioinformatics #tutorial

For further details on enhanced analysis, please refer to the indepth tutorial on [DIAMOND+MEGAN](https://github.com/husonlab/tutorials/wiki/Tutorial#minimum-requirements-to-run-full-tutorial).

## References:
[Patz, S., Rauh, M., Gautam, A., and Huson, D.H., 2024: mgPGPT: Metagenomic analysis of plant growth-promoting traits. ***BioRxiv***, pp.2024-02.](https://doi.org/10.1101/2024.02.17.580828)

[Patz, S., Gautam, A., Becker, M., Ruppel, S., Rodríguez-Palenzuela, P. and Huson, D.H., 2021. PLaBAse: A comprehensive web resource for analyzing the plant growth-promoting potential of plant-associated bacteria. ***BioRxiv***, pp.2021-12.](https://doi.org/10.1101/2021.12.13.472471)
