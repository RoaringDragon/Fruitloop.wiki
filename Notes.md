## Nextflow installation 
curl -s https://get.nextflow.io | bash

chmod +x nextflow

export NXF_HOME="/proj/snic2022-23-502/private/Fruitloop/Code/"


# Quality controll
module load bioinfo-tools Nextflow/20.10.0 Nextflow/20.10.0 MultiQC/1.12 fastp/0.23.2 tmux

# Pipeline
module load ioinfo-tools Nextflow/20.10.0 Nextflow/20.10.0 bwa-mem2/2.2.1-20211213-edc703f


