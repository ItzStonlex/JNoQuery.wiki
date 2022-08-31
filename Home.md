<div align="center">

# JNoQuery
Java Database connection with nosql &amp; sql management

[![MIT License](https://img.shields.io/github/license/pl3xgaming/Purpur?&logo=github)](LICENSE)

---
</div>

### Feedback

+ **[Discord Server](https://discord.gg/GmT9pUy8af)**
+ **[VKontakte Page](https://vk.com/itzstonlex)**

---

## WHAT IS THIS?


This library contains functionality for easy connection 
to different types of relational databases with support 
for synchronous and asynchronous query types.


The whole concept of JNoQuery is divided into several 
modules created for different technical solutions, namely:

* **JDBC**: Owns direct connection via URL formats, and also supports many previously known types of relational databases: 
  * H2;
  * MySQL;
  * MariaDB;
  * SQLite;
  * ClickHouse;
  * OracleSQL;
  * PostgreSQL;
  * *etc.*
  
<br>
  
* **NoSQL**: This type of technology makes it possible to create queries based on building on a builder pattern;
  
<br>
  
* **ORM**:This technology allows you to manipulate the database with any Java objects in general, while maintaining the ability to perform all the same familiar queries.

---

## CODE EXAMPLES

```java
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.jdbc.JDBCConnection;
import com.itzstonlex.jnq.jdbc.JDBCHelper;
import lombok.NonNull;

public class H2Connection extends JDBCConnection {

    public H2Connection(@NonNull String username, @NonNull String password) throws JnqException {
        super(JDBCHelper.toH2(), username, password);
    }
}
```

* **JDBC** code examples: <a href="https://github.com/ItzStonlex/JNoQuery/wiki/JDBC">[Go]</a>
* **NoSQL** code examples: <a href="https://github.com/ItzStonlex/JNoQuery/wiki/NoSQL">[Go]</a>
* **ORM** code examples: <a href="https://github.com/ItzStonlex/JNoQuery/wiki/ORM">[Go]</a>
