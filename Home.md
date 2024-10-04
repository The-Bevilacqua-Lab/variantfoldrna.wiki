<img src="https://github.com/The-Bevilacqua-Lab/variantfoldrna/raw/main/static/variantfoldrna_logo.png" width="60%">

## Summary
VariantFoldRNA brings together several popular tools for riboSNitch prediction in an automated, scalable, and efficient pipeline to facilitate genome-wide riboSNitch prediction.  

## Installation 
To help ensure reproducibility, VariantFoldRNA relies on several automatically built Conda environments. If you do not have Conda installed on your system, you can follow the instructions [here](https://conda.io/projects/conda/en/latest/user-guide/install/index.html). As an added layer of reproducibility, you also have the option running the Conda environments inside of a Docker container. For that option, ensure that [singularity](https://sylabs.io/guides/3.7/user-guide/quick_start.html#quick-installation-steps) installed on your system. 

Once you have Conda installed, create a new conda environment called variantfoldrna.
```bash
conda create -n variantfoldrna python=3.9 -y
conda activate variantfoldrna
```

Next, install VariantFoldRNA via pip:
```bash
git clone https://github.com/The-Bevilacqua-Lab/variantfoldrna.git
cd variantfoldrna
pip install .
```

## Pipeline Inputs 
VariantFoldRNA has two run modes, a VCF mode and a CSV mode. 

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

Examples of input files can be found in the `test_data` directory. These files were originally obtained from ENSEBML and the VCF file was subsetted to just the first 1000 lines.

## Supported RiboSNitch Prediction Tools
Currently, VariantFoldRNA supports four popular riboSNitch prediction tools:
* [SNPfold](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1001074)
* [RNAsnp](https://onlinelibrary.wiley.com/doi/10.1002/humu.22273)
* [RemuRNA](https://academic.oup.com/nar/article/41/1/44/1143617?login=true)
* [RipRap](https://academic.oup.com/nargab/article/2/3/lqaa057/5892759)

If running SNPfold, the output contains additional columns for ensemble diversity and free energy. 

## Getting Started
This quickstart guide is meant to help you get the pipeline up and running as quickly as possible for your particular application case of VariantFoldRNA.

### Predicting riboSNitches for natural variants
We will use SNPfold for this example. We also need to specify a flanking length for folding the RNA. Here, we will use a flanking length of 50 nucleotides on each side of the variant. Additionally, we are going to specify that we want to use the canonical and spliced transcripts for our analysis. While there are many more parameters we can specify, we will just use the defaults for the rest of the parameters. Note that file paths must be absolute. In the following example, the current working directory is stored in the variable ```cwd``` so you do not have to worry about it. This is what the command for our first example would look like:

```bash
cwd=$(pwd)
variantfoldrna run \
    --ref-genome ${cwd}/test_data/yeast_ref_genome.fa  \
    --gff ${cwd}/test_data/yeast_gene_model.gff3 \
    --vcf test_data/saccharomyces_cerevisiae_subset.vcf \
    --flank-len 50 \
    --ribosnitch-prediction-tool SNPfold \
    --tmp-dir ${cwd}/tmp_yeast \
    --out-dir ${cwd}/yeast_ribosnitches \
    --canonical \
    --spliced
```


This command will run the pipeline and generate a directory called 'yeast_ribosnitches'.

Inside the 'yeast_ribosnitches' directory will be another directory titled 'ribosnitch_predictions'. This folder contains several files, but the most important one is 'combined_ribosnitch_predictions_37.0.txt'. Here, the 37.0 refers to the temperature at which we folded the RNA for the riboSNitch predictions. Here is what the first few lines of the file should look like:

```
Chrom    Pos    Transcript_pos    Ref    Alt    Flank_left    Flank_right    Gene    Match    Type    Strand    Ref_dG    Alt_dG    Ref_ED    Alt_ED    Score
I	396	396	C	G	TAACACACACGTGCTTACCCTACCACTTTATACCACCACCACATGCCATA	TCACCCTCACTTGTATACTGATTTTACGTACGCACACGGATGCTACAGTA	YAL069W_mRNA	MATCHED_REF	missense_variant	1	-6.60	19.53	-7.30	25.05	0.867172
I	397	397	U	C	AACACACACGTGCTTACCCTACCACTTTATACCACCACCACATGCCATAC	CACCCTCACTTGTATACTGATTTTACGTACGCACACGGATGCTACAGTAT	YAL069W_mRNA	MATCHED_REF	synonymous_variant	1	-6.90	21.90	-6.90	20.27	0.991545
```

You can see that there is a lot going here. Each row is a riboSNitch prediction for each variant. The first few columns are the chromosome, position on the chromosome, the position in the transcript, the reference allele, the alternative allele, the sequence 5' of the variant, the sequence 3' of the varaint, the gene name, whether the reference genome matched the the reference allele in the VCF file, the class of mutation as identified by VEP, whether the variant was on the positive or negative strand, and the score from the riboSNitch prediction tool we used. This file is tab-seperated and can easily be imported into R or excel for further analysis. 

### Predicting riboSNitches at different temperatures
The VariantFoldRNA pipeline has functionality for generating riboSNitch predictions over a range of temperatures. This could be useful for studying riboSNitches that are temperature sensitive. To do this, we need to specify a minimum temperature, a maximum temperature, and a temperature step. The minimum and maximum temperatures should be separated by an '@' symbol. The temperature step is the amount to increase the temperature at each step. Here is an example of what the command would look like:  

```bash
cwd=$(pwd)
variantfoldrna run \
    --ref-genome ${cwd}/test_data/yeast_ref_genome.fa  \
    --gff ${cwd}/test_data/yeast_gene_model.gff3 \
    --vcf test_data/saccharomyces_cerevisiae_subset.vcf \
    --flank-len 50 \
    --ribosnitch-prediction-tool SNPfold \
    --tmp-dir tmp_yeast \
    --out-dir yeast_ribosnitches \
    --canonical \
    --spliced \
    --temperature 10@40 \
    --temp-step 5
```
The results folder will contain a subfolder called `ribosnitch_predictions`. Inside of the `ribosnitch_predictions` contains mutiple files, one for each temperature. The file names are formatted as `combined_ribosnitch_predictions_<temperature>.txt`.

## Command Line Options
```
 Usage: variantfoldrna [OPTIONS] COMMAND [ARGS]...                                                            
                                                                                                              
                  _              _     __       _     _                                                       
 __ __ __ _  _ _ (_) __ _  _ _  | |_  / _| ___ | | __| | _ _  _ _   __ _                                      
 \ V // _` || '_|| |/ _` || ' \ |  _||  _|/ _ \| |/ _` || '_|| ' \ / _` |                                     
  \_/ \__,_||_|  |_|\__,_||_||_| \__||_|  \___/|_|\__,_||_|  |_||_|\__,_|                                     
                                                                                                              
 A pipeline for genome-wide riboSNitch prediction                                                             
                                                                                                              
╭─ Options ──────────────────────────────────────────────────────────────────────────────────────────────────╮
│ --version             -v        Show the pipeline version and exit.                                        │
│ --path                -p        Show the pipeline path and exit.                                           │
│ --install-completion            Install completion for the current shell.                                  │
│ --show-completion               Show completion for the current shell, to copy it or customize the         │
│                                 installation.                                                              │
│ --help                -h        Show this message and exit.                                                │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Commands ─────────────────────────────────────────────────────────────────────────────────────────────────╮
│ config           Show the pipeline configuration.                                                          │
│ env              Access the pipeline conda environments.                                                   │
│ info             Show information about the pipeline.                                                      │
│ run              Run the pipeline.                                                                         │
│ script           Access the pipeline scripts.                                                              │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```
```
Usage: variantfoldrna run [OPTIONS] [TARGET]                                                                 
                                                                                                              
 Run the pipeline.                                                                                            
 All unrecognized arguments are passed onto Snakemake.                                                        
                                                                                                              
╭─ Arguments ────────────────────────────────────────────────────────────────────────────────────────────────╮
│   target      [TARGET]  File(s) to generate. If None will run the pipeline 'all' rule. [default: None]     │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
╭─ Options ──────────────────────────────────────────────────────────────────────────────────────────────────╮
│ *  --tmp-dir                     -wd       PATH     [CONFIG] Path to the temporary directory               │
│                                                     [default: None]                                        │
│                                                     [required]                                             │
│ *  --out-dir                     -o        PATH     [CONFIG] Path to the output directory [default: None]  │
│                                                     [required]                                             │
│    --chunks                      -c        INTEGER  [CONFIG] The number of splits of the input files       │
│                                                     [default: -1]                                          │
│    --vcf                                   PATH     [CONFIG] Path to the VCF file [default: none]          │
│    --gff                                   PATH     [CONFIG] Path to the GFF file [default: none]          │
│    --ref-genome                  -ref      PATH     [CONFIG] Path to the reference genome file             │
│                                                     [default: none]                                        │
│    --csv                         -csv      PATH     [CONFIG] Path to the CSV file [default: none]          │
│    --flank-len                   -fl       INTEGER  [CONFIG] Number of nucleotides on either side of the   │
│                                                     SNP for riboSNitch prediction                          │
│                                                     [default: 50]                                          │
│    --spliced                     -sp                [CONFIG] Predict riboSNitches in spliced transcripts   │
│                                                     [default: True]                                        │
│    --canonical                   -cs                [CONFIG] Predict riboSNitches in canonical transcripts │
│                                                     [default: True]                                        │
│    --variant-annotation-type     -vat      TEXT     [CONFIG] Variant annotation class to use               │
│                                                     [default: All]                                         │
│    --temperature                 -t        TEXT     [CONFIG] Temperature for RNA folding (in Celsius)      │
│                                                     [default: 37.0]                                        │
│    --temp-step                   -ts       TEXT     [CONFIG] Temperature step for RNA folding (in Celsius) │
│                                                     [default: 5]                                           │
│    --ribosnitch-prediction-tool  -r        TEXT     [CONFIG] Tool to use for predicting riboSNitches       │
│                                                     (SNPfold, RipRap, RNAsnp, or remuRNA)                  │
│                                                     [default: SNPfold]                                     │
│    --rna-folding-tool            -s        TEXT     [CONFIG] Tool to use for predicting the RNA structural │
│                                                     ensembles (Only for RipRap - RNAfold or RNAstructure)  │
│                                                     [default: RNAfold]                                     │
│    --riprap-min-window           -rw       INTEGER  [CONFIG] Minimum window size for RipRap [default: 3]   │
│    --config                                FILE     Path to snakemake config file. Overrides existing      │
│                                                     config and defaults.                                   │
│                                                     [default: None]                                        │
│    --resource                    -r        PATH     Additional resources to copy to workdir at run time    │
│                                                     (relative to pipeline directory).                      │
│    --profile                     -p        TEXT     Name of profile to use for configuring Snakemake.      │
│                                                     [default: None]                                        │
│    --force                       -f                 Force the execution of pipeline regardless of already  │
│                                                     created output.                                        │
│    --dry                         -n                 Do not execute anything, and display what would be     │
│                                                     done. If you have a very large workflow, use --dry     │
│                                                     --quiet to just print a summary of the DAG of jobs     │
│    --lock                        -l                 Lock the working directory.                            │
│    --keep-resources              -R                 Keep resources after pipeline completes.               │
│    --keep-snakemake              -S                 Keep .snakemake folder after pipeline completes.       │
│    --dag                         -d        PATH     Save directed acyclic graph to file. Must end in .pdf, │
│                                                     .png or .svg                                           │
│                                                     [default: None]                                        │
│    --cores                       -c        INTEGER  Set the number of cores to use. If None will use all   │
│                                                     cores.                                                 │
│                                                     [default: None]                                        │
│    --verbose                     -v                 Run pipeline in verbose mode.                          │
│    --help-snakemake              -hs                Print the snakemake help and exit.                     │
│    --help                        -h                 Show this message and exit.                            │
╰────────────────────────────────────────────────────────────────────────────────────────────────────────────╯
```

## Trouble Shooting
If you encounter any issues with VariantFoldRNA, please open an issue on the github page. 

### FAQ:
- **Q:** I am getting an error with the normalize rule where it says one of the ID lines is too long and it is not a valid VCF file. What is going on?
  - **A:** For some reason, bcftools does not like the ID columns for some VCF files. To fix this, you can use the `remove_id.py` script located in the `test_data` folder. This script will replace the ID column with a '.'. 
