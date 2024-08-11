## General

The database only holds disposable, dynamic data like accounts, loot-chests, skill-binds, etc.  
All static data like Spawners, Savepoints, Shops, ... are managed by `JsonDataContainers` (wiki to be created).

## Setup

There are 3 DB-Systems available: [MySQL](https://dev.mysql.com/downloads/installer/), [SQLite](https://www.sqlite.org/download.html) & [PostgreSQL](https://www.postgresql.org/download/).  
**1.** Please verify you have correctly installed your database of choice.  

**2.** Create a database.

**3.** Import the sql blueprint. [MySQL](https://github.com/zManuu/FPRework-Next/blob/master/sql/fp-mysql.sql) [SQLite](https://github.com/zManuu/FPRework-Next/blob/master/sql/fp-sqlite.sql) [PostgreSQL](https://github.com/zManuu/FPRework-Next/blob/master/sql/fp-psql.sql)

**4.** Create the following environment variables:  
- `FP_NEXT_DATABASE_TYPE` the database-type: MYSQL, POSTGRESQL, SQLITE are supported.
- `FP_NEXT_DATABASE_HOST` used for MYSQL, POSTGRESQL
- `FP_NEXT_DATABASE_PORT` used for MYSQL, POSTGRESQL
- `FP_NEXT_DATABASE_USER` used for MYSQL, POSTGRESQL
- `FP_NEXT_DATABASE_PASSWORD` optional (-> password null) used for MYSQL, POSTGRESQL
- `FP_NEXT_DATABASE_NAME` the db-name (when using SQLite, the path to the db-file)

⚠ Create all of them! If you are using SQLite, still create FP_NEXT_DATABASE_HOST, etc., as the mechanism requires all of them.

Optional database-configuration:
- `FP_NEXT_DATABASE_PRELOAD` whether database-entries should be preloaded - `true`/`false`
- `FP_NEXT_DATABASE_PRELOAD_LIMIT` the limit of entries to preload


***


## Using the database (internal)

### SQL Table

First of all, there needs to be a sql table to work with.
An example:
```sql
CREATE TABLE `accounts` (
  `id` int(11) NOT NULL AUTO_INCREMENT,
  `playerUuid` varchar(36) NOT NULL,
  `name` varchar(50) NOT NULL,
  `password` varchar(200) DEFAULT NULL,
  `lastLogin` varchar(19) DEFAULT NULL,
  PRIMARY KEY (`id`)
);
```

⚠ Be sure to create a table for all database-types.

### Creating an entity-class

To create an entity-class representing a table, there are 4 rules:
1. The class needs to have the `@Entity` annotation.
2. There must be an empty constructor (`@NoArgsConstructor`).
3. The class must have this field: `@Nullable (private) Integer id`.
4. The field names & order matches exactly with the sql-table.

An example:
```java
// @Setter, @Builder, @AllArgsConstructor, ...
@Getter
@NoArgsConstructor
@Entity(tableName = "accounts")
public class Account {

  @Nullable private Integer id;
  private String playerUuid;
  private String name;
  @Nullable private String password;
  private String lastLogin;

}
```

### Using DataRepo & DataRepoProvider

To access the database, you'll need a [**Service**](https://github.com/zManuu/FPRework-Next/blob/master/source/src/main/java/de/fantasypixel/rework/framework/provider/ServiceProvider.java) (see [**Controllers, Services**](https://github.com/zManuu/FPRework-Next/wiki/The-framework#controllers-services)).  
Simply use the DataRepo annotation on a DataRepoProvider<`E`> where `E` is the entity-type you just created.  
An example:
```java
@DataRepo private DataRepoProvider<Account> accountRepo;

public boolean hasAccount(@Nonnull Player player) {
  String playerUuid = player.getUniqueId().toString();
  return this.accountRepo.exists(
    new Query("playerUuid", playerUuid)
  );
}

// getAccount(Player)

public void login(@Nonnull Player player, @Nonnull Account account) {
  account.setLastLogin(this.dateUtils.getCurrentDateTime());
  this.accountRepo.update(account);
  // ...
}
```

### Query

The query object can be used to specify one or more WHERE statements. See `DataRepoProvider`.
For instance:
```java
// WHERE accountId = ?
new Query("accountId", account.getId())

// WHERE accountId = ? AND active = true
new Query()
  .where("accountId", account.getId())
  .where("active", true)
```