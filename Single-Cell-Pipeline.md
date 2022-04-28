We provide here our most up to date pipelines for processing and analyzing single cell and single nucleus RNA-Seq data. Our pipelines utilize [Cumulus](https://github.com/klarman-cell-observatory/cumulus) and the [Terra cloud platform environment](https://app.terra.bio/). You can read more about our updated pipelines in our recent [COVID-19 paper](https://www.nature.com/articles/s41586-021-03570-8). The pipeline performs our [preprocessing steps](https://github.com/klarman-cell-observatory/HTAPP-Pipelines/wiki/scRNA-Seq%20Preprocessing) and initial [sc/snRNA-Seq analysis](https://github.com/klarman-cell-observatory/HTAPP-Pipelines/wiki/scRNA-Seq%20Analysis) steps. 

Our pipeline includes a python script to facilitate rapid execution of the following: 
* Cellranger mkfastq (for demultiplexing the sequencing data to fastq files)
* Cellranger count (for generating the raw counts matrix) 
* Cellbender remove-background (for removing ambient RNA and empty droplets) 
* Cumulus pegasus (for data preprocessing and early analyses) 

The python script is intended to be run from a compute cluster and generates directories on both your local cluster and in the Google Bucket linked to your Terra Workspace. The script utilizes a master tracking sheet and stores input files for the steps listed above on both your cluster and in your Google Bucket. The script will generate commands you can use to run Cellranger mfkastq, Cellranger count, Cellbender remove-background and cumulus right from your command line, or files you can use to run these steps with the user interface on Terra. 

[Python script to run entire pipeline](https://github.com/klarman-cell-observatory/HTAPP-Pipelines/blob/master/HTAPP_methods_toolbox/make_terra_multipleflowcells_example.py) and [required input sample tracking sheet](https://github.com/klarman-cell-observatory/HTAPP-Pipelines/blob/master/HTAPP_methods_toolbox/sampletracking_example.csv).

In the [main folder](https://github.com/klarman-cell-observatory/HTAPP-Pipelines/tree/master/HTAPP_methods_toolbox), we also provide the sample sheets and json files created by the python script . json files are named input\*json and sample sheets are named samplesheet\*csv.
