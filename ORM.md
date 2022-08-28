## ORM EXAMPLES

Link to tests from the project that were used for
this documentation: <a href="https://github.com/ItzStonlex/JNoQuery/blob/main/jnq-test/src/test/java/com/itzstonlex/jnq/ORMTest.java">[Go]</a>

---

### Create a test user object:

by **Annotation** Mapper:
```java
import com.itzstonlex.jnq.orm.annotation.Mapping;
import com.itzstonlex.jnq.orm.annotation.MappingColumn;
import com.itzstonlex.jnq.orm.annotation.MappingInitMethod;
import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.ToString;

@Mapping // annotation from JNQ
@Getter
@AllArgsConstructor
@NoArgsConstructor
@ToString
public static class User {

    @MappingColumn // annotation from JNQ
    private String name;

    @MappingColumn("register_date") // annotation from JNQ
    private long registerTimeMillis;

    @MappingColumn("last_update_date") // annotation from JNQ
    private long lastUpdateTimeMillis;

    @MappingInitMethod // annotation from JNQ
    private void init() {
        System.out.println("User " + name + " was initialized!");
    }
}
```

by **Serialization** Mapper:
```java
@Getter
@AllArgsConstructor
@NoArgsConstructor
@ToString
public static class User implements java.io.Serializable {

    private String name;

    private long registerTimeMillis;
    private long lastUpdateTimeMillis;
}
```

by **JSON** Mapper:
```java
@Getter
@AllArgsConstructor
@NoArgsConstructor
@ToString
public static class User {

    private String name;

    private long registerTimeMillis;
    private long lastUpdateTimeMillis;
}
```

---

### Queries:

Setup connection examples:
```java
import com.itzstonlex.jnq.JnqConnection;
import com.itzstonlex.jnq.impl.content.SchemaContent;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.orm.data.ObjectMappingService;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;

public class ORMTest {

    private ObjectMappingService objectMappings;
  
    public void testConnectionSetup() 
    throws JnqObjectMappingException {

        JnqConnection connection = new H2Connection("root", "password");

        // Called here to automatically generate the required schema.
        SchemaContent defaultSchema = connection.getSchema(JDBCHelper.H2_DEFAULT_SCHEMA_NAME);

        objectMappings = ObjectMappingService.instanceOf(defaultSchema, "reg_users");

        // because some syntax is not supported in the H2 driver, then in order for some ORM functionality to work correctly, you need to set a different SQL syntax mode.
        connection.createRequest(defaultSchema)
                .toFactory()
                .fromQuery("set mode MySQL")
                .compile()
                .updateTransaction();
    }
  
}
```

**Object** Save examples:
```java
import com.itzstonlex.jnq.JnqConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.content.field.type.EntryField;
import com.itzstonlex.jnq.orm.data.ObjectMappingService;

public class ORMTest {

    private ObjectMappingService objectMappings;
    
    public void testSave() {
        objectMappings.getRequestFactory()
                .newUpdate()

                .markAutomapping()
                .compile()

                .save(new User("itzstonlex", System.currentTimeMillis(), System.currentTimeMillis()))
                .thenAccept(userID -> {

                    assertEquals(userID, 1);

                    System.out.println("Inserted User ID - " + userID);
                });
    }
}    
```

**Object** Find examples:
```java
import com.itzstonlex.jnq.JnqConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.content.field.type.EntryField;
import com.itzstonlex.jnq.orm.data.ObjectMappingService;

public class ORMTest {

    private ObjectMappingService objectMappings;

    public void testFetch() {
        List<User> usersList = objectMappings.getRequestFactory()
                .newFinder()

                .limit(100)
                .and(FieldOperator.MORE_OR_EQUAL, EntryField.create("id", 1))

                .markAutomapping()
                .compile()

                .fetchAll(User.class);

        assertEquals(usersList.size(), 1);

        System.out.println("Find users count: " + usersList.size());

        for (User user : usersList) {
            assertEquals(user.getName(), "itzstonlex");

            System.out.println(" - User: " + user);
        }
    }
}
```

Full Examples Response Text:
```
Inserted User ID - 1
User itzstonlex was initialized!
Find users count: 1
 - User: ORMTest.User(name=itzstonlex, registerTimeMillis=1661721816948, lastUpdateTimeMillis=1661721816948)
```