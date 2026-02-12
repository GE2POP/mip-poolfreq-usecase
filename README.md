
### [tmp] To-do:
- ajouter une section au début qui décrit où sont les sorties principales dans l'arborescence (matrice génotypage, allfreq, depths, genofreq, comparaisons...)
- mettre qqch à la place de [the paper reference]
- ajouter les cmdes pour dl les fastq d'entrée quand on les aura mis sur un dépot
- quand raw_data dispo se mettre à la place d'un utilisateur et check que tout tourne et donne les mêmes résultats
- refaire tourner RM sans sous-dossier SVEVO_BED_MIPS >> OK
- refaire tourner VC avec des noms de sous-dossier simplifiés dans VARIANT_CALLING_SUBFOLDER (genre COMPONENTS et MIXTURES) >> OK
- refaire tourner VF sans sous-dossier SVEVO_BED_MIPS_4COMPONENTS_FILTERED (ou alors juste "COMPONENTS" comme nom ?) >> OK
- fichiers config : enlever les commentaires (paramètres non utilisés)  + simplifier les chemins en dur >> OK
- màj fichier config GeCKO DC avec un nom de DEMULT_DIR qui correspond à ce qu'on va partager comme raw_data  >> MIP_POOLFREQ_USECASE_RAW_DATA >> OK
- ajouter après chaque appel de script R que les fichiers de sortie sont dispo dans ... (mettre le chemin du dossier)


A discuter :
- j'ai renommé le fichier targeted_SNPs.list en retrieved_targeted_SNPs.list, mais je ne sais plus à quoi il sert, est-ce que c'est nécessaire de le garder  >> c'était juste pour info, on peut le supprimer si c'est pas utile
- j'ai préféré mettre les fichiers intermédiaires (créés à la main hors de GeCKO) variant_calling_converted_targeted.vcf et retrieved_targeted_SNPs.list dans le dossier de sortie GeCKO (VARIANT_CALLING/SVEVO_BED_MIPS_4COMPONENTS/GENOTYPE_GVCFS) à côté de la sortie de GeCKO, plutôt que dans un dossier GENOTYPING_MATRIX parce que ça ne correspond pas au vcf final donc ça portait à confusion je trouve >> si on fait comme ça il faut màj le champ VCF_FILE du config VF avec le bon chemin >> OK
- idem pour variant_calling_converted_targeted_filtered.vcf (le vcf final des mixtures) que j'ai préféré mettre dans VARIANT_CALLING/SVEVO_BED_MIPS_27MIXTURES/GENOTYPE_GVCFS plutôt que dans RESULTS/ALLELIC_FREQUENCIES >> OK
- j'ai renommé targeted_filtered_SNPs.list (la liste finale des SNPs de la genotyping matrix) en validated_SNPs.list >> OK
- j'ai renommé variant_calling_converted_targeted_filtered.vcf (vcf des mixtures après extraction des validated) en variant_calling_converted_targeted.vcf >> Est-ce qu'il ne  faudrait pas mettre plutot "validated_SNPs" pour reprendre qu'on comprenne que c'est la liste de la matrice de génotypage issue de Targeted + filtered ? >> oui finalement on garde variant_calling_converted_validated.vcf
- j'ai enlevé _targeted_filtered des noms des fichiers de depths et all_freqs pour ne garder que mixtures et components >> OK
- j'ai enlevé les nombres (4 et 27) des noms des fichiers de config VC et VF pour ne garder que mixtures et components >> OK
- où on met les sorties de plot_depth_per_marker.R et plot_MAF_hist.R > dans ALLELE_FREQS ou GENOTYPE_FREQS ? >> plutôt ALLELE_FREQS

Morgane: 
- Est-ce qu'il ne faudrait pas mettre ces deux lignes ne sont pas dans la partie "Genotyping matrix construction"
  VF_COMP_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VCF_FILTERING/SVEVO_BED_MIPS_4COMPONENTS_FILTERED"
  grep "^chr" ${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf | cut -f1,2 > ${VF_COMP_OUTPUT_DIR}/validated_SNPs.list >> OK
- est-ce qu'il faut laisser 4 et 27 sur les noms des subbams.list ? (je les aurait enlever pour être raccord avec le nom des config mais en meme temps c'est bien de laisser 27 mixtures pour comprendre que c'est pas 31) >> on enlève
- il faudrait rajouter: list of targeted SNPs ( mips_snp.list) used for the filtering step (VF workflow) is available in [INFO_FILES/MIPS](https://github.com/GE2POP/mip-poolfreq-usecase/tree/main/INFO_FILES/MIPS) + maj commande bcftools view -R >> OK
- dans le config_VF il est noté que le vcf doit être au format .vcf.gz mais j'ai l'impression que ça marche avec le format .vcf >> OK
- voir si on peut ajouter SCRIPT dans le path:  AF_SCRIPTS=$(realpath "mip-poolfreq/Afreq/scripts") car si on ferme la cession entre la création du real path et ${AF_SCRIPTS}/compute_allelic_freqs.sh ça ne fonctionne pas + chmod 755 ${AF_SCRIPTS}/compute_allelic_freqs.sh
  >> problème de path pour faire les calculs des depth + freq > voir notes sur mon script : mip-poolfreq-usecase.sh
- où est-ce qu'on range les fichiers workflows_infos sur git ? 
---

This repository provides the data and configuration files used in the use case presented in [the paper reference].  
Executing the following commands will reproduce the results reported in the paper.

### Dependencies, input and config files

To clone this repo:
``` bash
git clone git@github.com:GE2POP/mip-poolfreq-usecase.git
USECASE_DATA=$(realpath "mip-poolfreq-usecase")
```

To download raw sequences:
``` bash
...
```

---

To get [GeCKO](https://github.com/GE2POP/GeCKO) (v1.2.0) and [mip-poolfreq](https://github.com/GE2POP/mip-poolfreq) dependencies:
``` bash
mkdir SCRIPTS && cd SCRIPTS
git clone git@github.com:GE2POP/mip-poolfreq.git
GF_SCRIPTS=$(realpath "mip-poolfreq/Gfreq/scripts")
AF_SCRIPTS=$(realpath "mip-poolfreq/Afreq/scripts")
git clone git@github.com:GE2POP/GeCKO.git
GECKO_PATH=$(realpath "GeCKO")
chmod 755 "${GECKO_PATH}/runGeCKO.sh"
cd ..
```

GeCKO workflows require **Snakemake v7** (tested with v7.32.4) and **Singularity** (tested with v3.11.4).  
Additional steps in the following analysis also make use of **Bcftools** (tested with v1.20) and **R** (tested with v4.4.1).  

The config and cluster profiles files used to run GeCKO workflows are available in [INFO_FILES/GECKO](https://github.com/GE2POP/mip-poolfreq-usecase/tree/main/INFO_FILES/GECKO).


### Folder organization
The following directory structure can be used to organize intermediate and final outputs:
``` bash
mkdir -p RESULTS/{GeCKO,ALLELE_FREQS/{COMPONENTS,MIXTURES},GENOTYPE_FREQS}
GECKO_OUTPUTS=$(realpath "RESULTS/GeCKO")
AF_COMPONENTS=$(realpath "RESULTS/ALLELE_FREQS/COMPONENTS")
AF_MIXTURES=$(realpath "RESULTS/ALLELE_FREQS/MIXTURES")
GF_MIXTURES=$(realpath "RESULTS/GENOTYPE_FREQS")
```

### Data cleaning and read mapping 
The adapter file used for the trimming step (DC workflow) is available in [INFO_FILES/EXPERIMENT](https://github.com/GE2POP/mip-poolfreq-usecase/tree/main/INFO_FILES/EXPERIMENT).  
The Svevo reference genome used for read mapping (RM workflow) was downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900231445.1/).  
The bed file used for the remapping step (RM workflow) is available in [INFO_FILES/MIPS](https://github.com/GE2POP/mip-poolfreq-usecase/tree/main/INFO_FILES/MIPS).

``` bash
cd "$GECKO_OUTPUTS"
${GECKO_PATH}/runGeCKO.sh --workflow DataCleaning --config-file CONFIG/config_DataCleaning.yml --cluster-profile CONFIG/DC_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60
${GECKO_PATH}/runGeCKO.sh --workflow ReadMapping --config-file CONFIG/config_ReadMapping.yml --cluster-profile CONFIG/RM_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60
```

### Genotyping matrix construction

``` bash
# Variant calling among the 4 components only
cd "$GECKO_OUTPUTS"
head -n 4 WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list.txt > WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list_4components.txt
${GECKO_PATH}/runGeCKO.sh --workflow VariantCalling --config-file CONFIG/config_VariantCalling_components.yml --cluster-profile CONFIG/VC_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60

# Filtering Variant Calling output to extract MIP-targeted SNPs only
VC_COMP_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VARIANT_CALLING/COMPONENTS/GENOTYPE_GVCFS"
bcftools view -R ${USECASE_DATA}/INFO_FILES/MIPS/mips_snp.list ${VC_COMP_OUTPUT_DIR}/variant_calling_converted.vcf.gz -o ${VC_COMP_OUTPUT_DIR}/variant_calling_converted_targeted.vcf
grep "^chr" ${VC_COMP_OUTPUT_DIR}/variant_calling_converted_targeted.vcf | cut -f1,2 > ${VC_COMP_OUTPUT_DIR}/retrieved_targeted_SNPs.list # à quoi sert ce fichier ? > juste info 

# Quality filtering of the retained MIP-targeted SNPs
${GECKO_PATH}/runGeCKO.sh --workflow VcfFiltering --config-file CONFIG/config_VcfFiltering_components.yml --cluster-profile CONFIG/VF_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60
```
The final genotyping matrix (VCF file) produced by the VcfFiltering step is available in the [GENOTYPING_MATRIX folder](https://github.com/GE2POP/mip-poolfreq-usecase/tree/main/GENOTYPING_MATRIX).

### Allele frequency estimation in mixtures

``` bash
# Variant calling among the mixtures
cd "$GECKO_OUTPUTS"
tail -n +5 WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list.txt > WORKFLOWS_OUTPUTS/READ_MAPPING/subbams_list_27mixtures.txt
${GECKO_PATH}/runGeCKO.sh --workflow VariantCalling --config-file CONFIG/config_VariantCalling_mixtures.yml --cluster-profile CONFIG/VC_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60

# Filtering Variant Calling output to extract validated SNPs only
VF_COMP_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VCF_FILTERING/COMPONENTS"
grep "^chr" ${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf | cut -f1,2 > ${VF_COMP_OUTPUT_DIR}/validated_SNPs.list
VC_MIX_OUTPUT_DIR="WORKFLOWS_OUTPUTS/VARIANT_CALLING/MIXTURES/GENOTYPE_GVCFS"
bcftools view -R ${VF_COMP_OUTPUT_DIR}/validated_SNPs.list ${VC_MIX_OUTPUT_DIR}/variant_calling_converted.vcf.gz -o ${VC_MIX_OUTPUT_DIR}/variant_calling_converted_targeted.vcf

# Compute mixtures' SNP read depths and allele frequencies
cd ${AF_MIXTURES}
${AF_SCRIPTS}/compute_allelic_freqs.sh ${VC_MIX_OUTPUT_DIR}/variant_calling_converted_targeted.vcf mixtures

# Compute components' SNP read depths and allele frequencies
cd ${AF_COMPONENTS}
${AF_SCRIPTS}/compute_allelic_freqs.sh ${VF_COMP_OUTPUT_DIR}/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf components
```
The SNP read depth and allele frequency files for the components and mixtures are available in the [ALLELE_FREQS folder](https://github.com/GE2POP/mip-poolfreq-usecase/tree/main/ALLELE_FREQS).

### Evaluation of genotype frequency accuracy and comparison with expected values
For a complete description of the scripts, required inputs, and expected outputs, please refer to the [mip-poolfreq Gfreq documentation](https://github.com/GE2POP/mip-poolfreq/tree/main/Gfreq).

#### Set variables
``` bash
cd "$USECASE_DATA"
vcf=$(realpath "GENOTYPING_MATRIX/04__Genotype_Locus1_Sample_Locus2_Filtered.vcf")
allele_freqs_mix=$(realpath "ALLELE_FREQS/ref_allelic_freqs_mixtures_targeted_filtered.tsv")
depths_mix=$(realpath "ALLELE_FREQS/total_depths_mixtures_targeted_filtered.tsv")
libs=$(realpath "INFO_FILES/EXPERIMENT/corresp_comp_genotypes_libnames.tsv")
allele_freqs_comp=$(realpath "ALLELE_FREQS/ref_allelic_freqs_components_targeted_filtered.tsv")
exp_freqs_mix=$(realpath "INFO_FILES/EXPERIMENT/expected_geno_freqs_mixtures.tsv")
depths_comp=$(realpath "ALLELE_FREQS/total_depths_components_targeted_filtered.tsv")
exp_freqs_comp=$(realpath "INFO_FILES/EXPERIMENT/expected_geno_freqs_components.tsv")
min_depth=40
subsampling_step=30
depth_files_list=$(realpath "ALLELE_FREQS/depth_files.list")
```

#### Plot depth per marker
``` bash
out_dir=$(realpath "${AF_MIXTURES}/plot_depth_per_marker")
mkdir -p "${out_dir}"
Rscript "${GF_SCRIPTS}/plot_depth_per_marker.R" \
  -d "$depth_files_list" \
  -l "$min_depth" \
  -o "$out_dir"
```

#### Compare estimated freqs with expected freqs
``` bash
out_dir=$(realpath "${GF_MIXTURES}/evaluate_frequency_accuracy")
mkdir -p "$out_dir"
Rscript "${GF_SCRIPTS}/evaluate_frequency_accuracy.R" \
  -v "$vcf" \
  --allele_freqs_mix "$allele_freqs_mix" \
  --depths_mix "$depths_mix" \
  --exp_freqs_mix "$exp_freqs_mix" \
  -t "$min_depth" \
  --allele_freqs_comp "$allele_freqs_comp" \
  --depths_comp "$depths_comp" \
  --exp_freqs_comp "$exp_freqs_comp" \
  -l "$libs" \
  -s "$subsampling_step" \
  -o "$out_dir"
```

#### Compute MAF values
``` bash
out_dir=$(realpath "${AF_MIXTURES}/plot_MAF_hist")
mkdir -p "$out_dir"
Rscript "${GF_SCRIPTS}/plot_MAF_hist.R" \
  -v "$vcf" \
  -l "$libs" \
  -o "$out_dir"
```





