# Schemando
###### Command line tool to handle migration database schemas

## Commands

Schemando interface have the follow commands.

```
create			Create new server or migration.
execute			Dump specified migration schema to server
help			Display help for itself or specified command.
init			Initialize a new migration project
list			List server or migrations
remove			Remove server or migrations
```

### init command

**Usage:**
>
```
init
```

The init command initializes a new migration schema configuration.
It creates schemas directory in the current directory, in this directory will be storage
 the config file call .conf.json and the migration schemas called file.json where file is
 the name of migration.

**Example:**
>
```
	php /path/to/schemando init
```

### Create command

Create new server or migration.

**Usage:**
>
```
create [server|migration]
```

**Arguments:**
>
```
migration		Creates a new migration schema.
server			Creates a new server access information.
```

**Create:**

The create command have two usages:

- Create a new migration schema file into directory schemas.

>
```
	php /path/to/schemando create migration [migration_name] [example]
```

**Arguments:**
>
```
	migration_name		the name of schemas file.
	example				create example data into migration file (optional).
```

- Create a new server access information.

>
```
	php /path/to/schemando create server
```

### List Command

The list command list servers or migrations in the migration schema project.

**Usage:**
>`list [servers|migrations]`

**Arguments:**
>
```
migrations		List all migrations in schemas directory.
servers			List all added servers.
```

**Example:**
>`	php /path/to/schemando list servers`

### Remove Command

The remove command delete a server or migration specified in item_name argument

**Usage:**
>`remove [server|migration] [item_name]`

**Arguments:**
>```
migration		Creates a new migration schema.
server			Creates a new server access information.
item_name		The server or migration name to delete.
```

**Example:**
>```
	php /path/to/schemando remove server local
```

### Execute command

The execute command dump the specified schema migration file to server.

**Usage:**
>`execute [migration_name]`

**Arguments:**
>```
	migration_name		Migration schema to be dumped into host
```

**Example:**
>```
	php /path/to/schemando execute dummy
```

## Schema code example

```json
{
    "database": {
        "name": "lorema",
        "collation": "utf8_unicode_ci",
        "tablePrefix": "lorema_",
        "engine": "InnoDB"
    },
    "foreignKeys": {
        "laboratory_has_user": {
            "to": {
                "table": "user",
                "column": "laboratory"
            },
            "references": {
                "table": "laboratory",
                "column": "id"
            },
            "onDelete": "cascade",
            "onUpdate": "cascade"
        }
    },
    "tables": {
        "user": {
            "fields": {
                "id": "pk",
                "user": "varchar(30) not null",
                "pass": "varchar(32) not null",
                "meta": "text default null",
                "build": "text default null",
                "status": "varchar(20) not null",
                "token": "varchar(32) default null",
                "keyaccess": "varchar(32)",
                "countDown": "int(10) unsigned default null",
                "updatedAt": "int(10) unsigned not null",
                "createdAt": "int(10) unsigned not null",
                "laboratory": "int(11) not null"
            },
            "keys": {
                "unique": "user"
            }
        },
        "laboratory": {
            "fields": {
                "id": "pk",
                "meta": "text default null",
                "updatedAt": "int(10) unsigned default null",
                "createdAt": "int(10) unsigned not null"
            }
        }
    }
}
```