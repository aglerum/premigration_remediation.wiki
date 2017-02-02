--A WORK IN PROGRESS!

#Elements
An "Elements" document is created to reformat MARC fields into a structure conducive for manipulation in OpenRefine. The transformation also adds institutional prefixes to existing 590 fields.  
 
## In oXygen, create the elements document
1. Correct any validation errors. A common error is invalid characters in the last 4 digits of the `LEADER`. Those should be replaced with `4500</leader>`.
2. If the file is to large to process, reduce the size of the file by removing the "marc:" prefixes, if present, and the namespaces and schema. 
    1. Use any method. If the file is not too larger, use Find/Replace.
    2. If XSLT: 
         1. Run copy_no_ns.xsl 
         2. Manually edit the result. In the `<collection>` element, delete `xmlns="http://www.loc.gov/MARC21/slim"` and  `xsi:schemaLocation="http://www.loc.gov/MARC21/slim http://www.loc.gov/standards/marcxml/schema/MARC21slim.xsd"`.
         3. Run replace_no_schema.xs
         4. Manually edit the result. In the `<collection>` element, delete `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`.
1. Run create_elements.xsl





