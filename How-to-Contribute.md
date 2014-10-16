#### Setup Dev Env
* Join [google group](https://groups.google.com/forum/#!forum/kylin-olap) for general discussion
* Fork on [GitHub](https://github.com/KylinOLAP)
* (TODO)


#### Making Changes
* Raise an issue on GitHub, describe the feature/enhancement/bug
* Discuss with others in google group or issue comments, make sure the proposed changes fit in with what others are doing and have planned for the project
* Make changes in your fork
* Write unit test if no existing cover your change
* Push to GitHub under your fork


#### Contribute The Work
* Raise a pull request on GitHub, include both **code** and **test**, link with **related issue**
* Committer will review in terms of correctness, performance, design, coding style, test coverage
* Discuss and revise if necessary
* Finally committer merge code into main branch


#### Wish List
Some potential work items
* Query Engine
  * [Calcite] Cache generated class, reduce delay into ms level and avoid full GC triggered by perm generation
  * [Calcite] Derive meaningful cost in OLAP relational operator
  * [Calcite] Implement multi-column distinct count
* ODBC/JDBC
  * Test Kylin remote JDBC with java report tools
  * Implement ODBC async mode, fetching from Kylin and feeding to client in parallel
* Benchmark
  * Benchmark on standard dataset


