## Install OpenRefine
See documentation the OpenRefine Github wiki here: https://github.com/OpenRefine/OpenRefine/wiki/Documentation-For-Users

## Format the Open Refine data
Note: Renaming the columns is not required, but it easier to identify columns with shorter names. Blank rows should be removed.

1.	Open in the "elements" file in OpenRefine (e.g. `fsmed_elements.xml`).
2.	In the **All** column pull down menu, go to **Edit columns>>Re-order / Remove columns...**.
3.	Remove columns for the parent elements: `record`, `record - field`, and `record - field - codes`.
4.	Move columns to this order: **bib** | **tag** | **oclc** | **text** | [codes].
5.	Rename columns to remove all preceding sibling names. e.g. `record - tag - codes - FTaSU` becomes `FTaSU`.
6.	If not already selected, **Show As: rows**.\
7.	In the **tag** column pull down menu, go to **Facet>>Text Filter>>Customized Facets>>Facet by blank**.
8.	In the **Facet/Filter** panel, select **true**.
9.	In the **All** column pull down menu, go to **Edit rows>>Remove all matching rows**.
10.     In the **bib** column pull down menu, go to **Edit cells>>Fill down**.
11.     In the **oclc** column pull down menu, go to **Edit cells>>Fill down**.
12.	Close the **Facet/Filter** panel.
13.     To export as a CSV file, go to **Export>>Comma-separated value**.