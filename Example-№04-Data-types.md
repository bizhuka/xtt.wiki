For MS Excel data types could be crutial, since most of the formulas depends on cell's type.
In `ZCL_XTT_REPLACE_BLOCK` attributes you can find the following declaretions.

Basic data types

|Type      | Description      |
|-------------|-------------|
|integer| Template format (int4, int8, b, s) |
|double| Template format (p, f, decfloat16, decfloat34) |
|date| Template format (d) |
|time| Template format (t) |
|string| Template format (string) |
|`datetime`| Virtual type (DATE + TIME) |
|`boolean`|For Excel logical functions (TRUE|FALSE)|
|`mask`|Use WRITE TO|
|`as_is`|Do not escape XML symbols (can contain special chars <>&'..)|

[[https://github.com/bizhuka/xtt/img/data_types_01.png]]
[[/bizhuka/xtt/img/data_types_01.png]]
[[/xtt/img/data_types_01.png]]
[[/img/data_types_01.png]]