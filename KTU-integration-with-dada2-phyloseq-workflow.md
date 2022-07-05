# Klustering from dada2 workflow  
It reads the output matrix from dada2::makeSequenceTable into KTU::klustering or KTU::ktusp  

### Usage
```
dada2KTU(seqtab = NULL, subset = NULL, method = "klustering", ...)
```
Arguments | Description
-- | --
seqtab | matrix, ouput from dada2::makeSequenceTable.
subset | (optional) 'numeric' for debugging. Limit klustering to a randomly sampled subset of ASVs/OTUs.
method | either 'klustering' or 'ktusp'.
... | pass arguments to 'klustering' or 'ktusp'.

### Examples  
```
data(seqtab)
# run klustering on a subset of the ASVs.
dada2KTU(seqtab = seqtab, subset = 200, cores = 1)
# run ktusp:
dada2KTU(seqtab = seqtab, method = "ktusp", subset = 800, cores = 2,
         split_tree_init = 5, split_lwrlim = 10000, split_reassemble = 200)
```

# Klustering using as input a phyloseq object 
It reads a phyloseq object with the refseq slot.
### Usage
```
ps2KTU(
  ps = NULL,
  subset = NULL,
  path2fasta = NULL,
  dnaseqs = NULL,
  method = "klustering",
  ...
)
```
Arguments | Description
-- | --
ps | phyloseq object.
subset | (optional) 'numeric' for debugging. Limit klustering to a randomly sampled subset of ASVs/OTUs.
dnaseqs | otu_table/refseq: slot to search for DNA sequences in phyloseq;  either as row/col names in otu_table or as a DNAStringSet in the refseq.
method | either 'klustering' or 'ktusp'.
... | pass arguments to 'klustering' or 'ktusp'.

### Examples  
```
ps <- readRDS(
url("https://zenodo.org/record/4155877/files/Schreuder2020_TemporalDynamicsCloacalMicrobiota_phyloseq.rds"))
# run klustering on a subset of the ASVs with DNA sequences as ASV name in otu_table:
ps2KTU(ps = ps, subset = 200, dnaseqs = "otu_table")
# run klustering on a subset of the ASVs with DNA sequences in refseq slot:
data(phyloseq_marsh)
ps2KTU(ps = phyloseq_marsh, subset = 200, dnaseqs = "refseq")
# run ktusp:
ps2KTU(ps = ps, method = "ktusp", subset = 800, cores = 2, dnaseqs = "otu_table",
         split_tree_init = 5, split_lwrlim = 10000, split_reassemble = 200)
```