# Welcome to the Premigration Remediation wiki!

This wiki contains instructions for performing remediation processes on Aleph MARC data before migrating to Sierra.

-Please note this project is in progress and this wiki is continuously being updated.

## Background

Due to the use of subfield $5 to protect potentially local data during the merge of 11 State University System (SUS) Libraries' bibliographic databases, many MARC bibliographic (BIB) records have local data and/or near-match data in MARC 500 fields. In some cases, there are multiple MARC fields with exactly the same data in the subfield $a but a different MARC Organization Code in the subfield $5. This causes unnecessary duplication of data during the de-duplicatation of BIB records within the SUS database which slows down the de-duplication process.

## Plan


### Step 1. Remediate near-match data in 500 fields. 

_Source data:_ SUS records that are OCLC duplicates with greater than one 500 fields.

Depending on the preferences of the consortium:
* Use OpenRefine to cluster 500 field data then standardize general data.

**Note:** This process is recommended for SUS records pre-migration because there are significantly more SUS duplicates. However, this process could be done for the smaller number of FSC duplicates if necessary.

### Step 2. Identify local data in 500 fields to flip to 590 fields.

_Source data:_ SUS records with at least one 500 field that has $5. Parsing the report into sets of 250,000 records might be necessary. Annie has worked with 292K row report in OpenRefine.

* Use OpenRefine to filter 500 field data to identify possible local data to move to 590 field.

**Note:** The reason these processes are only recommended for SUS records is due to the copious use of $5 during the Shared Bib merge in 2012. FSC has only recently began using $5, so a report needs to be run to see if there are any FSC 500 fields with $5, and if so, then those 500 $5 should be flipped to 590 $5 before the BSLW dedup process. 

### Step 3. Label local data with public institutional identifiers. 

This includes all fields designated for local data. Fields that will have their $5 subfields stripped will be processed first. Post-migration, other local data fields that retain their $5 subfield during the migration will be processed.

