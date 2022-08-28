## JDBC EXAMPLES

Link to tests from the project that were used for
this documentation: <a href="https://github.com/ItzStonlex/JNoQuery/blob/main/jnq-test/src/test/java/com/itzstonlex/jnq/JDBCTest.java">[Go]</a>

---

### Queries:

Setup connection examples:
```java
import com.itzstonlex.jnq.jdbc.JDBCConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.impl.content.SchemaContent;
import com.itzstonlex.jnq.content.type.TableContent;

public class JDBCTest {

    private JDBCConnection connection;
    private TableContent usersTable;
  
    public void testConnectionSetup() 
    throws JnqException {
      
        connection = new H2Connection("root", "password");

        // Called here to automatically generate the required schema.
        SchemaContent defaultSchema = connection.getSchema(JDBCHelper.H2_DEFAULT_SCHEMA_NAME);
        usersTable = defaultSchema.newTableInstance("reg_users");

        // because some syntax is not supported in the H2 driver, then in order for some ORM functionality to work correctly, you need to set a different SQL syntax mode.
        connection.createRequest(defaultSchema)
                .toFactory()
                .fromQuery("set mode MySQL")
                .compile()
                .updateTransaction();
    }
  
}
```

Create contents examples:
```java
import com.itzstonlex.jnq.jdbc.JDBCConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.field.FieldType;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.content.field.type.IndexField;

public class JDBCTest {

    private JDBCConnection connection;
    private TableContent usersTable;
  
    public void testContents() {
        usersTable.createRequest()
                .toFactory()
                .<IndexDataField>fromQuery("CREATE TABLE IF NOT EXISTS `{content}` ({0}, {1}, {2}, {3})")

                .beginCollection()
                    .add(IndexField.createPrimaryNotNullAutoIncrement("id"))
                    .add(IndexField.createNotNull(FieldType.VARCHAR, "name"))
                    .add(IndexField.createNotNull(FieldType.LONG, "register_date"))
                    .add(IndexField.createNotNull(FieldType.LONG, "last_update_date"))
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
import com.itzstonlex.jnq.jdbc.JDBCConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.content.field.type.EntryField;

public class JDBCTest {

    private JDBCConnection connection;
    private TableContent usersTable;
    
    public void testInsert() {
        usersTable.createRequest()
                .toFactory()
                .<ValueDataField>fromQuery("INSERT INTO `{content}` ({name0}, {name1}, {name2}) VALUES (?, ?, ?)")

                .beginCollection()
                    .add(EntryField.create("name", "itzstonlex"))
                    .add(EntryField.create("register_date", System.currentTimeMillis()))
                    .add(EntryField.create("last_update_date", System.currentTimeMillis()))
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
import com.itzstonlex.jnq.jdbc.JDBCConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.content.field.type.EntryField;

public class JDBCTest {

    private JDBCConnection connection;
    private TableContent usersTable;

    public void testFinder() {
        usersTable.createRequest()
                .toFactory()
                .fromQuery("SELECT {select} FROM `{content}` {where} {group} {sort} LIMIT 50")

                .beginSelection("{select}")
                    .withUpperCase("name").as("upper_name")
                    .withAll()

                .beginCondition("{where}")
                    .and(EntryField.create("name", "itzstonlex"))
                    .endpoint()

                .beginGrouping()
                    .by(EntryField.create("id"))
                    .endpoint()

                .beginSorting()
                    .byDesc(EntryField.create("id"))
                    .byAsc(EntryField.create("name"))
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
import com.itzstonlex.jnq.jdbc.JDBCConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.content.field.FieldOperator;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.content.field.type.EntryField;

public class JDBCTest {

    private JDBCConnection connection;
    private TableContent usersTable;

    public void testUpdate() {
        usersTable.createRequest()
                .toFactory()
                .fromQuery("UPDATE `{content}` SET {0} {condition}")

                .beginCollection()
                    .add(EntryField.create("last_update_date", System.currentTimeMillis()))
                    .endpoint()

                .beginCondition()
                    .and(FieldOperator.MORE_OR_EQUAL, EntryField.create("id", 1))
                    .and(EntryField.create("name", "itzstonlex"))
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