### Encoding Variable Length Integers
Source: [SQLite Lecture](https://youtu.be/gpxnbly9bz4?list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&t=2373)

Determine integer size by first byte. This enables comparing encoded values by first byte for range. `memcmp()` sorts in numeric order.

|A0 | Value|
|---|:-----|
|0-240| A0 |
|241-248|240 + 256*(A0 - 240) + A1|
|249|2288 + 256*A1 + A2|
|250|A1..A3 as 3-byte big-endian integer|
|251|A1..A4 as 4-byte big-endian integer|
|252|A1..A5 as 5-byte big-endian integer|
|253|A1..A6 as 6-byte big-endian integer|
|254|A1..A7 as 7-byte big-endian integer|
|255|A1..A8 as 8-byte big-endian integer|