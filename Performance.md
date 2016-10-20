# Comparing the Performances of Swift SQLite libraries

Below are performance benchmarks for [GRDB 0.89.1](https://github.com/groue/GRDB.swift), [FMDB 2.6.2](https://github.com/ccgus/fmdb), and [SQLite.swift 0.11.0](https://github.com/stephencelis/SQLite.swift). They are compared to Core Data, [Realm 2.0.2](https://realm.io) and the raw use of the SQLite C API from Swift.

Tests were run on a iMac (27-inch, Late 2013), by running the GRDBOSXPerformanceTests scheme of the GRDB.xcworkspace. You can run those tests yourself (use the Release configuration to get accurate figures).

All tests use the default settings of each library. For each library, we test:

- The low-level API (aiming at the best performance)
- The high-level API (the one that library users are most likely to use)
- Converting "Records" (custom model objects) to and from database rows, using the high-level API

As a bottom line, the raw SQLite C API is used as efficiently as possible, without any error checking.

|                               | Raw SQLite |     FMDB |        GRDB| SQLite.swift |  Core Data | Realm |
|:----------------------------- | ----------:| --------:| ----------:| ------------:| ----------:| -----:|
| **Low-level API**             |            |          |            |              |            |       |
| Fetch values by column index  |     *0.02* | **0.03** |       0.08 |         0.35 |          ¹ |     ¹ |
| Insert values by column index |     *0.02* |     0.28 |   **0.07** |         0.09 |          ¹ |     ¹ |
| **High-level API**            |            |          |            |              |            |       |
| Fetch values by column name   |          ¹ |     0.56 |   **0.13** |         0.52 |          ¹ |     ¹ |
| Insert values by column name  |          ¹ |     1.19 |   **0.11** |         1.50 |          ¹ |     ¹ |
| **Record**                    |            |          |            |              |            |       |
| Fetch records                 |     *0.05* |     3.75 | **0.23** ² |         0.55 |     0.43 ² |  0.10 |
| Insert records                |          ¹ |        ¹ | **0.16** ² |            ¹ |     0.37 ² |  0.70 |

¹ Not applicable

² Records provide change tracking.

- **Low-level API tests**:

    - **Fetch values by column index** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/FetchPositionalValuesTests.swift))
        
        This test fetches 100000 rows of 10 ints and extracts each int given its position in the row.
        
        It uses FMDB's `-[FMResultSet longForColumnIndex:]`, GRDB's `Row.value(atIndex:)`, and the low-level SQL API of SQLite.swift.
    
    - **Insert values by column index** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/InsertPositionalValuesTests.swift))
        
        This test inserts 20000 rows of 10 ints, by setting query arguments given their position.
        
        It uses FMDB's `-[FMDatabase executeUpdate:withArgumentsInArray:]` with statement caching, GRDB's `UpdateStatement.execute(arguments:Array)`, and the low-level SQL API of SQLite.swift.

- **High-level API tests**:

    - **Fetch values by column name** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/FetchNamedValuesTests.swift))
        
        This test fetches 100000 rows of 10 ints and extracts each int given its column name.
        
        It uses FMDB's `-[FMResultSet longForColumn:]`, GRDB's `Row.value(named:)`, and the high-level query builder of SQLite.swift.
    
    - **Insert values by column name** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/InsertNamedValuesTests.swift))
        
        This test inserts 20000 rows of 10 ints, by setting query arguments given their argument name.
        
        It uses FMDB's `-[FMDatabase executeUpdate:withParameterDictionary:]` with statement caching, GRDB's `UpdateStatement.execute(arguments:Dictionary)`, and the high-level query builder of SQLite.swift.

- **Record tests**:

    - **Fetch records** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/FetchRecordTests.swift))
        
        This test fetches an array of 100000 record objects initiated from rows of 10 ints.
        
        It builds records from FMDB's `-[FMResultSet resultDictionary]`, GRDB's built-in [Record](https://github.com/groue/GRDB.swift#record) class, and the values returned by the high-level query builder of SQLite.swift.
    
    - **Insert records** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/InsertRecordTests.swift))
        
        This tests inserts 20000 records with the persistence method provided by GRDB's [Record](https://github.com/groue/GRDB.swift#record) class.