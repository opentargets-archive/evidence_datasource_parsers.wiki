The ETL process to extract the Phenodigm data has changed over the last 3 years as the way to extract the data has changed too. In the first release, the ETL script sent a request to a remote SOLR instance to fetch the evidence in several steps. In the second release, the ETL script read the data directly from a JSON dump. 
In both cases, the process had to be run several times to ensure all data were extracted. 

Currently, we have access to a all the data index from a SOLR instance.
