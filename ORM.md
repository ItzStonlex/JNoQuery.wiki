## ORM EXAMPLES

Link to tests from the project that were used for
this documentation: <a href="https://github.com/ItzStonlex/JNoQuery/blob/main/jnq-test/src/test/java/com/itzstonlex/jnq/ORMTest.java">[Go]</a>

---

### Create a test user object:

by **Annotation** Mapper:
```java
import com.itzstonlex.jnq.orm.annotation.*;
import lombok.Getter;
import lombok.Setter;
import lombok.ToString;

import java.util.concurrent.TimeUnit;

@MappingEntity // annotation from JNQ
@Getter
@ToString
public class User {

    @Setter
    @MappingID // annotation from JNQ
    private int id;

    @MappingPrimary
    @MappingColumn // annotation from JNQ
    private String name;

    @MappingColumn("register_date") // annotation from JNQ
    private long registerTimeMillis;

    @MappingColumn("last_update_date") // annotation from JNQ
    @MappingLastUpdateTime(unit = TimeUnit.MILLISECONDS) // annotation from JNQ
    private long lastUpdateTimeMillis;

    // required for new instance calling.
    private User() {
    }

    // You object realisations.
    public User(String name, long registerTimeMillis) {
        this.name = name;
        this.registerTimeMillis = registerTimeMillis;
    }

    @MappingInitMethod // annotation from JNQ
    private void init() {
        System.out.println("User `" + name + "` was initialized!");
    }
}
```

by **Serialization** Mapper:
```java
@Getter
@AllArgsConstructor
@NoArgsConstructor // required for new instance calling.
@ToString
public class User implements java.io.Serializable {

    private String name;

    private long registerTimeMillis;
    private long lastUpdateTimeMillis;
}
```

by **JSON** Mapper:
```java
@Getter
@AllArgsConstructor
@NoArgsConstructor // required for new instance calling.
@ToString
public class User {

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
import com.itzstonlex.jnq.jdbc.JDBCHelper;
import com.itzstonlex.jnq.content.type.SchemaContent;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.orm.data.ObjectMappingService;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;

public class ORMTest {

    private ObjectMappingService objectMappings;
  
    public void testConnectionSetup() 
    throws JnqException {

        JnqConnection connection = new H2Connection("root", "password");

        // Called here to automatically generate the required schema.
        SchemaContent defaultSchema = connection.getSchema(JDBCHelper.H2_DEFAULT_SCHEMA_NAME);
        objectMappings = ObjectMappingService.instanceOf(defaultSchema, "reg_users");

        // because some syntax is not supported in the H2 driver, then in order for some ORM functionality to work correctly, you need to set a different SQL syntax mode.
        JDBCHelper.updateSyntaxMode(defaultSchema, "MySQL");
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
    
    public void testSaving()
    throws JnqObjectMappingException {
        
        User user = new User("itzstonlex", System.currentTimeMillis());
        
        objectMappings.getRequestFactory()
                .beginSaving()
                
                .checkAvailability()

                .markAutomapping()
                .compile()

                .save(user)
                .thenAccept(userID -> {

                    assertEquals(userID, 1);

                    System.out.println("Inserted User ID - " + (user.id = userID));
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

    public void testSearch()
    throws JnqObjectMappingException {
        
        List<User> usersList = objectMappings.getRequestFactory()
                .beginSearch()

                .markLimit(100)
                .and(FieldOperator.MORE_OR_EQUAL, EntryField.create("id", 1))

                .markAutomapping()
                .compile()

                .fetchAll(User.class);
        
        System.out.println("Find users count: " + usersList.size());

        for (User user : usersList) {
            System.out.println(" - " + user);
        }
    }
}
```

Full Examples of Response Text:
```
Inserted User ID - 1
User itzstonlex was initialized!
Find users count: 1
 - User(id=1, name=itzstonlex, registerTimeMillis=1661781076740, lastUpdateTimeMillis=1661781076768)
```

---

### Repositories Management

For user examples:
```java
import com.itzstonlex.jnq.content.field.FieldOperator;
import com.itzstonlex.jnq.orm.data.repository.annotation.EntityParam;
import com.itzstonlex.jnq.orm.data.repository.annotation.FindEntity;
import com.itzstonlex.jnq.orm.data.repository.annotation.FindEntityList;
import com.itzstonlex.jnq.orm.data.repository.annotation.SaveEntity;

import java.util.List;

public interface UserRepository {

    @SaveEntity
    void save(User user);

    @FindEntity
    User findByID(@EntityParam(name = "id") int id);

    @FindEntity
    User findByName(@EntityParam(name = "name") String name);

    @FindEntityList(limit = 100)
    List<User> findListByName(@EntityParam(operator = FieldOperator.LIKE, name = "name") String name);
}
```

Test **User Object** Save & Search examples:
```java
import com.itzstonlex.jnq.JnqConnection;
import com.itzstonlex.jnq.orm.exception.JnqObjectMappingException;
import com.itzstonlex.jnq.content.type.TableContent;
import com.itzstonlex.jnq.content.field.type.EntryField;
import com.itzstonlex.jnq.orm.data.ObjectMappingService;

public class ORMTest {

    private ObjectMappingService objectMappings;
    
    private User user;

    public void testRepository()
    throws JnqObjectMappingException {

        EntityRepositoryContext entityRepositoryContext = objectMappings.getEntityRepositoryContext();

        UserRepository repository = entityRepositoryContext.makeRepository(UserRepository.class);

        repository.save(user);

        User userByName = repository.findByName("itzstonlex");
        User userByID = repository.findByID(1);

        if (userByName.getId() == userByID.getId()) {
            System.out.println("It`s worked!");
        }
    }
}
```