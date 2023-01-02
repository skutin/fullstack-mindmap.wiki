# DataBase

## Table of contents
- Computer science
  - [Algorithms and data structures](/algorithms_and_data_structures/)
  - [Design principles & patterns](/design_patterns/)
  - [Networking](/networking/)
- Frontend
  - [Frontend overview: HTML, CSS, JS, bundling, browser](/frontend/)
  - [JavaScript](/javascript/)
- Backend
  - **Databases and Cache**
  - [PHP](/php/)
- DevOps
  - [WebServers and DevOPs](/web_servers_and_devops/)
  
## Languages
- DDL: Data definition language (CREATE, ALTER, DROP, RENAME)
- DML: Data manipulation language (INSERT, UPDATE, SELECT, DELETE)
- DCL: Data control language (GRANT, REVOKE)
- TCL: Transaction control language (COMMIT, ROLLBACK)

#### Query languages examples
- SQL: structured query language for relational databases
- XQuery: for XML data sources
- XPath: for navigating XML documents
- OQL: Object Query Language
- GraphQL: works with APIs
- LINQ: Language Integrated Query - extracts and processes data from XML docs


## Database models
Database model determines in which manner data can be stored, organized and manipulated.

#### Common models:
- Relational (table-based)
- Hierarchical model
- Flat file
- Network model
- Entity–relationship (ER) model
- Object model
- Object–relational database (combines the two related structures)
- Document model
- Entity–attribute–value model
- Graph
- Key–value


## Database management systems (DBMS)

#### Relational
- MySQL
- MariaDB
- Oracle Database
- Microsoft SQL Server
- PostgreSQL
- SQLite

#### Object-Oriented
- db4o
- ObjectDB
- ObjectDatabase++
- Objectivity/DB
- ObjectStore
- Wakanda
- GemStone
- JADE

#### Object–Relational
- PostgreSQL

#### NoSQL
- MongoDB - JSON-like document
- Redis - key–value
- memcached - Memory-caching system.


## General terms

**Database** - collection of data that is organized in a specific way.

**Database management system (DBMS)** is a software package designed to store, retrieve, query and manage data.

**Data Integrity** includes:
 - Consistency: all data points within the database system must align to in order to be properly read and accepted
 - Accuracy: data correctly describes the real-world or true value of an entity
 - Validity: data values are consistent, based on defined rules (data validation)
 - Completeness: all available fields are populated
 - Uniqueness: data without duplication
 - Timeliness: data is up-to-date

**Database normalization** is the process of structuring a relational database in accordance with a series of so-called normal forms in order to reduce data redundancy and improve data integrity.

**Primary Key** - is a single attribute, or combination of attributes, which can be used to uniquely identify a row of data in a given table.

**Foreign key** is an attribute or collection of attributes from one relational table whose values must match another relational table's primary key.

**Sharding** - A database shard, or simply a shard, is a horizontal partition of data in a database or search engine. Each shard is held on a separate database server instance, to spread load.

**Partition** is a division of a logical database or its constituent elements into distinct independent parts. Database partitioning is normally done for manageability, performance or availability reasons, or for load balancing. It is popular in distributed database management systems, where each partition may be spread over multiple nodes, with users at the node performing local transactions on the partition

**ORM** - Object–relational mapping is a technique for converting data between type systems using object-oriented programming languages. ORM Software example: Doctrine.

**Data migration** is the process of selecting, preparing, extracting, and transforming data and permanently transferring it from one computer storage system to another.

**Metadata** - data about data.

**Data Redundancy** is a situation in a database in which copies of a given piece of data are housed in 2 different places.


## Indexes
A database index is a data structure that improves the speed of data retrieval operations on a database table at the cost of additional writes and storage space to maintain the index data structure. Indexes are used to quickly locate data without having to search every row in a database table every time a database table is accessed. Indexes can be created using one or more columns of a database table, providing the basis for both rapid random lookups and efficient access of ordered records.

#### Index types
**From the point of view of the characteristics of the index attribute:**
 - Primary Index
 - Clustered Index
 - Secondary Index
**From the point of view of the number of index references to a data file:**
 - Dense Index
 - Sparse Index
**Specialized indexes for highly specific scenarios:**
 - Bitmap Index
 - Reverse Index
 - Hash Index
 - Filtered Index
 - Function-based Index
 - Spatial Index


## Transactions

Transaction is a unit of work, performed within a database management system (or similar system) against a database, that is treated in a coherent and reliable way independent of other transactions. A transaction generally represents any change in a database.

#### Properties of Transactions (ACID)
Transactions have the following four standard properties, usually referred to by the acronym **ACID**.
 - Atomicity − ensures that all operations within the work unit are completed successfully. Otherwise, the transaction is aborted at the point of failure and all the previous operations are rolled back to their former state.
 - Consistency − ensures that the database properly changes states upon a successfully committed transaction.
 - Isolation − enables transactions to operate independently of and transparent to each other.
 - Durability − ensures that the result or effect of a committed transaction persists in case of a system failure.

#### Transaction Control
The following commands are used to control transactions.
 - `COMMIT` − to save the changes.
 - `ROLLBACK` − to roll back the changes.
 - `SAVEPOINT` − creates points within the groups of transactions in which to `ROLLBACK`.
 - `SET TRANSACTION` − Places a name on a transaction.

#### Transaction Isolation Levels in DBMS

Isolation levels define the degree to which a transaction must be isolated from the data modifications made by any other transaction in the database system.

SQL standard defines four isolation levels:
 - Read Uncommitted – Read Uncommitted is the lowest isolation level. In this level, one transaction may read not yet committed changes made by other transactions, thereby allowing dirty reads. At this level, transactions are not isolated from each other.
 - Read Committed – This isolation level guarantees that any data read is committed at the moment it is read. Thus it does not allow dirty read. The transaction holds a read or write lock on the current row, and thus prevents other transactions from reading, updating, or deleting it.
 - Repeatable Read – This is the most restrictive isolation level. The transaction holds read locks on all rows it references and writes locks on referenced rows for update and delete actions. Since other transactions cannot read, update or delete these rows, consequently it avoids non-repeatable read.
 - Serializable – This is the highest isolation level. A serializable execution is guaranteed to be serializable. Serializable execution is defined to be an execution of operations in which concurrently executing transactions appears to be serially executing.


## Relation

Relation is a table-like data structure. Relation has:
 - **Name** (unique in the database).
 - **Heading** - set of **Attributes** (Columns, Fields). At least one. Each attribute has unique name and domain (or datatype).
 - **Body** - set of **Tuples** (Records, Rows). Each turple contains set of **attribute values** (or cells, or fields). 

#### Relationships
A relational database consists of a series of two or more tables linked by a specific key.
Relationships between tables are creating by specifying a **foreign key**. This key tells the relational database how the tables are related. In many cases, a column in Table A contains primary keys that are referenced from Table B.
Types of relationships:
 - One-to-one
 - One-to-many
 - Many-to-many


## Distributed database
A distributed database is a database in which data is stored across different physical locations.
Two processes ensure that the distributed databases remain up-to-date and current:
 - **Replication** involves using specialized software that looks for changes in the distributive database. Once the changes have been identified, the replication process makes all the databases look the same. The replication process can be complex and time-consuming, depending on the size and number of the distributed databases. This process can also require much time and computer resources.
 - **Duplication**, on the other hand, has less complexity. It identifies one database as a master and then duplicates that database. The duplication process is normally done at a set time after hours. This is to ensure that each distributed location has the same data. In the duplication process, users may change only the master database. This ensures that local data will not be overwritten.


## Cache
Cache is a hardware or software component that stores data so that future requests for that data can be served faster; the data stored in a cache might be the result of an earlier computation or a copy of data stored elsewhere.

**Cache invalidation** is a process in a computer system whereby entries in a cache are replaced or removed. The expiration is set by **TTL** (time to live).

**Cache hierarchy**, or **multi-level caches**, refers to a memory architecture that uses a hierarchy of memory stores based on varying access speeds to cache data.

**Negative cache** is a cache that also stores "negative" responses, i.e. failures. This means that a program remembers the result indicating a failure even after the cause has been corrected.
