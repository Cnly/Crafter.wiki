databases
---
The databases framework
* easily connect to your databases

e.g.
```java
CrafterDataBaseConnectionManager sdcm = new CrafterDataBaseConnectionManager().setDbType("mysql").setHost("localhost").setPort(3306).setUsername("root").setPassword("changeme");
sdcm.getConnection().preparedStatement(...)...; // sdcm.getConnection() ensures the connection is ready
sdcm.close();
```