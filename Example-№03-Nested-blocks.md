While processing a table it is necessary to determine the bounds of the "output area".
That's why you have to  define nested blocks (table of tables etc) very carefully.

```abap

    " Structure of document
    BEGIN OF ts_root,
      title  TYPE string,
      bottom TYPE string,
      t      TYPE tt_rand_data, " Table within another table (lt_root)
    END OF ts_root.
  DATA:
    lt_root TYPE STANDARD TABLE OF ts_root.

...
ro_xtt->merge( is_block = lt_root iv_block_name = 'R' ).
```

If you pass the whole table as a parameter to `merge` method the bounds for
`ZCL_XTT_WORD_DOCX`, `ZCL_XTT_EXCEL_XML` and `ZCL_XTT_PDF` will be the entire document. For the `ZCL_XTT_EXCEL_XML` the bounds will be a spreadsheet.

For MS Word the {R} bounds will be the document itself with trailing 'Page Break'
***
Title for new page: {R-TITLE}\
...\
Bottom {R-BOTTOM}\
...................................Page Break...................................
***
And {R-T} bounds will be 1 row without header

|Caption      | Group       |Date      | SUM1     | SUM 2    |
|-------------|-------------|:---------|---------:|---------:|
|{R-T-CAPTION}| {R-T-GROUP} |{R-T-DATE}|{R-T-SUM1}|{R-T-SUM2}| 


\
\
\
\
As for 'Xml Spreadsheet 2003' format {R} bounds will be middle sheet

|First sheet      | _{R-TITLE}_      |Last sheet      |
|-------------|-------------|:---------|

And after data replication each ts_root row will be a single sheet

|First sheet      | _Title 1_      | _Title 2_      | _Title 3_  |Last sheet |
|-------------|-------------|-------------|-------------|:---------|


