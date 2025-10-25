
### [tmp] To-do:
- refaire tourner le mapping sans sous-dossier SVEVO_BED_MIPS
- fichiers config : enlever les commentaires (paramètres non utilisés)
- màj fichier config GeCKO DC avec un nom de DEMULT_DIR qui correspond à ce qu'on va partager comme raw_data
- quand raw_data dispo se mettre à la place d'un utilisateur et check que tout tourne et donne les mêmes résultats

---

To clone this repo:
``` bash
git clone git@github.com:GE2POP/mip-poolfreq-usecase.git
```

To download raw sequences:
``` bash
...
```

## Commands used to obtain the results presented in the paper

Get GeCKO and mip-poolfreq dependencies:
``` bash
mkdir SCRIPTS && cd SCRIPTS
git clone git@github.com:GE2POP/mip-poolfreq.git
gf_scripts=$(realpath "mip-poolfreq/scripts/genotypeFreqEstimation/scripts")
af_scripts=$(realpath "mip-poolfreq/scripts/alleleFreqEstimation")
git clone git@github.com:GE2POP/GeCKO.git
gecko_path=$(realpath GeCKO)
chmod 755 "${gecko_path}/runGeCKO.sh"
cd ..
```

### Preamble
GeKCO workflows require snakemake v7.32.4 and singularity.  
The config and cluster profiles files used to run the workflows are available in INFO_FILES/GECKO.

### Data cleaning and read mapping 
The adapter file used for the trimming step (DC workflow) is available in INFO_FILES/EXPERIMENT.  
The reference genome used to map the reads (RM workflow) is available at [https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900231445.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900231445.1/)  
The bed file used for the remapping step (RM workflow) is available in INFO_FILES/MIPS.

``` bash
${gecko_path}/runGeCKO.sh --workflow DataCleaning --config-file CONFIG/config_DataCleaning.yml --cluster-profile CONFIG/DC_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60
${gecko_path}/runGeCKO.sh --workflow ReadMapping --config-file CONFIG/config_ReadMapping.yml --cluster-profile CONFIG/RM_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60
```

### Genotyping matrix construction

``` bash
head -n 4 WORKFLOWS_OUTPUTS/READ_MAPPING/SVEVO_BED_MIPS/subbams_list.txt > WORKFLOWS_OUTPUTS/READ_MAPPING/SVEVO_BED_MIPS/subbams_list_4components.txt
${gecko_path}/runGeCKO.sh --workflow VariantCalling --config-file CONFIG/config_VariantCalling_4components.yml --cluster-profile CONFIG/VC_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60

cd ${GENOTYPING_MATRIX}
bcftools view -R ${GENOTYPING_MATRIX}/mips_snp.list ${GECKO_OUTPUTS}/WORKFLOWS_OUTPUTS/VARIANT_CALLING/SVEVO_BED_MIPS_4COMPONENTS/GENOTYPE_GVCFS/variant_calling_converted.vcf.gz -o variant_calling_converted_targeted.vcf
grep "^chr" variant_calling_converted_targeted.vcf | cut -f1,2 > targeted_SNPs.list
${gecko_path}/runGeCKO.sh --workflow VcfFiltering --config-file CONFIG/config_VcfFiltering_4components.yml --cluster-profile CONFIG/VF_CLUSTER_PROFILE_SGE --jobs 20 --latency-wait 60
```

### Allele frequency estimation
*Requires bcftools*

### Evaluation of genotype frequency accuracy and comparison with expected values
*Requires R*
