This page intends to describe how the _MouseModels_ module is run given that there are multiple versions (branches) and the page [Phenodigm evidence reading and writing](https://github.com/opentargets/evidence_datasource_parsers/wiki/Phenodigm-evidence-reading-and-writing) is outdated and incomplete.

### What version should I run?
The PhenoDigm parser used to generate the 19.04 release data is the [solr_phenodigm_1904](https://github.com/opentargets/evidence_datasource_parsers/tree/solr_phenodigm_1904) branch.

The version in _master_ is an older version (October 2018) that **DOES NOT** call the IMPC SOLR API and it is **unlikely to work** but it has not been tested.

[solr_phenodigm](https://github.com/opentargets/evidence_datasource_parsers/tree/solr_phenodigm) is the version that Gautier handed over to the OT data team in February 2019. It *DOES* call the IMPC SOLR API but it has a number of bugs and **DOES NOT WORK**.

### System requirements and running time
The PhenoDigm parser has been run both in a MacBook Pro and a Google Cloud machine. The current version is very memory greedy, using up to 60 GB. 

* MacBook Pro: It takes around 8 hours to run in a 16 GB laptop.
* Google Cloud Machine: It runs in less than 2 hours in a 60 GB machine (_n1-standard-16_). _ag-phenodigm-1904_ in _open-targets-eu-dev_ is set up to run it (see below).

### Installation
Please see the readme in the [solr_phenodigm_1904](https://github.com/opentargets/evidence_datasource_parsers/tree/solr_phenodigm_1904) repository.

### Running MouseModels in _ag-phenodigm-1904_ Google Cloud machine
Start the machine and connect to it via SSH.

Before you start you may want to change the name of the output JSON by editing `MOUSEMODELS_EVIDENCE_FILENAME` variable in [settings.py](https://github.com/opentargets/evidence_datasource_parsers/blob/solr_phenodigm_1904/settings.py):
```python3
MOUSEMODELS_EVIDENCE_FILENAME = 'phenodigm-4-4-2019.json'
```
When you are ready follow these steps:
```sh
# Move to installation directory
cd opentargets/evidence_datasource_parsers/

# Activate virtual environment
. phenodigm_venv/bin/activate

# Set up PYTHONPATH AND GOOGLE_APPLICATION_CREDENTIALS environment variables
. phenodigm_venv/bin/set_env_variables.sh

# Update cache
# NOTE: This is only required once per release, i.e. is not needed if PhenoDigm is
# rerun multiple times in a short period of time
python3 modules/MouseModels.py --update-cache

# Run PhenoDigm parser
python3 modules/MouseModels.py 
```
**NOTE:** Remember to stop the machine once you are done as it costs money to have it on! 