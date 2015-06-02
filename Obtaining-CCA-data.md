# Obtaining CCA data

## Possible steps (this section can be moved to DIG-575 in due course).

1. Data resides in ISTR ES and/or ISTR Hbase
2. Create ES query accessing only a narrow window of ingest timestamps.  Might be from time 0 or from time an archive was ingested.  Name this ingest using timestamp (UTC?); follow what was done for the EMR HT ingests.
3. Page/ or use scan and scroll to go through each window as many times as needed
4. If necessary cross reference each returned ES to fetch images and/or Hbase keys
5. Join/lookup images/raw data from Hive instance (contact information TBD)
6. Run the raw HTML through Brian's extractor
7. Store the results in JSON-LINES or SEQ in HDFS

## Possible open issues

1. Sorting out which things are stored in CBOR, in JSON (?) and in Hbase and how to link them
1. Focus first on J3 (calguns, ar15, glocktalk) and then on J28
1. Track your work in DIG-575
2. How to get NYU extractions on new increments
3. How to get Stanford extractions on new increments
5. Be sure that HG data is being put into CCA (by whom?)
6. Brian's extractors will need to sniff the source ID.  I think this is straightforward using the CCA reverse FQDN syntax keys
7. Making sure Brian and all others have full access to DT open stack, hue etc.
8. Directory/timestamp conventions in Hue /user/worker/ingest should match those for EMR/HT to extent possible
9. use of memex API

https://www.elastic.co/guide/en/elasticsearch/guide/current/reindex.html
https://www.elastic.co/guide/en/elasticsearch/guide/current/pagination.html
http://docs.memexapi.apiary.io/#reference/artifacts/collection