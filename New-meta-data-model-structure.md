#New meta data model structure
Kylin is doing a round code refactor which will introduce the following two changes on meta data:

1. Abstract a "model_desc" layer from "cube_desc"
Before define a cube, user will need firstly define a model ("model_desc"); The model defines which is the fact table, lookup table and how they be joined;

With the model be created, when user define a cube ("cube_desc"), he/she only need to specify the table and column name when adding a dimension, as the join conditions have already been defined in model;

This abstraction is to extend the model to fulfill non-cube queries;

2. Support data tables from multiple hive databases;
User has the case that tables are from multiple hive database, and the table name might be the same; To support this case Kylin will use the database name + table name as the unique name for tables; And user need to specify the database name (if it is not "default") in SQL when query Kylin. 