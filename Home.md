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
  * SQLite;
  * ClickHouse;
  * PostgreSQL.
  
<br>
  
* **NoSQL**: This type of technology makes it possible to create queries based on building on a builder pattern;
  
<br>
  
* **ORM**:This technology allows you to manipulate the database with any Java objects in general, while maintaining the ability to perform all the same familiar queries.

---

## JDBC EXAMPLES

Link to tests from the project that were used for 
this documentation: <a href="https://github.com/ItzStonlex/JNoQuery/blob/main/jnq-test/src/test/java/com/itzstonlex/jnq/JDBCTest.java">[Go]</a>

Setup connection examples:
```java
import com.itzstonlex.jnq.exception.JnqException;
import com.itzstonlex.jnq.jdbc.JDBCConnection;
import com.itzstonlex.jnq.jdbc.JDBCHelper;
import lombok.NonNull;

public class H2Connection extends JDBCConnection {

    public H2Connection(@NonNull String username, @NonNull String password) throws JnqException {
        super(JDBCHelper.toH2(), username, password);
    }
}
```
```java
import com.itzstonlex.jnq.DataConnection;
import com.itzstonlex.jnq.connection.H2Connection;
import com.itzstonlex.jnq.exception.JnqException;
import com.itzstonlex.jnq.impl.content.SchemaContent;
import com.itzstonlex.jnq.impl.content.TableContent;

public class JDBCTest {

    private DataConnection connection;
    private TableContent usersTable;
  
    public void testConnectionSetup() 
    throws JnqException {
      
        connection = new H2Connection("root", "password");

        SchemaContent defaultSchema = connection.getSchema(JDBCHelper.H2_DEFAULT_SCHEMA_NAME);
        usersTable = defaultSchema.newTableInstance("reg_users");
    }
  
}
```

Create contents examples:
```java
import com.itzstonlex.jnq.DataConnection;
import com.itzstonlex.jnq.exception.JnqException;
import com.itzstonlex.jnq.field.FieldType;
import com.itzstonlex.jnq.impl.content.TableContent;
import com.itzstonlex.jnq.impl.field.IndexDataField;

public class JDBCTest {

    private DataConnection connection;
    private TableContent usersTable;
  
    public void testContents() {
        connection.createRequest(usersTable)
                .toFactory()
                .<IndexDataField>fromQuery("CREATE TABLE IF NOT EXISTS `{content}` ({0}, {1}, {2}, {3})")
    
                .sessionAppender()
                .append(IndexDataField.createPrimaryNotNullAutoIncrement("id"))
                .append(IndexDataField.createNotNull(FieldType.VARCHAR, "name"))
                .append(IndexDataField.createNotNull(FieldType.LONG, "register_date"))
                .append(IndexDataField.createNotNull(FieldType.LONG, "last_update_date"))
                .endpoint()
    
                .compile()
                .updateTransaction();
    
        // update schemas & tables content caches after table create.
        connection.updateContents();
    }
    
}
```

**Query** Insert examples:
```java
import com.itzstonlex.jnq.DataConnection;
import com.itzstonlex.jnq.exception.JnqException;
import com.itzstonlex.jnq.impl.content.TableContent;
import com.itzstonlex.jnq.impl.field.ValueDataField;

public class JDBCTest {

    private DataConnection connection;
    private TableContent usersTable;
    
    public void testInsert() {
        connection.createRequest(usersTable)
                .toFactory()
                .<ValueDataField>fromQuery("INSERT INTO `{content}` ({name0}, {name1}, {name2}) VALUES (?, ?, ?)")

                .sessionAppender()
                    .append(ValueDataField.create("name", "itzstonlex"))
                    .append(ValueDataField.create("register_date", System.currentTimeMillis()))
                    .append(ValueDataField.create("last_update_date", System.currentTimeMillis()))
                    .endpoint()

                .compile()
                .updateTransactionAsync()

                .whenComplete((updateResponse, error) -> {

                    System.out.println("INSERT RESPONSE:");
                    System.out.println(" Inserted User ID: " + updateResponse.getGeneratedKey());
                    System.out.println(" - " + updateResponse.getAffectedRows() + " affected rows");
                    System.out.println();
                });
    }
}    
```

**Query** Finder examples:
```java
import com.itzstonlex.jnq.DataConnection;
import com.itzstonlex.jnq.exception.JnqException;
import com.itzstonlex.jnq.impl.content.TableContent;
import com.itzstonlex.jnq.impl.field.ValueDataField;

public class JDBCTest {

    private DataConnection connection;
    private TableContent usersTable;

    public void testFinder() {
        connection.createRequest(usersTable)
                .toFactory()
                .fromQuery("SELECT {select} FROM `{content}` {where} {group} {sort} LIMIT 50")

                .sessionSelector("{select}")
                    .withUpperCase("name").as("upper_name")
                    .withAll()

                .sessionFilter("{where}")
                    .and(ValueDataField.create("name", "itzstonlex"))
                    .endpoint()

                .sessionGroup()
                    .by(ValueDataField.create("id"))
                    .endpoint()

                .sessionSort()
                    .byDesc(ValueDataField.create("id"))
                    .byAsc(ValueDataField.create("name"))
                    .endpoint()

                .compile()
                .fetchFirstLineAsync()

                .whenComplete((response, throwable) -> {

                    System.out.println("USER FETCH RESPONSE:");

                    System.out.println(" ID: " + response.getNullableInt("id"));
                    System.out.println(" Name (in upper-case): " + response.getNullableString("upper_name"));
                    System.out.println(" Name (without case): " + response.getNullableString("name"));
                    System.out.println(" Register Time Millis: " + response.getNullableTimestamp("register_date").toGMTString());
                    System.out.println(" Last Update Time Millis: " + response.getNullableTimestamp("register_date").toGMTString());
                    System.out.println();

                    System.out.println(" Response indexes: " + response.getIndexes());
                    System.out.println(" Response labels names: " + response.getLabels());
                    System.out.println();
                });
    }
}
```

**Query** Update examples:
```java
import com.itzstonlex.jnq.DataConnection;
import com.itzstonlex.jnq.exception.JnqException;
import com.itzstonlex.jnq.field.FieldOperator;
import com.itzstonlex.jnq.impl.content.TableContent;
import com.itzstonlex.jnq.impl.field.ValueDataField;

public class JDBCTest {

    private DataConnection connection;
    private TableContent usersTable;

    public void testUpdate() {
        connection.createRequest(usersTable)
                .toFactory()
                .fromQuery("UPDATE `{content}` SET {0} {filter}")

                .sessionAppender()
                    .append(ValueDataField.create("last_update_date", System.currentTimeMillis()))
                    .endpoint()

                .sessionFilter()
                    .and(FieldOperator.MORE_OR_EQUAL, ValueDataField.create("id", 1))
                    .and(ValueDataField.create("name", "itzstonlex"))
                    .endpoint()

                .compile()
                .updateTransactionAsync()

                .whenComplete((updateResponse, throwable) -> {

                    System.out.println("UPDATE RESPONSE:");
                    System.out.println(" - " + updateResponse.getAffectedRows() + " affected rows");
                    System.out.println();
                });
    }

}
```

Full Examples Response Text:
```
INSERT RESPONSE:
 Inserted User ID: 1
 - 1 affected rows

USER FETCH RESPONSE:
 ID: 1
 Name (in upper-case): ITZSTONLEX
 Name (without case): itzstonlex
 Register Time Millis: 22 Aug 2022 10:10:00 GMT
 Last Update Time Millis: 22 Aug 2022 10:10:00 GMT

 Response indexes: [1, 2, 3, 4, 5]
 Response labels names: [UPPER_NAME, ID, REGISTER_DATE, LAST_UPDATE_DATE, NAME]

UPDATE RESPONSE:
 - 1 affected rows
```

---

## SUPPORT ME

<a href="https://www.buymeacoffee.com/itzstonlex" target="_blank"><img src="https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png" alt="Buy Me A Coffee" style="height: 41px !important;width: 174px !important;box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;-webkit-box-shadow: 0px 3px 2px 0px rgba(190, 190, 190, 0.5) !important;" ></a>