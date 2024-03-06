# Datalog on SQL
A Datomic enabled data-model on top of a SQL database. The idea is to experiment implementing [Datomic](https://docs.datomic.com/cloud/whatis/data-model.html) style database model on top of [sqlite](https://sqlite.org/) and [h2](https://www.h2database.com/) database for fun and learning purposes. 

## Goal
- Design a generalized data model to store RDF-style [datoms](https://docs.datomic.com/cloud/whatis/data-model.html#datoms) in SQL tables.
- Implement prototype library to manage 
  - dynamic table setup
  - transactional writes
  - querying using datalog->SQL conversion in as few round trips as possible.

## SQL Schema Design

### tbl_attributes
Store details about all attributes in the database. This table will be append-only and should be safely cacheable.

- attr_id: primary key (maybe auto-generated)
- attr_name: string name of attribute
- attr_ns: string representing namespace part
- attr_type: string identifier of datatype attribute holds. (e.g. number, string, blob etc)

### tbl_entities_meta
Stores data about all entities in the database by auto assigning and entity ID for each unique entity value. Actual values will be stored as transit encoded message pack blobs.

- entity_id
- entity_value
- txn_id

### tbl_entity_hash_<type>
There will be unique table for each entity data-type for fast lookup by value
- entity_hash
- entity_id


### tbl_values
Stores 

- value_id
- value_hash
- value_type
- value_table

### tbl_datoms (default)
Stores the full EAV datom and the transaction that added the entry.

- datom_eid
- datom_aid
- datom_value (BLOB - transit-encoded_msgpack)
- datom_tid: transaction ID
- datom_op (boolean for added or removed)
- datom_usec (micro-seconds)

### tbl_transaction
- txn_id
- txn_usec
- txn_data 

## Handling Writes
- Perform all writes in a database transaction.
- To avoid attribute skew, distribute entities to multiple tables based on jump-consistent-hash.