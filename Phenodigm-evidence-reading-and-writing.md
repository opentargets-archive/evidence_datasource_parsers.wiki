The ETL process to extract the Phenodigm data has changed over the last 3 years as the way to extract the data has changed too. In the first release, the ETL script sent a request to a remote SOLR instance to fetch the evidence in several steps. In the second release, the ETL script read the data directly from a JSON dump. 
In both cases, the process had to be run several times to ensure all data were extracted. 

# Where are the Phenodigm data?
The Phenodigm data are located in the Google Cloud Storage in 
https://console.cloud.google.com/storage/browser/otar000-evidence_input/Phenodigm/?project=open-targets

# Loading the Phenodigm data into SOLR
Currently, we have access to a all the data index from a SOLR instance.
```
mkdir mycores
$ docker run --user root -v $PWD/mycores:/opt/solr/server/solr/mycores solr:6 /bin/chown -R solr:solr /opt/solr/server/solr/
$ docker run -v "$PWD/mycores:/opt/solr/server/solr/mycores" solr:6 /bin/cp -r /opt/solr/server/solr/configsets/data_driven_schema_configs /opt/solr/server/solr/mycores/core1
$ docker run -v "$PWD/mycores:/opt/solr/server/solr/mycores" solr:6 /bin/touch /opt/solr/server/solr/mycores/core1/core.properties
```

