# redbased


interact with your redis database as if you were using a package such as mongoose, redbased adds schemas and ease of use functions.

please make sure to read [Getting Started](https://github.com/404invalid-user/redbased/wiki/Getting-Started).

the documentation is still a work in progress please see [API References](https://github.com/404invalid-user/redbased/wiki/API-References)

## Starter Example

```js
const { RedBased, Schema } = require("redbased");
const  options = {
  port:  6379, // Redis port
  host:  "100.69.0.24", // Redis host
  username:  "default",
  password:  "p@55w0rd",
  db:  1, // can not be 0
};

const  db = new  RedBased(options);

const  UserSchema = new  Schema("User", {
  name: {
    required:  true,
    type:  String,
    defaultValue:  "jon demo",
  },
  age: {
    required:  true,
    type:  Number,
    defaultValue:  0,
  }
});

  

async  function  main() {
  try {
    await db.connect();
    console.log("connected to database");
  } catch(err) {
    console.log("could not connect to database");
    console.log(err.stack|err);
    process.exit(1);
  }

  db.newSchema(UserSchema);

  const newUser = await db.schemas["User"].create({
    id:  "1",
    name:  "bob",
  });
  console.log(newUser);

  const bob = await db.schemas["User"].findById("1");
  console.log(bob);

  bob.age = 33;
  await bob.save();
  console.log(bob);
}

main();

```
