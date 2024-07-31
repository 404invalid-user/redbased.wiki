# Getting Started


## Redis server setup

if you are looking to use redis as your only database you must enable persistence https://redis.io/docs/management/persistence/

please make sure to not use db 0 and that it is clear of all data, this package uses that database to store config options and schemas.


### Installing

simply run this in your project

```
npm i redbased
```

### Connect to database

To connect to your redis database you must create a new RedBased instance with the following redis options, most are self explanitory you can not use the db 0 as this will be used for storing configuration options/

```js
const { RedBased } = require("redbased");

const options = {
  port: 6379, // Redis port
  host: "100.69.0.24", // Redis host
  username: "default",
  password: "p@55w0rd",
  db: 1, // can not be 0
};

const db = new RedBased(options);

async function main() {
  try {
    await db.connect();
  } catch (err) {
    console.log(err.stack || err);
  }
}
```

multible instances are supported too so you can connect to another database or even redis server

```js
const { RedBased } = require("redbased");

const db1Options = {
  port: 6379, // Redis port
  host: "100.69.0.24", // Redis host
  username: "default",
  password: "p@55w0rd",
  db: 1, // can not be 0
};

const db2Options = {
  port: 6379, // Redis port
  host: "100.69.0.24", // Redis host
  username: "default",
  password: "p@55w0rd",
  db: 2, // can not be 0
};

const db1 = new RedBased(options);
const db2 = new RedBased(options);

async function main() {
  try {
    await db1.connect();
  } catch (err) {
    console.log(err.stack || err);
  }

    try {
    await db2.connect();
  } catch (err) {
    console.log(err.stack || err);
  }
}
```

## Logging


next take a look at [Schemas](https://github.com/404invalid-user/redbased/wiki/Schemas)
