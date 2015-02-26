databases
---
databases 框架
* 轻松连接数据库

示例
```java
CrafterDataBaseConnectionManager sdcm = new CrafterDataBaseConnectionManager().setDbType("mysql").setHost("localhost").setPort(3306).setUsername("root").setPassword("changeme");
sdcm.getConnection().preparedStatement(...)...; // sdcm.getConnection() 会确保连接可用
sdcm.close();
```