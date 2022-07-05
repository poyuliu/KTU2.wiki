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
DB name | Version/retrieval date | Region | DB file | Taxonomy file | Notes
-- | -- | -- | -- | -- | --
NCBI 16S | 2022/02/10 | V3V4 | NCBI_20220210_V3V4_DB.RDS | NCBI_20220210_V3V4_TX.RDS | Species+strain levels
NCBI 16S | 2022/02/10 | V4 | NCBI_20220210_V4_DB.RDS | NCBI_20220210_V4_TX.RDS | Species+strain levels
SILVA | 138 | V3V4  | SILVA_138_V3V4_DB.RDS | SILVA_138_V3V4_TX.RDS | 7 levels
SILVA | 138 | V4 | SILVA_138_EMPV4_DB.RDS | SILVA_138_EMPV4_TX.RDS | 7 levels

**Usage** 
```
DB <- system.file("extdata/NCBI_20220210_V3V4_DB.RDS",package = "KTU2")
TX <- system.file("extdata/NCBI_20220210_V3V4_TX.RDS",package = "KTU2")

kluster <- readRDS("kluster.RDS") # read klustering/ktusp result object from RDS file
kaxa <- kaxonomy(dbRDS = DB,
                 taxaRDS = TX,
                 kmer.table = kluster$kmer.table,
                 cores = 4)

write.table(kaxa,file = "kaxonomy.tsv",sep="\t") # write out with tab-delimited text file
saveRDS(kaxa,"kaxonomy.RDS") # write out with RDS format

```