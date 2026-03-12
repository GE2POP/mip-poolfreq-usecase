
### To-do:
- ajouter une section au début qui décrit où sont les sorties principales dans l'arborescence (matrice génotypage, allfreq, depths, genofreq, comparaisons...) (ne pas oublier mips_snp.list)
- mettre qqch à la place de [the paper reference]
- quand raw_data dispo se mettre à la place d'un utilisateur et check que tout tourne et donne les mêmes résultats
- ajouter après chaque appel de script R que les fichiers de sortie sont dispo dans ... (mettre le chemin du dossier)
- faire script ou bloc avec toutes les variables de chemins isolées à exécuter juste avant de commencer les analyses
- mettre les fichiers workflows_infos dans INFO_FILES/GECKO/WORKFLOW_INFO ?

### Fait :
- refaire tourner RM sans sous-dossier SVEVO_BED_MIPS
- refaire tourner VC avec des noms de sous-dossier simplifiés dans VARIANT_CALLING_SUBFOLDER (genre COMPONENTS et MIXTURES)
- refaire tourner VF sans sous-dossier SVEVO_BED_MIPS_4COMPONENTS_FILTERED (ou alors juste "COMPONENTS" comme nom ?) >> j'ai mis COMPONENTS
- fichier targeted_SNPs.list supprimé

### à réfléchir : 
- Est-ce qu'il ne faudrait pas mettre ces deux lignes dans la partie "Genotyping matrix construction"
  VF_COMP_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VCF_FILTERING/SVEVO_BED_MIPS_4COMPONENTS_FILTERED"
  grep "^chr" ${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf | cut -f1,2 > ${VF_COMP_OUTPUT_DIR}/validated_SNPs.list



---


# mip-poolfreq use case: wheat mixture analysis

This repository provides the data, configuration files, and analysis commands used in the use case presented in [paper reference].

The goal of this repository is twofold:

1. **Provide direct access to the data and results used in the study**  

2. **Allow users to reproduce the analysis pipeline step by step**  

The analysis demonstrates how **MIP-based targeted sequencing data** can be processed to estimate **genotype frequencies in wheat mixtures** using the `mip-poolfreq` toolkit.

The workflow combines three main components:

- **GeCKO**  
preprocessing of sequencing reads, read mapping, and variant calling

- **Afreq** (`mip-poolfreq`)  
extraction of reference allele frequencies and sequencing depths from VCF files

- **Gfreq** (`mip-poolfreq`)  
estimation and evaluation of genotype frequencies in mixtures


## Repository structure
The repository is organized by analysis outputs, reflecting the main steps of the study.

```
GENOTYPING_MATRIX/
    Final SNP genotyping matrix used for downstream analyses

ALLELE_FREQS/
    Allele frequency and sequencing depth tables extracted from VCF files
    as well as summary plots and statistics

GENOTYPE_FREQS/
    Estimated genotype frequencies in mixtures and evaluation results

INFO_FILES/
    Configuration files, experimental metadata, and MIP design files
```

Users can either directly inspect the data and results used in the paper, or regenerate the outputs by following the commands described below.

## Accessing the results
[... décrire les fichiers principaux avec leur chemin ...]

## Reproducing the analysis
Our workflow proceeds through the following steps:

- Data preprocessing and read mapping with GeCKO
- Variant calling and SNP filtering
- Extraction of allele frequencies with Afreq
- Estimation and evaluation of genotype frequencies with Gfreq

Raw sequencing data can be downloaded from the public data repository associated with the study.

### Clone the repository
First clone this repository:

``` bash
git clone git@github.com:GE2POP/mip-poolfreq-usecase.git
cd mip-poolfreq-usecase

USECASE_DATA=$(realpath .)
```

### Dependencies and software
The analysis relies on the following software:

- **GeCKO** for preprocessing, read mapping and variant calling
- **Snakemake** to run GeCKO workflows
- **mip-poolfreq** for allele and genotype frequency analyses
- **Apptainer / Singularity** to run the mip-poolfreq container

Tested versions:
```
Snakemake    7.32.4
Apptainer    ≥ 3.11
```

### Download raw sequencing data
Raw sequencing reads used in the study are available from the Recherche Data Gouv repository.

Download and extract the dataset:
``` bash
mkdir -p RAW_DATA && cd RAW_DATA && \
curl -L -o RAW_DATA.zip \
"https://entrepot.recherche.data.gouv.fr/api/access/dataset/:persistentId/?persistentId=doi:10.57745/HUHNZK"
unzip RAW_DATA.zip
rm RAW_DATA.zip
cd ..
```

The sequencing reads will be extracted to:  
`RAW_DATA/`

### Download reference genome
The read mapping step requires the Svevo durum wheat reference genome (assembly GCA_900231445.1).

Download and extract the genome:
``` bash
mkdir -p REFERENCE && cd REFERENCE && \
curl -L https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/900/231/445/GCA_900231445.1_Svevo.v1/GCA_900231445.1_Svevo.v1_genomic.fna.gz \
| gunzip > Svevo.fasta
cd ..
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
mkdir -p SCRIPTS && cd SCRIPTS && \
apptainer pull mip-poolfreq.sif docker://ghcr.io/ge2pop/mip-poolfreq:latest
MIP_POOLFREQ_SIF=$(realpath mip-poolfreq.sif)
cd ..
```

#### Retrieve GeCKO workflows
Clone the GeCKO repository:
``` bash
cd SCRIPTS
git clone git@github.com:/GE2POP/GeCKO.git
GECKO_PATH=$(realpath GeCKO)
cd ..
```

GeCKO documentation is available [here](https://github.com/GE2POP/GeCKO).


#### Prepare working directories
Create the result directory structure:
``` bash
mkdir -p RESULTS/{GeCKO,ALLELE_FREQS/{COMPONENTS,MIXTURES},GENOTYPE_FREQS}
GECKO_OUTPUTS=$(realpath "RESULTS/GeCKO")
AF_COMPONENTS=$(realpath "RESULTS/ALLELE_FREQS/COMPONENTS")
AF_MIXTURES=$(realpath "RESULTS/ALLELE_FREQS/MIXTURES")
GF_MIXTURES=$(realpath "RESULTS/GENOTYPE_FREQS")
CONFIG_PATH=$(realpath "INFO_FILES/GECKO")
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

### Data cleaning and read mapping
The first step consists of preprocessing sequencing reads from both the **component** and **mixture samples**, and mapping them to the reference genome using **GeCKO**.

Run the DataCleaning workflow:
``` bash
cd "$GECKO_OUTPUTS"
${GECKO_PATH}/runGeCKO.sh \
  --workflow DataCleaning \
  --config-file ${CONFIG_PATH}/config_DataCleaning.yml \
  --cluster-profile ${CONFIG_PATH}/DC_CLUSTER_PROFILE_SGE \
  --jobs 20 \
  --latency-wait 60
```

Then run the ReadMapping workflow:
``` bash
${GECKO_PATH}/runGeCKO.sh \
  --workflow ReadMapping \
  --config-file ${CONFIG_PATH}/config_ReadMapping.yml \
  --cluster-profile ${CONFIG_PATH}/RM_CLUSTER_PROFILE_SGE \
  --jobs 20 \
  --latency-wait 60
```

These steps produce cleaned mapped reads in:  
`WORKFLOWS_OUTPUTS/READ_MAPPING/`


### Genotyping matrix construction
#### Variant calling on mixture components
Variant calling is first performed on the four mixture components only.

``` bash
cd "$GECKO_OUTPUTS"

head -n 4 WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list.txt \
> WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list_components.txt

${GECKO_PATH}/runGeCKO.sh \
  --workflow VariantCalling \
  --config-file ${CONFIG_PATH}/config_VariantCalling_components.yml \
  --cluster-profile ${CONFIG_PATH}/VC_CLUSTER_PROFILE_SGE \
  --jobs 20 \
  --latency-wait 60
```
This step will produce an unfiltered VCF file:  
`variant_calling_converted.vcf.gz`

#### Extract MIP-targeted SNPs
Only SNPs targeted by the MIP panel are retained.

``` bash
VC_COMP_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VARIANT_CALLING/COMPONENTS/GENOTYPE_GVCFS"

apptainer exec "${MIP_POOLFREQ_SIF}" bcftools view \
  -R ../../INFO_FILES/MIPS/mips_snp.list \
  "${VC_COMP_OUTPUT_DIR}/variant_calling_converted.vcf.gz" \
  -o "${VC_COMP_OUTPUT_DIR}/variant_calling_converted_targeted.vcf"
```

#### Quality filtering
Run the GeCKO VcfFiltering workflow:

``` bash
${GECKO_PATH}/runGeCKO.sh \
  --workflow VcfFiltering \
  --config-file ${CONFIG_PATH}/config_VcfFiltering_components.yml \
  --cluster-profile ${CONFIG_PATH}/VF_CLUSTER_PROFILE_SGE \
  --jobs 20 \
  --latency-wait 60
```

The resulting filtered VCF file (`04__Genotype_Locus1_Sample_Locus2_Filtered.vcf`) constitutes the final genotyping matrix used in the downstream analyses.


### Allele frequency estimation
#### Variant calling on mixtures
Variant calling is then performed on the mixture samples.

``` bash
cd "$GECKO_OUTPUTS"

tail -n +5 WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list.txt \
  > WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list_mixtures.txt

"${GECKO_PATH}/runGeCKO.sh" \
  --workflow VariantCalling \
  --config-file "${CONFIG_PATH}/config_VariantCalling_mixtures.yml" \
  --cluster-profile "${CONFIG_PATH}/VC_CLUSTER_PROFILE_SGE" \
  --jobs 20 \
  --latency-wait 60
```

#### Restrict the mixture VCF to validated SNPs
The list of validated SNPs is derived from the filtered component VCF and used to restrict the mixture VCF to the same marker set.

``` bash
VF_COMP_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VCF_FILTERING/COMPONENTS"
VC_MIX_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VARIANT_CALLING/MIXTURES/GENOTYPE_GVCFS"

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
  --vcf "${GECKO_OUTPUTS}/${VC_MIX_OUTPUT_DIR}/variant_calling_converted_validated.vcf" \
  --out-prefix ${AF_COMPONENTS}/mixtures
```

This produces the following files:
- `mixtures_ref_allelic_freqs.tsv`
- `mixtures_total_depths.tsv`

#### Allele frequency estimation in components
The same is done for components:

``` bash
apptainer exec "${MIP_POOLFREQ_SIF}" Afreq estimate \
  --vcf "${GECKO_OUTPUTS}/${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  --out-prefix ${AF_COMPONENTS}/components
```
and produces:
- `components_ref_allelic_freqs.tsv`
- `components_total_depths.tsv`

### Genotype frequency estimation
Genotype frequencies in mixtures are estimated using mip-poolfreq ***Gfreq estimate***.

``` bash
out_file=$(realpath "${GF_MIXTURES}/genotype_frequencies.tsv")

apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq estimate \
  -v "${GECKO_OUTPUTS}/${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  -a "${AF_MIXTURES}/mixtures_ref_allelic_freqs.tsv" \
  -d "${AF_MIXTURES}/mixtures_total_depths.tsv" \
  -l "${USECASE_DATA}/INFO_FILES/EXPERIMENT/corresp_comp_genotypes_libnames.tsv" \
  -t 40 \
  -o "${out_file}"
```

### Evaluation of genotype frequency accuracy
Estimated genotype frequencies are compared with the expected mixture composition using ***Gfreq eval***.

``` bash
out_dir=$(realpath "${GF_MIXTURES}/compare_with_expected_frequencies")
mkdir -p "${out_dir}"

apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq eval \
  -v "${GECKO_OUTPUTS}/${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  --allele_freqs_mix "${AF_MIXTURES}/mixtures_ref_allelic_freqs.tsv" \
  --depths_mix "${AF_MIXTURES}/mixtures_total_depths.tsv" \
  --exp_freqs_mix "${USECASE_DATA}/INFO_FILES/EXPERIMENT/expected_geno_freqs_mixtures.tsv" \
  --allele_freqs_comp "${AF_COMPONENTS}/components_ref_allelic_freqs.tsv" \
  --depths_comp "${AF_COMPONENTS}/components_total_depths.tsv" \
  --exp_freqs_comp "${USECASE_DATA}/INFO_FILES/EXPERIMENT/expected_geno_freqs_components.tsv" \
  -l "${USECASE_DATA}/INFO_FILES/EXPERIMENT/corresp_comp_genotypes_libnames.tsv" \
  -t 40 \
  -o "${out_dir}"
```

### Additional analyses
#### Depth per marker
``` bash
printf "%s\n%s\n" \
"${AF_COMPONENTS}/components_total_depths.tsv" \
"${AF_MIXTURES}/mixtures_total_depths.tsv" \
> "${USECASE_DATA}/ALLELE_FREQS/depth_files.list"

apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq depth \
  -d "${USECASE_DATA}/ALLELE_FREQS/depth_files.list" \
  -l 40 \
  -o "${USECASE_DATA}/ALLELE_FREQS/plot_depth_per_marker"
```

#### Minor allele frequency distribution
``` bash
apptainer exec "${MIP_POOLFREQ_SIF}" Gfreq maf \
  -v "${GECKO_OUTPUTS}/${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf" \
  -l "${USECASE_DATA}/INFO_FILES/EXPERIMENT/corresp_comp_genotypes_libnames.tsv" \
  -o "${USECASE_DATA}/ALLELE_FREQS/plot_MAF_hist"
```
