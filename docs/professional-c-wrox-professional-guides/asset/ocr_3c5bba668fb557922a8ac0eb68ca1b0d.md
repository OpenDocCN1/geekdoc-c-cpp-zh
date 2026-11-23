The granularity of tests refers to their scope. As the following table illustrates, you can unit test a database class with just a few test functions, or you can go nuts and really ensure that everything works as it should.

| LARGE-GRAINED TESTS | MEDIUM-GRAINED TESTS | FINE-GRAINED TESTS |
|---|---|---|
| testConnection() | [all of the large-grained tests] | [all large- and medium-grained tests] |
| testInsert() | testConnectionDropped() | testConnectionThroughHTTP() |
| testUpdate() | testInsertBadData() | testConnectionLocal() |
| testDelete() | testInsertStrings() | testConnectionErrorBadHost() |
| testSelect() | testInsertIntegers() | testConnectionErrorServerBusy() |
| | testUpdateStrings() | testInsertWideCharacters() |
| | testUpdateIntegers() | testInsertLargeData() |
| | testDeleteNonexistentRow() | testInsertMalformed() |
| | testSelectComplicated() | testUpdateWideCharacters() |
| | testSelectMalformed() | testUpdateLargeData() |
| | | testUpdateMalformed() |
| | | testDeleteWithoutPermissions() |
| | | testDeleteThenUpdate() |
| | | testSelectNested() |
| | | testSelectWideCharacters() |
| | | testSelectLargeData() |

As you can see, each successive column brings in more-specific tests. As you move from large-grained tests to more finely grained tests, you start to consider error conditions, different input data sets, and different modes of operation.

Of course, the decision you make initially when choosing the granularity of your tests is not set in stone. Perhaps the database class is just being written as a proof-of-concept and might not even be used. A few simple tests may be adequate now, and you can always add more later. Or perhaps the use cases change at a later date. The database class might not initially have been written with international characters in mind. Once such features are added, they should be tested with specific targeted unit tests.

If you plan to revisit or refine the tests at a later date, you should make every effort to actually do so. Consider the unit tests to be part of the actual implementation. When you make a modification, don't just modify the tests so that they continue to work, write new tests and re-evaluate the existing ones.

Unit tests are part of the subsystem that they are testing. As you enhance and refine the subsystem, enhance and refine the tests.