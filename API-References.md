## `<RedBased>`

the redbased instance or database instance

#### Example

```js
const { RedBased } = require('redbased');
const db = new RedBased({/* config options */});
```
return: RedBased

<br>

## `<RedBased>.connect()`

initialise a database connections to Redis

#### Example

```js
const { RedBased } = require('redbased');
const db = new RedBased({/* config options */});
async function main() {
  try {
    await db.connect();
    console.log("connected to database");
  } catch (err) {
    console.log(err.stack|err);
  }
}
main();
```

return: Boolean | Error 


<br>

## `<RedBased>.newSchema(<schema: SchemaConstructor>)`

adds a new schema to the redbased instance, only works after a connection has been made.

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| schema       | SchemaConstructor | an instance of a new Schema you wish to add |

#### Example

```js
const { RedBased, Schema } = require('redbased');
const db = new RedBased({/* config options */});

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

//connect code...
db.newSchema(UserSchema);
```

returns: Void | Error

<br>

## `<RedBased>.schema[<Schema Name: String>]`
provides an instance of a schema you can then use methods.

#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| Schema Name  | String  | the name of the schema you wish to interact with |

#### Example

```js
const { RedBased, Schema } = require('redbased');
const db = new RedBased({/* config options */});

//connect and add new 'user' schema code...

const userSchema = db.schemas["User"];
```

return: <SchemaInstance>

<br>

## `<RedBased>.schema.<SchemaInstance>.create(<document: Object | Document>)`

creates/adds a new document to the schema

#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| document     | Object  | and object of keys that follow the schema for that document |

#### Example

```js
//...

const document = {
  id: "1", //optional if not included one will be generated
  name: "bob"
}
const newUser = await db.schemas["User"].create(document);

console.log(newUser); //should log:

/*
 * DocumentInstance {
 *   id: "1",
 *   name: "bob",
 *   age: 0
 * }
 */
```


return: Promise<DocumentInstance: Object>

<br>

## `<RedBased>.schema.<SchemaInstance>.delete(<id: String>)`

deletes a document by id

#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| id           | String  | the id of the document to delete |

#### Example

```js
//...

const document = {
  id: "1", //optional if not included one will be generated
  name: "bob"
}
const newUser = await db.schemas["User"].create(document);

console.log(newUser); //should log:

await db.schemas["User"].delete("1");
console.log("no more bob");
```


return: Promise<Boolean | Error>

<br>

## `<RedBased>.schema.<SchemaInstance>.find(<filterObject: Document | null>, <limit: Number | null>, <raw: Boolean | null>)`

allows you to find many documents that contain the same values as the keys provided in filterObject returns a steam of a number of arrays based on the limit provided

#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| filterObject | Object  | returns documents that contain the same value for the keys provides.                                                      |
| limit        | Number  | the amount of objects per array returned by the stream at a time.                                                         |
| raw          | Boolean | set to true will return the raw object of the document set to false will return a documentinstance will all its functions |
 

#### Example

```js
//...

const userStream = await db.schemas["User"].find({age:22});

userStream.on('data', (users) => {
  console.log(users) // an array of documentInstances of users whos age is 22
});

userStream.on('end', () => {
  console.log("users stream has ended");
});

userStream.on('error', (error) => {
  console.log("users stream has an error");
  console.log(error);
});
```


return: Promise<readableStream: Object[]>

<br>

## `<RedBased>.schema.<SchemaInstance>.findOne(<filterObject: Document | null>, <limit: Number | null>, <raw: Boolean | null>)`

allows you to find and return one document that matches the filter, note the redis stream does not return data in in orders so if there are more than one documents that match the filter it will return one at random.

#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| filterObject | Object  | returns documents that contain the same value for the keys provides.                                                      |
| limit        | Number  | the amount of objects per array returned by the stream at a time.                                                         |
| raw          | Boolean | set to true will return the raw object of the document set to false will return a documentinstance will all its functions |
 

#### Example

```js
//...

const user22Old = await db.schemas["User"].findOne({ age: 22 });
console.log(user22Old) // a documentInstances of a user whos age is 22
```

return: Promise<documentInstances: Object[]>

<br>

## `<RedBased>.schema.<SchemaInstance>.findAndDelete(<filterObject: Document>)`

allows you to find and delete documents that matches the filter.

#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| filterObject | Object  | returns documents that contain the same value for the keys provides.                                                      |

#### Example

```js
//...

const deletedUserCount = await db.schemas["User"].findAndDelete({ age: 22 });
console.log(deletedUserCount) // the number of users whos age was 22
```

return: Promise\<number\>

<br>

## `<RedBased>.schema.<SchemaInstance>.size(<filterObject: Document | null>)`

get how many documents that are in a schema 
#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |
| filterObject | Object  | returns the count of documents that contain the same value for the keys provides. |

#### Example

```js
//...

const user22OldCount = await db.schemas["User"].size({ age: 22 });
console.log(user22OldCount ) // the number of people who are 22
```

return: Promise<Number>

<br>

## `<DocumentInstance>.save()`

saves changes made to document
#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |

#### Example

```js
//...

const bob = await db.schemas["User"].findById('1');
bob.age = 22;

await bob.save()
```

return: <Void>

<br>

## `<DocumentInstance>.delete()`

deletes a document
#### parameters

| parameter    |  type   | function |
| ------------ | ------- | -------- |

#### Example

```js
//...

const bob = await db.schemas["User"].findById('1');
await bob.delete() //no more bob
```

return: Promise<Boolean | Error>