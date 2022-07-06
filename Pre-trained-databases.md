
# Pre-trained Databases for _Kaxonomy_ annotation
The pre-trained databases contain a species+strain levels 16S rRNA gene database retrieved from NCBI (2022/02/10) and SILVA 7-level 16S rRNA gene database (ver. 138). Two hypervariable-region trimmed formats, V3V4 (341F-805R, primer-trimmed) and V4 (515F-806R, primer-trimmed) regions, are available. A pair of files (DB and TX, RDS format) are required for annotation by using `kaxonomy` function.  
See how to use a pre-trained database for taxonomy annotation below. 

DB name | Version/retrieval date | Region | DB file | Taxonomy file | Notes
-- | -- | -- | -- | -- | --
NCBI_V3V4 | 2022/02/10 | V3V4 | NCBI_20220210_V3V4_DB.RDS | NCBI_20220210_V3V4_TX.RDS | Species+strain levels
NCBI_V4 | 2022/02/10 | V4 | NCBI_20220210_V4_DB.RDS | NCBI_20220210_V4_TX.RDS | Species+strain levels
SILVA138_V3V4 | 138 | V3V4  | SILVA_138_V3V4_DB.RDS | SILVA_138_V3V4_TX.RDS | 7 levels
SILVA138_V4 | 138 | V4 | SILVA_138_EMPV4_DB.RDS | SILVA_138_EMPV4_TX.RDS | 7 levels

**Usage (lazy loading)** 
```
data(NCBI_V3V4)

kluster <- readRDS("kluster.RDS") # read klustering/ktusp result object from RDS file
kaxa <- kaxonomy(dbRDS = NCBI_V3V4['DB'],
                 taxaRDS = NCBI_V3V4['TX'],
                 kmer.table = kluster$kmer.table,
                 cores = 4)

write.table(kaxa,file = "kaxonomy.tsv",sep="\t") # write out with tab-delimited text file
saveRDS(kaxa,"kaxonomy.RDS") # write out with RDS format
```

**Usage (load DB files from path)** 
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