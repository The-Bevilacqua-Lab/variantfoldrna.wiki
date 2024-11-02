<img src="https://github.com/The-Bevilacqua-Lab/variantfoldrna/raw/main/static/variantfoldrna_logo.png" width="60%">

## Summary
VariantFoldRNA integrates several popular tools for riboSNitch prediction into an automated, scalable, and efficient pipeline to facilitate genome-wide riboSNitch prediction.  

## Installation 
To help ensure reproducibility, VariantFoldRNA relies on several automatically built Conda environments. If you do not have Conda installed on your system, follow the instructions [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html). As an added layer of reproducibility, you also have the option of running the Conda environments inside of a Docker container. For that option, ensure that [singularity](https://sylabs.io/guides/3.7/user-guide/quick_start.html#quick-installation-steps) is installed on your system. 

Once you have Conda installed, create a new Conda environment called variantfoldrna.
```bash
conda create -n variantfoldrna python=3.9 -y
conda activate variantfoldrna
```

Next, install VariantFoldRNA via pip:
```bash
pip3 install variantfoldrna
```

## Pipeline Inputs 
VariantFoldRNA has two run modes: a VCF mode and a CSV mode. 

The three inputs needed to run VariantFoldRNA in VCF mode are:
*  [FASTA](https://en.wikipedia.org/wiki/FASTA_format) file containing the reference genome
*  [GFF3](https://useast.ensembl.org/info/website/upload/gff3.html) file containing the gene model
*  [VCF](https://www.ebi.ac.uk/training/online/courses/human-genetic-variation-introduction/variant-identification-and-analysis/understanding-vcf-format/#:~:text=VCF%20is%20the%20standard%20file,for%20variation%20archives%20like%20EVA.) file containing the variants for which you would like to predict riboSNitches. The input VCF file may be compressed in gzip format. 

For CSV mode, only a CSV file is needed. The CSV file should have the following columns:
* ID (There should be a separate ID for each SNP)
* Reference allele
* Alternative allele
* RNA sequence 
* SNP position (This is the 1-based location of the SNP)

The `example_data` directory contains examples of input files for the pipeline.

## Supported RiboSNitch Prediction Tools
Currently, VariantFoldRNA supports four popular riboSNitch prediction tools:
* [SNPfold](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001074)
* [RNAsnp](https://onlinelibrary.wiley.com/doi/10.1002/humu.22273)
* [remuRNA](https://academic.oup.com/nar/article/41/1/44/1143617?login=true)
* [Riprap](https://academic.oup.com/nargab/article/2/3/lqaa057/5892759)

If running SNPfold, the output contains additional columns for ensemble diversity and free energy. 

## Getting Started
This quickstart guide is meant to help you get the pipeline up and running as quickly as possible for your particular application case of VariantFoldRNA.

The tutorial below uses sample data from the VariantFoldRNA repository. Before moving on, first, clone the repository:
```bash
git clone https://github.com/The-Bevilacqua-Lab/variantfoldrna.git
cd variantfoldrna

```

### Predicting riboSNitches for natural variants
We will use SNPfold for this example. We also need to specify a flanking length for folding the RNA. Here, we will use a flanking length of 50 nucleotides on each side of the variant. Additionally, we will specify that we want to use the canonical and spliced transcripts for our analysis. While there are many more parameters we can specify, we will use the defaults for the rest of the parameters. Note that file paths must be absolute. In the following example, the current working directory is stored in the variable ```cwd``` so you do not have to worry about it. This is what the command for our first example would look like:

```bash
cwd=$(pwd)
variantfoldrna run \
    --ref-genome=${cwd}/example_input/yeast_ref_genome.fa  \
    --gff=${cwd}/example_input/yeast_gene_model.gff3 \
    --vcf=${cwd}/example_input/saccharomyces_cerevisiae_subset.vcf \
    --flank-len=50 \
    --ribosnitch-prediction-tool=SNPfold,Riprap,remuRNA,rnasnp:p-value \
    --tmp-dir=${cwd}/tmp_yeast \
    --out-dir=${cwd}/yeast_ribosnitches \
    --canonical \
    --spliced
```


This command will run the pipeline and generate a directory called 'yeast_ribosnitches'.

Inside the 'yeast_ribosnitches' directory will be another directory titled 'ribosnitch_predictions'. This folder contains several files, but the most important is 'combined_ribosnitch_predictions_37.0.txt'. Here, the 37.0 refers to the temperature at which we folded the RNA for the riboSNitch predictions. Here is what the first few lines of the file should look like:

```
Chrom   Pos     Transcript_pos  Ref     Alt     Flank_left      Flank_right     Gene      Match   Type    Strand  Ref_dG  Ref_ED  Alt_dG  Alt_ED  SNPfold_score   RNAsnp_score      RipRap_score    remuRNA_score
I       396     62      C       G       TAACACACACGTGCTTACCCTACCACTTTATACCACCACCACATGCCATA        TCACCCTCACTTGTATACTGATTTTACGTACGCACACGGATGCTACAGTA      YAL069W_mRNA      MATCHED_REF     missense_variant        1       -6.60   19.53   -7.30   25.05     0.867172        0.6563  25.192000       2.651
I       397     63      U       C       AACACACACGTGCTTACCCTACCACTTTATACCACCACCACATGCCATAC        CACCCTCACTTGTATACTGATTTTACGTACGCACACGGATGCTACAGTAT      YAL069W_mRNA      MATCHED_REF     synonymous_variant      1       -6.90   21.90   -6.90   20.27     0.991545        0.9740  2.454000        0.686
I       402     68      C       U       ACACGTGCTTACCCTACCACTTTATACCACCACCACATGCCATACTCACC        TCACTTGTATACTGATTTTACGTACGCACACGGATGCTACAGTATATACC      YAL069W_mRNA      MATCHED_REF     missense_variant        1       -9.80   9.69    -9.80   9.72      1.000000        1.0000  0.348000        0.010
```

You can see that a lot is going on here. Each row is a riboSNitch prediction for each variant. The first few columns are the chromosome, its position on the chromosome, the position in the transcript, the reference allele, the alternative allele, the sequence 5' of the variant, the sequence 3' of the variant, the gene name, whether the reference genome matched the reference allele in the VCF file, the class of mutation as identified by VEP, whether the variant was on the positive or negative strand, and the scores from the riboSNitch prediction tool we used. This file is tab-separated and can easily be imported into R or Excel for further analysis. 

### Predicting riboSNitches at different temperatures
The VariantFoldRNA pipeline has functionality for generating riboSNitch predictions over a range of temperatures. This could be useful for studying riboSNitches that are temperature sensitive. To do this, we need to specify a minimum temperature, a maximum temperature, and a temperature step. The minimum and maximum temperatures should be separated by an '@' symbol. The temperature step is the amount to increase the temperature at each step. Here is an example of what the command would look like:  

```bash
cwd=$(pwd)
variantfoldrna run \
    --ref-genome=${cwd}/example_input/yeast_ref_genome.fa  \
    --gff=${cwd}/example_input/yeast_gene_model.gff3 \
    --vcf=${cwd}/example_input/saccharomyces_cerevisiae_subset.vcf \
    --flank-len=50 \
    --ribosnitch-prediction-tool=SNPfold,Riprap,remuRNA \
    --tmp-dir=${cwd}/tmp_yeast \
    --out-dir=${cwd}/yeast_ribosnitches \
    --canonical \
    --spliced
    --temperature=10@40 \
    --temp-step=5
```
The results folder will contain a subfolder called `ribosnitch_predictions`. Inside of the `ribosnitch_predictions` contains multiple files, one for each temperature. The file names are formatted as `combined_ribosnitch_predictions_<temperature>.txt`.

### Running the pipeline in CSV mode
Running the pipeline in CSV mode is very similar to VCF mode, except the only required input is the CSV file. 
```bash
cwd=$(pwd)
variantfoldrna run \
    --csv=${cwd}/example_input/example_csv_input.csv \
    --ribosnitch-prediction-tool=SNPfold,Riprap,remuRNA \
    --tmp-dir=${cwd}/tmp_yeast \
    --out-dir=${cwd}/yeast_ribosnitches \
    --canonical \
    --spliced
```
The output should look the same as the input CSV except with extra columns added for the riboSNitch predictions. 

### Specifying paths to conda environments and singularity containers
Since VariantFoldRNA relies heavily on conda environments, it is a good idea to specify a separate folder to hold these environments since they are in total a few gigabytes. To do so, simply specify a path to the directory with the following flag:
```bash
--conda-prefix=<PATH_TO_DIRECTORY>
```
Similarally for the singularity container (which is optional), you can specify the location with the following flag:
```bash
--singularity-prefix=<PATH_TO_DIRECTORY>
```

### Running the pipeline on a HPC cluster 
With VariantFoldRNA, you have the option of running the different processes of the pipeline on an HPC cluster because of the underlying Snakemake framework. When running on a cluster, the `-j' flag specifies the maximum number of jobs to run at at any given time. For example, if your system lets you run 100 jobs at once, you could use `-j=100'. 

To specify how jobs should be submitted to the cluser along with the requested resources, include them after the `--cluster` flag. The example below is for the Slurm scheduler.
```bash
--cluster='sbatch --time=10:00:00 --ntasks=1 --mem=8gb --nodes=1'
```
## Command Line Options
```
Usage: variantfoldrna [OPTIONS] COMMAND [ARGS]...                                                                                                      
                                                                                                                                                        
                  _              _     __       _     _                                                                                                 
 __ __ __ _  _ _ (_) __ _  _ _  | |_  / _| ___ | | __| | _ _  _ _   __ _                                                                                
 \ V // _` || '_|| |/ _` || ' \ |  _||  _|/ _ \| |/ _` || '_|| ' \ / _` |                                                                               
  \_/ \__,_||_|  |_|\__,_||_||_| \__||_|  \___/|_|\__,_||_|  |_||_|\__,_|                                                                               
                                                                                                                                                        
 A pipeline for genome-wide riboSNitch prediction                                                                                                       
                                                                                                                                                        
╭─ Options ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --version             -v        Show the workflow version and exit.                                                                                  │
│ --path                -p        Show the workflow path and exit.                                                                                     │
│ --install-completion            Install completion for the current shell.                                                                            │
│ --show-completion               Show completion for the current shell, to copy it or customize the installation.                                     │
│ --help                -h        Show this message and exit.                                                                                          │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Commands ───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ config                  Show the workflow configuration.                                                                                             │
│ env                     Access the workflow conda environments.                                                                                      │
│ info                    Show information about the workflow.                                                                                         │
│ run                     Run the workflow.                                                                                                            │
│ script                  Access the workflow scripts.                                                                                                 │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯                                                         

```
```
Usage: variantfoldrna run [OPTIONS]                                                                                                                    
                                                                                                                                                        
 Run the workflow.                                                                                                                                      
 All unrecognized arguments are passed onto Snakemake.                                                                                                  
                                                                                                                                                        
╭─ Options ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --config                   FILE     Path to snakemake config file. Overrides existing workflow configuration. [default: None]                        │
│ --resource        -r       PATH     Additional resources to copy from workflow directory at run time.                                                │
│ --profile         -p       TEXT     Name of profile to use for configuring Snakemake. [default: None]                                                │
│ --force           -f                Force the execution of workflow regardless of already created output.                                            │
│ --dry             -n                Do not execute anything, and display what would be done.                                                         │
│ --lock            -l                Lock the working directory.                                                                                      │
│ --dag             -d       PATH     Save directed acyclic graph to file. Must end in .pdf, .png or .svg [default: None]                              │
│ --cores           -c       INTEGER  Set the number of cores to use. If None will use all cores. [default: None]                                      │
│ --no-conda                          Do not use conda environments.                                                                                   │
│ --keep-resources                    Keep resources after pipeline completes.                                                                         │
│ --keep-snakemake                    Keep .snakemake folder after pipeline completes.                                                                 │
│ --verbose         -v                Run workflow in verbose mode.                                                                                    │
│ --help-snakemake  -hs               Print the snakemake help and exit.                                                                               │
│ --help            -h                Show this message and exit.                                                                                      │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Workflow Configuration ─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --riprap-min-window,--rw                   INTEGER  Minimum window size for RipRap [default: 3]                                                      │
│ --chromosome,--chrom                       TEXT     Chromosome or chromosomes of interest, separated by commas (should match IDs from the VCF)       │
│                                                     [default: None]                                                                                  │
│ --flank-len,--fl                           INTEGER  Number of nucleotides on either side of the SNP for riboSNitch prediction [default: 50]          │
│ --spliced,--sp                                      Predict riboSNitches in spliced transcripts                                                      │
│ --temperature,--t                          TEXT     Temperature for RNA folding (in Celsius) [default: 37.0]                                         │
│ --chunks,--c                               INTEGER  The number of splits of the input files [default: -1]                                            │
│ --variant-annotation-type,--vat            TEXT     Variant annotation class to use [default: All]                                                   │
│ --gff                                      PATH     Path to the GFF file [default: none]                                                             │
│ --vcf                                      PATH     Path to the VCF file [default: none]                                                             │
│ --csv                                      PATH     Path to the CSV file [default: none]                                                             │
│ --tmp-dir,--wd                             PATH     Path to the temporary directory [default: none]                                                  │
│ --ribosnitch-prediction-tool,--rbsn        TEXT     Tool to use for predicting riboSNitches (SNPfold, RipRap, RNAsnp, or remuRNA) [default: SNPfold] │
│ --ref-genome,--ref                         PATH     Path to the reference genome file [default: none]                                                │
│ --temp-step,--ts                           FLOAT    Temperature step for RNA folding (in Celsius) [default: 5]                                       │
│ --canonical,--ct                                    Predict riboSNitches in canonical transcripts                                                    │
│ --out-dir,--o                              PATH     Path to the output directory [default: none]                                                     │
╰──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

## Trouble Shooting
If you encounter any issues with VariantFoldRNA, please open an issue on the GitHub page. 
