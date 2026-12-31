# Awesome sequence-to-function

A collection of models and methods that predict functional genomic readouts directly from DNA sequence.

## Sequence-to-expression models

- [AbExp](https://github.com/gagneurlab/AbExp): predicts tissue-specific aberrant gene expression from DNA sequence variants
- [AlphaGenome](https://github.com/google-deepmind/alphagenome): unified model predicting many regulatory modalities across 1 Mb of sequence at base resolution
- [Basenji](https://github.com/calico/basenji): dilated convolutional model predicting CAGE and epigenomic tracks from sequence
- [Borzoi](https://github.com/calico/borzoi): predicts RNA-seq coverage from sequence, including splicing and polyadenylation effects
- [Corgi](https://github.com/ekinda/corgi): context-aware model predicting cell-type-specific expression and chromatin tracks from DNA sequence and trans-regulator expression
- [Decima](https://github.com/Genentech/decima): single-cell resolution expression prediction from sequence
- [Enformer](https://github.com/google-deepmind/deepmind-research/tree/master/enformer): transformer model extending the receptive field for gene expression prediction
- [enformer-pytorch](https://github.com/lucidrains/enformer-pytorch): community PyTorch implementation with pretrained weights
- [EPInformer](https://github.com/pinellolab/EPInformer): gene expression prediction combining sequence, epigenomic signal, and enhancer-promoter contacts
- [ExPecto](https://github.com/FunctionLab/ExPecto): predicts tissue-specific expression and variant effects from sequence
- [Flashzoi](https://github.com/johahi/borzoi-pytorch): up to 3x faster Borzoi variant that predicts RNA-seq coverage from sequence at comparable accuracy
- [LegNet](https://github.com/autosome-ru/LegNet): predicts gene expression and variant effects from short regulatory DNA sequences
- [ProCapNet](https://github.com/kundajelab/ProCapNet): predicts base-resolution transcription initiation profiles from sequence
- [Scooby](https://github.com/gagneurlab/scooby): predicts single-cell gene expression and chromatin accessibility profiles directly from DNA sequence
- [Sei](https://github.com/FunctionLab/sei-framework): predicts sequence regulatory activity and assigns it to regulatory classes
- [Xpresso](https://github.com/vagarwal87/Xpresso): predicts steady-state mRNA levels from promoter sequence

## Chromatin accessibility and TF binding

- [ASAP](https://github.com/BoevaLab/ASAP): predicts fine-grained ATAC-seq signal from DNA sequence using ConvNeXt V2 feature extractors, with SNV effect prediction
- [Basset](https://github.com/davek44/Basset): learns the regulatory code of accessible DNA with convolutional networks
- [basepairmodels](https://github.com/kundajelab/basepairmodels): training and interpretation code for base-resolution profile models
- [BPNet](https://github.com/kundajelab/bpnet): base-resolution models of TF binding profiles
- [bpnet-lite](https://github.com/jmschrei/bpnet-lite): lightweight PyTorch reimplementation of BPNet and ChromBPNet
- [chromBPNet](https://github.com/kundajelab/chrombpnet): bias-factorized, base-resolution models of chromatin accessibility
- [CREsted](https://github.com/aertslab/CREsted): training and interpreting sequence models of cell-type-specific accessibility
- [DanQ](https://github.com/uci-cbcl/DanQ): hybrid convolutional and recurrent model of noncoding function
- [DeepArk](https://github.com/FunctionLab/DeepArk): predicts histone modifications, TF binding, and chromatin state from DNA sequence in fly, mouse, worm, and fish
- [DeepSEA](https://www.nature.com/articles/nmeth.3547): early deep model predicting chromatin effects of noncoding variants
- [DeepSTARR](https://github.com/bernardo-de-almeida/DeepSTARR): predicts enhancer activity measured by STARR-seq
- [FactorNet](https://github.com/uci-cbcl/FactorNet): predicts cell-type-specific transcription factor binding from sequence and cell-type features
- [gkmExplain](https://github.com/kundajelab/gkmexplain): efficient importance scores for gapped k-mer SVMs
- [lsgkm](https://github.com/Dongwon-Lee/lsgkm): large-scale gapped k-mer SVM for regulatory sequence classification
- [maxATAC](https://github.com/MiraldiLab/maxATAC): TF binding prediction from ATAC-seq signal and sequence
- [R3LM](https://github.com/DuanYi516/R3LM): LLM-based reasoning-informed regression predicting enhancer activity from DNA sequence, with interpretable rationales
- [scBasset](https://github.com/calico/scBasset): sequence-based modeling of single-cell chromatin accessibility
- [scPrinter](https://github.com/buenrostrolab/scPrinter): multi-scale footprinting and TF binding inference from accessibility data
- [Selene](https://github.com/FunctionLab/selene): PyTorch library for training and applying sequence models (DeepSEA successor framework)
- [TransBind](https://github.com/jianlin-cheng/TransBind): predicts genome-wide TF binding from DNA sequence and TF protein embeddings, including zero-shot prediction for unseen TFs

## Splicing

- [AbSplice](https://github.com/gagneurlab/absplice): predicts tissue-specific aberrant splicing from DNA sequence variants
- [HELIX](https://github.com/gyjames/HELIX): predicts splice site strength and isoform usage from pre-mRNA sequence and RNA-binding protein expression
- [minisplice](https://github.com/lh3/minisplice): small 1D-CNN that scores donor and acceptor splice sites from DNA sequence to improve spliced alignment with minimap2 and miniprot
- [MMSplice / MTSplice](https://github.com/gagneurlab/MMSplice_MTSplice): modular models of splicing and tissue-specific splicing effects
- [OpenSpliceAI](https://github.com/Kuanhao-Chao/OpenSpliceAI): PyTorch reimplementation of SpliceAI with retraining for other species and variant effect scoring
- [Pangolin](https://github.com/tkzeng/Pangolin): splice site usage prediction across tissues and species
- [SPLAM](https://github.com/Kuanhao-Chao/SPLAM): predicts splice site scores and junction quality from flanking DNA sequences
- [SpliceAI](https://github.com/Illumina/SpliceAI): predicts splice junctions from primary sequence
- [SpliceBERT](https://github.com/chenkenbio/SpliceBERT): pre-trained RNA language model predicting splicing features and variant effects from precursor RNA sequence
- [SpliceRead](https://github.com/OluwadareLab/SpliceRead): residual convolutional classifier of canonical and non-canonical splice sites from DNA sequence, with synthetic data augmentation
- [SpliceTransformer](https://github.com/ShenLab-Genomics/SpliceTransformer): predicts tissue-specific splice sites and variant effects from pre-mRNA sequence

## RNA stability, UTRs, and translation

- [APARENT](https://github.com/johli/aparent): predicts alternative polyadenylation from sequence
- [APARENT2](https://github.com/johli/aparent-resnet): residual network version of APARENT for polyadenylation variant effects
- [DeepRiPe](https://github.com/ohlerlab/DeepRiPe): predicts RNA-binding protein binding from sequence
- [Optimus 5-Prime](https://github.com/pjsample/human_5utr_modeling): 5' UTR design and variant effect prediction on translation
- [Orthrus](https://github.com/bowang-lab/Orthrus): contrastive mature RNA model for functional RNA property prediction
- [RiboNN](https://github.com/Sanofi-Public/RiboNN): predicts translation efficiency from mRNA sequence
- [Saluki](https://github.com/calico/basenji/tree/master/manuscripts/saluki): predicts mRNA half-life from sequence
- [UTR-LM](https://github.com/a96123155/UTR-LM): language model of 5' UTRs for translation and expression prediction

## 3D genome from sequence

- [Akita](https://github.com/calico/basenji/tree/master/manuscripts/akita): predicts 3D genome architecture and Hi-C contact maps directly from DNA sequence
- [C.Origami](https://github.com/tanjimin/C.Origami): predicts cell-type-specific 3D chromatin conformation and Hi-C contact maps from DNA sequence and genomic features
- [deepC](https://github.com/Hughes-Genome-Group/deepC): predicts Hi-C chromatin interactions from sequence
- [Orca](https://github.com/jzhoulab/orca): predicts multiscale 3D genome folding from sequence
- [Puffin](https://github.com/jzhoulab/puffin): interpretable model of transcription initiation from promoter sequence
- [TwinC](https://github.com/Noble-Lab/twinc): CNN predicting inter-chromosomal (trans) 3D genome contacts from DNA sequence

## Enhancer-gene linking

- [ABC model](https://github.com/broadinstitute/ABC-Enhancer-Gene-Prediction): activity-by-contact enhancer-gene prediction
- [Cicero](https://cole-trapnell-lab.github.io/cicero-release/): cis-regulatory co-accessibility links from single-cell accessibility
- [GraphReg](https://github.com/karbalayghareh/GraphReg): chromatin-interaction-aware gene regulation model
- [scE2G](https://github.com/EngreitzLab/sc-E2G): enhancer-gene prediction from single-cell multiome data
- [SCENIC+](https://github.com/aertslab/scenicplus): single-cell multiomic inference of enhancer-driven regulatory networks
- [SCENT](https://github.com/immunogenomics/SCENT): single-cell enhancer target gene mapping
- [TargetFinder](https://github.com/shwhalen/targetfinder): predicts enhancer-promoter interactions from genomic features
- [UniversalEPI](https://github.com/BoevaLab/UniversalEPI): predicts cell type-specific enhancer-promoter interactions up to 2 Mb from DNA sequence and ATAC-seq

## Variant effect prediction

- [AlphaMissense](https://github.com/google-deepmind/alphamissense): proteome-wide missense variant pathogenicity prediction
- [CADD](https://cadd.gs.washington.edu/): integrative deleteriousness score for variants across the genome
- [DeepAllele](https://github.com/mostafavilabuw/DeepAllele-public): predicts allele-specific TF binding, chromatin accessibility, and gene expression from paired allele sequences
- [DeepVRegulome](https://github.com/DavuluriLab/DeepVRegulome): DNABERT-based prediction of how short non-coding variants change TF binding, histone marks, and splice sites
- [GPN](https://github.com/songlab-cal/gpn): genomic pretrained network, including GPN-MSA for variant effect scoring

## Model interpretation

- [DeepLIFT](https://github.com/kundajelab/deeplift): importance scores by backpropagating activation differences
- [fastISM](https://github.com/kundajelab/fastISM): fast in-silico mutagenesis for convolutional sequence models
- [gopher](https://github.com/shtoneyan/gopher): evaluation and interpretation of quantitative regulatory sequence models
- [SEAM](https://github.com/evanseitz/seam-nn): attribution-based framework showing how mutations preserve, disrupt, or create regulatory mechanisms
- [SHAP](https://github.com/shap/shap): unified framework for feature attribution
- [SuPreMo](https://github.com/ketringjoni/SuPreMo): generates variant-perturbed sequences, including structural variants, for in silico mutagenesis with sequence-based models, with Akita 3D genome disruption scores
- [tangermeme](https://github.com/jmschrei/tangermeme): toolkit for attribution, marginalization, and motif analysis on sequence models
- [TF-MoDISco](https://github.com/kundajelab/tfmodisco): discovers motifs from attribution scores
- [tfmodisco-lite](https://github.com/jmschrei/tfmodisco-lite): faster, leaner reimplementation of TF-MoDISco

## Regulatory sequence design

- [boda2 / Malinois](https://github.com/sjgosai/boda2): deep learning design of cell-type-specific regulatory elements
- [DDSM](https://github.com/jzhoulab/ddsm): Dirichlet diffusion score model for generating regulatory sequence
- [DNA-Diffusion](https://github.com/pinellolab/DNA-Diffusion): generates cell-type-specific regulatory DNA sequences using diffusion models
- [Ledidi](https://github.com/jmschrei/ledidi): turns trained sequence models into sequence editors
- [regLM](https://github.com/Genentech/regLM): language-model-based design of regulatory DNA

## Frameworks and tooling

- [Caduceus](https://github.com/kuleshov-group/caduceus): bi-directional, reverse-complement equivariant DNA sequence model for long-range sequence modeling and downstream functional prediction
- [Carbon](https://github.com/huggingface/carbon): genomic foundation models trained on DNA and RNA sequences for sequence generation, zero-shot variant effect prediction, and fine-tuning
- [DNABERT-2](https://github.com/MAGICS-LAB/DNABERT_2): efficient foundation model for genomic sequence understanding and genome-wide functional prediction
- [EUGENe](https://github.com/ML4GLand/EUGENe): end-to-end framework for building and evaluating sequence models
- [Evo](https://github.com/evo-design/evo): long-context genomic foundation model predicting sequence function and generating DNA across molecular and genome scales
- [Evo 2](https://github.com/ArcInstitute/evo2): biological foundation model family for long-context sequence modeling, variant effect prediction, and genome design across all domains of life
- [EvoAug](https://github.com/p-koo/evoaug): evolution-inspired data augmentation for regulatory sequence models
- [GENA-LM](https://github.com/AIRI-Institute/GENA_LM): open-source DNA language models for long sequences, pretrained on the T2T human genome and fine-tuned for functional prediction tasks
- [GENERator](https://github.com/GenerTeam/GENERator): generative genomic foundation model for sequence understanding, variant effect prediction, and regulatory sequence design
- [gReLU](https://github.com/Genentech/gReLU): comprehensive framework for training, interpreting, and designing with sequence models
- [HyenaDNA](https://github.com/HazyResearch/hyena-dna): long-range genomic foundation model predicting chromatin accessibility, histone marks, and sequence features from DNA sequence
- [Kipoi](https://github.com/kipoi/kipoi): model zoo and standardized API for genomics models
- [ML4GLand](https://github.com/ML4GLand): collection of libraries for sequence-based machine learning in genomics
- [Nucleotide Transformer](https://github.com/instadeepai/nucleotide-transformer): foundation models trained on genomic DNA sequences across species for predicting molecular phenotypes and regulatory features

## Benchmarks and evaluation

- [BEND](https://github.com/frederikkemarin/BEND): benchmark of DNA language models on realistic genomic tasks
- [BEND 2.0](https://github.com/MachineLearningLifeScience/BEND2): benchmarks genomic models on mutation effects, context dependence, and sequence design across eight tasks
- [CAGI](https://genomeinterpretation.org/): community assessment of genome interpretation methods
- [DART-Eval](https://github.com/kundajelab/DART-Eval): benchmark of DNA models on regulatory sequence tasks
- [Genomic Benchmarks](https://github.com/ML-Bioinfo-CEITEC/genomic_benchmarks): datasets and baselines for genomic sequence classification

## Reviews

- [Deep learning: new computational modelling techniques for genomics](https://doi.org/10.1038/s41576-019-0122-6)
- [Obtaining genetics insights from deep learning via explainable artificial intelligence](https://doi.org/10.1038/s41576-022-00532-2)
- [Current sequence-based models capture gene expression determinants in promoters but mostly ignore distal enhancers](https://doi.org/10.1186/s13059-023-02899-9)
- [Leveraging genomic deep learning models for non-coding variant effect prediction](https://doi.org/10.48550/arxiv.2411.11158)
- [Advancing regulatory variant effect prediction with AlphaGenome](https://doi.org/10.1038/s41586-025-10014-0)
- [AlphaGenome, a Swiss-army knife for exploring non-coding DNA](https://doi.org/10.1016/j.tig.2025.11.007)
- [Toward Interpretable and Generalizable AI in Regulatory Genomics](https://arxiv.org/abs/2602.01230): review of interpretability and evaluation practices for sequence-to-function models
