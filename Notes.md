## Nextflow installation 
curl -s https://get.nextflow.io | bash

chmod +x nextflow

export NXF_HOME="/proj/snic2022-23-502/private/Fruitloop/Code/"

## Nextflow load
module load bioinfo-tools Nextflow/20.10.0

## Quality controll and trimming
module load bioinfo-tools Nextflow/20.10.0 MultiQC/1.12 fastp/0.23.2



