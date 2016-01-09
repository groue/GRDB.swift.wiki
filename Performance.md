# GRDB Performance

Below are performance benchmarks that compare GRDB with [FMDB](https://github.com/ccgus/fmdb), [SQLite.swift](https://github.com/stephencelis/SQLite.swift), and the raw use of the C SQLite API from Swift.

Tests were run on a MacBook Air, by running the GRDBOSXPerformanceTests scheme of the GRDB.xcworkspace (you can run those tests yourself).

All tests use the default settings of each library. For each library, we test both their low-level API (aiming at the best performance) and high-level API (the one that library users are most likely to use).

Swift libraries are compared with the raw C SQLite API, used without any error checking.

| Task                          | Raw SQLite |     FMDB |      GRDB| SQLite.swift |
|:----------------------------- | ----------:| --------:| --------:| ------------:|
| Fetch values by column index  |     *0.05* | **0.07** |     0.09 |         0.58 |
| Fetch values by column name   |            |     1.30 | **0.48** |         1.49 |
| Fetch records                 |     *0.09* |     0.98 | **0.65** |         1.50 |
| Insert values by column index |     *0.02* |     0.30 | **0.08** |         0.21 |
| Insert values by column name  |            |     0.90 | **0.25** |         1.23 |
| Insert records                |            |          |     0.81 |              |

- **Fetch values by column index** (low-level, [source](https://github.com/groue/GRDB.swift/blob/master/GRDB%20Tests/Performance/FetchPositionalValuesTests.swift))
    
    This test fetches 100000 rows of 10 ints and extracts each int given its position in the row.
    
    It uses FMDB's `-[FMResultSet longForColumnIndex:]`, GRDB's `Row.value(atIndex:)`, and the low-level SQL API of SQLite.swift.

- **Fetch values by column name** (high-level, [source](https://github.com/groue/GRDB.swift/blob/master/GRDB%20Tests/Performance/FetchNamedValuesTests.swift))

    This test fetches 100000 rows of 10 ints and extracts each int given its column name.
    
    It uses FMDB's `-[FMResultSet longForColumn:]`, GRDB's `Row.value(named:)`, and the high-level query builder of SQLite.swift.
    
    The raw SQLite C API can't really be tested for this task.

- **Fetch records** (high-level [source](https://github.com/groue/GRDB.swift/blob/master/GRDB%20Tests/Performance/FetchRecordTests.swift))
    
    This test fetches an array of 100000 record objects initiated from rows of 10 ints.
    
    It builds records from FMDB's `-[FMResultSet resultDictionary:]`, GRDB's built-in Record class, and the values returned by the high-level query builder of SQLite.swift.

- **Insert values by column index** (low-level, [source](https://github.com/groue/GRDB.swift/blob/master/GRDB%20Tests/Performance/InsertPositionalValuesTests.swift))
    
    This test inserts 10000 rows of 10 ints, by setting query arguments given their position.
    
    It uses FMDB's `-[FMDatabase executeUpdate:withArgumentsInArray:]` with statement caching, GRDB's `UpdateStatement.execute(arguments:Array)`, and the low-level SQL API of SQLite.swift.

- **Insert values by column name** (high-level, [source](https://github.com/groue/GRDB.swift/blob/master/GRDB%20Tests/Performance/InsertNamedValuesTests.swift))
    
    This test inserts 10000 rows of 10 ints, by setting query arguments given their argument name.
    
    It uses FMDB's `-[FMDatabase executeUpdate:withParameterDictionary:]` with statement caching, GRDB's `UpdateStatement.execute(arguments:Dictionary)`, and the high-level query builder of SQLite.swift.
    
    The raw SQLite C API can't really be tested for this task.

- **Insert records** (high-level, [source](https://github.com/groue/GRDB.swift/blob/master/GRDB%20Tests/Performance/InsertRecordTests.swift))
    
    This tests uses the persistence method provided by GRDB's Record class.
