
### To-do:
- mettre qqch à la place de [the paper reference]
- quand raw_data dispo se mettre à la place d'un utilisateur et check que tout tourne et donne les mêmes résultats
- ajouter après chaque appel de script R que les fichiers de sortie sont dispo dans ... (mettre le chemin du dossier)
- mettre les fichiers workflows_infos dans INFO_FILES/GECKO/WORKFLOW_INFO
- dire que single genotype seed pool de la publi = component ici

### à réfléchir : 
- Est-ce qu'il ne faudrait pas mettre ces deux lignes dans la partie "Genotyping matrix construction"
  VF_COMP_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VCF_FILTERING/SVEVO_BED_MIPS_4COMPONENTS_FILTERED"
  grep "^chr" ${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf | cut -f1,2 > ${VF_COMP_OUTPUT_DIR}/validated_SNPs.list



---


# mip-poolfreq use case: wheat mixture analysis

This repository provides the data, configuration files, and analysis commands used in the use case presented in [paper reference].

The analysis demonstrates how **MIP-based targeted sequencing data** can be processed to estimate **genotype frequencies in wheat mixtures** using the `mip-poolfreq` toolkit.

The workflow combines three analysis modules:

- **`GeCKO`**  
preprocessing of sequencing reads, read mapping, and variant calling

- **`Afreq`** (`mip-poolfreq`)  
extraction of reference allele frequencies and sequencing depths from VCF files

- **`Gfreq`** (`mip-poolfreq`)  
estimation and evaluation of genotype frequencies in mixtures

Users can either directly inspect the data and results used in the paper, or regenerate the outputs by following the commands described below.

*Note: In this documentation, the term “**components**” is used to refer to what is called “single-genotype seed pools” in our publication.*

## Accessing the results
This repository is organized by analysis outputs, reflecting the main steps of the study. It provides direct access to the main datasets and results.

### Genotyping matrix
- [`04__Genotype_Locus1_Sample_Locus2_Filtered.vcf`](GENOTYPING_MATRIX/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf)  
Final SNP genotyping matrix used in the study.
This multi-sample VCF file contains the genotypes of the component libraries at the validated SNP markers used for genotype frequency estimation.

- [`validated_SNPs.list`](GENOTYPING_MATRIX/validated_SNPs.list)  
List of SNP positions retained after variant filtering.
These loci correspond to the markers used in the downstream analyses.

### Allele frequency tables
Allele frequencies and sequencing depths extracted from the VCF files using `Afreq`.

- [`ref_allelic_freqs_components.tsv`](ALLELE_FREQS/ref_allelic_freqs_components.tsv)  
Reference allele frequencies for each SNP in the component libraries.

- [`ref_allelic_freqs_mixtures.tsv`](ALLELE_FREQS/ref_allelic_freqs_mixtures.tsv)  
Reference allele frequencies for each SNP in the mixtures.

- [`total_depths_components.tsv`](ALLELE_FREQS/total_depths_components.tsv)  
Sequencing depth per SNP in the component libraries.

- [`total_depths_mixtures.tsv`](ALLELE_FREQS/total_depths_mixtures.tsv)  
Sequencing depth per SNP in the mixtures.

### Depth summaries
Summary statistics and diagnostic plots of sequencing depth across SNP markers.

- [`mean_depth_per_marker.tsv`](ALLELE_FREQS/depth/mean_depth_per_marker.tsv)  
Mean read depth per SNP across samples.

- [`depth_per_marker_boxplots.png`](ALLELE_FREQS/depth/depth_per_marker_boxplots.png)  
Distribution of sequencing depth across markers.

### MAF summaries
Minor allele frequency statistics computed from the component genotypes.

- [`MAFs.tsv`](ALLELE_FREQS/maf/MAFs.tsv)  
Minor allele frequency values for each SNP.

- [`MAF_hist.png`](ALLELE_FREQS/maf/MAF_hist.png)  
Histogram of MAF values.

- [`marker_set_upsetplot.png`](ALLELE_FREQS/maf/marker_set_upsetplot.png)  
UpSet plot showing shared and component-specific SNP markers.

### Genotype frequency estimation

- [`genotype_frequencies.tsv`](GENOTYPE_FREQS/genotype_frequencies.tsv)  
Estimated genotype frequencies of each component in every mixture, inferred using Gfreq.

### Evaluation of estimation accuracy
- [`GENOTYPE_FREQS/eval`](GENOTYPE_FREQS/eval) directory   
Evaluation of genotype frequency estimation accuracy using `Gfreq eval`, including comparisons between estimated and expected mixture compositions.

This directory contains:
  - comparisons between expected and estimated genotype frequencies
  - bias and error statistics
  - analyses of the effect of SNP subsampling
  - analyses of the effect of depth-based weighting

For a detailed description of these outputs, see the `Gfreq eval` [documentation](https://github.com/GE2POP/mip-poolfreq/tree/main/Gfreq).

### Additional input and metadata files
The repository also provides a set of input and metadata files used throughout the analysis, grouped in the `INFO_FILES` directory.

#### Experimental metadata
Files in [`INFO_FILES/EXPERIMENT`](INFO_FILES/EXPERIMENT) describe the biological material and expected compositions used in the study.

- [`TKW.tsv`](INFO_FILES/EXPERIMENT/TKW.tsv)  
Thousand-kernel weight values for the component genotypes.

- [`adapter_file.txt`](INFO_FILES/EXPERIMENT/adapter_file.txt)  
Adapter sequences used for read trimming in the DataCleaning workflow.

- [`corresp_comp_genotypes_libnames.tsv`](INFO_FILES/EXPERIMENT/corresp_comp_genotypes_libnames.tsv)  
Correspondence table between component genotype names and library names.

- [`expected_geno_freqs_components.tsv`](INFO_FILES/EXPERIMENT/expected_geno_freqs_components.tsv)  
Expected genotype frequencies for the component libraries, used as controls in evaluation analyses.

- [`expected_geno_freqs_mixtures.tsv`](INFO_FILES/EXPERIMENT/expected_geno_freqs_mixtures.tsv)  
Expected genotype frequencies for the artificial mixtures, used to evaluate estimation accuracy.

#### MIP target definition files
- [`mips_snp.list`](INFO_FILES/MIPS/mips_snp.list)  
List of SNP positions targeted by the MIP panel.

- [`mips_zones.bed`](INFO_FILES/MIPS/mips_zones.bed)  
BED file describing the genomic regions targeted during read remapping.

#### GeCKO configuration files
The [`INFO_FILES/GECKO`](INFO_FILES/GECKO) directory contains the GeCKO workflow configuration files used to reproduce the analysis (see [GeCKO configuration files](#gecko-configuration-files)).

## Reproducing the analysis
Our workflow proceeds through the following steps:

- Data preprocessing and read mapping with **`GeCKO`**
- Variant calling and SNP filtering
- Extraction of allele frequencies with **`Afreq`**
- Estimation and evaluation of genotype frequencies with **`Gfreq`**

It assumes the following project structure:

<pre>
<em>mip-poolfreq-usecase/</em>
│
├── <em>vars.sh</em>                     # <em>provided in this repository</em>
│
├── <em>INFO_FILES/</em>                 # <em>provided in this repository</em>
│   ├── <em>EXPERIMENT</em>
│   ├── <em>GECKO</em>
│   └── <em>MIPS</em>
│
├── <strong>RAW_DATA/                   # downloaded sequencing reads
│
├── REFERENCE/                  # downloaded reference genome
│   └── Svevo.fasta
│
├── SCRIPTS/                    # analysis tools
│   ├── GeCKO/
│   └── mip-poolfreq.sif
│
└── RESULTS/                    # outputs generated when reproducing the analysis
    ├── GeCKO/
    ├── ALLELE_FREQS/
    └── GENOTYPE_FREQS/</strong>
</pre>

Directories `RAW_DATA`, `REFERENCE`, `SCRIPTS` and `RESULTS` will be generated automatically by the commands described below.

### Clone this repository
``` bash
git clone git@github.com:GE2POP/mip-poolfreq-usecase.git
cd mip-poolfreq-usecase
```

### Dependencies
Before starting the analysis, the following software must be available in the execution environment:

- **Snakemake** – used to run the GeCKO workflows
- **Apptainer / Singularity** – used to run the mip-poolfreq container

Tested with:
```
Snakemake    7.32.4
Apptainer    ≥ 3.11
```

The **GeCKO** and **mip-poolfreq** repositories will be downloaded locally in the next section.

### Download raw sequencing data
Raw sequencing reads used in the study are available from the Recherche Data Gouv repository.

Download and extract the dataset:
``` bash
mkdir -p RAW_DATA
curl -L -o RAW_DATA/RAW_DATA.zip \
    "https://entrepot.recherche.data.gouv.fr/api/access/dataset/:persistentId/?persistentId=doi:10.57745/HUHNZK"
unzip RAW_DATA/RAW_DATA.zip -d RAW_DATA
rm RAW_DATA/RAW_DATA.zip
```

The sequencing reads will be extracted to:  
`RAW_DATA/`

### Download reference genome
The read mapping step requires the Svevo durum wheat reference genome (assembly GCA_900231445.1).

Download and extract the genome:
``` bash
mkdir -p REFERENCE
curl -L \
"https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/900/231/445/GCA_900231445.1_Svevo.v1/GCA_900231445.1_Svevo.v1_genomic.fna.gz" \
| gunzip \
| sed -E 's/^>.*chromosome: ([0-9][AB]).*/>chr\1/' \
> REFERENCE/Svevo.fasta
```
The reference genome will be stored at:  
`REFERENCE/Svevo.fasta`


### Retrieve analysis tools
#### Download the mip-poolfreq container
The `mip-poolfreq` container provides the two command-line tools used in this analysis:

- **Afreq** – extraction of allele frequencies and sequencing depths
- **Gfreq** – genotype frequency estimation and evaluation

Download the container from **GHCR**:
``` bash
mkdir -p SCRIPTS
apptainer pull SCRIPTS/mip-poolfreq.sif docker://ghcr.io/ge2pop/mip-poolfreq:latest
```

#### Retrieve GeCKO workflows
Clone the GeCKO repository:
``` bash
mkdir -p SCRIPTS
git clone git@github.com:GE2POP/GeCKO.git SCRIPTS/GeCKO
```

#### Prepare working directories
Create the result directory structure:
``` bash
mkdir -p RESULTS/{GeCKO,ALLELE_FREQS/{COMPONENTS,MIXTURES},GENOTYPE_FREQS}
```

#### GeCKO configuration files
The GeCKO configuration files used in this study are provided in:  
[INFO_FILES/GECKO](INFO_FILES/GECKO)

This folder contains two types of configuration files:
1.	**Workflow configuration files**, which define input file paths and tool parameters
2.	**Cluster profile configuration files**, which define how jobs are submitted to a computing cluster

The workflow configuration files can be used as provided, as they already contain relative paths matching the repository structure described in this guide.

However, the cluster profile files listed below must be adapted to your local computing environment before launching the workflows:
- `INFO_FILES/GECKO/DC_CLUSTER_PROFILE/config.yaml`
-	`INFO_FILES/GECKO/RM_CLUSTER_PROFILE/config.yaml`
-	`INFO_FILES/GECKO/VC_CLUSTER_PROFILE/config.yaml`
-	`INFO_FILES/GECKO/VF_CLUSTER_PROFILE/config.yaml`

These files define scheduler-specific parameters such as queue names, memory requirements, and thread allocation. Guidance for adapting them is available in the GeCKO documentation:
-	[DataCleaning profile](https://github.com/GE2POP/GeCKO/tree/main/DATA_CLEANING#a-the-profile-configyaml-file)
-	[ReadMapping profile](https://github.com/GE2POP/GeCKO/tree/main/READ_MAPPING#a-the-profile-configyaml-file)
-	[VariantCalling profile](https://github.com/GE2POP/GeCKO/tree/main/VARIANT_CALLING#a-the-profile-configyaml-file)
-	[VcfFiltering profile](https://github.com/GE2POP/GeCKO/tree/main/VCF_FILTERING#a-the-profile-configyaml-file)

### Environment variables

Set-up predefined environment variables:
``` bash
source vars.sh
```

This file defines paths used throughout the workflow (data directories, tools, outputs).

### Data cleaning and read mapping
The first step consists of preprocessing sequencing reads from both the **component** and **mixture samples**, and mapping them to the reference genome using **GeCKO**.

Run the DataCleaning workflow:
``` bash
(
  cd "$GECKO_OUTPUTS"
  ${GECKO_PATH}/runGeCKO.sh \
    --workflow DataCleaning \
    --config-file ${CONFIG_PATH}/config_DataCleaning.yml \
    --cluster-profile ${CONFIG_PATH}/DC_CLUSTER_PROFILE_SGE \
    --jobs 20 \
    --latency-wait 60
)
```

Then run the ReadMapping workflow:
``` bash
(
  cd "$GECKO_OUTPUTS"
  ${GECKO_PATH}/runGeCKO.sh \
    --workflow ReadMapping \
    --config-file ${CONFIG_PATH}/config_ReadMapping.yml \
    --cluster-profile ${CONFIG_PATH}/RM_CLUSTER_PROFILE_SGE \
    --jobs 20 \
    --latency-wait 60
)
```

These steps produce cleaned mapped reads in:  
`WORKFLOWS_OUTPUTS/READ_MAPPING/`


### Genotyping matrix construction
#### Variant calling on mixture components
Variant calling is first performed on the four mixture components only.

``` bash
(
  cd "$GECKO_OUTPUTS"

  head -n 4 WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list.txt \
  > WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list_components.txt

  ${GECKO_PATH}/runGeCKO.sh \
    --workflow VariantCalling \
    --config-file ${CONFIG_PATH}/config_VariantCalling_components.yml \
    --cluster-profile ${CONFIG_PATH}/VC_CLUSTER_PROFILE_SGE \
    --jobs 20 \
    --latency-wait 60
)
```
This step will produce an unfiltered VCF file:  
`variant_calling_converted.vcf.gz`

#### Extract MIP-targeted SNPs
Only SNPs targeted by the MIP panel are retained.

``` bash
apptainer exec "${MIP_POOLFREQ_SIF}" bcftools view \
  -R ../../INFO_FILES/MIPS/mips_snp.list \
  "${VC_COMP_OUTPUT_DIR}/variant_calling_converted.vcf.gz" \
  -o "${VC_COMP_OUTPUT_DIR}/variant_calling_converted_targeted.vcf"
```

#### Quality filtering
Run the GeCKO VcfFiltering workflow:

``` bash
(
  cd "$GECKO_OUTPUTS"
  ${GECKO_PATH}/runGeCKO.sh \
    --workflow VcfFiltering \
    --config-file ${CONFIG_PATH}/config_VcfFiltering_components.yml \
    --cluster-profile ${CONFIG_PATH}/VF_CLUSTER_PROFILE_SGE \
    --jobs 20 \
    --latency-wait 60
)
```

The resulting filtered VCF file (`04__Genotype_Locus1_Sample_Locus2_Filtered.vcf`) constitutes the final genotyping matrix used in the downstream analyses.


### Allele frequency estimation
#### Variant calling on mixtures
Variant calling is then performed on the mixture samples.

``` bash
(
  cd "$GECKO_OUTPUTS"

  tail -n +5 WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list.txt \
    > WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list_mixtures.txt

  "${GECKO_PATH}/runGeCKO.sh" \
    --workflow VariantCalling \
    --config-file "${CONFIG_PATH}/config_VariantCalling_mixtures.yml" \
    --cluster-profile "${CONFIG_PATH}/VC_CLUSTER_PROFILE_SGE" \
    --jobs 20 \
    --latency-wait 60
)
```

#### Restrict the mixture VCF to validated SNPs
The list of validated SNPs is derived from the filtered component VCF and used to restrict the mixture VCF to the same marker set.

``` bash
grep "^chr" "${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  | cut -f1,2 \
  > "${VF_COMP_OUTPUT_DIR}/validated_SNPs.list"

apptainer exec "${MIP_POOLFREQ_SIF}" bcftools view \
  -R "${VF_COMP_OUTPUT_DIR}/validated_SNPs.list" \
  "${VC_MIX_OUTPUT_DIR}/variant_calling_converted.vcf.gz" \
  -o "${VC_MIX_OUTPUT_DIR}/variant_calling_converted_validated.vcf"
```

#### Allele frequency estimation in mixtures
Reference allele frequencies and total sequencing depths are computed from the VCF files using mip-poolfreq ***Afreq estimate***.

``` bash
apptainer exec "${MIP_POOLFREQ_SIF}" Afreq estimate \
  --vcf "${VC_MIX_OUTPUT_DIR}/variant_calling_converted_validated.vcf" \
  --out-prefix ${AF_MIXTURES}/mixtures
```

This produces the following files:
- `mixtures_ref_allelic_freqs.tsv`
- `mixtures_total_depths.tsv`

#### Allele frequency estimation in components
The same is done for components:

``` bash
apptainer exec "${MIP_POOLFREQ_SIF}" Afreq estimate \
  --vcf "${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  --out-prefix ${AF_COMPONENTS}/components
```
and produces:
- `components_ref_allelic_freqs.tsv`
- `components_total_depths.tsv`

#### Restrict the components Afreq files to SNPs found in mixtures
```
awk 'NR==FNR {key[$1 FS $2]=1; next}
    (($1 FS $2) in key)' ${AF_MIXTURES}/mixtures_ref_allelic_freqs.tsv ${AF_COMPONENTS}/components_ref_allelic_freqs.tsv > ${AF_COMPONENTS}/components_ref_allelic_freqs_mixtureValidated.tsv

awk 'NR==FNR {key[$1 FS $2]=1; next}
    (($1 FS $2) in key)' ${AF_MIXTURES}/mixtures_total_depths.tsv ${AF_COMPONENTS}/components_total_depths.tsv > ${AF_COMPONENTS}/components_total_depths_mixtureValidated.tsv
```

### Genotype frequency estimation
Estimate genotype frequencies in mixtures using mip-poolfreq ***Gfreq estimate***.

``` bash
apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq estimate \
  --vcf "${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  --allele_freqs "${AF_MIXTURES}/mixtures_ref_allelic_freqs.tsv" \
  --depths "${AF_MIXTURES}/mixtures_total_depths.tsv" \
  --libs "${EXP_FILE_PATH}/corresp_comp_genotypes_libnames.tsv" \
  --min_depth 40 \
  --output_file "${GF_MIXTURES}/genotype_frequencies.tsv"
```

### Evaluation of genotype frequency accuracy
Compare estimated genotype frequencies to the expected mixture composition to assess estimation accuracy (using ***Gfreq eval***).

``` bash
out_dir="${GF_MIXTURES}/eval"
mkdir -p "${out_dir}"

apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq eval \
  --vcf "${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  --allele_freqs_mix "${AF_MIXTURES}/mixtures_ref_allelic_freqs.tsv" \
  --depths_mix "${AF_MIXTURES}/mixtures_total_depths.tsv" \
  --exp_freqs_mix "${EXP_FILE_PATH}/expected_geno_freqs_mixtures.tsv" \
  --min_depth 40 \
  --allele_freqs_comp "${AF_COMPONENTS}/components_ref_allelic_freqs_mixtureValidated.tsv" \
  --depths_comp "${AF_COMPONENTS}/components_total_depths_mixtureValidated.tsv" \
  --exp_freqs_comp "${EXP_FILE_PATH}/expected_geno_freqs_components.tsv" \
  --libs "${EXP_FILE_PATH}/corresp_comp_genotypes_libnames.tsv" \
  --sampling_step 5 \
  --sampling_reps 20 \
  --sampling_seed 123 \
  --out_dir "${out_dir}"
```

### Additional analyses
#### Depth per marker
Compute the mean read depth for each SNP marker across samples and generate a boxplot of depth distributions.

``` bash
printf "%s\n%s\n" \
"${AF_COMPONENTS}/components_total_depths.tsv" \
"${AF_MIXTURES}/mixtures_total_depths.tsv" \
> "${USECASE_DATA}/ALLELE_FREQS/depth_files.list"

apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq depth \
  --depth_files_list "${USECASE_DATA}/ALLELE_FREQS/depth_files.list" \
  --hline 40 \
  --out_dir "${USECASE_DATA}/ALLELE_FREQS/depth"
```

#### Minor allele frequency distribution
Compute minor allele frequencies (MAF) across SNP markers in the component libraries and visualize their distribution.

``` bash
apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq maf \
  --vcf "${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  --libs "${EXP_FILE_PATH}/corresp_comp_genotypes_libnames.tsv" \
  --out_dir "${USECASE_DATA}/ALLELE_FREQS/maf"
```
