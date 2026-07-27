### Frequently Asked Questions (FAQ)
#### AutoGVP is running too slow. How can I improve this run-time?
The runtime varies and is machine-specific, but there are multiple ways to decrease runtime. 
You can try to add more stringent filters for your vcf when running ```01-filter_vcf.sh```. 
Currently, the [default filtering](https://github.com/diskin-lab-chop/AutoGVP/blob/2e6ffb69305de91a645f3f8343fdc00f7280e280/scripts/01-filter_vcf.sh#L19) retains only ```PASS``` variants, but users can add additional criteria such as read depth and allele frequencies to filter out common variants.

```bash
# define default filters
cmd="bcftools view -f 'PASS,.' $vcf_file"
```

#### What if I want to use a different version of ClinVar database or submission files?
You can use any version of the ClinVar database. 
We provide June 2026 versions of ClinVar variant and submission summary files via download by executing `scripts/download_db_files.sh`.
Alternatively, you can place any version of these files in the `data/` directory and supply these as arguments when running AutoGVP. 

#### Why do you recommend lift over of AutoPVS1 gene symbols if not using VEP v104?
As of AutoGVP v2.0.1, AutoPVS1 hg38 uses gene symbols from VEP 104.
Therefore, we recommended to either run VEP v104 to ensure optimal tool compatibility. 
Alternatively, if using VEP > v104, we recommend to lift over the gene symbols in the `PVS1.level` file located in the AutoPVS1 data folder using this [custom python script](https://github.com/d3b-center/D3b-DGD-Collaboration/blob/main/scripts/update_gene_symbols.py) where `hgnc_tsv` is the gene name database TSV file from the monthly HGNC server [here](https://ftp.ebi.ac.uk/pub/databases/genenames/hgnc/archive/monthly/tsv/). 

Alternatively, [D3b-AutoPVS1 v2.0.0](https://github.com/d3b-center/D3b-autoPVS1) has been modified to use VEP 105 symbols, so this is a more straightforward run option if your VCFs are annotated with v105. 

Example command, with results used to replace `PVS1.level` file:
```python
python3 D3b-DGD-Collaboration/scripts/update_gene_symbols.py -g hgnc_complete_set_2021-06-01.txt -f PVS1.level -z GENE level -u GENE -o results --explode_records 2> old_new.log
```

#### What is the recommended `conflict_res` option?
We have ```most_severe``` and ```latest``` as options when running ```run_autogvp.sh``` as to allow the user to tailor for their use-case. Although we have not seen major differences from our testing, there may be some more specific cases where this matters.
The default is to use the “latest” submission based on the assumption that technology and methods get better over time (re: variant predictions).
However, if the latest entries are deposited around the same time period in the ClinVar database, it may be more appropriate to use the ```most_severe```. 
We strongly recommend manual inspection for genes of interest.

#### How can I create my own Concept ID list?
You can find a current list of MedGen Concept IDs and their associated diseases in the `MedGenIDMappings.txt.gz` file [here](https://ftp.ncbi.nlm.nih.gov/pub/medgen/) and filter on diseases of interest.
Provide this file as a text file of Concept IDs with no column header.
We provide two Concept ID lists in the `data/` folder: 
1. A [full disease Concept ID list](https://github.com/diskin-lab-chop/AutoGVP/blob/main/data/clinvar_all_disease_concept_ids.txt) pulled from the `disease_names` text file on the [ClinVar FTP](https://ftp.ncbi.nlm.nih.gov/pub/clinvar/). This file was filtered for IDs for which `Category == "disease"`, and disease IDs associated with `"Not specified"` and `"Not provided"` were removed.    
2. A [CPG-associated Concept ID list](https://github.com/diskin-lab-chop/AutoGVP/blob/main/data/clinvar_cpg_concept_ids.txt), including only those concept IDs associated with variants in [214 cancer predisposition genes](https://github.com/diskin-lab-chop/AutoGVP/blob/main/data/cancer-predisposition-genes.txt). Gene-concept ID associations can be pulled from the `gene_condition_source_id` text file on the ClinVar FTP. 

Both lists were derived from ClinVar FTP files pulled on 10/05/2023. 

#### Why is there a CAVATICA version?
CAVATICA is a open and public cloud-based tool that uses our workflow based on upstream Kids First workflows([Germline SNV Annotations](https://github.com/kids-first/kf-germline-workflow/blob/v0.4.4/docs/GERMLINE_SNV_ANNOT_README.md), [Pathogenicity-Preprocessing](https://github.com/d3b-center/D3b-Pathogenicity-Preprocessing)).
The Kids First germline harmonization workflow contains custom annotations.
This workflow is intended for users that wish to apply the standard KidsFirst workflows to their data or AutoGVP to harmonized Kids First datasets. 
