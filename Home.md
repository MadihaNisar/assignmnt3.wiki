### RELATIONAL DATABASE
In relational database data is stored in relations.Relation is a short term used for tables.the term also derived the set theory of mathematics.in relational model, each row is called tuple.An attribute is a named column of a relation.The number of attributes is called degree.the number of tuples is called cardinality.

### ADVANTAGES OF RELATIONAL DATABASE
### 1.High speed
In Relational database, SQL queries can be used ###  retreive large amount of records from a database quickly and efficiently.
### 2.Well defined Standard Exists
SQL database use long established standard.Non-SQL database do not adhere to any clear standard.
### 3. No Coding Required
Using standard SQL it is easier to manage database systems without having to write substantial amount of code.
### 4. DAta Redundancy
In relational database, data is stored once.
### 5. Efficient Storage
Relational database requires more efficient storage than No-SQL.
### 6.MOdify
Simple to delete and Modify details
### 7. Show the Change
All records in other tables having a link to that entry will show the change
### 8. Add and removed
Data can be easily added and removed.
### 9.Maintain Security
In relational database data, it is very easier to maintain security.
### 10. Ease of use
Relational database is ease of use, users can easily use it.
### 11. Cater for future requirement
By having data held in seperate tables, it is simple to add records that are not yet needed but may be in the future.
### 12. Precision
The usage of relational algebra and relational calculus in the manipulation of relations between the tables ensures that there is no ambiguity, which may otherwise arise in establishing the linkages in a complicated network type database.
### 13.Flexibility
Different tables from which information has to be linked and extracted can be easily manipulated by operators such as join to give information in the complicated network type database.
### 14.Data integrity
Relational database allows data integrity from field level to table level to avoid duplication of records. 
### 15.Data independence
The implementation of database will not affected by changes made in logical design of the database or changes made in the database software.
### 16.Data Sharing
In relational database, data can be easily share to one and other.
### 17. Easy to Upgrade
Can be easily upgraded to newer version, or to an enterprise edition.
### 18. Wide platform support
It supports a wide range of platforms including Linux and Windows.
### 19. Scalability
Although the scalability of this database is not cost effective as MySQL server, but the solution is very reliable, secure, easily manageable and productive.



### DISADVANTAGES OF RELATIONAL DATABASE
### 1. Cost
One disadvantage of relational database is the expensive of setting up and maintaining the database system.In order to set up a relational database, you generally need to purchase special software IF you are not a programmer ,you can use any number of products to set up a relational database.It does take time to enterin all the information and set up the program. 
### 2. Abundance of information
Advances in the complexity of information cause another draw back to relational databases. Relational database are made for common characteristic of organizing data. it does not organize complex data.
### 3. Structured Limits 
Some relational database have limits on field length, When you design the database you have to specify the amount of data you can fit into a field.
### 4.Performance
A major constraint and therefore disadvantage in the use of relational database system is the machine performance,If the number of tables between which relationships to be established are large and the tables themselves effect the performance in responding to the SQL queries.
### 5. Data Complexity
Data in relational database system resides in multiples tables, which are linked to each other through shared key values.An RDBMS does not force database to impose a coherent table, inexperienced programmers crreate databse that create data complexity.
### 6. Slow extraction of meaning of data
### 7.Developer expertise
As the complexity of database increases, the skill required by the RDBMS administrator various users and report developers increase.
### 8. Hardware Performance
Complex queries require sophisticated processing power.Although a database with external data sources or very complex data structure may require more powerful servers to return results within an acceptable response time.

### NON-RELATIONAL DATABASE
The non-relational database is the object base database, document base database. it is also called non-sql database.The term non-relational database system refers to any database that does not have a schema bound tabular model (the model used by RDBMS like sql,oracle etc)one such group of database are refered to as non-sql database(stands for not only sql) and is the fastest growing out of the lot. Mongo DB, is a NO SQL database.
### Advantages of Non-relational database
### 1. No fixed Schema
This is the biggest advantage of no sql databases.One does not need to knowthe structure of data before hand as it is with the RDBMS (requires a fixed schema). The format/data model can be changed anytime without affecting the application driven by the database.This in turn provides business flexibility.
### 2. Ability to handle big data better
Using Hadoop implementation in conjugation with No SQL database, data could be stored across 1000s of servers(volumes of data which even the biggest RDBMS can nog handle) This data can be processed and retrieved really fast.
### 3. Lesser server cost
NoSQL databases use clusters of cheap commodity servers to manage the exploding data and transaction volumes, while RDMS tends to rely on expensive proprietary servers and storage systems.

### DISADVANTAGES OF NON-RELATIONAL DATABASE 

### 1.Customers Support
RDBMS vendors provide high level enterprise solution to clients.But most of the companies developing No-SQL systems are start ups that lack of global reach.
### 2.Coding difficulty
Writing SQL queries (in RDBMS) is really easy and fast.But in NO SQL systems even a simple query requires significant programming expertise.


### COMPARISON SQL VS NO-SQL
*SQL databases are primarily called as Relational Databases (RDBMS); whereas NoSQL database are primarily called as non-relational or distributed database.
*SQL databases are table based databases whereas NoSQL databases are document based, key-value pairs, graph databases or wide-column stores. This means that SQL databases represent data in form of tables which consists of n number of rows of data whereas NoSQL databases are the collection of key-value pair, documents, graph databases or wide-column stores which do not have standard schema definitions which it needs to adhered to.
*SQL databases have predefined schema whereas NoSQL databases have dynamic schema for unstructured data.
*SQL databases uses SQL ( structured query language ) for defining and manipulating the data, which is very powerful. In NoSQL database, queries are focused on collection of documents. Sometimes it is also called as UnQL (Unstructured Query Language). The syntax of using UnQL varies from database to database.
*SQL database examples: MySql, Oracle, Sqlite, Postgres and MS-SQL. NoSQL database examples: MongoDB, BigTable, Redis, RavenDb, Cassandra, Hbase, Neo4j and CouchDb
*For complex queries: SQL databases are good fit for the complex query intensive environment whereas NoSQL databases are not good fit for complex queries. On a high-level, NoSQL don’t have standard interfaces to perform complex queries, and the queries themselves in NoSQL are not as powerful as SQL query language.
*For the type of data to be stored: SQL databases are not best fit for hierarchical data storage. But, NoSQL database fits better for the hierarchical data storage as it follows the key-value pair way of storing data similar to JSON data. NoSQL database are highly preferred for large data set (i.e for big data). Hbase is an example for this purposes.
*For high transactional based application: SQL databases are best fit for heavy duty transactional type applications, as it is more stable and promises the atomicity as well as integrity of the data. While you can use NoSQL for transactions purpose, it is still not comparable and sable enough in high load and for complex transactional applications.
*For properties: SQL databases emphasizes on ACID properties ( Atomicity, Consistency, Isolation and Durability) whereas the NoSQL database follows the Brewers CAP theorem ( Consistency, Availability and Partition tolerance )
*For DB types: On a high-level, we can classify SQL databases as either open-source or close-sourced from commercial vendors. NoSQL databases can be classified on the basis of way of storing data as graph databases, key-value store databases, document store databases, column store database and XML databases.
*one of the best thing about MYSQL and relational database in gemeral is the almighty JOIN operation.This allows you to perform queries across multiple tables.MongoDB doesnot support joins but it does multi-dimensional data types such as arraysnand even other documents.
