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
