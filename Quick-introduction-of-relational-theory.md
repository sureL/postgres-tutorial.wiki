# Relational Theory
From Wikipedia:
"A relational database is a digital database based on the relational model of data, as proposed by E. F. Codd in 1970."

From [PostgreSQL Documentation](https://www.postgresql.org/docs/12/tutorial-concepts.html)
"PostgreSQL is a relational database management system (RDBMS). That means it is a system for managing data stored in relations. Relation is essentially a mathematical term for table. The notion of storing data in tables is so commonplace today that it might seem inherently obvious, but there are a number of other ways of organizing databases. Files and directories on Unix-like operating systems form an example of a hierarchical database. A more modern development is the object-oriented database.

Each table is a named collection of rows. Each row of a given table has the same set of named columns, and each column is of a specific data type. <-- To do: draw an example table with labels

Whereas columns have a fixed order in each row, it is important to remember that SQL does not guarantee the order of the rows within the table in any way (although they can be explicitly sorted for display).

Tables are grouped into databases, and a collection of databases managed by a single PostgreSQL server instance constitutes a database cluster."

## Jargon
- Table, primary key, column, record
insert, update, delete
- Atomic values
Null values
- View (updateable)

## [Codd's 12 rules](https://en.wikipedia.org/wiki/Codd%27s_12_rules)
"Codd's Twelve Commandments" lay out the rules software must follow to be a RDBMS.

## Data Normalization
### First Normal Form
### Second Normal Form
### Third Normal Form
"[every] non-key [attribute] must provide a fact about the key, the whole key, and nothing but the key, so help me Codd".