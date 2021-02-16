A space delimited text file.

Each line has a name and one or two values.

| name | value1 | value2 | description |
|---|---|---|---|
Bin | x | y | Bin capacity<br>First line of input<br> One value specifies 1D packing
Item | x | y | Item dimensions, 1D or 2D
Algorithm | "01" | | Specifies 01 packing<br>Default is unbounded packing
Algorithm | "closest" | | Specifies closest to bin capacity +/-<br>Default is closest less than bin capacity
Algorithm | "spin" | | Specifies items can be rotated to fit

"i" is an alias for "Bin"
"d" is an aliad for "Item"

