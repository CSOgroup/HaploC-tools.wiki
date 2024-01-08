## Follow the following steps to set up the environment for running HaploC tools

1. Clone the repository: `git clone https://github.com/CSOgroup/HaploC-tools.git`
2. Download data files required by `HaploC-tools` (1000 Genomes reference panel haplotypes, genomic reference data) and put (or link) it under `HaploC-tools`. The data files can be downloaded from [zenodo](https://zenodo.org/records/10446020).

```
# Within the HaploC-tools folder run:
wget --content-disposition https://zenodo.org/records/10446020/files/demo_data.tar.gz?download=1
wget --content-disposition https://zenodo.org/records/10446020/files/genomicData.tar.gz?download=1

tar -xvzf demo_data.tar.gz
tar -xvzf genomicData.tar.gz

```


3. Create conda environment with specified dependencies
```
conda env create -f HaploC-tools/environments/env_HapCUT2.yml # environment required for HapCUT2-based operations
conda env create -f HaploC-tools/environments/env_nHapCUT2.yml # environment required for all other operations
```
To fasten up the procedure, you can consider using [mamba](https://mamba.readthedocs.io/en/latest/installation/mamba-installation.html), a drop-in replacement for `conda`.

4. Install required R packages under the nHapCUT2 environment:

* R.utils (>= 2.9.0),
* doParallel (>= 1.0.15),
* ape (>= 5.3),
* dendextend (>= 1.12.0),
* fitdistrplus (>= 1.0.14),
* igraph (>= 1.2.4.1),
* Matrix (>= 1.2.17),
* rARPACK (>= 0.11.0),
* factoextra (>= 1.0.5),
* data.table (>= 1.12.2),
* fields (>= 9.8.3),
* GenomicRanges (>= 1.36.0)
* ggplot2 (>= 3.3.5)
* strawr (>= 0.0.9)
> Also install CALDER R packages under the nHapCUT2 environment:
```
install.packages("HaploC-tools/CALDER2/", repos = NULL, type = "source")
```




## Next steps
* [Prepare working directory](Prepare-working-directory)
* [Run HaploC-tools with slurm](Run-HaploC-tools-with-slurm)
* [Run HaploC-tools without slurm](Run-HaploC-tools-without-slurm)
* [Downstream-analysis](Downstream-analysis)