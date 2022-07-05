The `klustering` iteratively searches optimal cluster numbers in the cosine dissimilarity space of tetranucleotide frequencies by partitioning around medoids (PAM/K-medoids) algorithm. The PAM algorithm can only implement with a single thread per run and also account for large memory while clustering > 10k features. In the second version of the KTU package, we developed a single-function pipeline `ktusp` (KTU clustering by splitting kmer-tree) for reclustering ASVs as well as improving computing efficiency and memory usage.  
The main idea of `ktusp` is partitioned clustering ASV subsets extracted from the kmer tree branches. The branches of the kmer tree can correspond to the phylogeny of microbes without sequence alignment. In addition, because the KTU only aims to cluster the end nodes' taxonomic units, the main branches' partitioning doesn't significantly affect clustering optimization.   

### Steps in the single-function pipeline of `ktusp`:  
1. Making a kmer tree and partitioning tetranucleotide frequency table  
The pipeline first builds a kmer tree and split the kmer tree into 5 sub-trees. If a sub-tree has more than 10k tips, the sub-tree will be split again till it tips less than 10k. On the other hand, if some sub-trees are too small (less than 1000 tips), they will be combined
2. Clustering subsetted ASVs by embedded `klustering` function  
3. Merging each batch of clustering results

### How to use `ktusp` to reclustering ASVs:
```
ktusp(repseq, feature.table = NULL, write.fasta = TRUE,
      split_tree_init = 5, split_lwrlim = 10000, split_reassemble = 1000, cores = 1, ...)
```

Arguments | Description
-- | --
repseq | The fasta file path / Biostrings DNAStringSet object (supported from KTU 2.0) 
feature.table | (optional) 'data.frame' formated ASV/OTU table. Note: first column must be ID.
write.fasta | (optional) write out a representative KTU sequence fasta file.  Logical (output with ktu-sequences.fasta) or characters+.fasta  (user-defined names).
split_tree_init | Initial numbers for cutting kmer tree, default is 5
split_lwrlim | Split kmer subtrees if tree tips > n, n default is 10000
split_reassemble | Reassemble tree tips when subtrees are too small, default is 1000
cores | Numbers of CPUs
... | other parameters of the original 'klustering' function

### Comparison of the computing efficiency between `ktusp` and `klustering`: 
1. Testing dataset: 11,645 gut microbiota ASVs from 2,024 wild/lab mice (collected from multiple studies).  
2. Computing efficiency comparisons  

Function | Running time (h) | Average memory usage (Gb) | # of KTUs
-- | -- | -- | --
klustering | 5.59 | 3.42 | 9,109
ktusp | 2.65 | 1.48 | 9,113

![](https://raw.githubusercontent.com/poyuliu/KTU-validation/main/figures/Rprof_mice.png)