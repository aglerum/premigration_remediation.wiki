# Welcome to the Premigration Remediation wiki!

This wiki contains instructions for performing remediation processes on Aleph MARC data before migrating to Sierra.

--A WORK IN PROGRESS!

## Background

Due to the use of subfield $5 to protect potentially local data during the merge of 11 State University System (SUS) Libraries' bibliographic databases, many MARC bibliographic (BIB) records have local data and/or near-match data in MARC 500 fields. In some cases, there are multiple MARC fields with exactly the same data in the subfield $a but a different MARC Organization Code in the subfield $5. This causes unnecessary duplication of data during the de-duplicatation of BIB records within the SUS database which slows down the de-duplication process.

## Plan


### Step 1. Identify local data in 500 fields to flip to 590 fields.

_Source data:_ SUS records with at least one 500 field by sublibrary, and collection if needed. Parsing the report into sets of 50,000 records might be needed.

* Use OpenRefine to filter 500 field data to identify possible local data to move to 590 field.

### Step 2. Remediate near-match data in 500 fields. 

_Source data:_ SUS records that are OCLC duplicates with greater than one 500 fields.

Depending on the preferences of the consortium:
* Use OpenRefine to cluster 500 field data then standardize general data.

OR

* Remove existing 500 fields from the Aleph record then replace with 500 fields from the matching OCLC master record.