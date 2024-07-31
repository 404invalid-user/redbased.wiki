## create document

using the information in [Schemas](https://github.com/404invalid-user/redbased/wiki/Schemas) you have now setup a User schema and can access it using the `User` variable.
to create a new user use the create method on the schema you would like to add a document to 

an id is optional if you don't include one it will be auto generated.

```js
//...

const bob = await User.create({
  name: "bob"
});

console.log(bob) //returns DocumentInstance of bob
```


## Find document by id


## find many documents with filter

