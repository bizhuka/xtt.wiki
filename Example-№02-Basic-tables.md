To represent table in a template you have to declare it as a internal table
```abap
    " Document structure
    BEGIN OF ts_root,
      footer   TYPE string,
      header   TYPE string,
      t        TYPE tt_rand_data, " internal flat table ( In template {R-T} )
      date     TYPE d,            " 8
      time     TYPE t,            " 6
      datetime TYPE char14,       " date(8) + time(6)
    END OF ts_root.
```
Where **tt_rand_data** is a standard table
```abap
      " Random table data
      BEGIN OF ts_rand_data,
        group   TYPE string,
        caption TYPE string,
        date    TYPE d,
        sum1    TYPE p LENGTH 13 DECIMALS 2,
        sum2    TYPE p LENGTH 13 DECIMALS 2,
      END OF ts_rand_data,
      tt_rand_data TYPE STANDARD TABLE OF ts_rand_data WITH DEFAULT KEY,
```
The template
***
**Basic table example**

|Caption      | Group       |Date      | SUM1     | SUM 2    |
|-------------|-------------|:---------|---------:|---------:|
|{R-T-CAPTION}| {R-T-GROUP} |{R-T-DATE}|{R-T-SUM1}|{R-T-SUM2}|
***
The pattern for rows can take several rows (From row with first **{R-T}** to the last one)\
\
Data filling
```abap
    " {R-T} in a temaplte. @see get_random_table description
    ls_root-t      = cl_main=>get_random_table( ).

    " For printing
    ls_root-footer = 'Footer'.
    ls_root-header = 'Header'.
```
\
\
The final result for table
***
**Basic table example**
Word & PDF


|Caption	|	Group	|	Date	|	SUM1	|	SUM2
|-------------|-------------|:---------|---------:|---------:|
|<Caption 1 />	|	GRP C	|	43142	|	6758,57	|	5563,86|
|<Caption 2 />	|	GRP A	|	43144	|	982,68	|	9927,07|
|<Caption 3 />	|	GRP C	|	43142	|	6836,72	|	7795,09|
|<Caption 4 />	|	GRP C	|	43142	|	4038,64	|	7742,85|
|<Caption 5 />	|	GRP A	|	43144	|	7630,05	|	6014,38|
|<Caption 6 />	|	GRP C	|	43142	|	5746,69	|	1997,34|
|<Caption 7 />	|	GRP C	|	43142	|	471,62	|	6510,54|
|<Caption 8 />	|	GRP A	|	43144	|	6001,36	|	7509,6|
|<Caption 9 />	|	GRP B	|	43143	|	9950,9	|	7487,59|

\
\
All list objects in Excel with corresponding formulas would be properly zoomed.

![basic_table_01](https://user-images.githubusercontent.com/36256417/36720933-9d25ffa0-1bd3-11e8-9118-2d1981e683da.png)