## At a glance ##
Datarobot for Android is a lightweight framework, which frees you from the burden of dealing with Androids SQLite database directly if you don't want to and let's you access it directly if you have to.

With an annotation based approach you are able to get a database up and running in no time. Simple annotate your data classes and let Datarobot do the work.


## Features ##
 * [Annotation based implementation](Annotations)
 * No hard coded Strings anywhere
 * Code generation for the ceremonial tasks
 * Compile time protection when renaming fields or tables
 * Fall back to Android default API is always possible


## Get started ##
[Downloading the needed artifacts](Download)

[Setting up Datarobot for Android in your IDE](Setup)

[First contact](Tutorial)

## Example ##

The Datarobot configuration
```Java
@Update
@Persistence(dbName = "my_database.db", dbVersion = 1)
public class PersistenceConfig implements DbUpdate {
    @Override
    public void onUpdate(final SQLiteDatabase db, final int oldVersion, final int newVersion) {
        // here you can put your update code, when changing the database version
    }
}
```

A simple entity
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

Using the entity to store and retrieve data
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
