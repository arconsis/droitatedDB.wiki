## Get started ##
[Downloading the needed artifacts](Download)

[Setting up Datarobot for Android in your IDE](Setup)

[Tutorial](Tutorial)

## News ##
**06.06.2014 - Released Version 0.1.1 of the Datarobot API**

The release contains some bugfixes with relationships and also removes the necessity to call the close method on the EntityService. Therefore a ConnectedEntityService is introduced, which keeps a longer connection to the database if needed.

## Example ##

Here are some short code samples, so you can get an impression of how to use Datarobot for Android. If you want a more detailed explanation check out the [Tutorial](Tutorial).

**The Datarobot configuration**
```Java
@Update
@Persistence(dbName = "my_database.db", dbVersion = 1)
public class PersistenceConfig implements DbUpdate {
    @Override
    public void onUpdate(SQLiteDatabase db, int oldVersion, int newVersion) {
        // here you can put your update code, when changing the database version
    }
}
```

**A simple entity**
```Java
@Entity
public class User {
   @PrimaryKey
   @AutoIncrement
   @Column
   private Integer _id;
   @Column
   private String name;

   ...
}
````

**Using the entity to store and retrieve data**
```Java
User newUser = new User();
newUser.setName("user #1")

EntityService userService = new EntityService(this, User.class);
userService.save(newUser);
userService.close();
```

```Java
EntityService userService = new EntityService(this, User.class);
List<User> allUsers = userService.get();
userService.close();
```
