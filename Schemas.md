# Schemas

## pluralisation
all schemas are pluralised when added to the database for example you create a schema called "User" it will show up in the database as "Users"

## Define a Schema
setup and define your schema instance by providing a schema name and object containing keys defined by the schema definition

##### schema-definition

a schema will contain an object of keys each key must be this specific schema definition:

```js
{
  required: true,
  type: String,
  defaultValue: "jon demo"
}
```

if we break this down

- **required** < Boolean > is whether or not that particular key is required in your schema object when saving, true means it is required and false means it is not so it can be null or undefined or just not exist.

- **type** < Type > is the data type that must be saved under that key currently we only support the following types: String, Number, Boolean, and Object.

- **defaultValue** < String | Number | Boolean | Object | undefined > is the value that will be saved under that key by default if one is not provided on creation.

```js
const { RedBased, Schema } = require('redbased');
//...

const UserSchema = new Schema("User", {
  name: {
    required: true,
    type: String,
    defaultValue: "jon demo",
  },
  age: {
    required: true,
    type: Number,
    defaultValue: 0,
  },
});
```


this will then return a SchemaConstructor instance

## Add schema

adding your schema to your database is simple you just need to do `<database instance>.newSchema(<SchemaConstructor>)` after successfully connecting to your database

```js
//...

db.newSchema(UserSchema);

```

## Access schemas

all schemas that have been added to the database instance can then be accessed under `<database instance>.schemas` for example to use the user schema we just added we would do

```js
//...

const User = db.schemas['User'];

```

