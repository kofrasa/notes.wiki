### Integer Encoding Technique
From [SQLite Lecture](https://www.youtube.com/watch?v=gpxnbly9bz4&list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&index=4)
- Determine integer size by first byte
- Enables `memcmp` to work since encoded numbers are sorted numerically

|A0 | Value|
|---|:-----|
|0-240| A0 |
|241-248|240+256*(A0-240)+A1|
|249|2288+256*A1+A2|
|250|A1..A3 as 3-byte big-endian integer|
|250|A1..A3 as 3-byte big-endian integer|
|250|A1..A3 as 3-byte big-endian integer|
|250|A1..A3 as 3-byte big-endian integer|
|250|A1..A3 as 3-byte big-endian integer|