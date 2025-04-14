# 🧬 SIVA+MEGAN Tutorial: Long-Read 16S Classification

This tutorial walks you through using **MEGAN** to analyze long-read 16S
sequencing data using a **pre-clustered SILVA database**. 

This is a very simplistic pipeline and requires tuning for real applications.

It requires that you have installed the following programs:

- blastn
- MEGAN
- (Optionally: cdhit)


</div>

## 📦 Download Tutorial Materials

Download the tutorial materials from
[here](https://software-ab.cs.uni-tuebingen.de/download/megan6/tutorial/MEGAN_SILVA.zip),
then extract them and navigate to the tutorial folder:

    cd MEGAN_SILVA

You should see the following files:

- `FBC13197_pass_barcode01_65849b91_a47ca350_9.fasta`
- `SILVA_138.2_SSURef_NR99_tax_silva_90.fasta`
- `SSURef_138.2_Nr99_tax_silva_to_NCBI.map`
- A folder named `out/` that contains already processed results

To check the contents, use:

    ls

The `out/` folder contains:

- `FBC13197_pass_barcode01_65849b91_a47ca350_9.blast.txt`
- `FBC13197_pass_barcode01_65849b91_a47ca350_9.blast.txt.rma`

If the analysis doesn’t complete successfully during the tutorial, you
can explore these pre-processed output files directly in MEGAN.

## 📁 Database Preparation

<div class="note">

**Note:** You can optionally skip the step of Database Preparation,
as we provide the clustered file in the download.


We used the following command to cluster the SILVA 138.2 SSURef NR99
database:

     cd-hit-est \
     -i SILVA_138.2_SSURef_NR99_tax_silva.fasta \
     -o SILVA_138.2_SSURef_NR99_tax_silva_90.fasta \
     -c 0.9 -aL 0.9 -M 0 -T 0 -d 180000

This gives us 50,562 clusters. In this tutorial, we assign taxonomy
using the representative sequence of each cluster. Ideally, taxonomic
assignment should be based on the **lowest common ancestor (LCA)** of
all cluster members.

### Create BLAST Database

Use the following command to create a nucleotide BLAST database:

    makeblastdb -in SILVA_138.2_SSURef_NR99_tax_silva_90.fasta -out SILVA.SSU -dbtype nucl

- `-in`: input FASTA file
- `-out`: prefix name for output database files
- `-dbtype nucl`: specifies that this is a nucleotide database

This will create three files: `.nin`, `.nhr`, and `.nsq`.

## 🔬 Analyzing a Sample

We’ll use the following long-read 16S sample:

    barcode01/FBC13197_pass_barcode01_65849b91_a47ca350_9.fastq

**Note:** This file has already been converted to FASTA format, so you
can directly use:

    FBC13197_pass_barcode01_65849b91_a47ca350_9.fasta

### Run BLAST

    blastn -db SILVA.SSU \
     -query FBC13197_pass_barcode01_65849b91_a47ca350_9.fasta \
     -out FBC13197_pass_barcode01_65849b91_a47ca350_9.blast.txt \
     -num_threads 6

- `-db`: name of the BLAST database
- `-query`: input query file (FASTA format)
- `-out`: output file name for BLAST results
- `-num_threads`: number of threads to use for faster processing

This will take ~15 minutes depending on system performance.

## 📦 Convert BLAST Output to RMA

MEGAN requires RMA format for this type of input. Use `blast2rma`:

    megan/tools/blast2rma \
     -i FBC13197_pass_barcode01_65849b91_a47ca350_9.blast.txt \
     -f BlastText -bm BlastN \
     -a2t SSURef_138.2_Nr99_tax_silva_to_NCBI.map \
     -o FBC13197_pass_barcode01_65849b91_a47ca350_9.rma

- `-i`: input BLAST file
- `-f BlastText`: format of the input (BLAST text format)
- `-bm BlastN`: BLAST mode (nucleotide vs. nucleotide)
- `-a2t`: mapping file linking accession to taxonomy ID
- `-o`: output RMA file

This step takes about 2 minutes.

## 🧭 Explore in MEGAN

1.  Open MEGAN.
2.  Go to **File → Open** and select the `.rma` file.
3.  Explore the sample — do you recognize any familiar organisms?

## 🔁 Try Long-Read Mode

Convert the file to RMA format by using the `-lg` flag in `blast2rma`.
This enables **long-read mode**, which applies a specific set of
taxonomic assignment parameters optimized for long-read data.

     megan/tools/blast2rma \
     -i FBC13197_pass_barcode01_65849b91_a47ca350_9.blast.txt \
     -f BlastText -bm BlastN \
     -lg \
     -a2t SSURef_138.2_Nr99_tax_silva_to_NCBI.map \
     -o FBC13197_pass_barcode01_65849b91_a47ca350_9.longread.rma

Once complete, open the new `.longread.rma` file in MEGAN. Observe if
there are any changes in taxonomic assignment or resolution compared to
the standard RMA file.

------------------------------------------------------------------------

Happy exploring with MEGAN! 🧬🧠
