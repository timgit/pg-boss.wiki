# pg-boss API Documentation
pg-boss exports a class for you to instantiate with your configuration.  It inherits from node's [EventEmitter](https://nodejs.org/api/events.html) class, so you'll want to create listeners on at least a couple events for standard usage.

## Constructor
Below is an an example of creating an instance of pg-boss using an inline configuration object. Since pg-boss wraps the ever so popular [node-postgres](https://github.com/brianc/node-postgres) library, you can refer to its docs for connection string and object arguments.
```
const PgBoss = require('pg-boss');

var config = {
  database: "ReallyImportantDb",
  user: "importantUser",
  password": "12201fe5e202883bd45fc97e87366ea05183e0e4"
};

var boss = new PgBoss(config);
```

## Setup
One of the following methods must be called in order to start using pg-boss once you've created your instance. Each method emits the `ready` event on success, and the method you choose will be based on your requirements.

###`start()`
`start()` is the happy path.  You simply point pg-boss at your database and it will **automatically create the required schema** then emit the `ready` event. In order for this step to be successful, the user account will need the [CREATE](http://www.postgresql.org/docs/9.5/static/sql-grant.html) privilege. For example, the following command grants this privilege.

```
GRANT CREATE ON DATABASE ReallyImportantDb TO importantUser;
```

By default, a schema named `pgboss` will be created.  You can override this by passing a `schema` configuration setting.

### `connect()`
`connect()` verifies the necessary job storage is present in the database then emits the `ready` event.  

This setup option assumes the required schema is already present in the target database, so it may be desirable if you are forking worker instances using [cluster](https://nodejs.org/api/cluster.html) or in a multi-server architecture. You may also opt for `connect()` if you've manually created the required schema since your run-time user account doesn't have `CREATE` privilege.


## Events
### `error`
You should add a listener to the error event, such as the code below.  This should be the very first line of code you write after creating your instance. It's there to let you know if anything bad ever happens.  Pretty much every database interaction that occurs in pg-boss has a `catch()` that emits an error event. You're welcome.

```
boss.on('error', error => logger.error(error));
```

### `ready`
The ready event is raised once pg-boss has confirmed the necessary tables exist in your database to begin issuing jobs. The following example assumes your job subscriptions and/or submissions would occur in `init()`.

```
boss.on('ready', init);

function init() {
  boss.publish('bauce', {eatsABagel: 'like a boss'});
}
```

## Publish


## Subscribe
