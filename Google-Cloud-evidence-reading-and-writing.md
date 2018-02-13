Login to the Open Targets google cloud at https://cloud.google.com/

```{shell}
gcloud auth --project=open-targets login
```

To generate the Gene2Phenotype evidence strings on the command line:

```{shell}
python CommandLine.py --gene2phenotype
```

To generate the GenomicsEnglandPanelApp evidence strings on the command line:

```{shell}
python CommandLine.py --genomicsengland
```
