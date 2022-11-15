## Nextflow installation 
curl -s https://get.nextflow.io | bash

chmod +x nextflow

export NXF_HOME="/proj/snic2022-23-502/private/Fruitloop/Code/"

## Nextflow load
module load bioinfo-tools Nextflow/20.10.0

## FastQC and MultiQC and Trimming
module load FastQC/0.11.9 MultiQC/1.12 trimmomatic/0.39

