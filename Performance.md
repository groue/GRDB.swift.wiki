# GRDB Performance

Below are performance benchmarks that compare GRDB with [FMDB](https://github.com/ccgus/fmdb) and [SQLite.swift](https://github.com/stephencelis/SQLite.swift).

Those were made on a MacBook Air, by running the GRDBOSXPerformanceTests scheme of the GRDB.xcworkspace. You can run those tests yourself.

| Task | FMDB | GRDB | SQLite.swift |
|:---- | ----:| ----:| ------------:|
| Fetch values by column index | **0.06** | 0.09 | 0.57 |
| Fetch values by column name | 1.27 | **0.48** | 1.47 |
| Fetch records | 0.98 | **0.63** | 1.48 |
| Insert values by column index | 0.35 | 0.27 | **0.20** |
| Insert values by column name | 0.94 | **0.59** | 1.15 |

- **Fetch values by column index**
    
    This test fetches 10000 rows of 10 ints and extracts each int given its position in the row.
    
    It uses FMDB's `-[FMResultSet longForColumnIndex:]`, GRDB's `Row.value(atIndex:)`, and the low-level SQL API SQLite.swift.

- **Fetch values by column name**

    This test fetches 10000 rows of 10 ints and extracts each int given its column name.
    
    It uses FMDB's `-[FMResultSet longForColumn:]`, GRDB's `Row.value(named:)`, and the high-level query builder of SQLite.swift.

- **Fetch records**
    
    This test turns 10000 rows of 10 ints into an array of record objects.
    
    It builds records from FMDB's `-[FMResultSet resultDictionary:]`, GRDB's native Record class, and a custom record initializer based on the values returned by the high-level query builder of SQLite.swift.

- **Insert values by column index**
    
    This test inserts 10000 rows of 10 ints, by setting prepared statement arguments given their position.
    
    It uses FMDB's `-[FMDatabase executeUpdate:withArgumentsInArray:]`, GRDB's `Database.execute(_:arguments:Array)`, and the low-level SQL API SQLite.swift.

- **Insert values by column name**

    This test inserts 10000 rows of 10 ints, by setting prepared statement arguments given their argument name.
    
    It uses FMDB's `-[FMDatabase executeUpdate:withParameterDictionary:]`, GRDB's `Database.execute(_:arguments:Dictionary)`, and the high-level query builder of SQLite.swift.
