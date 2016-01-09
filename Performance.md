# GRDB Performance

Below are performance benchmarks that compare GRDB with [FMDB](https://github.com/ccgus/fmdb), [SQLite.swift](https://github.com/stephencelis/SQLite.swift), and the raw use of the C SQLite API from Swift.

Those were made on a MacBook Air, by running the GRDBOSXPerformanceTests scheme of the GRDB.xcworkspace. You can run those tests yourself.

| Task | Raw SQLite | FMDB | GRDB | SQLite.swift |
|:---- | ----------:| ----:| ----:| ------------:|
| Fetch values by column index | *0.05* | **0.06** | 0.09 | 0.56 |
| Fetch values by column name | *0.05* | 1.29 | **0.48** | 1.42 |
| Fetch records | *0.08* | 0.99 | **0.66** | 1.48 |
| Insert values by column index | *0.02* | 0.36 | **0.08** | 0.22 |
| Insert values by column name | *0.02* | 1.03 | **0.28** | 1.28 |

- **Fetch values by column index**
    
    This test fetches 100000 rows of 10 ints and extracts each int given its position in the row.
    
    It uses FMDB's `-[FMResultSet longForColumnIndex:]`, GRDB's `Row.value(atIndex:)`, and the low-level SQL API SQLite.swift.

- **Fetch values by column name**

    This test fetches 100000 rows of 10 ints and extracts each int given its column name.
    
    It uses FMDB's `-[FMResultSet longForColumn:]`, GRDB's `Row.value(named:)`, and the high-level query builder of SQLite.swift.

- **Fetch records**
    
    This test turns 100000 rows of 10 ints into an array of record objects.
    
    It builds records from FMDB's `-[FMResultSet resultDictionary:]`, GRDB's built-in Record class, and the values returned by the high-level query builder of SQLite.swift.

- **Insert values by column index**
    
    This test inserts 10000 rows of 10 ints, by setting prepared statement arguments given their position.
    
    It uses FMDB's `-[FMDatabase executeUpdate:withArgumentsInArray:]`, GRDB's `Database.execute(_:arguments:Array)`, and the low-level SQL API SQLite.swift.

- **Insert values by column name**

    This test inserts 10000 rows of 10 ints, by setting prepared statement arguments given their argument name.
    
    It uses FMDB's `-[FMDatabase executeUpdate:withParameterDictionary:]`, GRDB's `Database.execute(_:arguments:Dictionary)`, and the high-level query builder of SQLite.swift.
