Login to the Open Targets google cloud at https://cloud.google.com/

```{shell}
gcloud auth --project=open-targets login
```

To generate the PheWAS Catalog evidence strings on the command line:

```sh
python CommandLine.py --phewas --schema-version=1.2.8
```

To generate the Gene2Phenotype evidence strings on the command line:

```{shell}
python CommandLine.py --gene2phenotype
```

To generate the GenomicsEnglandPanelApp evidence strings on the command line:

```{shell}
python CommandLine.py --genomicsengland
```
