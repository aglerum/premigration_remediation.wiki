--A WORK IN PROGRESS!

## Format the Open Refine data
Note: Formatting is not required, but it easier to identify columns with shorter names. Blank rows should be removed.

1.	Open in the "elements" file in OpenRefine (e.g. `fsmed_elements.xml`).
2.	Remove columns for the parent elements: `record`, `record - tags`, and `record - tags - codes`.
3.	In the **All** column pull down menu, go to **Edit columns>>Re-order / Remove columns...**.
4.	Move columns to this order: **bib** | **tag** | **text** | [codes].
5.	Rename columns to remove all preceding sibling names. e.g. `record - tag - codes - FTaSU` becomes `FTaSU`.
6.	If not already selected, **Show As: rows**.\
7.	In the **tag** column pull down menu, go to **Filter>>Text Filter>>Customized Facets>>Facet by blank**.
8.	In the **Facet/Filter** panel, select **true**.
9.	In the **All** column pull down menu, go to **Edit rows>>Remove all matching rows**.
10.     In the **bib** column pull down menu, go to **Edit cells>>Fill down**.
11.     In the **oclc** column pull down menu, go to **Edit cells>>Fill down**.
12.	Close the **Facet/Filter** panel.
13.     To export as a CSV file, go to **Export>>Comma-separated value**.

## Examine 500 fields for possible local data 

1.	In the **tag** column pull down menu, go to **Filter>>Text Filter**.
2.	In the **Facet/Filter** panel, select **500**.
3.	In the **tag** column pull down menu, go to **Edit rows>>Cluster and edit**.
4.	Chose the most common version of the notes or preferred note.
5.	For any non-transcribed notes, correct any errors in punctuation, spacing, or spelling, such as `Title from BioMed Central archive volume screen (viewed Mar.9, 2005)` to `...(viewed Mar. 9, 2005)`.
6.      Delete any rows containing irrelevant data, such as `500 __ .` or `500 __ "`
7.	Click **Merge selected and Close**.
8.	In the **tag** column pull down menu, go to **Filter>>Text Filter**.
9.	In the **Facet/Filter** panel, select **500** then **Sort by count**.
10.	Scan the list to identify possible local notes. e.g. `Donated by Dr. Charlotte Maguire.` with only one code -- `FtaSU`.
11.	If the note is determined to be local:
    1.	In the **Facet/Filter** panel, select the local note.
    1.	In the **tag** column, select the cell of the first row, click **Edit**, enter **590**, then **Apply to All Identical Cells**.
12.	If the note doesn't have an institutional prefix, select the cell of the first row, click **Edit**, enter the prefix, then **Apply to All Identical Cells**.
13.	If the note indicates an institution, but there isn't a $5 code, add the Institution Branch (i.e. `FSU Libraries`) in the column for the appropriate MARC Organization Code.

## Things to out look for 

* Select any quoted notes with caution. Sometimes only difference is incorrect punctuation or spacing (e.g., note missing period at end or an extra or missing space). For RDA, capitalization does matter; however, okay to make local or consortial decision on standardizing capitalization in notes. For example, there may be instances of `500 __ "July 12, 2003."` and `500 __ July 12, 2016.` These could be standardized as a recorded note (`500 __ July 12, 2016.`). However, in the case of a series-like phrase, the note should be transcribed and quoted. To determine if these similar notes are found in the same record, click **Browse this Cluster** at the bottom of that text group. This option only appears if the selection box is unchecked.
* Occasionally, there will situations where the same data is present in multiple 500 fields and one has a $5 and the other one doesn't. Search OCLC to confirm if this is truly local data. For example, "Author's autograph presentation copy. Signed." looks like a local note, but the record is for an online version, and since this is true for the digitized copy, it is not a local note. 
* Especially when working with bib records for special collections, there may be near-match data that is a result of different description conventions. For example, `500 __ Vol. 1 has added t.-p., engraved.` vs. `500 __ Vol. 1 has added t.p., engraved.` The best practice would be for the libraries that use these shared records to agree on standardizing some aspects of the description, such as abbreviations for title page.
*Similarly, agreement on the syntax of commonly found notes would also be the best practice. For example, `500 __ Each vol. has also a distinctive title.` vs. `500 __ Each vol. also has a distinctive title.` Another area for agreement would be standardization of quoted notes as recorded notes unless required by descriptive conventions, such as would be necessary for a series-like phrase. For example, `500 __ "350 copies printed."` would be standardized to `500 __ 350 copies printed.`
* Use **Browse this cluster** to correct individual selections of each cluster. ''Note:'' If you are working on a large file this may crash the browser.

##Agreed Upon Practices
Get consensus on these grammatical practices.

*Periods should be entered inside quotation marks.  `500 __ "For private circulation."` not `500 __ "For private circulation".`
*Numbers greater than 999 should have separating commas. `500 __ Limited ed. of 1,500 copies.` not `500 __ Limited ed. of 1500 copies.'