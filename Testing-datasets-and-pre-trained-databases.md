# Testing datasets  
## Subsampled ASVs abundance table from metabarcoding of 16S from marsh soils

**Description**  
This dataset contains subsampled most frequent ASVs and their counts as a matrix across 41 samples from marsh soils in southern Spain. They come from: Camacho-Sanchez et al. Bacterial assemblage in Mediterranean salt marshes: disentangling the relative importance of seasonality, zonation and halophytes. In review.  

**Usage**  
data(seqtab)  

**Format**  
A matrix containing 1000 columns, ASVS, and 41 rows, samples.  

**Source**  
https://github.com/csmiguel/marsh_metabarcoding 

## Subsampled phyloseq object from metabarcoding of 16S from marsh soils

**Description**  
This dataset contains subsampled most frequent ASVs and their counts as a matrix across 41 samples from marsh soils in southern Spain. They come from: Camacho-Sanchez et al. Bacterial assemblage in Mediterranean salt marshes: disentangling the relative importance of seasonality, zonation and halophytes. In review.  

**Usage**  
data(phyloseq_marsh)  

**Format**  
A phyloseq object containing 2417 ASVs and 10 samples.  

**Source**  
https://github.com/csmiguel/marsh_metabarcoding 

# Pre-trained Databases for _Kaxonomy_ annotation
DB name | Region | DB file | Taxonomy file
-- | -- | -- | --
NCBI 16S | V3V4 | NCBI_20220210_V3V4_DB.RDS | NCBI_20220210_V3V4_TX.RDS
NCBI 16S | V4 | NCBI_20220210_V4_DB.RDS | NCBI_20220210_V4_TX.RDS
SILVA 138 |V3V4  | SILVA_138_V3V4_DB.RDS | SILVA_138_V3V4_TX.RDS
SILVA 138 | V4 | SILVA_138_EMPV4_DB.RDS | SILVA_138_EMPV4_TX.RDS

**Usage** 
```
DB <- system.file("extdata/NCBI_20220210_V3V4_DB.RDS",package = "KTU2")
TX <- system.file("extdata/NCBI_20220210_V3V4_TX.RDS",package = "KTU2")

kluster <- readRDS("kluster.RDS") # read klustering/ktusp result object from RDS file
kaxa <- kaxonomy(dbRDS = DB,
                 taxaRDS = TX,
                 kmer.table = kluster$kmer.table,
                 cores = 4)
```