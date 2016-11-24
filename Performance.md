# Comparing the Performances of Swift SQLite libraries

*Last updated November 24, 2016*

Below are performance benchmarks made on for [GRDB 0.90.1](https://github.com/groue/GRDB.swift), [FMDB 2.6.2](https://github.com/ccgus/fmdb), and [SQLite.swift 0.11.0](https://github.com/stephencelis/SQLite.swift). They are compared to Core Data, [Realm 2.1](https://realm.io) and the raw use of the SQLite C API from Swift.

Tests were run on a MacBook Pro (15-inch, Late 2016), by running the GRDBOSXPerformanceTests scheme of the GRDB.xcworkspace with Xcode 8.1.

You can run those tests yourself (checkout FMDB, SQLite.swift and Realm submodules, build Realm, and use the Release configuration to get accurate figures).

All tests use the default settings of each library. For each library, we:

- Build and consume database rows with raw SQL and column indexes (aiming at the best performance)
- Build and consume database rows with column names (sacrificing performance for maintainability)
- Build and consume "Records" (custom model objects) to and from database rows (aiming at the shortest code from database to records)

As a bottom line, the raw SQLite C API is used as efficiently as possible, without any error checking.

|                                       | Raw SQLite |     FMDB |        GRDB| SQLite.swift |  Core Data | Realm |
|:------------------------------------- | ----------:| --------:| ----------:| ------------:| ----------:| -----:|
| **Column indexes**                    |            |          |            |              |            |       |
| Fetch                                 |     *0.03* | **0.03** |       0.09 |         0.43 |          ¹ |     ¹ |
| Insert                                |     *0.02* |     0.34 |   **0.08** |         0.11 |          ¹ |     ¹ |
| **Column names**                      |            |          |            |              |            |       |
| Fetch                                 |          ¹ |     0.74 |   **0.15** |         0.65 |          ¹ |     ¹ |
| Insert                                |          ¹ |     1.44 |   **0.13** |         1.87 |          ¹ |     ¹ |
| **Records**                           |            |          |            |              |            |       |
| Fetch                                 |     *0.05* |     4.78 | **0.28** ² |         0.68 |     0.53 ² |  0.13 |
| Insert                                |          ¹ |        ¹ | **0.20** ² |            ¹ |     0.39 ² |  0.36 |

¹ Not applicable

² Records provide [change tracking](https://github.com/groue/GRDB.swift#changes-tracking).

- **Column indexes**:

    - **Fetch** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/FetchPositionalValuesTests.swift))
        
        This test fetches 100000 rows of 10 ints and extracts each int given its position in the row.
        
        It uses FMDB's `-[FMResultSet longForColumnIndex:]`, GRDB's `Row.value(atIndex:)`, and the low-level SQL API of SQLite.swift.
    
    - **Insert** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/InsertPositionalValuesTests.swift))
        
        This test inserts 20000 rows of 10 ints, by setting query arguments given their position.
        
        It uses FMDB's `-[FMDatabase executeUpdate:withArgumentsInArray:]` with statement caching, GRDB's `UpdateStatement.execute(arguments:Array)`, and the low-level SQL API of SQLite.swift.

- **Column names**:

    - **Fetch** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/FetchNamedValuesTests.swift))
        
        This test fetches 100000 rows of 10 ints and extracts each int given its column name.
        
        It uses FMDB's `-[FMResultSet longForColumn:]`, GRDB's `Row.value(named:)`, and the high-level query builder of SQLite.swift.
    
    - **Insert** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/InsertNamedValuesTests.swift))
        
        This test inserts 20000 rows of 10 ints, by setting query arguments given their argument name.
        
        It uses FMDB's `-[FMDatabase executeUpdate:withParameterDictionary:]` with statement caching, GRDB's `UpdateStatement.execute(arguments:Dictionary)`, and the high-level query builder of SQLite.swift.

- **Records**:

    - **Fetch** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/FetchRecordTests.swift))
        
        This test fetches an array of 100000 record objects initiated from rows of 10 ints.
        
        It builds records from FMDB's `-[FMResultSet resultDictionary]`, GRDB's built-in [Record](https://github.com/groue/GRDB.swift#record-class) class, and the values returned by the high-level query builder of SQLite.swift.
    
    - **Insert** ([source](https://github.com/groue/GRDB.swift/blob/master/Tests/Performance/InsertRecordTests.swift))
        
        This tests inserts 20000 records with the persistence method provided by GRDB's [Record](https://github.com/groue/GRDB.swift#record-class) class.