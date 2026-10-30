# #FlavonoidFriday
This repository provides additional background to the #FlavonoidFriday posts. #FlavonoidFriday is maintained by the [PuckerLab](https://www.pbb.uni-bonn.de).

## Introduction ##
The flavonoid biosnythesis is one of the best studied specialized metabolism pathways in plants. Flavonoids are produced by almost all land plants, but specific branches of this pathway are not present in all species. Flavonol biosynthesis, flavone biosynthesis, anthocyanin biosnythesis, and proanthocyanidin biosynthesis are some branches of the flavonoid biosynthesis. Products of these branches have different functions and the enzymes might compete for substrate when branches are active at the same time. Therefore, the gene expression of all players in this pathway is tightly regulated by a number of transcription factors (see Transcriptional Regulation). Fig. 1 provides a simplified overview of the flavonoid biosynthesis ([Pucker et al., 2020](https://doi.org/10.3390/plants9091103), [Grünig et al., 2025](https://doi.org/10.1186/s12870-025-08006-3)).


<a href="https://doi.org/10.1186/s12870-025-08006-3">
<img alt="Flavonoid biosynthesis pathway overview" src="https://github.com/bpucker/figures/blob/main/flavonoid_biosynthesis_Gruenig2025.png?raw=true"  width="600">
</a>  


Fig. 1: Simplified overview of the flavonoid biosynthesis. Source: [Grünig et al., 2025](https://doi.org/10.1186/s12870-025-08006-3).


Flavonoids are transported from the site of biosynthesis (ER) into the central vacuole. Two potential flavonoid transport routes have been proposed: (1) transport across the tonoplast mediated by membrane-bound transport proteins and (2) vesicle-mediated transport with or without an involvement of the Golgi apparatus (Fig. 2, [Pucker & Selmar, 2022](https://doi.org/10.3390/plants11070963), [Grünig et al., 2025](https://doi.org/10.1186/s12870-025-08006-3)). It is important to note that previously suggested GST is probably not involved in this process, because it has an enzymatic activity in the anthocyanin biosynthesis (Eichenberger et al., 2023).

<a href="https://doi.org/10.1186/s12870-025-08006-3">
<img alt="Intracellular flavonoid transport overview" src="https://github.com/bpucker/figures/blob/main/anthocyanin_transport_Gruenig2025.png?raw=true" width="600">
</a>  

Fig. 2: Simplified overview of the intracellular flavonoid transport. Source: [Pucker & Selmar, 2022](https://doi.org/10.3390/plants11070963).


### Transcriptional Regulation ###
The sophisticated regulatory network of the flavonoid biosnythesis contains members of numerous transcription factor families. Among the important families are MYBs, bHLHs, WD40s, NACs, and WRKYs. Some MYBs, bHLHs, and WD40s form a complex which is called MBW. More information about the MYBs is available through the **[MybMonday](https://github.com/bpucker/MybMonday)**.

### Mutual Exclusion of Anthocyanins and Betalains ###
While the flavonoid biosynthesis is present in (almost) all land plants, certain branches are not. One famous example is the mutual exclusion of anthocyanins and betalains in the Caryophyllales ([Pucker&Khan, 2026](https://doi.org/10.1111/plb.70254)). The yellow to red betalains are tyrosine-derived pigment group which replaced anthocyanins in several families of the Caryophyllales. Both pigments have never reported together in the same tissue and the same species. Please see [Timoneda *et al*., 2019](https://doi.org/10.1111/nph.15980) for a recent review of the complex pigment evolution in the Caryophyllales. Our latest publication on the topic explains why there are no anthocyanins in the betalain-pigmented Caryophyllales: [Pucker et al., 2024](https://doi.org/10.1111/nph.19341).


### Automatic annotation of the flavonoid biosynthesis ###
Do you have a new transcriptome and genome assembly of a plant species? If you are interested in studying the flavonoid biosynthesis, [KIPEs](https://github.com/bpucker/KIPEs) [(Pucker et al., 2020)](https://doi.org/10.3390/plants9091103) could be helpful. KIPEs produces an annotation of the flavonoid biosynthesis players based on knowledge about the flavonoid biosynthesis in other species (Fig. 3). A table of the involved genes and phylogenetic trees of all players in the pathways can serve as basis to investigate the flavonoid biosynthesis in a new species. KIPEs is freely available for download via GitHub. Additionally, we operate a web server for convenient use: [KIPEs web server](https://pbb-tools.de/KIPEs/). The latest version also enables the annotation of the carotenoid biosynthesis: [Rempel et al., 2023](https://doi.org/10.1371/journal.pone.0294342).

<a href="https://doi.org/10.1371/journal.pone.0294342">
<img alt="KIPEs3 workflow" src="https://journals.plos.org/plosone/article/figure/image?size=large&id=10.1371/journal.pone.0294342.g001"  width="300">
</a>  

Fig. 3: KIPEs workflow. Source: [Rempel et al., 2023](https://doi.org/10.1371/journal.pone.0294342).

### Intraspecific anthocyanin loss - a frequent event during evolution ###
Accessions of many plant species lack anthocyanin pigmentation. This is often visible when flowers of individual plants appear white instead of red or blue. These evolutionary color changes are not randomly affecting genes in the anthocyanin biosynthesis, but are mostly affecting transcription factors. The most frequently affected transcription factor in the anthocyanin activating R2R3-MYB. Read more about this topic in a systematic assessment of available studies: [Recinos & Pucker, 2024](https://doi.org/10.1186/s12870-024-05316-w).

<a href="https://doi.org/10.1186/s12870-024-05316-w">
<img alt="Phylogenetic distribution of anthocyanin loss events" src="https://github.com/bpucker/figures/blob/main/phylogenetic_distribution_antho_loss_MarinRecinos2024.png?raw=true"  width="600">
</a>  

Fig. 4: Phylogenetic distribution of anthocyanin loss events. Source: [Marin-Recinos & Pucker, 2024](https://doi.org/10.1186/s12870-024-05316-w).

### Conservation of the anthocyanin biosynthesis during evolution ###
While the anthocyanin biosynthesis is generally believed to be highly conserved during evolution, many recent findings question this long standing belief. For example, a rewiring occurred in the Poaceae, in which a different MYB transcription factor lineage is responsible for controlling the anthocyanin biosynthesis genes and the arGST function is fulfilled by Bz2, which is not an ortholog of An9 or TT19, but has been recruited independently ([Khatun et al., 2025](https://doi.org/10.1101/2025.09.21.677584)). The Caryophyllales are well known for the substitution of anthocyanin biosynthesis by betalains and the repeated loss of the anthocyanin biosynthesis ([Timoneda et al., 2019](https://doi.org/10.1111/nph.15980), [Pucker et al., 2024](https://doi.org/10.1111/nph.19341)). Recently, a loss of the anthocyanin biosynthesis has been identified in the Cucurbitaceae thus further questioning the conservation of this pigment biosynthesis pathway ([Choudhary et al., 2026](https://doi.org/10.1111/tpj.71136)).

### Anthocyanin biosynthesis is still a hot topic ###
Despite almost 200 years of research on the anthocyanin biosynthesis, there is still huge potential for significant discoveries. Many knowledge gaps exist and most of the available knowledge is restricted to some model organisms. The current knowledge, the limitations of our understanding, and important research questions for the future have been summarized by [Choudhary et al., 2026](https://doi.org/10.1111/plb.70283).

<a href="https://doi.org/10.1111/plb.70283">
<img alt="Discoveries connected to anthocyanin research" src="https://github.com/bpucker/figures/blob/main/anthocyanin_research_over_time.png?raw=true"  width="600">
</a>  

Fig. 5: Discoveries connected to anthocyanin research. Source: [Choudhary et al., 2026](https://doi.org/10.1111/plb.70283).



### Recommended reviews about the flavonoid biosynthesis ###
There are several excellent resources to get an overview of the flavonoid biosynthesis. This is an incomplete list:

Winkel-Shirley, 2001: Flavonoid Biosynthesis. A Colorful Model for Genetics, Biochemistry, Cell Biology, and Biotechnology. doi:[10.1104/pp.126.2.485](https://doi.org/10.1104/pp.126.2.485)

Grotewold, 2006: The Science of Flavonoids. [Book published by Springer](https://www.springer.com/de/book/9780387288215)

Tohge _et al_., 2017: Current understanding of the pathways of flavonoid biosynthesis in model and crop plants. doi:[10.1093/jxb/erx177](https://doi.org/10.1093/jxb/erx177)

Davies _et al._, 2024: The evolution of flavonoid biosynthesis. doi: [10.1098/rstb.2023.0361](https://doi.org/10.1098/rstb.2023.0361).

Grünig _et al._, 2025: Diversity and Ecological Functions of Anthocyanins. doi: [10.1186/s12870-025-08006-3](https://doi.org/10.1186/s12870-025-08006-3).

Choudhary et al., 2026: Almost 200 Years of Anthocyanin Research: What We Know, What We Assume, and What Remains Unknown. doi: [10.1111/plb.70283](https://doi.org/10.1111/plb.70283).


## Social media posts with addtional background ##

### (1) General Flavonoid Biosynthesis Overview ###
> **Post:** Flavonoids are a large group of phenylalanine-derived specialized metabolites in plants. Branches of the biosynthesis lead to flavonols, anthocyanins, proanthocyanins, flavones, and others. #FlavonoidFriday

<img alt="Flavonoid biosynthesis pathway overview (Tweet #1)" src="https://pbs.twimg.com/media/Eu4yOCfWYAIMKxJ?format=jpg&name=4096x4096"  width="400">
(Figure source: [Pucker et al., 2020](https://doi.org/10.3390/plants9091103))

The background about this tweet is described above in the general introduction to the flavonoid biosynthesis.


### (2) Flavonol biosynthesis is an old branch of the flavonoid biosynthesis ###
> **Post:** Flavonols are an evolutionary old group of flavonoids. Their functions include UV & ROS protection, but also signaling & regulation of developmental processes. Flavonol production is triggered by biotic and abiotic factors #FlavonoidFriday

<img alt="Flavonol biosynthesis pathway (Tweet #2)" src="https://pbs.twimg.com/media/EvVYRu-XUAY864Q?format=png&name=900x900"  width="400">


### (3) Anthocyanins are colourful pigments ###
> **Post:** Anthocyanins (Greek: 'blue flower') are pigments with pH-dependent colours ranging from red to blue. Their functions include attraction of animals for pollination & seed dispersal, but also protection against abiotic stressors. #FlavonoidFriday

<img alt="Anthocyanins (Tweet #3)" src="https://pbs.twimg.com/media/EvVbCduXMAEDII8?format=jpg&name=medium"  width="400">

While anthocyanins are well known for their colour, it is likely that additional functions in stress response might be even more important (reviewed by Landi et al., 2015).


### (4) Proanthocyanidins are responsible for seed coat colouration ###
> **Post:** Proanthocyanidins (PA) are responsible for a dark appearance of seed coats. The biosynthesis of PAs is not completely understood and probably differs between species #FlavonoidFriday

<img alt="Proanthocyanidins (Tweet #4)" src="https://pbs.twimg.com/media/EwyzS7hWYAI6zQZ?format=jpg&name=medium"  width="400">

LAR and ANR are involved in the PA biosynthesis in many species. However, A. thaliana lacks LAR, but is still able to produce proanthocyanidins which provide a dark colouration to the seed coat. This indicates that there must be a PA biosynthesis pathway which does not require LAR.


### (5) Dietary Flavonoids ###

> **Post:** Flavonoids are abundant phytochemicals in fruits and vegetables. Health and nutritional benefits were reported for several flavonoids including antioxidant and anti-inflammatory functions #FlavonoidFriday

<img alt="Dietary Flavonoids (Tweet #5)" src="https://pbs.twimg.com/media/ExYtlWkWEAEworj?format=jpg&name=4096x4096" width="400">
(Figure source: [Ahn-Jarvis et al., 2019](https://doi.org/10.3390/antiox8070202))

Flavonoids are not just responsible for beautiful flower phenotypes. These molecules can also be beneficial for human health. Flavonoids in the human diet and the potential for biomedical/biotechnological applications in the future were recently reviewed by [Ahn-Jarvis et al.](https://doi.org/10.3390/antiox8070202). They discus the releveance of increasing the bioavailability of flavonoids through agricultural engineering and targeted food design. The anti-proliferative, antioxidant, anti-inflammatory, and estrogenic activities of flavonoids could be harnessed to support classical treatments. While flavonoids show promising effects in cellular studies, the applied concentrations are almost impossible to reach with conventional food products. Changing the food processing might be one option to enhance the bioavailability. However, the bioavailability of flavonoids also depends on host factors like age and gender. Further research is required to understand the relevance of the nutrition in complex diseases.


### (6) Colours of Anthocyanins ###

> **Post:** Pelargonidin, cyanidin, peonidin, delphinidin, petunidin and malvidin are among the most common precursors of anthocyanins. #FlavonoidFriday

<img alt="Colours of Anthocyanins (Tweet #6)" src="https://pbs.twimg.com/media/EygvdJdWEAoTWyK?format=jpg&name=900x900" width="400">

Pelargonidin (Pg), cyanidin (Cy), peonidin (Pn), delphinidin (Dp), petunidin (Pt) and malvidin (Mv) are the six most common anthocyanidins ([Sun et al., 2012](https://onlinelibrary.wiley.com/doi/full/10.1002/rcm.6209)). Anthocyanidins are unstable until sugar groups are attached. This modification step converts anthocyanidins (aglycones) into anthcyanins. Anthocyanins are contribute to a wide range of colours ranging from red to mangenta (cyanin), from orange to red (pelargonin), and from magenta to purple (delphinin) ([Ferreyra et al., 2012](https://doi.org/10.3389/fpls.2012.00222)).


### (7) Replacement of Anthocyanins by Betalains ###

> **Post:** While anthocyanins are present in most plant species, they are replaced by another group of pigments in some families of the Caryophyllales: betalains. #FlavonoidFriday
(src:https://doi.org/10.1111/nph.15980)

<img alt="Replacement of Anthocyanins by Betalains (Tweet #7)" src="https://pbs.twimg.com/media/EzEFv8lWEAAoA3H?format=jpg&name=large" width="400">

Both pigments (anthocyanins and betalains) were never observed together in the same plant which resulted in the mutual exclusion theory. A molecular mechanism which could cause this mutual exclusion is not known yet. Betalains do not occur in plant species outside the Caryophyllales. The current knowledge about the evolution of the betalain biosynthesis was recently reviewed in [Timoneda et al., 2019](https://doi.org/10.1111/nph.15980).


### (8) Anthocyanins - more than just colourful ###

> **Post:** Anthocyanins are not just colourful pigments, but have additional funtions: 1) metal-chelating agent 2) photoprotection & antioxidant 3) modulator of ROS signaling 4) delay of senescence #FlavonoidFriday

<img alt="Anthocyanins - more than just colourful (Tweet #8)" src="https://pbs.twimg.com/media/Ezou1oRWQAApjzb?format=png&name=900x900" width="400">

Anthocyanins are well known for the colouring of flowers and other plant tissue. However, the evolution of these pigments might not only be due to the colour. It is possible that additional functions provided evolutionary advantages. A publication by [Landi et al., 2015](https://doi.org/10.1016/j.envexpbot.2015.05.012) describes some of these functions:
1) Anthocyanins can serve as metal-chelating agents.
2) Anthocyanins can have a photoprotective and antioxidant effect.
3) The ROS signaling can be modulated by anthocyanins.
4) It seems that anthocyanins can delay senescencs that is promoted by nutient deficiency.
The functions and possible also additional ones can contribute differently to the evolutionary value of anthocyanins in numerous land plant species.


### (9) Red leaf colour of _Perilla frutescens_ ###

> **Post:** A relative increase of anthocyanin biosynthesis over flavonol biosynthesis seems to explain the leaf colour difference between the Perilla frutescens cultivars JIZI1 and JIZI2. #FlavonoidFriday

<img alt="Red leaf colour of _Perilla frutescens_ (Tweet #9)" src="https://pbs.twimg.com/media/E0MY1HHWQAgGKgN?format=png&name=900x900" width="400">

_Perilla frutescens_ is a Chinese plant with nutritional and medical use. Flavonoids are probably an important factor. The varieties JIZI1 and JIZI2 differ in the (relative) amount of accumulated flavonoids. The green vs. red leaf colour difference indicates that anthocyanins might be involved. Differential expression analysis revealed 15 enzymes involved in this pathway. [Jiang et al., 2020](https://doi.org/10.1038/s41598-020-73274-y) state that 109 flavones, 33 flavonols, 27 flavonoids, 22 anthocyanins, 20 flavanones, and 12 isoflavones differ in their concentration between both cultivars. A gene expression analysis of the flavonoid biosynthesis shows up-regulation of almost all steps except for CHI and FLS. This might suggest (1) a general up-regulation of the pathway and (2) that the flux is directed towards anthocyanins and away from flavonols.

However, several open questions remain:
1) Why are DFR and ANS not up-regulated on all parallel branches of the flavonoid biosynthesis?
2) Is UGT75C1 accepting flavonol derivates and not just anthocyanins?
3) Which sequences are the orthologs of well characterized transcriptional regulators like MYB75, TT8, and TTG1?
4) Is the transcriptome assembly available?


### (10) Decoration of anthocyanins differs between species ###

> **Post:** Anthocyanins are modified by glycosyltransferases, methyltransferases, and acyltransferases. These modifications can stabilize anthocyanins and are responsible for the huge diversity. #FlavonoidFriday

<img alt="Decoration of anthocyanins differs between species (Tweet #10)" src="https://pbs.twimg.com/media/E0xCO0CXEAEA9tq?format=jpg&name=4096x4096" width="400">

[Tohge et al., 2017](https://doi.org/10.1093/jxb/erx177) provide a great summary of the current knowledge about the diversity of the flavonoid decoration/modification steps. While the aglycon biosynthesis is well characterized and highly conserved between species, the modification appears to be more flexible. Generally, sugars can be added at the OH groups at the C3, C5, and C7 positions. Not just single sugars, but also sugar chains or trees can serve as decoration. A recently identified flavonol modifying enzyme is BGLU6 ([Ishihara et al., 2016](https://doi.org/10.1093/jxb/erv546)) which shows differences between A. thaliana accessions i.e. within a species. Therefore, it is not surprising that these decoration pathways are different between plant species.


### (11) Repressors of the anthocyanin biosynthesis ###

> **Post:** Repressors of the anthocyanin biosynthesis are regulated by (1) development, (2) environmental triggers, or (3) plant hormones. Proteins and small RNAs can play a role. #FlavonoidFriday

<img alt="Repressors of the anthocyanin biosynthesis (Tweet #11)" src="https://pbs.twimg.com/media/E1U6b3VX0AAL3o1?format=jpg&name=4096x4096" width="400">

An excellent Tansley review by [LaFountain & Yuan (2021)](https://doi.org/10.1111/nph.17397) summarizes the current knowlege about negative regulators of the anthocyanin biosynthesis and gives perspective for future research. Anthocyanin repressors are generally activated by (1) developmental processes, (2) environmental factors, or (3) plant hormones. Most repressors destablize the MBW complex which would otherwise activate anthocyanin biosynthesis genes. While the first anthocyanin repressors were identified more than 20 years ago, most were discovered in the last decade. Activators of the anthocyanin biosynthesis belong to R2R3-MYB subgroup 6 or 5. In contrast, many repressors fall in subgroup 4.
1) There are active repressors in subgroup 4, which can be classified into FaMYB1-type and AtMYB4-type. It appears that an EAR motif is crucial for the repressor function. LaFountain & Yuan describe the function of the repressors as a "break" instead of an "off-switch". 
2) Another group of repressors lost one MYB repeat and is characterized by the presence of a 'TLLLFR' motif. There are indications for multiple different origins of these anthocyanin biosynthesis repressors.
3) The CPC-clade of repressors emerged in the common ancestor of monocots and dicots. Members of this clade lack the bHLH interaction motif which leads to passive represssion by competing for the bHLH component of the MBW complex. Expression of these MYBs is activated by the MBW complex which creates a periodic pattern of gene expression which becomes visible as spots or stripes of pigmentation.
4) miR156-SPL is highly expressed in seedlings and down-regulated a negative regulator (_SQUAMOSA PROMOTER BINDING PROTEIN-LIKE 9_) of the anthocyanin biosynthesis. This explains a temporal pigmentation of seedlings called "juvenile reddening" which is lost in later stages.
5) miR858 targets the anthocanin activator MYB113 in A. thliana. miR828 targets the negative regulator _MYBL2_ in _A. thaliana_, but the positive regulator _MYB7-like_ in tomato.
6) GL2 in _A. thaliana_ is a HD-ZIP family member that down-regulates _PAP2_ and _MYB113_. HAT1 is another HD-ZIP member that represses anthocyanin biosynthesis. GL2 and HAT1 might be a lineage-specific specialty of _A. thaliana_. In contrast, HB1 (discovered in apple) might be a more conserved repressor of the HD-ZIP family.


### (12) MYB117 can boost the anthocyanin biosynthesis in poplar ###

> **Post:** Overexpression of poplar MYB117 boosts the anthocyanin biosynthesis. Up-regulation of the flavonoid 3',5'-hydroxylase genes leads to increased B-ring hydroxylation of flavonoids. #FlavonoidFriday

<img alt="MYB117 can boost the anthocyanin biosynthesis in poplar (Tweet #12)" src="https://pbs.twimg.com/media/E144mTUXEAI8rij?format=jpg&name=medium" width="400">

[Ma et al., 2021](https://academic.oup.com/jxb/article/72/10/3864/6169232?login=true) present the poplar MYB117 as a powerful activator of the anthocyanin biosynthesis. Overexpression under control of the 35S promoters provides a general boost to the anthocyanin biosynthesis. The up-regulation of F3'5'H genes causes an increased B-ring hydroxylation which affects also other branches of the flavonoid biosynthesis. Multiple investigations of several flavonoid biosynthesis activators suggest that different MYBs can fine tune the hydroxylation level of flavonoids. MYB117 sits in an array of six PAP1-type MYBs: MYB113, MYB116, MYB117, MYB118, MYB119, and MYB120.


### (13) Tobacco CHS is crucial for salt tolerance ###

> **Post:** Overexpression of the tobacco MYB4 reduces the salt tolerance of seedlings through repression of flavonoid production. The flavonoid biosynthesis is inhibited by down-regulation of the CHS (first step) #FlavonoidFriday

<img alt="Tobacco CHS is crucial for salt tolerance (Tweet #13)" src="https://pbs.twimg.com/media/E2dFaAeXoAAUdjK?format=png&name=small" width="400">

Salt stress is known to induce the flavonoid biosynthesis. [Chen et al. 2019](https://doi.org/10.3389/fpls.2019.00178) report that rutin content increased in tobacco under salt stress. However, the overexpression of NtMYB4 caused a reduced production of rutin leading to a lower salt tolerance. MYB4 overexpression lines were more similar to the WT when rutin was externally supplied. Rutin is probably involved in reduction of ROS which accumulates under salt stress. It seems that NtMYB is a strong negative regulator of the CHS, but does not affect ANS substantially. However, down-regulation of CHS by RNAi lead to a reduced transcript abundance of the downstream genes.


### (14) TTG2 controls epicatechin transport ###

> **Post:** TTG2 (WRKY44) influences the seed coat pigmentation through regulation of the epicatechin transport (TT12, AHA10). Formation of a MBW-like complex comprising TTG2+TTG1+TT8 was postulated #FlavonoidFriday

<img alt="TTG2 controls epicatechin transport (Tweet #14)" src="https://pbs.twimg.com/media/E2xycrXWQAEfcLg?format=png&name=900x900" width="400">

[Gonzalez et al., 2016](https://doi.org/10.1016/j.ydbio.2016.03.031) present TTG2 as an important regulator of epicatechin transporters like TT12/MATE and TT13/AHA10. Epicatechins are imported into the vacuoles of seed coats where they are condensed into proanthocyanidins (condensed tannins). Proanthocyanidins (PAs) provide the dark colouration to seeds. There is a large mutant collection comprising lines with specific blocks in the PA biosynthesis or accumulation pathway. These are called transparent testa (tt) mutants [Appelhagen et al., 2014](https://doi.org/10.1007/s00425-014-2088-0). A transcription factor complex of MYB+bHLH+WDR is known to regulate several steps in the flavonoid biosynthesis and especially in the anthocyanin and PA biosynthesis. _TTG2_ (_WRKY44_) expression is controlled by the MBW complex [Ishida et al., 2007](https://doi.org/10.1105/tpc.107.052274). TTG2 shows high binding affinity towards the W box, a motif of (C/T)TGAC(T/C), which was detected in the promoter sequences of many target genes. TTG2 is specific to the PA biosynthesis, because anthocyanins are not affected in the ttg2 mutant. The TT12 promoter region contains several W boxes, but it is not cleary which of them is the actual TTG2 binding site. TT12 overexpression partialy rescued the ttg2 phenotype thus suggesting that this is one of the most important targets. In summary, TTG2 appears to be a regulator of the PA transport pathway.


### (15) Role of TT10 in the seed coloration ###

> **Post:** TT10 is a laccase-like polyphenol oxidase which appears to be involved in the oxidative polymerization of flavonoids in developing Arabidopsis thaliana seed coats. The TT10 products are responsible for the brown seed color. #FlavonoidFriday

<img alt="Role of TT10 in the seed coloration (Tweet #15)" src="https://pbs.twimg.com/media/E286633XoAQxJZC?format=jpg&name=large" width="400">

[Pourcel et al., 2005](https://dx.doi.org/10.1105%2Ftpc.105.035154) characterized _TRANSPARENT TESTA 10_ (_TT10_) which encodes a laccase-like enzymes which is most likely involved in the oxidative polymerization of epicatechins and catechins in the seed coat of _A. thaliana_. These oxidized compounds provide the brown coloration of seeds. Oxidized forms of colorless epicatechins and catechins are called quinones which turn from yellow to brown with increase in oxidation level. Given the TT10 function, it is not surprising that the _tt10_ mutant shows a delayed appearance of the brown color. None of the other 16 laccase-like proteins in _A. thaliana_ are able to fullfill the TT10 function. Instead an autoxidation is assumed in the _tt10_ mutant. Epicatechin and catechin accumulate in the vacuole, but might be released into the cytoplasm upon cell death through a burst of the vacuole. TT10 would get in contact with its substrates and could produce oxidized and polymerized products. Additionally, TT10 might process PAs in the cell wall. TT10 is also involved in the formation of flavonol dimers (quercetine rhamnoside oxidative polymerization), but this product does not contribute to the brown seed color. Interestingly, it appears that _TT10_ is not regulated by the TT2+TT8+TTG1 complex like other genes in the proanthocyanidin biosynthesis.



### (16) Phenylpropanoids in strawberry ###

> **Post:** F3'H seems to be a decisive step in the flavonoid biosynthesis of strawberry, because higher gene expression correlates with increased content of specific flavonoids #FlavonoidFriday

<img alt="Phenylpropanoids in strawberry (Tweet #16)" src="https://pbs.twimg.com/media/E4IpNXlVkAAfp2b?format=jpg&name=4096x4096" width="400">

Flavonoids have nutritional benefits for humans mostly due to their antioxidant activity. [Pott et al., 2020](https://www.nature.com/articles/s41598-020-76946-x) investigated the flavonoid biosynthesis as well as the general phenylpropanoid biosynthesis in strawberry. The composition and concentration of flavonoids changes during strawberry development: tannins are produced in the early stages and flavonols and anthocyanins in the later stages. Important for the pigmentation of the fruits are glycosylated pelargonidins and cyanidins. The authors investigated the heritability of phenylpropanoid metabolites including flavonoids. QTL for phenylpropanoids were identified, but there is a large number of QTL spanning substantial parts of almost all linkage groups. However, there are hotspots which seem to be associated with multiple phenlypropanoids. An interesting observation is that one copy of the anthocyanin repressor FaMYB was located in a QTL, but the gene expression does not correlate with the investigated flavonoids. The authors present F3'H as a potentially decisive step in the flavonoid biosynthesis that can control the metabolic flux. The correlation of F3'H gene expression correlates with the amount of specific flavonoiods (see paper for details). The substrate specificity of enzymes with respect to hydroxylation patterns needs further investigation.


### (17) MYB4, MYB7, and MYB32 are anthocyanin repressors ###

> **Post:** MED5a & MED5b control the expression of AtMYB4 which interacts with the bHLHs TT8, GL3, and EGL3 leading to a reduced expression of anthocyanin and proanthocyanidin biosynthesis genes #FlavonoidFriday

<img alt="MYB4, MYB7, and MYB32 are anthocyanin repressors (Tweet #17)" src="https://pbs.twimg.com/media/E4tj1ieX0AU-4cw?format=jpg&name=large" width="400">

[Wang et al., 2019](https://doi.org/10.1111/tpj.14570) report that MYB4, MYB7, and MYB32 interact with the bHLHs TT8, GL3, and EGL3 leading to a repression of the flavonoid biosynthesis. MYB4 is also a direct repressor of Arogenate Dehydratase 6 (ADT6) - the last step in the shikimate biosynthesis, which feeds substrate to the flavonoid biosynthesis. A complex of MED5a and MED5b regulates the gene expression of MYB4, MYB7, and MYB32. If only MED5a is knocked-out, the anthocyanin accumulation is increased due to a reduced expression of the repressors MYB4, MYB7, and MYB32. While MYB4, MYB7, and MYB32 can bind to bHLHs, they do not interact with the anthoyanin activating MYBs. MYB4, MYB7, and MYB32 show different affinities for specific bHLHs suggesting a fine regulation of specific MBW complexes.



### (18) Flavonoid biosynthesis regulator miR858 ###

> **Post:** pri-miR858a encodes a small peptide which promotes miR858 transcription. miR858a controls lignin and flavonoid biosynthesis through repression of MYB12 #FlavonoidFriday

<img alt="Flavonoid biosynthesis regulator miR858 (Tweet #18)" src="https://pbs.twimg.com/media/E5RYxV0WQAEHYLN?format=jpg&name=large" width="400">

miRNAs are single stranded RNAs that regulate gene expression through increased transcript degradation or repressed translation. These miRNAs can encode small proteins which increase their own transcription. miR858 is a repressor of the MYB11/MYB12/MYB111 transcription. This negative regulation results in reduced flavonol production. [Sharma et al., 2016](https://pubmed.ncbi.nlm.nih.gov/27208307/), [Wang et al., 2016](https://pubmed.ncbi.nlm.nih.gov/27450422/), and [Sharma et al., 2020](https://www.nature.com/articles/s41477-020-00769-x) investigated the functions of miR858. The latest study used a modification via (1) CRISPR/Cas-based modification and (2) supplementation of miPEP858a.
miPEP858a was identified through the test of all potential ORFs in a GUS fusion experiment. Only one of the potential ORFs was actually translated leading to detectable GUS activity.
Supplementation of miPEP585a in the media resulted in enhanced transcription of miR858 and slightly shorter roots. Several additional experiments support that miPEP858a is important in the transcriptional control of miR858.
Overexpression of miR858 resulted in reduced flavonol and anthocyanin aglycones as well as increased lignin levels. The modification (knock-out) of miR858 resulted in the opposite effect i.e. increased anthocyanin and flavonol levels at the cost of lignin.
It is known that flavonoids have a negative impact on auxin transportation and plant growth. Loss of miR858 leads to lower expression of auxin-associated genes, while the overexpression of miR858 increases the expression of these genes.


### (19) Anthocyanin degradation ###

> **Post:** Accumulation of anthocyanins in the central vacuole leads to a coloration of plant structures. Numerous modifications and degradation determine how quickly the color fades #FlavonoidFriday

<img alt="Anthocyanin degradation (Tweet #19)" src="https://pbs.twimg.com/media/E50YKbgWUAAE8DW?format=jpg&name=medium" width="400">

[Passeri et al., 2016](https://doi.org/10.3389/fpls.2016.00153) reviewed the stabilization of anthocyanins in the vacuole with respect to biotechnological applications. Enriching food with anthocyanins is important, because several studies identified health promoting effects of anthocyanins. Generating new colors through modifications of anthocyanins is of huge importance for the ornamental plant and cut flower industry.
Anthocyanin decorating enzymes include UDP-glucose:flavonoid 3-O-glucosyltransferase (3UFGT), rhamnosyl transferase (RT), UDP-glucose:flavonoid 5-O-glucosyltransferase (5UFGT), anthocyanin acyltransferase (AAT), and methyltransferase (MT). Expression of the corresponding genes is controlled by the MBW complex. Loss of anthocyanin pigmentation is often caused by mutations in the regulator genes (MYB, bHLH, WDR), because mutations in structural genes would be insufficient or could have pleitropic effects.
Active degradation of anthocyanins could be catalyzed by polyphenol oxidases if the glycosylation is missing/lost. The relevance of different anthocyanin decorations on degrading enzymes is still under investigation. This anthocyanin degradation can strongly affect the market value of ornamental plants. Therefore, it is important to understand the process and to improve plants bassed on this knowledge. A vacuolar peroxidase is suspected to be involved in this anthocyanin degradation process. A proton pump (AHA10) influences the pH value of the vacuole, but this has only a minor effect on anthocyanin fading if any. The anthocyanin degradation in leaves might be beneficial for photosynthesis efficiency. The degradation in flowers is coupled with the release of fragrant volatils which could be a signal for pollinators.



### (20) Mutual exclusion of anthocyanins and betalains in _Hylocereus_ ###

> **Post:** Anthocyanins are replaced by betalains in some Caryophyllales. There is a mutual exclusion of both pigments. A species is only anthocyanin-pigmented OR betalain-pigmented #FlavonoidFriday https://rdcu.be/cn0UW

<img alt="Mutual exclusion of anthocyanins and betalains in _Hylocereus_ (Tweet #20)" src="https://pbs.twimg.com/media/E50laJ-XsAMoet0?format=jpg&name=medium" width="400">

A recent publication by Fan et al., 2020 in BMC Plant Biology claimed the detection of anthocyanins in the betalain-pigmented genus _Hylocereus_ and stated that anthocyanins are responsible for the red coloration of pitaya fruits. This analysis was based on the comparison of a white, a pink, and a red pitaya cultivar. However, this paper was retracted due to various issues. A [re-analysis](https://doi.org/10.1186/s12870-021-03080-9) of the RNA-seq data sets revealed that transcripts of the anthocyanin biosynthesis genes (_DFR_ & _ANS_) are barely detectable. Moreover, the abundances of these transcripts in different cultivars do not support the corresponding pigment phenotypes. Several studies already reported that betalains are responsible for the red coloration of pitaya fruits. In summary, the re-analysis supports the mutual exclusion paradigm and suggests that not anthocyanin, but betalains, are responsible for the coloration of pitaya fruits.


### (21) KIPEs - automatic identification of flavonoid biosynthesis genes or enzymes ###

> **Post:** Looking for flavonoid biosynthesis genes/enzymes in a transcriptome or genome assembly? KIPEs can perform this identification automatically in your species of interest: [KIPEs](https://pbb-tools.de/KIPEs/) #FlavonoidFriday

<img alt="KIPEs - automatic identification of flavonoid biosynthesis genes or enzymes (Tweet #21)" src="https://pbs.twimg.com/media/Eu4yOCfWYAIMKxJ?format=jpg&name=4096x4096" width="400">

[KIPEs](https://github.com/bpucker/KIPEs) is freely available via github. Data sets are included to allow the identification of genes/enzymes of the core flavonoid biosynthesis pathway. Additional data sets to find the players of additional reactions are under construction. More pathways will be supported in the future. Please get in touch if you have suggestions for pathways that should be included.


### (22) Brassinosteroids inhibit flavonoid biosynthesis in apple ###

> **Post:** Brassinosteroid treatment reduces the flavonoid biosynthesis in apple. BR-induced MdBEH2.2 might form a complex with the anthocyanin regulator MdMYB60 leading to this inhibition #FlavonoidFriday

<img alt="Brassinosteroids inhibit flavonoid biosynthesis in apple (Tweet #22)" src="https://pbs.twimg.com/media/E7hyOQPXMAE8pLf?format=jpg&name=medium" width="400">

[Wang et al., 2021](https://doi.org/10.1093/jxb/erab284) investigated the inhibitation of the flavonoid biosynthesis in red-fleshed apple by brassinosteroids. Brassinosteroids (BRs) are steroid hormones with an inibitory effect on the flavonoid biosynthesis. A central inhibitor involved in this process is probably MdBEH2.2 which form a coplex with MdMYB60 leading to an inhibition of this MYB protein. However, many additional proteins are involves in detecting BRs and transmitting the triggered singnal. While treatments with BRs lead to a reduced flavonoid accumulation, the opposite effect was observed in treatments with a BR biosynthesis inhibitor (brassinazole).


### (23) Auxiliary proteins in the flavonoid biosynthesis ###

> **Post:** Chalcone isomerase-like (CHIL) and pathogenesis-related 10 (PR10) proteins play probably non-enzymatic, but important regulatory roles in the flavonoid biosynthesis #FlavonoidFriday

<img alt="Auxiliary proteins in the flavonoid biosynthesis (Tweet #23)" src="https://pbs.twimg.com/media/E8Fjt8NWYAAELgq?format=jpg&name=4096x4096" width="400">

Two families of auxiliary proteins are important regulators of the flavonoid biosynthesis ([Dastmalchi, 2021](https://onlinelibrary.wiley.com/doi/epdf/10.1111/tpj.15446)):
(1) Chalcone isomerase-like (CHIL) proteins bind to CHS and influence the catalyzed reaction. This might be necessary to reduce the promiscuity of CHS, which was observed in _in vitro_ assays. CHILs increased the flavonoid biosynthesis in plants. Loss of this activity can lead to a loss of pigmentation in flower and fruit. These CHILs are closely related to _bona fide_ CHIs and form the type IV CHI clade. Members of the type III CHIs have also been reported to act as polyketide-binding proteins (PBPs). These non-CHI proteins lack the amino acids of the CHI active center and position the ligand naringenin in a non-productive. However, it appears that CHILs are crucial for the coordination between CHS and CHI. It is possible that CHILs influence the biosynthesis of different anthocyanins, but do not alter the overall amount. The R2R3-MYB TT2 was identified as regulator of _A. thaliana_ CHIL.

(2) Pathogenesis-related 10 (PR10) proteins seem to bind intermediates of the flavonoid biosynthesis and could have an impact on the anthocyanin composition. PR10 is also involved in other spececialized metabolism pathways. Unfortunately, there is no uniform nomenclature for members of this gene family, because they were discovered and described independently in different species. PR1 in _Petroselium crispum_, _Bet v 1_ in _Betula verrucosa_, and Major latex proteins (MLPs) in _Papaver somniferum_. The PR10 clade is highly susceptible to neofunctionalization.


### (24) Flavonoid absorption spectra ###

> **Post:** Flavonoid absorption spectra depend on the pH. Cyanidin- and pelargonidin-based anthocyanins peak in blue-green wavelength at low pH, but shift to longer wavelengths at higher pH #FlavonoidFriday

<img alt="Flavonoid absorption spectra (Tweet #24)" src="https://pbs.twimg.com/media/E8pkBfmWEAQvU1p?format=jpg&name=large" width="400">

[Stavenga et al., 2021](https://doi.org/10.3389/fpls.2020.600124) investigated the impact of pH change on the absorption spectra of extracts from flowers. The color of flavonoids accumulating in the central vacuole is generally dependent on the vacuolar pH. Investigated species are the red flowering _Papaver dubium_, the orange flowering _Meconopsis cambrica_, and two _Mandevilla sanderi_ varities that flower in red and white, respectively. The absorption spectra of red extracts from _P. dubium_ flowers can be explained by cyanidin and pelargonidin glycosides. An analysis of _P. rhoeas_ extracts revealed that the contribution of flavonols with the same hydroxylation pattern (kaempferol and quercetin) is rather small. White flowers of _M. sanderi_ show a strong absorption in the UV range indicating the presence of flavonols. Methanolic extracts represent the native plant tissue well. 


### (25) Petal color differences in _Lysimachia arvensis_ ###

> **Post:** DFR and F3'5'H are two important genes influencing the petal color of Lysimachia arvensis. Two DFR copies differ in amino acid residues which probably cause substrate affinity changes #FlavonoidFriday

<img alt="Petal color differences in _Lysimachia arvensis_ (Tweet #25)" src="https://pbs.twimg.com/media/E9NpifSXEAAhV8b?format=jpg&name=4096x4096" width="400">

[Sanchez-Cabera et al.](https://www.frontiersin.org/articles/10.3389/fpls.2021.633979/full) investigated the flower color transition from blue to orange in _Lysimachia arvensis_ based on a transcriptomic data sets. Blue and orange flowered _L. arvensis_ plants can be found across Europe. Interestingly, the proportion of blue-flowered plants increases with temperature and daylength, while higher precipitation leads to a decrease. 39 of all 140 genes associated with the flavonoid biosynthesis showed differential expression. _F3'5'H_ and _DFR_ were among these DEGs. _F3'5'H_ showed reduced expression in orange petals and two DFR copies revealed differential expression. These DFR copies showed amino acid substitutions that affected the substrate specificity region: primarily malvidin (blue) to primarily pelargonidin (orange). A phylogenetic analysis revealed that these DFR copies belong to two distinct lineages that resulted from a duplication deep in the angiosperms. Another important factor for the orange coloration is probably the high abundance of BZ1-2 which adds a glucose to the 3-position of anthocyanidins. Blue petals showed high abundance of OMT (methylation of delphinidin) and 3GT (adds rhamnoside), which are probably required for stabilization of the pigments. 


### (26) Flavonoid biosynthesis in _Cosmos caudatus_ ###

> **Post:** Microscopic analysis of anthocyanin patterns in _Cosmos caudatus_ reveals pigmentation of individual cells in the epidermis #FlavonoidFriday

<img alt="Flavonoid biosynthesis in _Cosmos caudatus_ (Tweet #26)" src="https://pbs.twimg.com/media/E9xFDprXsAQ8pet?format=jpg&name=large" width="400">

[Gunasekaran et al., 2021](https://doi.org/10.3390/agronomy11040661) looked at the anthocyanin biosynthesis in _Cosmos caudatus_ with omics and microscopic methods. The microscopic analysis revealed strong pigmentation of individual cells in the epidermis of different plant parts. It would be very interesting to understand how this pigmentation pattern emerges. For example, it would be exciting to see if the F3'5'H expression correlates with the blue pigmentation. A connection of the metabolite levels (Fig.7) with the gene expression in the same tissue could help to answer such questions.

BLAST does not perform a search for "homology", but only identifies similar sequences which may or may not be homologs. While the best BLAST hits are often orthologs, the results can be misleading in some cases. Therefore, it is better to rely on global alignments and a phylogenetic analysis. This would have been a perfect case for [KIPEs](https://doi.org/10.1371/journal.pone.0294342) to perform an automatic annotation and to find the actual functional isoform among the up to 12 unigenes for steps in the flavonoid biosynthesis. A phylogenetic tree could help to visually distinguish between functional and non-functional isoforms.


### (27) Red poplar leaves ###

> **Post:** Color differences of poplar leaves involve an up-regulation of HY5, HYH, and TTG2 which activate the anthocyanin biosynthesis #FlavonoidFriday

<img alt="Red poplar leaves (Tweet #27)" src="https://pbs.twimg.com/media/E9x2l17XEAA7WsG?format=jpg&name=large" width="400">

[Chen et al., 2021](https://doi.org/10.1007/s11103-021-01166-4) investigated the molecular mechanisms underlying the color differences of poplar leaves. Analyses on the transcriptomic and proteomic level were combined. The transcription factors HY5, HYH, and TTG2 appeared to be involved in the up-regulation of anthocyanin biosynthesis in red leaves. Anthocyanins are presented as the major factor responsible for the color change from green to red. There seems to be a negative correlation between the chlorophyll and the anthocyanin content in some cases. 

While this study provides first insights, there are also several open questions:
(1) Although it seems that anthocyanins are contributing to this color differences, it is not clear if additional factors are involved.
(2) It seems that genes for some steps in the pathway were not identified in one or the other species (Fig. 5). The missing steps are C4H, 4CL, and ANS. This is surprising as all three would be required for the anthocyanin biosynthesis.
(3) What is about the GM/MT/AT and GST steps whcih are apparently not covered by any gene/protein?


### (28) Radish GST involved in anthocyanin transport ###

> **Post:** RsGST1 is involved in anthocyanin and proanthocyanidin accumulation in radish #FlavonoidFriday

<img alt="Radish GST involved in anthocyanin transport (Tweet #28)" src="https://pbs.twimg.com/media/E-qxzOhWUAEbS6E?format=jpg&name=large" width="400">

[Lai et al., 2021](https://pubmed.ncbi.nlm.nih.gov/34247029/) identified and characterized RsGST1 in radish which can complement _Arabidopsis thaliana tt19_ (_gstf12_) mutants. This indicates that this gluthathione S-transferase is involved in the anthocyanin accumulation in the vacuole. RsGST1 was identified from a set of 40 GST members in radish. Additional evidence came from a higher expression of _RsGST1_ in red tissues compared to white ones. Overexpression of _RsGST1_ alone does not increase the anthocyanin biosynthesis. Overexpression of _RsGST1_ and the anthocyanin activating _RsMYB1a_ increased anthocyanin production and accumulation. It was also demonstrated that RsMYB1a is a transcriptional activator of _RsGST1_.


### (29) Artificial producation of anthocyanins in the betalain-pigmented cactus ###

> **Post:** Artificial production of anthocyanins in the betalain-pigmented cactus Astrophytum myriostigma through heterologous expression of anthocyanin biosynthesis genes #FlavonoidFriday

<img alt="Artificial producation of anthocyanins in the betalain-pigmented cactus (Tweet #29)" src="https://pbs.twimg.com/media/E-q5QKBXMAAo5xZ?format=jpg&name=large" width="400">

[Sakuta et al., 2021](https://doi.org/10.1007/s10265-021-01341-0) achieved the artificial production of anthocyanins in a betalain-pigmented species. Naturally, anthocyanins and betalains are mutually exclusive (they do not co-occur in the same plant species) as recently reviewed [Timoneda et al., 2019](https://doi.org/10.1111/nph.15980). Overexpression of the anthocyanin biosynthesis genes _DFR_ and _ANS_ along with the anthocyanin transport factor _AN9_ in the cactus _Astrophytum myriostigma_ resulted in anthocyanin pigmentation. The authors postulate that a lack of transcriptional activation by the MYB transcription factor could be the reason for the lack of anthocyanin producation in betalain-pigmented species.


### (30) Anthocyanin transport in sweetpotato ###

> **Post:** IbGSTF4 was identified as an anthocyanin transport-associated protein in sweetpotato. Gene expression correlates with anthocyanin pigmentation and the tt19 mutant was complemented #FlavonoidFriday

<img alt="Anthocyanin transport in sweetpotato (Tweet #30)" src="https://pbs.twimg.com/media/E-rcudkXEAIh04S?format=jpg&name=large" width="400">

[Kou et al., 2019](https://doi.org/10.1016/j.plaphy.2018.12.028) identified a glutathione S-transferase in sweetpotato (_IbGSTF4_, _Ipomoea batatas_) that is involved in the anthocyanin transport. The first evidence for the identification was high sequence similarity to the previously chracterized AN9 in petunia.
_IbGSTF4_ showed strong gene expression in purple-fleshed tissues. A complementation of the _Arabidopsis thaliana tt19_ mutant with _IbGSTF4_ was successful. _IbGSTF4_ expression was not activated by the anthocyanin regulating MYB (IbMYB1).


### (31) Plant Biotechnology and Bioinformatics group starts research on specialized metabolites at TU Braunschweig ###

> **Post:** Today, @PuckerLab starts research on specialized metabolism at @tuBraunschweig. Genomics & bioinformatics will help to unlock the secrets of plants. Details: [@PuckerLab](https://www.mps.uni-bonn.de) #PlantSci #FlavonoidFriday

<img alt="Plant Biotechnology and Bioinformatics (Tweet #31)" src="https://pbs.twimg.com/media/FAl8hVBWQAEFgVe?format=jpg&name=4096x4096" width="400">

Details about the research in the group and open positions can be found on the website: [@PuckerLab](https://www.pbb.uni-bonn.de).


### (32) Bifunctional FLS in rapeseed ###

> **Post:** A flavonol derivative is a major off-taste component in rapeseed protein isolates preventing use in human consumption. Read about bifunctional FLS in B. napus seeds: [paper](https://doi.org/10.1101/2021.06.30.450533) #FlavonoidFriday

<img alt="Bifunctional FLS in rapeseed (Tweet #32)" src="https://pbs.twimg.com/media/FAZXihWVQAUhCDS?format=jpg&name=4096x4096" width="400">

[Schilbert et al., 2021](https://doi.org/10.1101/2021.06.30.450533) characterized the FLS gene family in _Brassica napus_.


### (33) New to flavonoids? ###

> **Post:** New to flavonoids? They are exciting! Diverse in structure, function, and color. Promiscutity of the biosynthesis and decorating enzymes leads to a plethora of metabolites #FlavonoidFriday

<img alt="New to flavonoids? (Tweet #33)" src="https://pbs.twimg.com/media/FBrywCIXIAg1Z_-?format=jpg&name=4096x4096" width="400">

If you are new to flavonoids, you can get an introduction into the genes involved in the biosynthesis [here](https://doi.org/10.3390/plants9091103) or [here](https://doi.org/10.1186/s12870-025-08006-3). The biosynthesis is always displayed in a simplified way, because the number of modifying enzymes is huge. There are glycosyltransferases, methyltransferases, acyltransferases ... that can act on various flavonoids. Promiscuity of these enzymes is a major factor that leads to a plethora of different metabolites in plants.


### (34) Chokecherry pigmentation ###

> **Post:** Red pigmentation of _Padus virginiana_ leaves is largely dependent on activity of the anthocyanidin glycosyltransferases #FlavonoidFriday

<img alt="Chokecherry pigmentation (Tweet #34)" src="https://pbs.twimg.com/media/FCQLc_7WUBIWYrU?format=jpg&name=large" width="400">

[Li et al., 2021](https://doi.org/10.3390/ijms221910697) identified the anthocyanin glycosyltransferases in _Padus virginiana_ (chokecherry) as the bottleneck in the coloration of leaves. Homologs of BZ1 and other flavonoid glucosyltransferases show substantially increased gene expression in red leaves compared to green leaves. This tree is an important ornamental species thus understanding the mechanism could pave the way for improvements.


### (35) Black rice pigmentation ###

> **Post:** Upregulation of the anthocyanin biosynthesis by OsC1 improves the stress tolerance of rice #FlavonoidFriday

<img alt="Black rice pigmentation (Tweet #35)" src="https://pbs.twimg.com/media/FCzqyflXMAQPRnI?format=jpg&name=medium" width="400">

[Upadhyaya et al., 2021](https://doi.org/10.1111/ppl.13583) investigated the tissue-specific regulation of anthocyanin biosynthesis in rice through the comparison of white and black accessions. _OsC1_, a gene encoding a R2R3-MYB transcription factor, was overexpressed in white rice to study its function. Developmental stages of white and black rice were compared and revealed a strong correlation between the antioxidant activity and the anthocyanin level (mostly cyanidin 3-glucoside). Overexpression of _OsC1_ resulted in elevated expression levels of the anthocyanin biosynthesis genes. The OX lines also showed a lower production of reactive oxyen species (ROS), less photosynthetic damage, and less membrane damage. Natural expression of _OsC1_ correlates with the expression of anthocyanin biosynthesis genes in black rice panicle.


### (36) Hydroxylation patterns of flavonoids ###

> **Post:** Hydroxylation patterns of anthocyanins and flavonols are well correlated in the flowers of Iochrominae, but correlation is low between flower and leaves #FlavonoidFriday

<img alt="Hydroxylation patterns of flavonoids (Tweet #36)" src="https://pbs.twimg.com/media/FDX0_-qXEAES_0p?format=jpg&name=large" width="400">

[Berardi et al., 2016](http://dx.doi.org/10.1016/j.phytochem.2016.05.007) investigated the hydroxylation patterns of flavonoids in Iochrominae (Solanaceae). Anthocyanins and flavonols can have between one and three hydroxy groups which determine their biochemical properties. The color of anthocyanins depends on the hydroxylation state with trihydroxylated anthocyanins appearing as blue pigments. The most abundant anthocyanin usually determines the observed flower color, but other pigments like carotenoids can have an influence. Different Iochrominae were analyzed with respect to the abundance of differently hydroxylated flavonoids. Species with a high amount of trihydroxylated anthocyanins also showed a high amount of trihydroxylated flavonols (myricetin glcyosides). Species with a high amount of dihydroxylated anthocyanins also showed a high amount of dihydroxylated flavonols (quercetin glcyosides). Species with a high amount of monohydroxylated anthocyanins also showed a high amount of monohydroxylated flavonols (kaempferol glcyosides). Myricetin was only detected in the purple flowers probably due to the exclusive presence of F3'5'H in these flowers.


### (37) Anthocyanin colors ###

> **Post:** Anthocyanins appear in a wide range of colors depending on decorations/modification of Pelargonidin, Cyanidin, Delphinidin, Peonidin, Petunidin, Malvidin (and more) #FlavonoidFriday

<img alt="Anthocyanin colors (Tweet #37)" src="https://github.com/bpucker/figures/blob/main/FlavonoidFriday_AnthocyaninColors.png?raw=true" width="400">
(original figure contained a mistake concerning the structures)

Pelargonidin, Cyanidin, and Delphinidin are the first anthocyanidins and differ in the number of hydroxy groups. The color ranges from orange over purple to blue. Additional modifications are Peonidin (O-methylated Cyanidin), Petunidin (O-methylated Delphinidin), and Malvidin (2x O-methylated Delphinidin). The addition of sugar moieties turns the anthocyanidins into anthocyanins.


### (38) Anthocyanin degradation ###

> **Post:** Potato tubers accumulate anthocyanins and maintain stable levels, while purple-fruited genotypes of eggplant and pepper show high levels in unripe fruits which decrease during ripening #FlavonoidFriday

<img alt="Anthocyanin degradation (Tweet #38)" src="https://pbs.twimg.com/media/FEga17BWYAsw2A3?format=jpg&name=large" width="400">

[Liu et al., 2018](https://doi.org/10.3389/fchem.2018.00052) reviewed anthocyanin degradation mechanisms in the Solanaceous vegetables. The color of eggplant, pepper, and potato is influenced by anthocyanins. Besides the well characterized biosynthesis the degradation of anthocyanins also contributes to the observed pigment levels. There is a genetic factor that influences the speed of the anthocyanin degradation. However, the molecular mechanism of this degradation remains largely unknown. Potential degradation pathways are (1) oxidation by a peroxidase and (2) deglycosylation by a ß-glucosidase and oxidation by a polyphenol oxidase or peroxidase.


### (39) Banana ODDs ###

> **Post:** Flavanone 3-hydroxylase (F3H), flavonol synthase (FLS), and anthocyanidin synthase (ANS) belong to the 2-oxoglutarate-dependent dioxygenase (ODD) gene family #FlavonoidFriday

<img alt="Banana ODDs (Tweet #39)" src="https://pbs.twimg.com/media/FFEpJjXXMA41eib?format=jpg&name=4096x4096" width="400">

[Busche et al., 2021](https://doi.org/10.3389/fpls.2021.701780) characterized three members of the 2-oxoglutarate-dependent dioxygenase (ODD) family in _Musa acuminata_. First, flavanone 3-hydroxylase (F3H), flavonol synthase (FLS), and anthocyanidin synthase (ANS) functions were checked through a bioconversion assay. Next, these functions were also validated _in planta_ through complementation of the corresponding _Arabidopsis thaliana_ mutant lines. This study provides the basis for genetic engineering of banana plants towards enhanced antioxidant activity and increased nutritional value (biofortification).


### (40) Proanthocyanidins ###

> **Post:** Proanthocyanidins (PAs) comprise 2-30 subunits. Polymerization of the flavan-3-ol subunits still poses many questions #FlavonoidFriday

<img alt="Proanthocyanidins (Tweet #40)" src="https://pbs.twimg.com/media/FFoEofZX0AMEK5x?format=jpg&name=medium" width="400">

[Constable, 2018](https://pubs.acs.org/doi/10.1021/acs.jafc.8b02950) reviews the current knowlede about proanthocyanidins (PAs). While the biosynthesis of the flavan-3-ol precursors is well understood, the polymerization to PAs still poses questions. 2,3-cis-flavan-3-ols (epicatechin, epigallocatechin) and 2,3-trans-flavan-3-ols (catechin, gallocatechin) are PA subunits. Between 2 and 30 of these subunits are connected in the polymerization process. PAs are abundant in trees and in the coats of seeds. Living tissues contain PAs in the central vacuole. It is assumed that MATE transporteres are required to import 3-O-glycosylated precursors thus the polymerization might happen in the vacuole. The closely related species _Populus angustifolia_ and _P. fremontii_ differ substantially in their polymer size thus indicating an enzymatic basis. The hydroxylation of the B-ring can differ between precursors with procyanidin-type subunits beeing the most abundant onces in most species. The biosynthesis of prodelphinidin-type precursors requires F3'5'H activity. Further decoration of PAs with acyl groups is possible and might boost their health benefits.


### (41) Loss of rice pigments ###

> **Post:** MYB (C1), bHLH (S1), and DFR (A1) control the pigmentation of rice. Loss of purple hull color occurred independently in many cultivars #FlavonoidFriday

<img alt="Loss of rice pigments (Tweet #41)" src="https://pbs.twimg.com/media/FCzqyflXMAQPRnI?format=jpg&name=medium" width="400">

[Sun et al., 2018](https://academic.oup.com/jxb/article/69/7/1485/4816143) studied the C-S-A gene system that controls the hull pigmentation in rice. _C1_ encodes a R2R3-MYB transcription factors, _S1_ encodes a bHLH protein, and _A1_ encodes the anthocyanin biosynthesis enzyme DFR. A genetic investigation of differently pigmented mutants (brown, purple, yellow) revealed that three loci are involved in the control of hull pigmentation. Epistasis was inferred from crossing experiments. The interaction between the MYB C1 and the bHLH S1 was demonstrated in yeast-two-hybrid experiments. Interestingly, anthocyanins are only produced in the purple pigmented cultivars with cyanidin 3-O-glucoside beeing one major contributor. The loss of this pigmentation occurred independently in _Oryza sativa_ and _Oryza japonica_. Different molecular events were identified within both species thus suggesting multiple independent losses. Black pigmentation is the results of a gain-of-function mutation in the bHLH.


### (42) Biochemical diversity of flavonoids ###

> **Post:** Biochemical diversity of flavonoids is based on hydroxylation, glycosylation, methylation, acylation, and many other modifications #FlavonoidFriday

<img alt="Biochemical diversity of flavonoids (Tweet #42)" src="https://pbs.twimg.com/media/FGgMKCDWQAI4B_8?format=jpg&name=4096x4096" width="400">

Hydroxylation patterns and other modifications of the aglcyon distinguish between different types of flavonoids. Aglycons can be modified through the successive addition of sugar moieties. The 3 and 5 position of the C ring are most frequently modified. Different sugar groups and can be attached by a large set of different glycosyltransferases as recently reviewed by [Tohge et al., 2017](https://doi.org/10.1093/jxb/erx177).


### (43) Red pigmentation of poinsettia ###

> **Post:** Euphorbia pulcherima cultivar 'Harvest Orange' has a frameshift mutation in the flavonoid 3'-hydroxylase gene (non-functional enzyme) compared to ‘Christmas Beauty’ and ‘Christmas Feeling’ #FlavonoidFriday

<img alt="Red pigmentation of poinsettia (Tweet #43)" src="https://pbs.twimg.com/media/FGgM-kRXoAU7X2M?format=jpg&name=large" width="400">

[Nitarska et al., 2018](https://bmcplantbiol.biomedcentral.com/articles/10.1186/s12870-018-1424-0) investigated red hues in the bracts of different _Euphorbia pulcherima_ cultivars. Dark red coloration of the cultivars ‘Christmas Beauty’ and ‘Christmas Feeling’ is based on cyanidin derivatives. Other cultivars show an orange-red bract color that is caused by pelargonidin derivatives. DFRs of _E. pulcherima_ prefer dihydromyricetin and dihydroquercetin over dihydrokaempferol thus producing more cyanidin than pelargonidin. A frameshift mutation in the F3'H of 'Harvest Orange' results in a premature stop codon and an inactive enzyme. Although this cultivar is heterozygot for this mutation, only the non-functional allele is expressed in the bracts.


### (44) Red leaves of _Pennisetum setaceum_ 'Rubrum' ###

> **Post:** Gene expression changes in chlorophyll and flavonoid biosynthesis are associated with color changes in Pennisetum setaceum ‘Rubrum’ upon changes of sun light exposure #FlavonoidFriday

<img alt="Red leaves of _Pennisetum setaceum_ 'Rubrum' (Tweet #44)" src="https://pbs.twimg.com/media/FGgN_MPWYAE3GBC?format=jpg&name=medium" width="400">

[Zhu et al., 2020](https://doi.org/10.1371/journal.pone.0242618) investigated the genes responsible for the redish pigmentation of the ornamental grass _Pennisetum setaceum_ 'Rubrum'. The redish pigmentation is induced by light exposure.  An RNA-seq experiment was performed to find differences in genes expression between leaves in the dark and those exposed to strong sun light. T0 are leaves under normal condition. These leaves turn green if shading is provided for 12 days (T1). The leaves turn red again if exposed to sun light (T2, T3, T4). RNA-seq revealed that the chlorophyll biosynthesis is activated when leaves are moved from light exposure to shadow. Genes involved in the flavonoid biosynthesis showed down-regulation once the sun light is blocked off. This can explain the shift from red to green when protecting plants from the sun light. The color changes back to redish once the plants are exposed to sun light again.


### (45) KIPEs ###

> **Post:** Starting 2022 with research on flavonoids? KIPEs can help you to find the flavonoid biosynthesis genes in your plant species of interest: [KIPEs paper](https://doi.org/10.3390/plants9091103) #FlavonoidFriday

<img alt="KIPEs (Tweet #45)" src="https://pbs.twimg.com/media/FGgOhLZXIAUJqTh?format=jpg&name=4096x4096" width="400">
(Figure source: doi:[10.3390/plants9091103](https://doi.org/10.3390/plants9091103))

[KIPEs](https://github.com/bpucker/KIPEs) can be applied to identify the genes of the flavonoid biosynthesis in a species with a new transcriptome/genome sequence assembly. This can be helpful to understand stress response or pigmentation patterns. Details are described in the corresponding publication ([Pucker et al., 2020](https://doi.org/10.3390/plants9091103)).


### (46) Tomato fruit colours ###

> **Post:** Engineered anthocyanin biosynthesis allows modulation of tomato fruit colours ranging from 'Crimson' over 'Magenta' to 'Indigo' #FlavonoidFriday

<img alt="Tomato fruit colours (Tweet #46)" src="https://pbs.twimg.com/media/FJDmK64XsAU4u3J?format=jpg&name=large" width="400">

[Butelli et al., 2021](https://doi.org/10.3390/horticulturae7090327) genetically modified tomatoes to achieve different colouration of the fruits. Naturally, the fruit is not coloured by anthocyanins, but by carotenoids. The heterologous expression of the three transcription factors _AmDel_ (bHLH), _AmRos1_ (MYB), and _AtMYB12_ together with _AmDFR_ and combined with a f3'5'h mutation (premature stop codon) allowed to span a huge range of fruit colours. The constructed lines differ in the major anthocyanin that is produced: pelanin in 'Crimson', peonanin in 'Magenta', and petanin in 'Indigo'. 


### (47) Anthocyanins in carrots ###

> **Post:** Carrots are usually orange due to carotenoids, but high levels of anthocyanins can result in purple or black coloration of carrots #FlavonoidFriday

<img alt="Anthocyanins in carrots (Tweet #47)" src="https://pbs.twimg.com/media/FJXUXnOX0AUpWd1?format=jpg&name=4096x4096" width="400">

[Iorizzo et al., 2020](https://www.mdpi.com/2073-4425/11/8/906) reviewed the anthocyanin biosynthesis in carrots. Carrot extracts are used as "natural" colorants of nutritional products. Anthocyanins are approved in the USA and Europe, but products must be labeld with E163 to show that these pigments are included. Carrots are rich in anthocyanins and lack off-taste components that are preventing the use of other plant species. The wide color range of these anthocyanins is another advantage. Anthocyanins account for a major fraction of the phenolic compounds in carrots. Purple carrots have often five different types of cyanidin glycosides (2 are non-acylated and 3 are acylated). Many studies reported a dominance of the acylated anthocyanins over the non-acylated anthocyanins. Acylation with ferulic (Cy3XFGG), sinapic (Cy3XSGG), and coumaric acid (Cy3XCGG) are the most abundant cyanidin glycoside modifcations in carrot roots. These acylated anthocyanins are better suited for food coloration than non-acylated anthocyanins due to their higher stability at higher pH values. Four major quantitative trait loci (QTL) were identified that are responsible for the purple pigmentation of carrots. In total, 159 potential anthocyanin biosynthesis genes were detected in the carrot genome sequence annotation. No _F3'5'H_ was identified suggesting that it is not present in carrots. _FNS_ and _FLS_ show low expression in roots of purple carrots suggesting that substrate competition needs to be avoided for high anthocyanin formation. _DFR1_ was found to be up-regulated in all studies suggesting that this is a crucial point in controlling the anthocyanin content. DcMYB6 was identified as important anthocyanin activator in some, but not in all purple cultivars. DcMYB7 and DcMYB113 were identified as additional anthocyanin activators. These MYBs might activate the anthocyanin biosynthesis in slightly different ways resulting in different ratios of anthocyanin types. A bHLH transcription factor and a GST were identified in other QTL. The modification of anthocyanin biosynthesis genes by genome editing or the application of co-pigmentation could be future research fields.


### (48) Anthocyanin color change ###

> **Post:** Increase in the vacuolar pH of Ipomoea tricolor results in a color change from purplish red to blue. NHX1 imports Na+ into the vacuole in exchange for H+ #FlavonoidFriday

<img alt="Anthocyanin color change (Tweet #48)" src="https://pbs.twimg.com/media/FKF-MCWWUAM1LcJ?format=jpg&name=4096x4096" width="400">

[Yoshida et al., 2005](https://academic.oup.com/pcp/article/46/3/407/1817366) observed that a shift in the vacuolar pH of _Ipomoea tricolor_ (morning glory) from 6.6 to 7.7 results in a color change from purplish red to blue. Generally, a shift towards alkaline pH in anthocyanin-pigmented plants leads to blue coloration while a shift towards acidic pH shifts the color back to red. A Na+/H+ exchanger (NHX1) was identified in the tonoplasts of _I. tricolor_ petals. This transporter is most likely responsible for the pH shift. Anthocyanins would loose their color under alkaline conditions unless they are polyacylated and stabalized by intramolecular stacking of caffeoyl residues to the chromophore. Expression of _NHX1_ coincided with anthocyanin pigmentation in the petal cells. This correlation was strong in a time course experiment around the flower opening suggesting that pH change is synchronized with flower opening.


### (49) Glycosylation and acylation of anthocyanins ###

> **Post:** Modification of anthocyanins is based on glycosylation and acylation catalyzed by enzymes of different families. Some are located in the cytoplasm and some in the vacuole #FlavonoidFriday

<img alt="Glycosylation and acylation of anthocyanins (Tweet #49)" src="https://pbs.twimg.com/media/FKvT45UWYAESJUf?format=jpg&name=large" width="400">

[Sasaki et al., 2014](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6271837/) reviewed the enzymes involved in the glycosylation and acylation of anthocyanins: glycosyltransferases (GTs) and acyltransferases (ATs). Various decorations of anthocyanins influence their biochemical properties e.g. their stability. Cytoplasmic GTs use UDP-sugar as donor while vacuolar GTs use aromatic acyl-glucose or p-hydroxybenzoylglucose. Usually the 3-position and the 5-position of anthocyanins are modified by the addition of sugars. There are species-specific differences. Vacuolar GTs belong to the glycoside hydrolase family 1 (GH1) which was initially discovered to hydrolyze glycosides. These acyl-glucose dependent anthocyanin glucosyltransferases (AAGTs) contain a signal peptide that determines their vacuolar localization.
Cytoplasmic ATs use acyl-CoA as donor while vacuolar ATs use malylglucose and sinapoylglucose. Acylation can take place on sugar moities in the 5-position and 3'-position. This happens while only one of these positions is glycosylated. Cytoplasmic ATs belong to the BAHD family that was named after the first identified members and their functions. Members of the serine carboxypeptidase-like (SCPL) are ATs located in the vacuole. 


### (50) Flavonoid metabolons ###

> **Post:** Flavonoid biosynthesis enzymes cluster in metabolons around the membrane-bound cytochrome P450s. Metabolons result in efficient substrate channeling #FlavonoidFriday

<img alt="Flavonoid metabolons (Tweet #50)" src="https://pbs.twimg.com/media/FLGCkdaXIAkb4vm?format=jpg&name=4096x4096" width="400">

[Nakayama et al., 2019](https://doi.org/10.3389/fpls.2019.00821) reviewed the role of metabolons (clusters of enzymes participating in the same pathway) in the flavonoid biosynthesis. Flavonoids show numerous lineage-specific modifications that result in an enormous number of thousands of different metabolites. This chemodiversity of flavonoids forms the basis of specific traits that provide an evolutionary benefit to these plants. The cytochrome P450 monooxygenases (FNS II, F3'H, F3'5'H, IFS) are assumed to be bound to the ER membrane, while the other enzymes of the flavonoid biosynthesis are most likely soluble. Flavonoid metabolons were first postulated by Stafford in 1974. Evidence for their existence in multiple species was provided in the following years. The interaction of enzymes in the flavonoid biosynthesis was demonstrated via Y2H and other interaction experiments in multiple species. Flavonoid metabolons are probably not linear, but a globular construct of multiple enzymes. Non-enzymatic proteins like CHI-like or non-functional paralogs can be part of these metabolons. Different paralogs can show substantial differences in there affinity to other enzymes of the flavonoid biosynthesis. Interaction of FNS II with DFR and ANS suggest a scaffolding role, because FNS II is not required for the anthocyanin biosynthesis. Loss of FNS II leads to a reduced formation of anthocyanins. 


### (51) F3H evolved from FNS I ###

> **Post:** F3H of seed plants most likely evolved from FNS I. While FNS I is still widely distributed across liverworts, it was lost in most seed plant lineages #FlavonoidFriday

<img alt="F3H evolved from FNS I (Tweet #51)" src="https://pbs.twimg.com/media/FLvvgwKXEAY_4LX?format=jpg&name=large" width="400">

[Li et al., 2020](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7723094/pdf/PP_202001185DR1.pdf) investigated the distribution and function of flavone synthase I (FNS I) candidates in the liverworts. Their investigation suggest that the flavone biosynthesis is an old pathway that even predates flavonol biosynthesis. F3H of seed plants seems to have emerged from a FNS I lineage. FNS I undetectable in most seed plant species. The presence of FNS II in seed plants could explain the loss of FNS I in most of them. FNS I and II are funtionally redundant, but belong to different gene families.


### (52) OvPAP2 activates anthocyanin biosynthesis ###

> **Post:** Ectopic expression of _Orychophragmus violaceus_ _PAP2_ in rapeseed shifts the flower color from yellow to red(ish) #FlavonoidFriday

<img alt="OvPAP2 activates anthocyanin biosynthesis (Tweet #52)" src="https://pbs.twimg.com/media/FMYr0cHWUAgJKTq?format=jpg&name=4096x4096" width="400">

[Fu et al., 2017](https://doi.org/10.1111/pbi.12777) investigated the molecular basis of flower pigmentation in _Orychophragmus violaceus_ through the comparison of colorless mutants against the anthocyanin-pigmented wild type. The mutant was characterized by a lack of gene expression of the _DFR_, _ANS_, and _TT19_ homologs. The bHLH _GL3_ (Bra025508) revealed no expression in the white varieties which could be an explanation for the observed phenotype. For unknown reasons, the authors continued to investigate the extopic expression of _O. violaceus_ _PAP2_ in rapeseed. One pair of _O. violaceus_ chromosomes was introduced into the closely related rapeseed. Overexpression of _OvPAP2_ in _Arabidopsis thaliana_ resulted in an enhanced anthocyanin accumulation in various plant parts including the flowers. This overexpression also caused a stronger expression of several anthocyanin biosynthesis genes. Changing the flower color of rapeseed from yellow to red would be a major step in pest control.


### (53) Apiaceae FNS evolution ###

> **Post:** Apiaceae harbour an individual FNS I lineage. This FNS I evolved through tandem gene duplication from F3H #FlavonoidFriday (https://doi.org/10.1101/2022.02.16.480750)

<img alt="Apiaceae FNS evolution (Tweet #53)" src="https://pbs.twimg.com/media/FM848TbWUAAbezd?format=jpg&name=medium" width="400">

[Pucker & Iorizzo, 2022](https://doi.org/10.1101/2022.02.16.480750) described the evolution of _FNS I_ in the Apiaceae. _FNS I_ evolved through tandem duplication of _F3H_ followed by neo-functionalization. Only a few amino acid substitutions are required to shift the activity of a protein from F3H to FNS. This emergence of _FNS I_ in the Apiaceae is striking, because flavone biosynthesis is catalyzed by FNS II in most seed plants. It is even assumed that _F3H_ evolved from an _FNS I_ lineage in the early land plants: from FNS I to F3H and back again.


### (54) Hyperacidification of vacuoles leads to colour change ###

> **Post:** Petunia P-ATPases PH1 and PH5 cause hyperacidification of vacuoles. Vacuolar pH determines the colour of anthocyanins. Low vacuolar pH in petunia results in a blue colouration #FlavonoidFriday

<img alt="Hyperacidification of vacuoles leads to colour change (Tweet #54)" src="https://pbs.twimg.com/media/FNjHV8GVgAo5INS?format=jpg&name=large" width="400">

[Faracao et al., 2014](http://dx.doi.org/10.1016/j.celrep.2013.12.009) investigated the involvement of two P-ATPases in the hyperacidification of the petunia vacuoles in petals that determines the flower colour. Vacuoles are characterized by a midly acidic pH that can be maintained by V-ATPases and pyrophosphatases. The pH of the vacuole determines the colour of anthocyanins that are imported into this vacuole. Enzyme activities and transport processes are also dependent on the pH. Petunia petals are characterized by a hyperacidification of their vacuoles that requires additional proton transporters. If this hyperacidification fails, the petals turn blue. The petunia _ph5_ mutant shows such a blue colouration. _PH5_ was identified to encode a 3A family P-ATPase. While P-ATPase are usually located in the plasmamembrane, PH5 sits in the tonoplast and acidifies the vacuole. PH1 is another P-ATPase located in the tonoplast and the combined expression of _PH1_ and _PH5_ is sufficient to complement _ph_ mutants. In contrast to _ph5_, the _ph1_ mutant does not abolish proanthocyanidin accumulation in the seed. It was observed that _PH1_ expression is activated by a protein complex: AN1(bHLH)-PH4(MYB)-PH3(WRKY)-AN11(WD40). PH1 and PH5 belong to different subfamilies of P-ATPases. PH1 is unable to translocate protons across the tonoplast. The authors speculate that it might be required for Mg2+ transport to compensate the electric potential generated through the proton transport of PH5, but experiments to test this hypothesis do not provide any support. A direct interaction of PH1 and PH5 was observed and results in an enhanced activity of PH5. P-ATPases can pump protons against a larger electrochemical gradient than V-ATPases which might explain the presence of PH1 and PH5 in the tonoplast and their involvement in hyperacidification.


### (55) Connecting core and specialized metabolism ###

> **Post:** The activation of the flavonoid biosynthesis (especially anthocyanin biosynthesis) in response to high light is regulated by triosephosphate export from the chloroplasts #FlavonoidFriday

<img alt="Connecting core and specialized metabolism (Tweet #55)" src="https://pbs.twimg.com/media/FOC3yCEWQAcmv9b?format=jpg&name=4096x4096" width="400">

[Zirngibl et al., 2022](https://doi.org/10.1101/2022.03.09.483619) investigated the regulatory role of triosephosphatexports from the chloroplast on the flavonoid biosynthesis. The activation of photoprotective flavonoids in response to high light conditions is not completely understood yet. Increased availability of sugars upon high light treatment provides the basis for flavonoid production. The triosephosphat transporter TPT is essential for the transport of photosynthesis products across the chloroplast membrane. Phytohormones and ROS have only a minor influence on the anthocyanin biosynthesis activation upon high light. Inactivation of the SNF1-RELATED PROTEIN KINASE 1 (SnRK1) was a prerequirement for the activation of the flavonoid biosynthesis upon high light exposure. SnRK1 is repressed by regulatory sugar-phosphates.


### (56) Up-regulation of _MdACO1_ promotes anthocyanin formation in apple ###

> **Post:** High light promotes ethylene production in apple fruits through activation of MdACO1 by the long non-coding RNA MdLNC610. This activation of the ethylene biosynthesis leads to an increased anthocyanin formation #FlavonoidFriday

<img alt="Up-regulation of _MdACO1_ promotes anthocyanin formation in apple (Tweet #56)" src="https://pbs.twimg.com/media/FOq4amaXsCQ9Rr2?format=jpg&name=medium" width="400">

[Yu et al., 2022](https://doi.org/10.1093/plphys/kiac049) investigated the effects of high light on the ripening of apple fruits. They noticed an increased ethylene and anthocyanin formation under high light treatment compared to moderate light condition. Expression of the ethylene and anthcoyanin biosynthesis genes was increased under high light. Inhibition of the ethylene biosynthesis also resulted in a blocked anthocyanin biosynthesis suggesting that the anthocyanin biosynthesis dependes on the ethylene biosynthesis. The gene encoding the long non-coding RNA MdLNC610 (MSTRG.97610.1) is located downstream of the ethylene biosynthesis gen _MdAC01_. Both genes show strong co-expression. While the _MdACO1_ promoter does not have any light responsive cis-elements, the _MdLNC610_ promoter does have a light responsive element. Therefore, this long non-coding RNA might be the regulator of the ethylene biosynthesis. An up-regulation of _ACO1_ resulted in an increased anthocyanin formation in apple fruits.


### (57) Anthocyanic Vacuolar Inclusions ###

> **Post:** Anthocyanic vacuolar inclusions (AVIs) are clusters of anthocyanins in the vacuole. Aromatic acylation of cyanidin 3-O-glucoside can be used to induce the formation of AVIs. pH can influence the AVI formation #FlavonoidFriday

<img alt="Anthocyanic Vacuolar Inclusions (Tweet #57)" src="https://pbs.twimg.com/media/FPPDE19XsCwaapJ?format=jpg&name=large" width="400">

[Kallam et al, 2017](https://www.cell.com/current-biology/pdfExtended/S0960-9822(17)30164-1) investigated the formation of anthocyanic vaucolar inclusions (AVIs) in tobacco. AVIs are clusters of anthocyanins in the vacuole which are not enclosed by a membrane. Heterologous expression of different acyltransferases caused the formation of AVIs in tobacco where no AVIs are formed naturally. This seems to be due to aromatic acylations. Aliphatic acylation did not induce the formation of AVIs. Precipitation studies with different pH values and salt concentrations identified a mechanism that could explain the formation of AVIs composing anthocyanins with aromatic acyl moieties. AVI formation _in planta_ only occurs if the anthocyanin formation and accumulation lead to high concentrations. AVI formation is pH-dependent and can be suppressed by acidification or activation by alkalinization.
Decoration of anthocyanins with aromatic acyl groups is one way to achieve blue flowers. 5-O-glycosylation might be a mechanism to maintain a high solubility and this mechanism could have been lost in species without acyltransferase activity. Overexpression of a _5GT_ reduces the AVI formation. 


### (58) Peach flower color ###

> **Post:** Pigmentation differences between white, pink, and red peach flowers are due to an InDel in the anthocyanin transporter gene Riant #FlavonoidFriday

<img alt="Peach flower color (Tweet #58)" src="https://pbs.twimg.com/media/FPzFQG8X0AQdWB7?format=jpg&name=large" width="400">

[Cheng et al., 2015](https://academic.oup.com/jxb/article/66/22/7227/2893283) investigated the molecular mechanisms underlying the flower color differences in peach. There are white, pink, and red flowers on the same peach tree. A small InDel in the _Riant_ gene (Regulator involved in anthocyanin transport) that encodes an anthocyanin transport protein was identified as the causal mutation. A 2bp deletion in the last exon results in a frameshift leading to a premature stop codon. White flowers carry a homozygous knock-out, while pink flowers are heterozygous.


### (59) Anthocyanin inclusions ###

> **Post:** Light can induce the darkening of anthocyanin pigmentation in maize through spread of anthocyanins from vacuolar inclusions into the vacuolar sap #FlavonoidFriday

<img alt="Anthocyanin inclusions (Tweet #59)" src="https://pbs.twimg.com/media/FQReHE_WUAICrCM?format=jpg&name=large" width="400">

[Irani & Grotewold, 2005](https://bmcplantbiol.biomedcentral.com/articles/10.1186/1471-2229-5-7) studied the influence of light on the formation and destabalization of anthocyanic vacuolar inclusion (AVI)-like structures. Overexpression of _R_ and _C1_ was sufficient to enhance the accumulation of anthocyanins independent of the light treatment. Exposure of the resulting maize cells to light caused the spread of anthocyanins from vacuolar inclusions to the whole vacuole. This caused a darker pigmentation of the maize cells.


### (60) Prenyltransferase in _Lupinus albus_ ###

> **Post:** Lupinus albus prenyltransferase LaPT2 modifies flavonol aglycons while LaPT1 acts upon isoflavonoids. Flavonols with a low degree of hydroxylation (kaempferol) are preferred substrates of LaPT2 #FlavonoidFriday

<img alt="Prenyltransferase in _Lupinus albus_ (Tweet #60)" src="https://pbs.twimg.com/media/FQ7MU7pWUAEPeh2?format=jpg&name=4096x4096" width="400">

[Liu et al., 2021](https://doi.org/10.3389/fpls.2021.673337) studied the _LaPT2_ gene in white lupin (_Lupinus albus_) which encodes a prenyltransferase that acts upon the flavonols kaempferol, quercetin, and myricetin. Prenylation of flavonoids is a modification that has been reported in Leguminosae, Moraceae, Umbelliferae, and Euphorbiaceae. Health promoting properties were assigned to prenylated flavonoids thus increasing the interest to study prenyltransferases. In a previous study, LaPT1 was identified to prenylate only genistein (isoflavonoid).
_LaPT2_ is expressed in roots and shows co-expression with _LaF3H1_ and _LaFLS2_. These genes already indicate an involvement in the flavonol biosynthesis. Enzyme assays revealed that flavonols are the preferred substrate of LaPT2. This is in contrast to LaPT1 which modifies isoflavonoids. Dimethylallyl pyrophosphate (DMAPP) serves as the preferred prenyl donor for the reaction catalyzed by LaPT2. LaPT2 only accepts the flavonol aglycon which suggests that the prenylation preceds the glycosylation. LaPT2 prefers flavonols with a lower degree of hydroxylation, because conversion rate decreases from kaempferol over quercetin to mycricetin.


### (61) KIPEs3 online ###

> **Post:** Automatic annotation of flavonoid biosynthesis genes with KIPEs3 is now available as an online service: http://pbb-tools.de/KIPEs/. Just submit a FASTA file of your species of interest to start the analysis. #FlavonoidFriday (https://doi.org/10.3390/plants9091103)

<img alt="KIPEs3 online (Tweet #61)" src="https://pbs.twimg.com/media/FRemcC5XEAA1YZN?format=jpg&name=large" width="400">

An automatic flavonoid annotation workflow ([Pucker et al., 2020](https://www.mdpi.com/2223-7747/9/9/1103/htm)), is now available as an online service: [KIPEs3 online](https://pbb-tools.de/KIPEs/). Users can submit a FASTA file with peptide sequences of their species of interest without having to install the tool locally.


### (62) Independent evolution of prenyltransferases ###

> **Post:** Discovery of prenyltransferases in Morus alba and Cudrania tricuspidata suggested independent evolution of this enzymatic function in different plant lineages #FlavonoidFriday

<img alt="Independent evolution of prenyltransferases (Tweet #62)" src="https://pbs.twimg.com/media/FSAPf4VWYAACFC6?format=jpg&name=large" width="400">

[Wang et al., 2014](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4276850/) identified flavonoid prenyltransferases (FPTs) outside the Leguminosae. _Morus alba_ and _Cudrania tricuspidata_ harbour isoliquiritigenin 3'-dimethylallyltransferases (IDTs). Both sequences show low similarity to FPTs of the legumes and form a distant clade in a phylogentic tree. This suggest an independent evolution. The IDTs acted upon chalcones, isoflavones, and flavones. 


### (63) Purple pigmentation of tomato fruits ###

> **Post:** Novel alleles of anthocyanin biosynthesis genes form the basis for purple pigmentation of Solanum galapagense-derived tomato fruits #FlavonoidFriday

<img alt="Purple pigmentation of tomato fruits (Tweet #63)" src="https://pbs.twimg.com/media/FSnB6paXoAc0kfY?format=jpg&name=large" width="400">

[Fenstemaker et al., 2022](https://doi.org/10.1002/pld3.394) identified quantitative trait loci of the anthocyanin pigmentation in _Solanum galapagense_-derived tomato fruits. Purple pigmentation was observed in _Solanum lycopersicoides_ LA2951 and _Solanum lycopersicum_ LA1996, but not in most of the other tomato cultivars. Most cultivars have green or red fruits. _Solanum galapagense_ LA1141 shows purple pigmentation that seems to have evolved independently. Malvidin and petunidin are responsible for this pigmentation. The MYB transcription factor _atv_ seems to be non-functional in _Solanum galapagense_ LA1141, but the MYB transcription factor _AFT_ could be responsible for the purple pigmentation. A phylogenetic analysis suggest an independent evolution of this MYB towards anthocyanin regulation in _Solanum galapagense_ LA1141, because closely related cultivars show green or red pigmentation. An alternative explanation would be introgression from a red pigmented relative, because this clade shares a gain-of-function mutation in _AFT_.



### (64) Pigmentation of sweet basil ###

> **Post:** Mutations in two ANS genes of Ocimum basilicum are responsible for the lack of anthocyanins observed in green sweet basil plants with white flowers #FlavonoidFriday

<img alt="Pigmentation of sweet basil (Tweet #64)" src="https://pbs.twimg.com/media/FTG_HCBWYAA1slw?format=jpg&name=large" width="400">

[Gonda et al., 2022](https://doi.org/10.1101/2022.05.16.492104) investigated the presence/absence of anthocyanins in different sweet basil (_Ocimum basilicum_) cultivars. Some cultivars have white flowers and green leaves, while others have purple flowers and purplish leaves. The F2 of crossing a green/white with a purple plant showed a 3:1 ratio of purple to green plants suggesting a single responsible locus. The plants showed a difference in the pigmentation intensity with 50% showing light pigmentation. Association of this color phenotype with SNPs revealed a locus that explains 62% of the phenotypic variation. A candidate gene approach revealed that ANS is the only anthocyanin biosynthesis gene located in this region of the genome. Due to the ploidy of _O. basilicum_ there are two homeologous regions that harbour one ANS each: ObANS1 and ObANS2. Expression analyses did not reveal a difference between the cultivars. ObANS1 has a 1bp deletion that causes a frameshift. ObANS2 has a substitution that causes a premature stop codon. There are additional mutations that render both genes non-functional in the green/white cultivar. The presence of two non-functional ANS in the same cultivar is probably the result of breeding for anthocyanin free plants. The analysis of other cultivars suggests that the regulation of anthocyanin biosynthesis might be different between leaves and flowers.


### (65) CHS in safflower ###
> **Post:** CHS4 of safflower (Carthamus tinctorius) appears to be regulated by differential alternative splicing which influences the completeness of the resulting protein #FlavonoidFriday

<img alt="CHS in safflower (Tweet #65)" src="https://pbs.twimg.com/media/FTtlr21WQAAZ94V?format=jpg&name=small" width="400">

[Wu et al., 2021](https://doi.org/10.1111/pbi.13586) investigated the flavonoid biosynthesis genes in the safflower (_Carthamus tinctorius_) genome. Seven CHS candidate genes were identified. _CarCHS1_, _CarCHS4_, _CarCHS5_, _CarCHS6_, and _CarCHS7_ are expressed in the flower, while _CarCHS3_ is expressed in the cotyledons. Several CHS genes showed colienearily with CHS genes in lettuce and sunflower. _CarCHS5_ and _CarCHS6_ are the result of a tandem duplication of _CarCHS4_. Genes of the flavonoid biosynthesis appear regulated at the transcriptional level and even through differential alternative splicing.


### (66) Glycosylation of flavonoids ###
> **Post:** Deglycosylation of flavonoids is used in food industry to improve taste through removal of off-taste components e.g. debittering of citrus juice #FlavonoidFriday

<img alt="Glycosylation of flavonoids (Tweet #66)" src="https://pbs.twimg.com/media/FUR4v4FX0AE1WQT?format=jpg&name=large" width="400">

[Slamova et al., 2018](10.3390/ijms19072126) reviewed the current knowledge about addition and removal of sugar moieties in the flavonoid metabolism of plants. Flavonoids account for a major proportion of phenolic compounds in fruits and vegetables. Many flavonoids were reported to have a beneficial physiological effects. Natural flavonoids are often glycosylated which improves their bioavailability. Removal of sugar groups is widely used in the food industry to improve the taste by depletion of off-taste components.


### (67) Role of MtrGSTF7 in anthocyanin transport ###
> **Post:** The gstf7 mutant of Medicago truncatula shows a lack of anthocyanins, but an increased accumulation of proanthocyanidins in the leaves. MtrGSTF7 can complement the corresponding A. thaliana mutant (tt19) #FlavonoidFriday

<img alt="Role of MtrGSTF7 in anthocyanin transport (Tweet #67)" src="https://pbs.twimg.com/media/FU3iDJ5WQAA-Ea8?format=jpg&name=medium" width="400">

[Panara et al., 2022](https://doi.org/10.3390/plants11101318) studied the function of MtrGSTF7 in _Medicago truncatula_. The _mtrgstf7_ mutant lacks anthocyanins in the leaves, but shows an increased level of proanthocyanidins. This suggests that different GSTs are responsible for anthocyanin and proanthocyanin transport, respectively. The same observation was previously reported in _Vitis vinifera_.


### (68) Highland barley cultivars are rich anthocyanin sources ###
> **Post:** Colored highland barley varieties are rich in flavonoids/anthocyanins and polyphenols. Nutritional value is high due to antioxidant and hypoglycemic properties of these compounds #FlavonoidFriday

<img alt="Highland barley cultivars are rich anthocyanin sources (Tweet #68)" src="https://pbs.twimg.com/media/FVbBGiiWYAAZhyU?format=jpg&name=large" width="400">

[Jin et al., 2022](https://doi.org/10.3390/molecules27113411) investigated the polyphenol and anthocyanin composition of differently colored highland barley varieties. The color correlated with particular levels of certain anthocyanins and other flavonoids. Purple barley displayed the highest levels of anthocyanins. Black and blue bareley varieties were characterized by high levels of chalcones and flavones, while yellow and purple showed high amounts of flavonols. Cornflower pigment-3-glucoside was the dominant anthocyanin in blue, yellow and black barley varieties. In contrast, delphinidin dominated in the black barley variety. While all colored barley varieties have nutritional value due to their antioxidant and hypoglycemic value, purple and black varieties are outstanding.


### (69) Branches of the flavonoid biosynthesis ###
> **Post:** The flavonoid biosynthesis comprises multiple branches leading to flavones, aurones, isoflavones, flavonols, phlobaphenes, proanthocyanidins, and anthocyanins #FlavonoidFriday

<img alt="Branches of the flavonoid biosynthesis (Tweet #69)" src="https://pbs.twimg.com/media/FV_OgqlWAAElI-O?format=jpg&name=4096x4096" width="400">

[Liu et al., 2021](https://doi.org/10.3390/ijms222312824) reviewed the latest discoveries concerning the flavonoid biosynthesis. Eight branches leading to stilbenes, aurones, flavones, isoflavones, flavonols, phlobaphenes, proanthocyanidins, and anthocyanins are covered. Important intermediates are chalcones, flavanones, dihydroflavonols, and leucoanthocyanidins. MYB-bHLH-WD40 and NF-Y transcription factor complexes are involved in the transcriptional regulation of the flavonoid biosynthesis.


### (70) Anthocyanin accumulation in cotton ###
> **Post:** Red and blue light induce the accumulation of anthocyanins in cotton. The anthocyanin regulator (PAP) and anthocyanin transporter (GST) are activated under these light conditions #FlavonoidFriday

<img alt="Anthocyanin accumulation in cotton (Tweet #70)" src="https://pbs.twimg.com/media/FWjZrWWXEAEd6Dm?format=jpg&name=large" width="400">

[Shao et al., 2022](https://doi.org/10.3389/fpls.2022.788828) investigated the impact of red and blue light on the anthocyanin accumulation of cotton (_Gossypium hirsutum_). The R2R3-MYB transcription factor _GhPAP1D_ and the anthocyanin transporter _GhGSTF12_ were identified as up-regulated under these treatment conditions. GhHY5 might be an additional regulator that controlls the flavonoid biosynthesis through GhPAP1D.


### (71) Automatic annotation of the flavonoid biosynthesis ###
> **Post:** Interested in the flavonoid biosynthesis of a new plant species? An automatic annotation of the flavonoid biosynthesis genes is enabled by this web server: http://pbb-tools.de/KIPEs/ #FlavonoidFriday (https://doi.org/10.1101/2022.06.30.498365)

<img alt="Automatic annotation of the flavonoid biosynthesis (Tweet #71)" src="https://pbs.twimg.com/media/FXHhzi1WYAEXd_6?format=jpg&name=large" width="400">

Knowledge-based Identification of Pathway Enzymes v3 (KIPEs3) is available on a [web server](http://pbb-tools.de/KIPEs/). A recent preprint by [Rempel & Pucker, 2022](https://doi.org/10.1101/2022.06.30.498365) describes describes the novel functions. For example, KIPEs3 can also identify flavonoid decorating enzymes and protein involved in the flavonoid transport. Additionally, information about the carotenoid biosynthesis is added to enable an automatic annotation of this pathway in the core metabolism.


### (72) Modification of anthocyanins in blueberry ###
> **Post:** Do you like blueberries? Identification of genetic loci determining fruit quality trais in Vaccinium corymbosum: https://doi.org/10.3389/fpls.2022.964656 #Genomics #Bioinformatics #FlavonoidFriday

<img alt="Modification of anthocyanins in blueberry (Tweet #72)" src="https://pbs.twimg.com/media/Fc-iF0HX0AE59Z-?format=jpg&name=large" width="400">

[Mengist et al., 2022](https://doi.org/10.3389/fpls.2022.964656) identified genomic regions harbouring genes that are associated with anthocyanin modification. Anthocynins are a major factor contributing to the nutritional value of blueberries. Four major QTLs were identified on chromosomes 1, 2, 4, and 8. Genes associated with acylation and glycosylation of anthocyanins (transferases) are located in these regions.


### (73) Two strawberry DFRs show substrate specificity differences ###
> **Post:** Strawberry has two DFRs with specific substrate preferences: DFR1 accepts only dihydrokaempferol, while DFR2 accepts only dihydroquercetin and dihydromyricetin. Resulting anthocyanins are orange/red or red/pink, respectively #FlavonoidFriday

<img alt="Two strawberry DFRs show substrate specificity differences (73)" src="https://pbs.twimg.com/media/Fq1JDvDWAAMublK?format=jpg&name=4096x4096" width="400">

[Miosic et al., 2014](https://doi.org/10.1371/journal.pone.0112707) described that strawberry is characterized by the presence of two dihydroflavonol 4-reductases (DFRs) that differ in their substrate preferences. DFR1 accepts only dihydrokaempferol (DHK), but does not work on diyhdroquercetin (DHQ) or dihydromyricetin (DHM). These three dihydroflavonols differ in the number of hydroxyl groups at the B-ring. DHK has only one, DHQ has two, and DHM as three hydroxyl groups at the B-ring. DFR2 only accepts DHQ and DHM, but does not accept DHK. DFR1 leads to the production of pelargonin (orange/red), while DFR2 channels substrate towards cyanin (dark red). The DFR reaction is followed by anthocyanin synthase (ANS) and a glycosyltransferase (UGT) that turn a leucoanthocyanidin produced by DFR into a colorful anthocyanin. The availability of dihydroflavonols changes during strawberry development. DHQ is available in early phases of fruit development, but DHK dominates towards the end of the fruit development. Flavonoid 3'-hydroxylase (F3'H) is an important enzyme that converts DHK into DHQ. The corresponding gene shows low expression during flower development, which could explain the shift in dihydroflavonol abundances. This [simplified illustration of the flavonoid biosynthesis](https://www.mdpi.com/plants/plants-09-01103/article_deploy/html/images/plants-09-01103-g001.png) shows the connection of different reactions in this metabolic network. The substrate specificity of strawberry DFR1 is caused by alanine at position 133. A substitution with asparagin in DFR2 is important for the differences in substrate preference. However, asparagin alone cannot explain the substrate preference, because the same amino acid is present at this position in the broad substrate DFR from gerbera.


### (74) Chickpea seed pigmentation ###
> **Post:** Tissue-specific silencing of the transcription factor CaTT8 or the transporter CaMATE1 in chickpea type desi prevents the formation and accumulation of anthocyanins and proanthocyanidins leading to lighter seed color #FlavonoidFriday

<img alt="Chickpea seed pigmentation (74)" src="https://pbs.twimg.com/media/Fq7cdlMWAAAU4-5?format=jpg&name=medium" width="400">

[Pal et al., 2022](https://doi.org/10.1101/2022.08.22.504750) investigated the seed coloration of chickpea. There are two types of chickpea that difference in the seed and flower color. Desi is characterized by dark seeds and purple flower, while kabuli shows lighter seed color and white flowers. These phenotypes suggest that the flavonoid biosynthesis is implicated. Anthocyanins and proanthocyanidins (PAs) are known to cause dark pigmentation in plants. Tissue-specific silencing of the anthocyanin/PA regulating bHLH CaTT8 or the transporter CaMATE1 in desi resulted in a phenotype that resembles kabuli. A simlified illustration of the [flavonoid biosynthesis](https://www.mdpi.com/plants/plants-11-00963/article_deploy/html/images/plants-11-00963-g001.png) and the associated [flavonoid transport](https://www.mdpi.com/plants/plants-11-00963/article_deploy/html/images/plants-11-00963-g002.png) illustrate the role of MATE in transporting anthocyanins and PAs into the vacuole for long term storage. The substitution of a single amino acid in MATE1 (A117D) was sufficient to substantially reduce the transport function. It seems that an effective block of the anthocyanin and PA biosynthesis could be achieved through lack of gene expression or lack of anthocyanin transport.


### (75) Flavonoid genetics in Vaccinium ###
> **Post:** Comprehensive review about flavonoid genetics in Vaccinium crops including blueberry, cranberry, bilberry, and lingonberry #FlavonoidFriday (https://doi.org/10.1093/plphys/kiad250)

<img alt="Flavonoid genetics in Vaccinium (75)" src="https://pbs.twimg.com/media/FwW8EADXsAI9-UW?format=jpg&name=900x900" width="400">

The genus _Vaccinium_, which includes popular berry crops like blueberries, cranberries, bilberries, and lingonberries, is known for its potential health benefits. These benefits are often attributed to the high levels of flavonoids, particularly anthocyanins, which give the berries their vibrant red and blue colors. Due to the growing interest in these phytochemicals among consumers, breeders have focused on developing Vaccinium varieties with enhanced flavonoid content. Recent advancements in _Vaccinium_ genomics and genetics, as well as functional studies on flavonoid regulation, have provided insights into the control of flavonoid development and identified specific genes and genetic regions that can be targeted for crop improvement. This progress not only contributes to the enhancement of Vaccinium crops but also deepens our understanding of flavonoid regulation and biosynthesis in a wider range of fruit crops. This update discusses the recent advancements in understanding flavonoid regulation, using _Vaccinium_ as a case study, and emphasizes the significant improvements in genomic tools and functional analysis. Read more about this topic in a recent review article by [Albert et al., 2023](https://doi.org/10.1093/plphys/kiad250).


### (76) Multiple bHLHs control flower pigmentation ###
> **Post:** Floral pigmentation patterns revealed: Study on Antirrhinum majus mutants highlights the specific roles of multiple bHLH proteins and showcased fascinating interactions. #FlavonoidFriday

<img alt="Multiple bHLHs control flower pigmentation (76)" src="https://pbs.twimg.com/media/F0pVNVVXoAEgl91?format=jpg&name=medium" width="400">

[Albert et al., 2020](https://doi.org/10.1111/nph.17142) present two bHLH transcription factors with functionally overlapping roles in _Antirrhinum majus_ flower pigmentation. The patterning of floral pigmentation plays a crucial role in attracting pollinators and enhancing aesthetic appeal. This patterning is often associated with the activity of a transcription factor complex (MBW) consisting of MYB, bHLH, and WDR proteins, which regulates anthocyanin biosynthesis. A study conducted on two mutants, _mutabilis_ and _incolorata I_, in _Antirrhinum majus_ (common snapdragon) revealed their impact on a gene that encodes a bHLH protein belonging to subclade bHLH-2. Another gene, Delila, known for encoding a bHLH-1 protein, displayed a two-colored mutant phenotype, with _Incolorata I_ responsible for residual lobe-specific pigmentation. Both _Incolorata I_ and _Delila_ induce the expression of _DFR_, a gene involved in anthocyanin biosynthesis. The proteins Rosea 1 (MYB) and WDR1 compete for interaction with Delila, but they positively interact to promote the activity of Incolorata I. Delila also positively regulates the expression of _Incolorata I_ and _WDR1_. This hierarchical regulation explains the two-colored patterning observed in _delila_ mutants, affecting both regulatory gene (MBW) expression and the activity of promoters for biosynthetic genes such as _DFR_. The bHLH-1 and bHLH-2 proteins in _A. majus_ flowers contribute to the establishment of pigment distribution patterns in two ways: through functional redundancy in regulating the expression of anthocyanin biosynthetic genes and through differences between the proteins in their ability to regulate genes that encode transcription factors.


### (77) Evolution of red pigmentation ###
> **Post:** Discovering the colorful secrets of plants: Red pigmentation in land plants and terrestrial algae is often a response to stress. Flavonoids, betalains, and carotenoids play key roles. #FlavonoidFriday

<img alt="Evolution of red pigmentation (77)" src="https://pbs.twimg.com/media/F0pVliDWIAMgtMz?format=jpg&name=large" width="400">

The paper by [Davies et al., 2022](https://doi.org/10.1093/aob/mcac109) discusses the production of red pigmentation in land plants and terrestrial algae as a response to environmental stress. It explores the various types of pigments involved, such as flavonoids, betalains, and carotenoids. The study examines the triggers for stress-induced pigmentation, theories on their functions, the evolution of biosynthetic pathways, and the structure-function aspects of different pigment types. The paper also compares stress-induced pigmentation in land plants and terrestrial algae and discusses the absence of red pigmentation in the hornwort lineage. Overall, the research highlights the multiple evolutionary occurrences of pigment biosynthesis in land plants and their benefits in protecting against harmful radiation and providing specific advantages to different plant lineages.


### (78) Roles of ANS and LDOX in PA biosynthesis ###
> **Post:** Medicago produces proanthocyanidins (PAs) through ANS & LDOX enzymes operating in parallel pathways to generate different starter and extension units for PAs. Understanding these mechanisms enables engineering of PA composition. #FlavonoidFriday

<img alt="Roles of ANS and LDOX in PA biosynthesis (78)" src="https://pbs.twimg.com/media/F0pWyxNXgAEYImk?format=jpg&name=large" width="400">

This paper by [Jun et al., 2018](https://doi.org/10.1038/s41477-018-0292-9) investigates the formation of proanthocyanidins (PAs), which are composed of flavan-3-ol subunits, in the model legume _Medicago truncatula_. The study reveals that two 2-oxoglutarate-dependent dioxygenases, anthocyanidin synthase (ANS) and leucoanthocyanidin dioxygenase (LDOX), operate in parallel pathways to generate the (-)-epicatechin extension and starter units of PAs, with (+)-catechin acting as an intermediate in the formation of the (-)-epicatechin starter unit. The presence or absence of the LDOX pathway explains natural variations in PA compositions among different species. Genetic manipulation of ANS or LDOX provides a means to modify PA compositions for various applications. The research sheds light on the biochemical and genetic mechanisms underlying PA biosynthesis, offering insights for engineering PAs with specific properties.



### (79) Flavonols in the glasshouse plant _Rheum nobile_ ###
> **Post:** Quercetin-derived flavonols support UV protection in the incredible alpine plant, Rheum nobile, with its built-in glasshouse #FlavonoidFriday (https://doi.org/10.1038/s42003-023-05044-1)

<img alt="Flavonols in the glasshouse plant _Rheum nobile_ (79)" src="https://pbs.twimg.com/media/F1fIorHakAA5jq4?format=jpg&name=large" width="400">

_Rheum nobile_ is an alpine plant that brings its own glasshouse. A recent publication by [Feng et al., 2023](https://doi.org/10.1038/s42003-023-05044-1) presents the genome sequence as a basis for various investigations of exciting traits. Some translucent leaves protect the plant and increase the temperature inside this leaf-protected space. As an alpine plant, _R. nobile_ is exposed to high UV radiation. quercetin-derived flavonols were detected as the major compound in UV stress mitigation. The genome sequence of _R. nobile_ enabled the identification of underlying genes including _CHS_ and _FLS_.


### (80) Pink strawberries ###
> **Post:** R130H substitution in strawberry F3H causes a pigmentation shift from red to pink. Anthocyanin accumulation in fruits and petioles appeared independent #FlavonoidFriday

<img alt="Pink strawberries (80)" src="https://pbs.twimg.com/media/F4MP8aFXkAABujs?format=jpg&name=medium" width="400">

A mutation resulting in the replacement of R130 by histidine in strawberry _F3H_ resulted in a shift from red to pink fruit color ([Xu et al., 2023](https://doi.org/10.1093/plphys/kiad424)). This color change is caused by an almost complete lack of anthocyanins in the fruits. The _f3h_ mutant investigation also revealed differences in the anthocyanin biosynthesis regulation in the fruits and petioles. It seems that a completely independent set of genes is responsible for the anthocyanin formation in petioles. The MYB10 was confirmed as a fruit-specific activator of the anthocyanin biosynthesis. Since the f3h mutant is the product of an EMS mutagenesis, secondary mutations might contribute to the overall phenotype like the green petioles that showed an increased chlorophyll accumulation.


### (81) Vaccinium as model system to explore flavonoid biosynthesis ###
> **Post:** Vaccinium is well known for blue anthocyanins and also serves as a model system to understand the regulation of the complex flavonoid biosynthesis in fruits #FlavonoidFriday

<img alt="Vaccinium as model system to explore flavonoid biosynthesis (81)" src="https://pbs.twimg.com/media/F8xxut1XEAA6TJm?format=jpg&name=4096x4096" width="400">

A recent review by [Albert et al., 2023](https://doi.org/10.1093/plphys/kiad250) summarizes current knowledge about the flavonoid biosynthesis in the genus Vaccinium and highlights future research questions. Species like blueberry and bilberry belong to Vaccinium and are economically important crop species. Vaccinium is an important comparative system to explore the complex flavonoid accumulation profiles and regulation in fruits. Previous studies assigned a range of health benefits to anthocyanins. The huge diversity of flavonoid in Vaccinium is caused by hydroxylation differences and the addition of sugar moieties and acyl groups.


### (82) Genetic factors blocking anthocyanin biosynthesis ###
> **Post:** Lack of anthocyanins in plants is often caused by transcriptional changes. Mutations associated with MYBs and bHLHs are the most frequent explanations #FlavonoidFriday

<img alt="Genetic factors blocking anthocyanin biosynthesis (82)" src="https://pbs.twimg.com/media/F8xyBxFW4AAaXM6?format=jpg&name=4096x4096" width="400">

Genetic factors explaining anthocyanin pigmentation differences within plant species was explored by [Recinos & Pucker, 2023](https://doi.org/10.1101/2023.06.05.543820). Mutations associated with transcription factors were identified as the most frequent reasons for the lack of anthocyanins. Anthocyanin biosynthesis activating MYBs are by far the most important transcription factor group. Anthocyanin biosynthesis activating bHLHs are the second most important group. Mutations in structural genes are rarely the responsible factor. _DFR_ stands out as the most frequently mutated structural gene in plants lacking anthocyanins.


### (83) Flavonol influence on glucosinolate biosynthesis ###
> **Post:** Flavonols can repress camalexin biosynthesis while up-regulating aliphatic glucosinolate biosynthesis #FlavonoidFriday (https://doi.org/10.1093/jxb/erad391)

<img alt="Flavonol influence on glucosinolate biosynthesis (83)" src="https://pbs.twimg.com/media/F9Svi0sWQAAIeW_?format=jpg&name=large" width="400">

A flavonol feeding study by [Naik et al., 2023](https://doi.org/10.1093/jxb/erad391) revealed regulatory effects: flavonols negatively regulate camalexin biosynthesis, but promote aliphatic glucosinolate biosynthesis. The three different flavonols kaempferol, quercetin, and rutin were fed to a flavonol synthase (_fls_) mutant. Gene expression in these plants was compared to an untreated plant. Interestingly, the camalexin biosynthesis is negatively regulated, while the aliphatic glucosinolate biosynthesis is up-regulated. Quercetin treatment caused a stronger response than the kaempferol or rutin treatment.


### (84) Mechanisms explaining the lack of anthocyanins in betalain-pigmented Caryophyllales ###
> **Post:** Lack of anthocyanins in betalain-pigmented Caryophyllales is explained by loss of AN9/TT19 and low transcription of DFR and LDOX/ANS (https://doi.org/10.1111/nph.19341) #FlavonoidFriday

<img alt="Mechanisms explaining the lack of anthocyanins in betalain-pigmented Caryophyllales (84)" src="https://pbs.twimg.com/media/F9nbpFyXEAAHzTP?format=jpg&name=4096x4096" width="400">

A comprehensive data analysis revealed several mechanisms that explain the lack of anthocyanin pigmentation in betalain-pigmented Caryophyllales species ([Pucker et al., 2023](https://doi.org/10.1111/nph.19341)): (1) Loss of the anthocyanin biosynthesis gene _AN9_/_TT19_ and (2) low transcription of the crucial anthocyanin biosynthesis genes _DFR_ and _LDOX_/_ANS_ in the betalain-pigmented species. The low transcription of _DFR_and _ANS_ is explained by changes in their transcriptional regulator. The anthocyanin activating MYB transcription factor lost its ability to interact with its bHLH partner in the betalain-pigmented lineages. Usually, anthocyanin biosynthesis is activated by a transcription factor complex comprizing a MYB, a bHLH, and a WD40 component. 


### (85) Mitigating substrate competition of FLS and DFR ###
> **Post:** Competition for dihydroflavonol between flavonol synthase (FLS) and dihydroflavonol 4-reductase (DFR) could be mitigated by nuances in substrate preferences #FlavonoidFriday (https://doi.org/10.1101/2023.11.05.565693)

<img alt="Mitigating substrate competition of FLS and DFR (85)" src="https://www.biorxiv.org/content/biorxiv/early/2024/01/17/2023.11.05.565693/F2.large.jpg?width=800&height=600&carousel=1" width="400">

A systematic investigation of flavonol synthase (FLS) and dihydroflavonol 4-reductase (DFR) suggested nuances in substrate preferences as a potential mechanism for mitigation of substrate competition ((Choudhary&Pucker,2023)[https://doi.org/10.1101/2023.11.05.565693]). Differences in the expression of the corresponding genes is an additional mechanism that could mitigate the substrate competition. Specific amino acid residues in FLS and DFR influence their preferences for dihydroflavonols with a particular hydroxylation pattern. FLS and DFR appear to have different preferred substrates in many plant species i.e. one preferring dihydrokaempferol and the other one preferring dihydroquercetin. This systematic analysis also revealed some deep gene duplications which resulted in clades with yet unknown functions.


### (86) Anthocyanin losses across plantae ###
> **Post:** Mutations associated with the loss of anthocyanin pigmentation are often affecting the transcriptional regulation #FlavonoidFriday (details: https://doi.org/10.1101/2023.06.05.543820)

<img alt="Anthocyanin losses across plantae (86)" src="https://pbs.twimg.com/media/GGY2nODXYAAHJsR?format=jpg&name=4096x4096" width="400">

Loss of anthocyanins have been described in a wide range of different plant species. A recent publication by [Recinos & Pucker, 2023](https://doi.org/10.1101/2023.06.05.543820) revealed that many different plant lineages show the same pattern: transcription factor mutations are most often associated with the loss of anthocyanins. There is only a very small number of cases in which structural genes are responsible for the anthocyanin loss.


### (87) Red pigmentation of peach flesh ###
> **Post:** The NAC transcription factors BLOOD and PpNAC1 form a dimer to activate PpMYB10.1 resulting in anthocyanin pigmentation in peach #FlavonoidFriday

<img alt="Red pigmentation of peach flesh (87)" src="https://pbs.twimg.com/media/GIPnV-YX0AAVUiZ?format=jpg&name=large" width="400">

[Zhou et al., 2015](https://doi.org/10.1111/tpj.12792) investigated the transcriptional regulation of the anthocyanin formation responsible for the blood-flesh trait of peach (_Prunus persica_). A mapping study revealed a 200-kb interval harbouring the causal gene of the blood-flesh trait. The NAC transcription factor gene _BLOOD_ (_BL_) is located in this interval. BL forms a heterodimer with PpNAC1 to activate the expression of _PpMYB10.1_ which triggers the anthocyanin biosynthesis genes ultimately resulting in coloration of the fruit. The presence of an additional bHLH partner seems to be required for the transcriptional activaton.


### (88) Pigmentation loss in _Digitalis purpurea_ flowers ###
> **Post:** Large insertion in the anthocyanidin synthase (ANS) gene is associated with flower pigmentation loss in Digitalis purpurea (foxglove) #FlavonoidFriday (details: https://doi.org/10.1101/2024.02.14.580303)

<img alt="Pigmentation loss in _Digitalis purpurea_ flowers (88)" src="https://www.biorxiv.org/content/biorxiv/early/2024/02/15/2024.02.14.580303/F1.large.jpg?width=800&height=600&carousel=1" width="400">

[Horz et al., 2024](https://doi.org/10.1101/2024.02.14.580303) describes the genome sequence and corresponding annotation of _Digitalis purpurea_ (common foxglove). The comparison of red and white flowering plants based on long read sequencing of their genomes. A large insertion in the anthocyanidin synthase (_ANS_) gene is associated with the white flower color. Loss-of-function mutations in _ANS_ have been reported before in the context of anthocyanin loss.


### (89) BGLU characterizations in _Arabidopsis thaliana_ ###
> **Post:** BGLU1, BGLU3, and BGLU4 are involved in the glycosylation of already glycosylated flavonoids in Arabidopsis thaliana #FlavonoidFriday (details: https://doi.org/10.1101/2024.01.30.577901)

<img alt="BGLU characterizations in _Arabidopsis thaliana_ (89)" src="https://pbs.twimg.com/media/GIU_R29WQAAHlNc?format=jpg&name=4096x4096" width="400">

[Frommmann et al., 2024](https://doi.org/10.1101/2024.01.30.577901) descibe the roles of BGLU1, BGLU3, and BGLU4 in the glycosylation of already glycosylated flavonoids in _Arabidopsis thaliana_. The name BGLU was assigned based on family members that act as ß-glucosidases. Glycosylation is a crucial factor contributing to the enormous diversity of different flavonoid observed in plants. BGLU1, BGLU3, and BGLU4 belong to the glycoside hydrolase family 1-type glycosyltransferases (GH1-type GTs). BGLU1 appears to add rhamnosyl groups to kaempferol diglycosides in leaves. BGLU3 and BGLU4 seem to transfer glycosyl groups to quercetin glycosides in seeds. BGLU3 is characterized by a high substrate promiscuity. While GH1-type GTs have previously been reported in the central vacuole, the BGLUs studied here were observed in the cytoplasm at the ER around the nucleus suggesting that they might undergo vesicle transport to the vacuole.


### (90) _Victoria cruziana_ flower color change ###
> **Post:** Did you know? 🌸 The color change from white to pink in the giant waterlily (Victoria) is due to increased anthocyanin biosynthesis! 🌺 #FlavonoidFriday

<img alt="_Victoria cruziana_ flower color change" src="https://pbs.twimg.com/media/GRGWsJFXMAAq3yf?format=jpg&name=4096x4096" width="400">

[Nowak et al., 2024](https://doi.org/10.1101/2024.06.15.599162) investigated the flower color of the giant waterlily _Victoria cruziana_. This species is known to bloom at night. It has been reported that the majestic flower apears white in the first night and turns pinkish during the following day. Anthocyanins appear as a likely explanation. Anthocyanin biosynthesis genes were identified based on a _V. cruziana_ genome sequence. RNA-seq and direct RNA sequencing provided information about the activity of genes. Anthocyanin biosynthesis genes (_DFR_, _ANS_, _arGST_) and the corresponding MYB transcription factors were only substantially expressed in pinkish flowers.



### (91) Genetic hot spots of anthocyanin loss ###
> **Post:** Did you know? White flowers often result from interrupted anthocyanin biosynthesis. MYB transcription factors and DFR are key 'hot spots' for anthocyanin loss. #FlavonoidFriday

<img alt="Genetic hot spots of anthocyanin loss" src="https://pbs.twimg.com/media/GRGXE65XcAADsT_?format=jpg&name=large" width="400">

A systematic analysis of literature about intraspecific anthocyanin loss events by [Recinos & Pucker, 2024](https://doi.org/10.1186/s12870-024-05316-w) revealed that certain steps in the biosynthesis pathway are more often affected than others. Generally, transcription factors are more often hit than structural genes. MYBs are the predominant group among the transcription factors. Among the structural genes, DFR - the first committed step in the pathway - appears most often as block in the anthocyanin biosynthesis.


### (92) Dark side of anthocyanin biosynthesis ###
> **Post:** Anthocyanins typically give flowers their orange, red, magenta, blue, or purple hues. However, they can sometimes create very dark pigmentation! #FlavonoidFriday #FlavonoidFriday

<img alt="Dark side of anthocyanin biosynthesis" src="https://pbs.twimg.com/media/GRGXbF8XwAEhbxB?format=jpg&name=large" width="400">

A systematic assessment of dark (almost black) pigmentation of plant structures by [Wolff & Pucker, 2024](https://doi.org/10.20944/preprints202406.1824.v1) revealed a polyphyletic nature of this trait. Multiple plant lineages show independently dark leaves, flowers, or berries. Mechanisms leading to this unsualy pigmentation remain largely unknown, but a hyperactivation of the anthocyanin biosynthesis seems to play an important role. The ecological functions might be pollinator interaction, protection, and camouflage.


### (93) _ANS_ loss of function underlies yellow raspberry ###
> **Post:** Loss of ANS activity blocks anthocyanin biosynthesis, explaining the absence of dark pigmentation and resulting in yellow raspberries. #FlavonoidFriday

<img alt="_ANS_ loss of function underlies yellow raspberry" src="https://pbs.twimg.com/media/GUuK4m-WEAATkuf?format=jpg&name=4096x4096" width="400">

[Rafique et al., 2016](https://doi.org/10.3389%2Ffpls.2016.01892) identified a nonsense mutation in ANS. The ANS enzyme catalyzes a crucial step in the anthocyanin biosynthesis. This mutation causes a block in the pathway, leading to a substantial reduction in anthocyanin pigment accumulation. The causal mutation is a 5bp insertion in the CDS of _ANS_, resulting in a frameshift. Reduced _ANS_ transcript abundance may be explained by nonsense-mediated mRNA decay.


### (94) Genetic Basis of Pigmentation in Sicilian Blood Oranges ###
> **Post:** Pigmentation in Sicilian blood oranges is driven by a cold-activated Copia-like retrotransposon insertion near the anthocyanin-activating MYB gene Ruby #FlavonoidFriday

<img alt="Genetic Basis of Pigmentation in Sicilian Blood Oranges" src="https://pbs.twimg.com/media/GUuLojKWoAAV6Vl?format=jpg&name=large" width="400">

[Butelli et al., 2012](https://doi.org/10.1105/tpc.111.095232) identified a retrotransposon near the anthocyanin-activating MYB transcription factor gene Ruby. This cold-induced retrotransposon may explain the importance of cold for anthocyanin pigmentation in Sicilian blood oranges. The authors suggest that retrotransposons are a key source of variation in _Citrus_.


### (95) SlAN1 controls anthocyanin accumulation in tomato fruit tissues ###
> **Post:** SlAN1, a bHLH transcription factor, limits anthocyanin biosynthesis in tomato fruit. Light-induced anthocyanin production is confined to the peel #FlavonoidFriday

<img alt="SlAN1 controls anthocyanin accumulation in tomato fruit tissues" src="https://pbs.twimg.com/media/GUuMczXWIAAFYki?format=jpg&name=large" width="400">

[Reis et al., 2024](https://doi.org/10.1101/2024.04.02.587792) identified the bHLH transcription factor SlAN1 (Solyc09g065100) as the limiting factor for anthocyanin accumulation in tomato fruit tissues. Tomatoes, a key global crop, exhibit light-dependent anthocyanin biosynthesis. The cyanin-colored epicarp’s sun-blocking property explains the low anthocyanin content in most cultivars. This finding suggests a potential engineering strategy, already implemented by overexpressing MYB and bHLH in purple tomatoes [Butelli et al., 2008](https://doi.org/10.1038/nbt.1506).


### (96) Mitigating competition of FLS and DFR ###
> **Post:** How do plants balance FLS and DFR in flavonoid biosynthesis? Through differential expression and substrate preferences. #FlavonoidFriday (details: https://doi.org/10.1371/journal.pone.0305837)

<img alt="Mitigating competition of FLS and DFR" src="https://pbs.twimg.com/media/GWaP0dzXUAAJ6tR?format=jpg&name=large" width="400">

FLS (Flavonol Synthase) and DFR (Dihydroflavonol 4-reductase) are the first committed enzymes in competing branches of the flavonoid biosynthesis pathway. DFR catalyzes the production of anthocyanins, which contribute to pigmentation in plants, while FLS leads to the formation of flavonols. [Pucker & Choudhary, 2024](https://doi.org/10.1371/journal.pone.0305837) identified several mechanisms that reduce competition between these enzymes. Specific amino acid residues in DFR and FLS are crucial for their substrate preferences, with DFR favoring monohydroxylated substrates (e.g., dihydrokaempferol) and FLS favoring dihydroxylated substrates (e.g., dihydroquercetin). Additionally, _DFR_ and _FLS_ exhibit near-mutual exclusivity in expression across different plant tissues.


### (97) Functions of anthocyanins ###
> **Post:** Anthocyanins fulfill diverse physiological and ecological roles, aiding in plant stress response and reproduction #FlavonoidFriday (details: https://doi.org/10.20944/preprints202408.2272.v1)

<img alt="Functions of anthocyanins" src="https://pbs.twimg.com/media/GWaQ5SXWwAIZvwg?format=jpg&name=medium" width="400">

A chemically diverse set of modified anthocyanins fulfills various functions in plants ([Grünig et al., 2024](https://doi.org/10.20944/preprints202408.2272.v1)). Anthocyanins are renowned for imparting red, blue, purple, and black colors to flowers. Beyond coloration, these compounds serve as potent antioxidants, helping plants scavenge reactive oxygen species (ROS). They also protect plants from excessive radiation by blocking light. Additionally, anthocyanins play a crucial role in attracting pollinators and seed dispersers, thus aiding plant reproduction.


### (98) Flavonoid biosynthesis evolution ###
> **Post:** Flavonoid biosynthesis is widespread across land plants, but major differences between lineages are still unexplored. A recent review summarizes open questions #FlavonoidFriday

<img alt="Flavonoid biosynthesis evolution" src="https://pbs.twimg.com/media/Ga62NH2XcAE1bLE?format=jpg&name=4096x4096" width="400">

[Davies _et al_., 2024](https://doi.org/10.1098/rstb.2023.0361) summarized the knowledge about the evolution of the flavonoid biosynthesis. Gene gain and loss events on major plant lineages are postulated based on available plant genome sequences. A set of questions and next steps to further advance our understanding of the flavonoid biosynthesis are presented: (1) establishing more non-flowering plant model systems, (2) functional characterization of enzymes, (3) unraveling the functions of flavonoids in different plant lineages, (4) identifying gene loss events, (5) understanding the metabolons of the flavonoid biosynthesis, and (6) investigating the transcriptional regulation of the flavonoid biosynthesis. 


### (99) Bean seed color patterns ###
> **Post:** Seed color patterns in beans are due to sequence variants in genes encoding components of the MBW complex #FlavonoidFriday: https://lnk.tu-bs.de/C0Mcgj

<img alt="Seed color patterns in beans. Reference: https://doi.org/10.1111/tpj.16947" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreihzrpgk5d7djo6vptdtdqwn3zky4fwu5ihtsgwhsz76neojc24ltm@jpeg" width="400">

A recent study by [Parker et al., 2024](https://doi.org/10.1111/tpj.16947) investigated the molecular basis of various seed color patterns and flower colors. A MYB protein (TT2), a bHLH protein (TT8, MYC1), and the WD40 protein TTG1 form the MBW complex, which is well known for regulating anthocyanin and proanthocyanidin biosynthesis. A RIL population analysis revealed several QTLs containing genes encoding these three components of the MBW complex. Multiple alleles of these key regulatory genes have been reported.


### (100) Vibrant blue color of cornflower ###
> **Post:** Cornflower vibrant color comes from a unique complex of anthocyanins, flavones, and metal ions (Fe³⁺, Mg²⁺), stabilized by pH. This metal-anthocyanin interaction shifts the pigment to blue! #FlavonoidFriday: https://lnk.tu-bs.de/9Zz2uG
(📸 https://doi.org/10.1101/2025.01.31.635922)

<img alt="Vibrant blue color of cornflower. Reference: [https://doi.org/10.1111/tpj.16947](https://doi.org/10.1101/2025.01.31.635922)" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreih7rv55cvealjfeq7rap2hyupg35cukliliq3jcsfyocat5bfwb7q@jpeg" width="400">

Cornflower, _Centaurea cyanus_, is famous for its striking blue petals. But what makes this wildflower so vibrantly colored? The molecular basis of this coloration is different from many other blue flowering plants, which accumulate only anthocyanins. The cornflower pigmentation is a fascinating interplay of chemistry and light based on a unique pigment complex. This complex is composed of anthocyanins (cyanidins), flavones, and metal ions (such as iron or magnesium), which interact to stabilize the blue color. In other flowers, anthocyanins typically produce purple or red shades, but in cornflowers, the presence of these additional compounds shifts the spectrum to an unmistakable blue. Interestingly, cornflowers can also display variations in color, including shades of pink, purple, or even white. These color variations are often due to genetic variants that alter pigment production or pH differences in the petal cells. The vivid blue petals are highly attractive to pollinators. This ensures successful pollination and contributes to the plant’s survival in meadows and fields. The recently released cornflower genome sequence ([Dassow et al., 2025](https://doi.org/10.1101/2025.01.31.635922)) may provide new insights into the molecular mechanisms behind its unique pigmentation.


### (101) Anthocyanin accumulation in cannabis ###
> **Post:** Color differences between cannabis accessions can be explained by differential expression of flavonoid biosynthesis genes #FlavonoidFriday: https://lnk.tu-bs.de/8ubwTn

<img alt="Anthocyanin accumulation in cannabis. Reference: [10.1002/pld3.70016](https://doi.org/10.1002/pld3.70016)" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreifsduijdrwdgcwlfd3qdpnppsftukpk4dnhkfbxgvilbq4nhcebau@jpeg" width="400">

A recent study by [Gaglova et al., 2024](https://doi.org/10.1002/pld3.70016) investigated the flavonoid biosynthesis in cannabis (_Cannabis sativa_). Genes encoding core enzymes of the flavonoid biosynthesis were identified based on orthology to previously characterized genes. Differential expression of several genes involved in the flavonoid biosynthesis was observed between cannabis cultivars differing in pigmentation intensity. 

### (102) _Digitalis_ flower color variation ###
> **Post:** _Digitalis purpurea_ (foxglove) usually sports magenta blooms thanks to anthocyanins—but mutations in pigment genes can lead to striking white flowers 🌸 #FlavonoidFriday (https://doi.org/10.1101/2024.02.14.580303)

<img alt="_Digitalis_ flower color variation. Reference: [10.1101/2024.02.14.580303](https://doi.org/10.1101/2024.02.14.580303)" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreihpn72tjch3ciebjumlheypkqdtfd7ce67b4xwbcfdpt2n77kam54@jpeg" width="400">

_Digitalis purpurea_ is well known for its large populations displaying bright magenta flowers. However, some individual plants within these populations lack this pigmentation, as evidenced by their white flowers. [Horz et al. (2024)](https://doi.org/10.1101/2024.02.14.580303) discovered that a large DNA insertion in the critical anthocyanidin synthase gene is responsible for disrupting pigment biosynthesis.


### (103) _LAR_ evolution ###
> **Post:** The _LAR_ gene (key to proanthocyanidin biosynthesis) occurs in two copies in many plant species — a great example of how gene duplication drives plant evolution #FlavonoidFriday https://doi.org/10.1101/2025.08.06.668978

<img alt="_LAR_ evolution" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreiaay6jp3t3dkcefkoygss4t52k24j4iv735kknjxihayqxzuj6a2y@jpeg" width="400">


A recent study by [Marin-Recinos & Pucker, 2025](https://doi.org/10.1101/2025.08.06.668978) investigated the evolutionary dynamics of the proanthocyanidin biosynthesis gene _LAR_, encoding leucoanthocyanidin reductase, through large-scale phylogenetic, syntenic, and expression analyses. An ancient duplication event at the base of dicots was discovered, resulting in two distinct paralog clades, _LAR1_ and _LAR2_, which have been differentially retained and diversified in many dicot lineages. A similar deep duplication occurred at the base of gymnosperms, giving rise to two gymnosperm-specific clades, _LARI_ and _LARII_, indicative of early divergence in that lineage. In dicots, numerous species feature multiple _LAR_ copies—particularly in lineages such as Fabaceae, Rosaceae, Theaceae, and Malvaceae—reflecting further lineage-specific expansions within the _LAR1_ subclade. Conversely, several Brassicaceae genomes, including _Arabidopsis thaliana_, appear to lack _LAR_ entirely - a finding supported by synteny analyses - highlighting a wholesale LAR loss in this lineage.


### (104) _DFR_ Gene Family Expansion in _Fagopyrum_ ###
> **Post:** The crucial anthocyanin biosynthesis gene DFR shows multiple duplications in Fagopyrum, hinting at potential novel or specialized functions #FlavonoidFriday details: https://doi.org/10.1101/2025.09.20.677491 & https://rb.gy/l6ekn9

<img alt="_DFR_ Gene Family Expansion in _Fagopyrum_" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreifoqrexhxypnhfxmeu3mriv3zaie7kqmoqomwhnufilli6hp7tqlu@jpeg" width="400">


A recent study by [Samsolnizam & Pucker (2025)](https://doi.org/10.1101/2025.09.20.677491) reports an expansion of the _DFR_ gene family in _Fagopyrum_. Dihydroflavonol 4-reductase (DFR) is a key enzyme in anthocyanin biosynthesis. This gene family expansion suggests that diversification of the anthocyanin pathway may be occurring in _Fagopyrum_. This is particularly surprising, as _Fagopyrum_ belongs to the Caryophyllales—the only order of flowering plants in which anthocyanin biosynthesis has been replaced by betalain biosynthesis in some families. The authors also propose putative mechanisms for the duplication of _DFR_ in _Fagopyrum_.


### (105) Ups and Downs of Anthocyanin Biosynthesis in Poaceae ###
> **Post:** Anthocyanin biosynthesis in grasses took a divergent path, with key gene losses and independent evolutionary innovations #FlavonoidFriday (details: https://doi.org/10.1101/2025.09.21.677584)

<img alt="Ups and Downs of Anthocyanin Biosynthesis in Poaceae" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreie7xqzbneuq7humqgkq5cbuaqnf3oj5zlw7zchvj2braosdp536h4@jpeg" width="400">

[Khatun et al. (2025)](https://doi.org/10.1101/2025.09.21.677584) explore the evolutionary history of anthocyanin biosynthesis genes in Poaceae. While this pathway is generally considered highly conserved, several notable divergences have occurred within the grass family. For example, anthocyanin biosynthesis in Poaceae is regulated by an independently evolved MYB transcription factor lineage. Furthermore, the otherwise widespread TT19/An9 lineage (arGST, anthocyanin-related glutathione S-transferase) appears to be absent; instead, a functionally analogous enzyme, BZ2, evolved independently. The study also reports the loss of several key anthocyanin biosynthesis genes in _Brachypodium_, which impairs its ability to accumulate pigmentation.


### (106) Flavonol glucosyltransferase loss confers insect resistance ###
> **Post:** Soybean flavonol 3-O-glucosyltransferase (UFGT78D2) makes plants more susceptible to leaf-chewing insects, while its loss confers resistance #FlavonoidFriday

<img alt="Flavonol glucosyltransferase loss confers insect resistance" src="https://cdn.bsky.app/img/feed_thumbnail/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreib32hk3wbdqtyp3vbubms6ootgxo3cijvsungruzdtvzyxxsgdjo4@jpeg" width="400">

A recent study by [Prabhakar et al., 2025](https://doi.org/10.1101/2025.10.01.679769) discovered that a flavonol 3-O-glucosyltransferase in soybean makes plants susceptible to leaf-chewing insects. A QTL analysis revealed the locus harboring this gene. The loss of the UGT78D2 flavonol gucosyltransferase resulted in resistance to these insects.


### (107) Anthocyanin associated with resistance ###
> **Post:** Plants do not just turn red when stressed: pathogen-induced red pigmentation actively boosts disease resistance through protective anthocyanins in Asteraceae #FlavonoidFriday (https://doi.org/10.64898/2026.02.24.707787)

<img alt="Anthocyanin associated with resistance" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreidhio4yotl2hdv2dcyb2drrf533vo5r4culnvqkbwmsvbufv3ajcu@jpeg" width="400">

[Muralidhar et al., 2026](https://doi.org/10.64898/2026.02.24.707787 ) report that red pigmentation triggered by pathogen infection in certain flowering plants reflects an active defense response rather than merely a visual stress symptom. Using genetically related color mutants, it was shown that increased accumulation of anthocyanins—the pigments responsible for red and purple coloration—enhances resistance to the widespread fungal pathogen _Botrytis cinerea_. Comparative analyses suggest that this pigmentation-based immune strategy represents a conserved defensive mechanism across members of the Asteraceae plant family.


### (108) Anthocyanins - A Hot Topic in Plant Biology ###
> **Post:** Excited about plant pigments? Anthocyanin biosynthesis is a hot topic in plant biology, judging by the growing number of publications #FlavonoidFriday https://doi.org/10.20944/preprints202603.2058.v1 & https://shorturl.at/Hrm4c

<img alt="Anthocyanins - A Hot Topic in Plant Biology" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreifum2bwxn4u5ryjln6luszflob7pxtg34tca447gdkxc2jna6a544" width="400">

A recent review article by [Choudhary et al. (2026)](https://doi.org/10.20944/preprints202603.2058.v1) summarizes key insights from nearly 200 years of research on anthocyanins. It highlights open questions to guide future research on this biosynthetic pathway. The review covers topics ranging from classical biochemical and genetic research to recent large-scale studies based on genomics and transcriptomics. A particular focus is placed on evolutionary questions and the role of transcriptional regulation.



### (109) Dark pigmentation of _Tacca chantrieri_ ###
> **Post:** Near-black flowers of Tacca chantrieri are connected to anthocyanin genes including a curious DFR twist #FlavonoidFriday https://doi.org/10.64898/2026.03.17.712415

<img alt="Dark pigmentation of _Tacca chantrieri_" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreia37yqkpwbiwacechtklqqfctncu7zy7wb2q7wkvarkvytqryv3gy" width="400">

_Tacca chantrieri_ (the “black bat flower”) has showy flowers with unusually dark coloration. The explanation lies in anthocyanins, the same pigments responsible for reds and purples, but with some notable tweaks. A newly assembled genome sequence revealed key genes in the anthocyanin biosynthesis pathway ([de Oliveira & Pucker, 2026](https://doi.org/10.64898/2026.03.17.712415)). A standout finding is a variant of the enzyme dihydroflavonol 4-reductase (DFR) carrying an uncommon amino acid substitution that may shift which pigment precursors are produced. This kind of change might influence the final pigment profile and could contribute to the flower’s near-black appearance. More broadly, the study suggests that extreme pigmentation does not require entirely new pathways. Instead, subtle adjustments in enzyme function and pathway balance can push anthocyanin production toward much darker tones.



### (110) Dark pigmentation of _Rubus armeniacus_ ###
> **Post:** Dark pigmentation of blackberry can be explained by high amounts of cyanidin-3-O-glucosides #FlavonoidFriday 

<img alt="Dark pigmentation of _Rubus armeniacus_" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreicvxgu3uwnkojwedt7g6wgtpx3ioyuiqogoumguiiaywrivwnolsq" width="400">

A new study by [Wolff et al., 2026](https://doi.org/10.64898/2026.05.05.723051) on _Rubus armeniacus_ combines genome sequencing, transcriptomics, and metabolomics to explain why blackberries develop their deep dark color during ripening. A high-quality tetraploid genome assembly was generated and the activity of anthocyanin biosynthesis genes was traced across berry development. The key finding: ripe blackberries accumulate enormous amounts of the anthocyanin cyanidin-3-O-glucoside, with levels increasing roughly 500-fold from green to black fruit stages. The study also provides an important new genomic resource for the _Rubus_ genus and shows that anthocyanin-related MYB transcription factors become strongly activated during ripening, closely matching the dramatic color change of the fruit.


### (111) Light-Dependent Anthocyanin Biosynthesis in _Utricularia gibba_ ###
> **Post:** Activation of anthocyanin biosynthesis in _Utricularia gibba_ depends on nitrogen starvation and light exposure #FlavonoidFriday https://doi.org/10.64898/2026.08.27.747637 & https://shorturl.at/Be9T2

<img alt="Light-Dependent Anthocyanin Biosynthesis in _Utricularia gibba_" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreifsmht3gbwsr3r4xq7754xo3xhwr22nbtwbyphxlcdjqy2gs223gy" width="400">

[Meckoni et al., 2026](https://doi.org/10.64898/2026.08.27.747637) reveal that nitrogen deficiency alone is insufficient to strongly activate anthocyanin biosynthesis in _Utricularia gibba_. The combination of nitrogen deprivation with light exposure activates the complete anthocyanin biosynthetic pathway and produces visible red trap coloration. Under nitrogen deprivation and light, the genes of the anthocyanin pathway are activated, supporting the conclusion that the red pigmentation is associated with increased anthocyanin production. In darkness, the anthocyanin biosynthesis remains largely inactive, and most anthocyanin biosynthetic genes do not show significant induction in response to nitrogen deficiency. In summary, this study suggests that anthocyanin accumulation in _U. gibba_ traps is controlled by an interaction between nutrient stress and light exposure, highlighting light-dependent regulation of the anthocyanin pathway.


### (112) Almost 200 Years of Anthocyanin Research and Still Mysteries to Solve ###
> **Post:** Anthocyanin biosynthesis remains a hot topic in plant biology despite nearly 200 years of research #FlavonoidFriday https://doi.org/10.1111/plb.70283 & https://shorturl.at/fCVcO

<img alt="Almost 200 Years of Anthocyanin Research and Still Mysteries to Solve" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreiepez4t3kfv6nsmxnw5443opqxmxyottf6wbnujcqiu2hus7ipgeq" width="400">

Anthocyanins are a well-studied subclass of flavonoids that contribute to the red, purple, and blue colours of plants. Although almost 200 years of research have greatly advanced our understanding of anthocyanin biosynthesis, important questions about the pathway remain unanswered. [Choudhary et al., 2026](https://doi.org/10.1111/plb.70283) examine the evolution of anthocyanin biosynthesis and highlight unknowns and uncertainties that persist despite extensive research. This review emphasizes that revisiting established assumptions may reveal overlooked aspects of pathway evolution and regulation. Highlighting these knowledge gaps is crucial to improve our understanding of plant pigmentation and flavonoid diversity through future research.


### (113) Out of the blue: family-wide loss of anthocyanin biosynthesis in Cucurbitaceae ###
> **Post:** Why are there no blue pumpkins? Anthocyanin biosynthesis genes are missing in the Cucurbitaceae thus explaining the lack of blue pigments #FlavonoidFriday https://doi.org/10.1111/tpj.71136 & https://shorturl.at/EBI2K

<img alt="Out of the blue: family-wide loss of anthocyanin biosynthesis in Cucurbitaceae" src="https://cdn.bsky.app/img/feed_fullsize/plain/did:plc:bjzck6puj4zafmxm4it6yr6w/bafkreidhhyq4rcdodewl6wbw3oc5oskwsme73n7bugwr2i7b45mg3ws4vu" width="400">

Anthocyanins are widespread plant pigments, but their biosynthesis is not universally conserved across flowering plants. [Choudhary et al., 2026](https://doi.org/10.1111/tpj.71136) searched for anthocyanin biosynthesis genes in Cucurbitaceae, a family that includes numerous crops like cucumber, melon, and pumpkin. A comparative analysis of 258 datasets representing 183 species across all 15 tribes revealed a systematic absence of key genes involved in anthocyanin and proanthocyanidin biosynthesis. In summary, these findings suggest that anthocyanin and proanthocyanidin biosynthesis pathways were lost early during cucurbit evolution, with carotenoids potentially taking over some pigmentation functions. This family-wide loss provides an excellent opportunity to investigate how biosynthesis pathways evolve and how plants achieve pigmentation through alternative metabolic routes.


### (114) Genetic Switch Behind Cassava Pigmentation ###
> **Post:** A MYB transcription factor is the switch behind the cassava pigmentation difference #FlavonoidFriday https://doi.org/10.64898/2026.09.18.752618 & https://shorturl.at/zp0vP

Anthocyanins contribute to plant pigmentation and can also play roles in protection against environmental stress. In cassava (_Manihot esculenta_), intraspecific differences in anthocyanin pigmentation provide an opportunity to investigate the genetic regulation of anthocyanin biosynthesis. [Shittu & Pucker, 2026](https://doi.org/10.64898/2026.09.18.752618) use comparative genomics and phylogenetic analyses to identify candidate genes associated with these differences. The best candidate is a R2R3-MYB transcription factor, related to known anthocyanin biosynthesis activators, whose orthologs were absent from three cultivars without visible anthocyanin pigmentation but present in cultivars known to produce anthocyanins. These findings align with previous reports about intraspecific differences in anthocyanin pigmentation and reinforce the importance of transcriptional regulation in flavonoid biosynthesis.


### (115) Mutual Exclusion of Anthocyanin and Betalain Biosynthesis ###
> **Post:** Anthocyanin and betalain pigmentation appears mutually exclusive in plants. Genetic engineering is needed to have both pigments in the same plant #FlavonoidFriday https://doi.org/10.1111/plb.70254 & https://shorturl.at/B7KTG

Anthocyanins and betalains are two groups of water-soluble plant pigments that contribute to pigmentation and are believed to have diverse physiological and ecological functions. Their biosynthetic pathways differ: anthocyanins are derived from phenylalanine through the phenylpropanoid pathway, whereas betalains originate from tyrosine. Their distribution shows a striking pattern of mutual exclusion, with betalains occurring only in certain families of the order Caryophyllales. These betalain-pigmented families do not display anthocyanin pigmentation. [Pucker & Khan, 2026](https://doi.org/10.1111/plb.70254) critically evaluate reports claiming that both pigment groups occur together, identifying methodological limitations and analytical misinterpretations that can lead to incorrect conclusions. The authors emphasize the need for rigorous analytical evidence when exploring pigmentation in the Caryophyllales.


### (116) Moving Flavonoids: Transporters Boost Montbretin A Production ###
> **Post:** Heterologous production of montbretin A is boosted by enhanced transport into the vacuole #FlavonoidFriday https://doi.org/10.1111/pbi.70765 & https://shorturl.at/XFShm

Montbretin A is a complex acylated flavonol glycoside being investigated as a potential treatment for type 2 diabetes due to its ability to block alpha-amylase. Its natural abundance in the roots of a plant is low, making the development of alternative production systems an important biotechnological objective. [Hijmans et al., 2026](https://doi.org/10.1111/pbi.70765) investigated whether transport processes limit montbretin production in engineered _Nicotiana benthamiana_ plants. Co-expression of certain tonoplast-localized ABCC transporters increased the accumulation of montbretins, including montbretin A, likely by facilitating their sequestration into the central vacuole. The results demonstrate how engineering metabolite transport can improve the production of valuable flavonoid-derived compounds in plants.


### (117) _Muscari commutatum_ genome sequences reveal genetic basis of flower pigmentation ###
> **Post:** _Muscari commutatum_ genome sequences reveals a putative flavanone 3-hydroxylase loss as genetic basis of anthocyanin pigmentation loss #FlavonoidFriday https://doi.org/10.64898/2026.09.18.752705 & https://shorturl.at/XdDz0

Flower colour diversity is an important feature of plant evolution. [de Oliveira et al., 2026](https://doi.org/10.64898/2026.09.18.752705) compare genome sequences from a anthocyanin-pigmented and a largely unpigmented individual of _Muscari commutatum_, a species known for its dark violet flowers. Most genes associated with flavonoid biosynthesis and its transcriptional regulation were identified in both genome sequences, but the gene encoding flavanone 3-hydroxylase (F3H) was not detected in the unpigmented individual. Further analysis suggested that the loss of _F3H_ may be associated with a genomic rearrangement. These findings highlight how changes in individual biosynthetic genes can contribute to flower colour variation.




### FlavonoidFriday posts will become less frequent ###
Due to a lack of recent open access publications about the flavonoid biosynthesis, the frequency of posts will decrease. Some classic publications will be posted again. Additionally, we are happy to share high quality findings once they get published.


## Contact ##
Do you have a recent open access publication about the flavonoid biosynthesis that could be featured here? Please get in touch: [Boas Pucker (email)](mailto:pucker@uni-bonn.de?subject=[GitHub]FlavonoidFriday)

