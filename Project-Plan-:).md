# 1. Background

Sorghum is one of the earliest domesticated food crops (Wendorf et al. 1992). The origin of the cereal is expected to be in the west of Africa. It is one of the most important cereal crops today. There are several studies investigating the genome of the grain, most comparing wild type to domesticated. Wild type has more diversity and the domesticated variants show signs of selection (Mace et al. 2013). The allele frequency is skewed towards certain features, many of which are known to be beneficial properties for grain production, suggesting the selection to be artificial and man made. Many of the features are in regulatory sequences.

There are several studies investigating linguistic groups of Africa, correlating their geographical position, migration patterns and genetic variation (Schlebusch & Jakobsson 2018). One of the methods used is Principal Component Analysis (PCA) on SNPs of different linguistic populations, which can be used to generate representations of the diversity, found to significantly resemble the geographic location of the sampled populations(Gurdasani et al. 2015).

There are multiple proposed origins of agricultural practice in Africa. One origin of agricultural practices could be in east-Africa were introduced by interaction Eurasian populations may have occurred, shown by ancient admixture (Gurdasani et al. 2015). The practices should then have spread to the south, evidenced by lactase persistence genes with east-African origin in south-Africa populations(Schlebusch et al. 2012). Another possible origin of the agricultural practices is the Bantu group, which expanded from west-Africa east and southwards 3000-4000 years ago (Patin et al. 2017). The group had prior to the expansion adapted agricultural practices. This expansion may be particularly noteworthy for this project due to the suspected origin of Sorghum.

There are many studies that investigate either Sorghum or the human populations, but there are, from what the client or the project group could find, no studies that correlate both of them.

# 2. Goals
The large-scale goal is to find variation between the indigenous species through variant calling. This could then in a bigger study be used to investigate how crop diversity is related to domestication by different linguistic groups of Africa and their migration. Examining patterns of neutral as well as adaptive evolution with correlation with agricultural practices, could give insight in the interactions between crops species and human farming populations.

This project will mainly focus on implementing the variant calling procedure as a pipeline. If time allows, the group will perform a Principal Component Analysis of the crop variants to correlate to geography and linguistic groups of Africa.

# 3. Project specifications (or similar)
The first step would be to develop a preprocessing step for the Sorghum bicolor data. Some time may have to be devoted to learning how to set up Nextflow. This should then be followed by development of the variant calling pipeline, using GATK4 that should be available in UPPMAX. Functional annotation of the SNPs may be done using the snpEFF tool available in GATK4. Then appropriate post processing steps should be added, completing the main pipeline.

The group will then attempt to do some simple analysis through PCA & admixture. These analyses could be used to compare crop diversity to geographical data (coordinates) to find patterns of domestication. This may, however, according to our client, require doing down sampling beforehand.

If further time is available the project may also include using the variant calling pipeline on chloroplast genome. But this will only be done if the project is ahead of schedule by the 12th of December. 

# 4. Time plan
See appendix A.

# 5. Organization
Since the group is small, having a single leader is redundant. The group believes in being able to come to decisions through discussion and if needed through voting. During meeting roles for the meeting will be assigned, but certain communication and documentation roles may be fixed. (see Appendix B Group Contract for more details).

Weekly tasks for the group will be fixed and the tasks will be segregated each week - according to the workflow. To streamline this each part of the project will have a person responsible.

