## Prepare Hi-C fastq files
Put all Hi-C fastq files under the working directory. If the purpose is only to phase SNPs, all Hi-C dataset sharing the same haplotype can be pooled together
```
wk_dir/
|-- HiC_data1_1.fastq.gz
|-- HiC_data1_2.fastq.gz
|-- HiC_data2_1.fastq.gz
|-- HiC_data2_2.fastq.gz
|-- HiC_data3_1.fastq.gz
|-- HiC_data3_2.fastq.gz
...
```

## Prepare configuration file
```
repo_dir=HaploC-tools
maxIS=5,10,20,50,100
genome_version=hg19
thread4bwa=30
enzyme=MboI
sizeGb=5
x=30
unphased_resolutions=10000,25000,40000,50000,100000,250000,500000,1000000
phased_resolutions=10000,25000,40000,50000,100000,250000,500000,1000000

```

> Make sure that the config file ends with an empty line.


## Parameters in configuration file:

| Name              | Description |  
| --------------------- | ----------------------- |
| **repo_dir**                | The full path to the `HaploC-tools ` repository
| **maxIS**                | different maximum insert size to be used by HapCUT2
| **genome_version**                | Version of the reference genome. Currently supported: `hg19` and `mm10`. When using `mm10`, no population phasing will be conducted in HapCUT2. Other genome will be added soon
| **thread4bwa**                | Number of threads for Hi-C read alignment using bwa
| **enzyme**                | Cutting enzyme used in the Hi-C experiment. As in `juicer`, we support the following enzymes/mixes: `HindIII`, `NcoI`, `DpnII`, `MboI`,`Arima`.
| **sizeGb**                | Split Hi-C fastq files into chunks of at most 5Gb size. Each chunk is then processed in parallel for several of the `HaploC` process
| **x**                | When calling SNPs, using a subset of Hi-C reads to reach coverage of `x`
| **unphased_resolutions**                | Create unphased Hi-C maps at these resolutions. If it is not included in the config file, these resolutions will be included by default: 10000,25000,40000,50000,100000,250000,500000,1000000. Important: The 25000, 40000, 50000, and 100000 resolutions are mandatory when running downstream analysis modules.
| **phased_resolutions**                | Create phased Hi-C maps at these resolutions. If it is not included in the config file, these resolutions will be included by default: 10000,25000,40000,50000,100000,250000,500000,1000000. Important: The 25000, 40000, 50000, and 100000 resolutions are mandatory when running downstream analysis modules.


A demo working directory (containing Hi-C reads of chr14 and chr18 from the WSU cell line) can be downloaded from [zenodo](https://zenodo.org/records/10446020) as outlined in the previous section. Follow this [guideline](https://ict.ipbes.net/ipbes-ict-guide/data-and-knowledge-management/technical-guidelines/zenodo) to enable command line download (section V).


### Next steps
* [Run HaploC-tools with slurm](Run-HaploC-tools-with-slurm)
* [Run HaploC-tools without slurm](Run-HaploC-tools-without-slurm)
* [Downstream-analysis](Downstream-analysis)
