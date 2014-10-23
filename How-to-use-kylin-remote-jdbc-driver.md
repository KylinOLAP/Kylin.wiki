### Authentication
Build on kylin authentication restful service. Supported parameters:
* user : username 
* password : password
* ssl: true/false. If true, all the services call will use https.

### 1. Query with Statement
```
        Driver driver = (Driver) Class.forName("com.kylinolap.kylin.jdbc.Driver").newInstance();

        Connection conn = driver.connect("jdbc:kylin://test_url/test_db", null);
        Statement state = conn.createStatement();
        ResultSet resultSet = state.executeQuery("select * from test_table");

        while (resultSet.next()) {
            assertEquals("foo", resultSet.getString(1));
            assertEquals("bar", resultSet.getString(2));
            assertEquals("tool", resultSet.getString(3));
        }
```

### 2. Query with PreparedStatement
Supported prepared statement parameters:
* setString
* setInt
* setShort
* setLong
* setFloat
* setDouble
* setBoolean
* setByte
* setDate
* setTime
* setTimestamp

```
        Driver driver = (Driver) Class.forName("com.kylinolap.kylin.jdbc.Driver").newInstance();

        Connection conn = driver.connect("jdbc:kylin://test_url/test_db", null);
        PreparedStatement state = conn.prepareStatement("select * from test_table where id=?");
        state.setInt(1, 10);
        ResultSet resultSet = state.executeQuery();

        while (resultSet.next()) {
            assertEquals("foo", resultSet.getString(1));
            assertEquals("bar", resultSet.getString(2));
            assertEquals("tool", resultSet.getString(3));
        }
```

### 3. Get query result metadata
Kylin jdbc driver supports metadata list methods:
List catalog, schema, table and column with sql pattern filters(such as %).

```
        Driver driver = (Driver) Class.forName("com.kylinolap.kylin.jdbc.Driver").newInstance();

        Connection conn = driver.connect("jdbc:kylin://test_url/test_db", null);
        Statement state = conn.createStatement();
        ResultSet resultSet = state.executeQuery("select * from test_table");

        ResultSet tables = conn.getMetaData().getTables(null, null, "dummy", null);
        while (tables.next()) {
            for (int i = 0; i < 10; i++) {
                assertEquals("dummy", tables.getString(i + 1));
            }
        }
```
