The ETL process to extract the Phenodigm data has changed over the last 3 years as the way to extract the data has changed too. In the first release, the ETL script sent a request to a remote SOLR instance to fetch the evidence in several steps. In the second release, the ETL script read the data directly from a JSON dump. 
In both cases, the process had to be run several times to ensure all data were extracted. 

# Where are the Phenodigm data?
The Phenodigm data are located in the Google Cloud Storage in 
https://console.cloud.google.com/storage/browser/otar000-evidence_input/Phenodigm/?project=open-targets

# Loading the Phenodigm data into SOLR
Currently, we have access to all the SOLR data. Creating and running an instance of SOLR with the Phenodigm data is straightforward.

First, create a directory on your local computer to store the documents.
```bash
mkdir -p $HOME/Documents/data/phenodigm/mycores
```
Then, copy the latest solr index there
```bash
cp -r phenodigm2_v20171129-0 $HOME/Documents/data/phenodigm/mycores/
```
Finally, start SOLR on a machine by pointing to the SOLR core that you have created.
```bash
mkdir mycores
$ docker run -p 8983:8983 -v $HOME/Documents/data/phenodigm/mycores:/opt/solr/server/solr/mycores solr:5
```
From this point, you'll be able to query the data directly from SOLR like in this simple example:
```bash
curl http://localhost:8983/solr/phenodigm/query -d '
{
  query:"*"
}'
```
