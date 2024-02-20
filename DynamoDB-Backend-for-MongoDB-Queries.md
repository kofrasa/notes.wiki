# Problem
Model a flexible schema for storing JSON objects in DynamoDB that can be queried using MongoDB syntax.

## Limitations
- Cannot support filtering by multiple indexes in one request due to DynamoDB limitation. 

## Ideas
- Use single table for each collection.
- Separate values for different data types into different rows to grab large sets of same attributes.
- Store sampled sorted values for list types.
- The primary record representation will be version for fast updates.
- Encode data blob into a compact format in main data record.
- All records will use the partition key attribute "PK" and sort key attribute "SK".
- Partition and sort key values will be written with tags to identify their use case.
- Prefix application attributes with "_" for storage to avoid conflict with DynamoDB [reserved words](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/ReservedWords.html).
- Special data type records will be implemented using triggers acting on streams for insert, update, and delete.
- Store schema for documents in metadata and enforce strict validation. This should happen on application layer.


### Table format for collection
A table store documents of a single collections. Each document of the collection will contain;

- Primary record: A mapping of the ID to the all attributes of the document along with some metadata and versioning.
- Map record(s): A record for each attribute whose value is a map to unwind nested mappings.
- Vector record(s): A record to store data for list values for use in optimizing range queries.

Storing documents of a single collections makes it easy to drop a collection by deleting the table.


The following document will be used for all examples below.

```js
{
  username: "neo",
  age: 25,
  verified: false,
  photo: <blob>
  history: {
    super: { startYear: 2015, endYear: 2019 },
    easy: { startYear: 2020 },
    simple: true
  },
  scores: [20, 10, 40]
}
```

#### Document representation
The partition key for the document is the unique identifier written with the "ID" tag. Format "ID|<value>"

|PK|SK|m_doc|_username|_age|_verified|_photo|_friends|_history|_scores|
|:-|:-|:-|:-|:-|:-|:-|:-|:-|
|"ID#abcde"|"VERSION#20220201231202Z.189"|\<doc\>|"neo"|25|false|<blob-s3-path>|\<array-hash\>|\<map-hash\>|\<array-hash\>|

|PK|SK|m_sha2|_simple|
|:-|:-|:-|:-|
|"MAP#history"|"ID#abcde"|\<sha2\>|true|

|PK|SK|m_sha2|_startYear|_endYear|
|:-|:-|:-|:-|:-|
|"MAP#history.super"|"ID#abcde"|\<sha2\>|2015|2019|
|"MAP#history.easy"|"ID#abcde"|\<sha2\>|2020||

|PK|SK|m_sha2|m_min|m_max|m_mid|
|:-|:-|:-|:-|:-|:-|
|"VEC#friends"|"ID#abcde"|\<sha2\>|"Tank"|"Trinity"|"Trinity"|

|PK|SK|m_sha2|m_min|m_max|m_mid|
|:-|:-|:-|:-|:-|:-|
|"VEC#scores"|"ID#abcde"|\<sha2\>|10|40|20|