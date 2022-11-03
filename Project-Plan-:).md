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

Weekly tasks for the group will be fixed and the tasks will be segregated each week - according to the workflow. To streamline this each part of the project will have a person responsible. This includes reading up on that part, and all potential sub-parts, before the group starts on that part (according to timeplan), and making sure that the part is finished on time (according to timeplan). Each person will NOT be solely responsible for performing their respective parts. 

| Processes | Responsibility |
| :-----: | :-----: |
| Preprocessing | Kaavya |
| Pipeline design(Nextflow) | Carl |
| Variant calling(GATK4) | Andreas |
| Post Processing | Kaavya |
| Admixture | Carl* |
| PCA Analysis | Carl* | 
| Chloroplast | Andreas |

_*preliminarily depends on how far the project have reached at that point_

# 6. Documentation
The group will strive to perform as much documentation as possible during the project.
Since the project will include coding we will create a git with this wiki page.
Meetings will be documented with meeting protocols. Andreas will be responsible for keeping track of the protocols.
The group will record the work hours in a work log:
[Work log](https://docs.google.com/spreadsheets/d/1oKCmliXkgwdl5BZcQwrez2YUrIMIlPcXxeSVOev58ps/edit?usp=sharing )

# 7. Communication plan

| Stakeholder | Purpose | Form of communication | Frequency | Responsible |
|:--------: | :-------: | :------:| :-----:| :-----: |
| Group | Coordination & Work |  Whatsapp | All times | Group |
| Group | Coordination & Work | Meetings | Alternating days | Group |
| Client | Insight & Advice | Email | As needed | Kaavya |
| Client | Insight & Advice | Meetings | Weekly | Group |
| Supervisor | Insight & Advice | Email | As needed | Carl |
| Supervisor | Insight & Advice | Meetings | Weekly | Group |

<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-270f8fc0-7fff-2801-f9ef-3e3502ae2907"><h1 dir="ltr" style="line-height:1.38;margin-top:20pt;margin-bottom:6pt;"><span style="font-size:20pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">8. Risk analysis&nbsp;</span></h1><br /><div dir="ltr" style="margin-left:-7.5pt;" align="left">

Risk | Probability (1-5) | Consequence (1-5) | Risk value (Prob*Con) | Proactive action | Responsible
-- | -- | -- | -- | -- | --
Fail to reach primary goal | 1 | 5 | 5 | Work efficiently, Keep schedule | Group is responsible for keeping pace
Uppmax maintenance | 3 | 2.5 | 7.5 | Plan around | University to inform, Group needs to pay attention announcements
Sickness | 3 | 1.5 | 4.5 | Stay warm, Extra work after recovery | Self
Tools | 2.5 | 3 | 7.5 | Find alternative, Seek support | Group





#  9. References
Insert citations to scientific publications, websites etc. throughout the text and list the references here. Use the IBG styles for references. See “Presenting Science” https://ibg.uu.se/digitalAssets/334/c_334486-l_1-k_presenting-science-2019-en-tryck.pdf

[Gurdasani D, Carstensen T, Tekola-Ayele F, Pagani L, Tachmazidou I, Hatzikotoulas K, Karthikeyan S, Iles L, Pollard MO, Choudhury A, Ritchie GRS, Xue Y, Asimit J, Nsubuga RN, Young EH, Pomilla C, Kivinen K, Rockett K, Kamali A, Doumatey AP, Asiki G, Seeley J, Sisay-Joof F, Jallow M, Tollman S, Mekonnen E, Ekong R, Oljira T, Bradman N, Bojang K, Ramsay M, Adeyemo A, Bekele E, Motala A, Norris SA, Pirie F, Kaleebu P, Kwiatkowski D, Tyler-Smith C, Rotimi C, Zeggini E, Sandhu MS. 2015. The African Genome Variation Project shapes medical genetics in Africa. Nature 517: 327–332.](https://www.zotero.org/google-docs/?lTYcoe)

[Mace ES, Tai S, Gilding EK, Li Y, Prentis PJ, Bian L, Campbell BC, Hu W, Innes DJ, Han X, Cruickshank A, Dai C, Frère C, Zhang H, Hunt CH, Wang X, Shatte T, Wang M, Su Z, Jun L, Lin X, Godwin ID, Jordan DR, Wang J. 2013. Whole-genome sequencing reveals untapped genetic potential in Africa’s indigenous cereal crop sorghum - PMC. WWW document 27 August 2013: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3759062/. Accessed 1 November 2022.](https://www.zotero.org/google-docs/?lTYcoe)

[Patin E, Lopez M, Grollemund R, Verdu P, Harmant C, Quach H, Laval G, Perry GH, Barreiro LB, Froment A, Heyer E, Massougbodji A, Fortes-Lima C, Migot-Nabias F, Bellis G, Dugoujon J-M, Pereira JB, Fernandes V, Pereira L, Van der Veen L, Mouguiama-Daouda P, Bustamante CD, Hombert J-M, Quintana-Murci L. 2017. Dispersals and genetic adaptation of Bantu-speaking populations in Africa and North America. Science 356: 543–546.](https://www.zotero.org/google-docs/?lTYcoe)

[Schlebusch CM, Jakobsson M. 2018. Tales of Human Migration, Admixture, and Selection in Africa. Annual Review of Genomics and Human Genetics 19: 405–428.](https://www.zotero.org/google-docs/?lTYcoe)
[Schlebusch CM, Skoglund P, Sjödin P, Gattepaille LM, Hernandez D, Jay F, Li S, De Jongh M, Singleton A, Blum MGB, Soodyall H, Jakobsson M. 2012. Genomic variation in seven Khoe-San groups reveals adaptation and complex African history. Science (New York, NY) 338: 374–379.](https://www.zotero.org/google-docs/?lTYcoe)

[Wendorf F, Close AE, Schild R, Wasylikowa K, Housley RA, Harlan JR, Królik H. 1992. Saharan exploitation of plants 8,000 years BP. Nature 359: 721–724.](https://www.zotero.org/google-docs/?lTYcoe)

# Appendix 
## Appendix A - [Time table, Gantt chart])https://docs.google.com/spreadsheets/d/1D2hRlHyhQ82dMtjmvURvRwRUexcHZOiJr19ncEZDV0E/edit#gid=0)
## Appendix B - [Group contract](https://github.com/RoaringDragon/Fruitloop/wiki/Group-Contract)



