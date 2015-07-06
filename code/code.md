


# namespace
- dont use `using namespace std`, instead prefix every `string` or `vector` with `std::string` or `std::vector`. See why: http://stackoverflow.com/questions/1452721/why-is-using-namespace-std-considered-bad-practice



# query

When query a database, could use the words `get`, `select`, `query` or `find`. We decided to keep `query` because odb use it. We use `find` when it is a table specific query (`FindPatient`).


# classes organisation

- (prevent Record to be created outside a pointer)

## Base class `syd::Database`

All database type in inherit from this class (in particular `syd::StandardDatabase`).  This is an abstract class. Any class inheriting from syd::Database must implement `CreateTables`, with a calls to `AddTable<MyRecord>`, this will define the tables.

Common functions to all databases:
- Dump
- New
- Insert
- Set
- Find
-*fixme*


## base class Table<RecordType>

Inherit from TableBase. Automated class for a new Record type. Created by `AddTable`

- class syd::Record base class for all table



<!-- auto r = db->Find("Patient", 1); -->
<!-- db->Update(r); -->
<!-- db->Delete(r); -->



# misc
