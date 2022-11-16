## Nextflow installation 
curl -s https://get.nextflow.io | bash

chmod +x nextflow

export NXF_HOME="/proj/snic2022-23-502/private/Fruitloop/Code/"

## Nextflow load
module load bioinfo-tools Nextflow/20.10.0

## Quality controll and trimming
module load bioinfo-tools Nextflow/20.10.0 MultiQC/1.12 fastp/0.23.2


## Running main_nf
nextflow run main.nf --rawreads "/proj/snic2022-23-502/private/Fruitloop/Data/Sequences/Uppsala/*.gz" --outdirtrimmed "/proj/snic2022-23-502/private/Fruitloop/Res/QualityControll/Uppsala" --outdirqc "/proj/snic2022-23-502/private/Fruitloop/Data/Trimmed/Uppsala" -c nextflow.config -profile uppmax --project "snic2022-22-1048" --clusterOptions "-M rackham" -resume

