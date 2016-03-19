# pg-boss API Documentation
pg-boss exports a class for you to instantiate with your configuration.  It inherits from node's [EventEmitter](https://nodejs.org/api/events.html) class, so you'll want to create listeners on at least a couple events for standard usage.

## Constructor
A typical usage may look like the following.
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
###`start()`
`start()` is the happy path.  You simply point pg-boss at your database, and it will create the required schema and persistence tables required to publish and subscribe to jobs.  In order for this step to be successful, the user account will need the `CREATE` privilege. For example, the following command grants this privilege.
```
GRANT CREATE ON DATABASE ReallyImportantDb TO importantUser;
```

By default, a schema named `pgboss` will be created.  You can override this by passing a `schema` configuration setting.

###`connect()`
`connect()` verifies the job storage is present in the database then emits the `ready` event.  If the database doesn't have the proper schema, it will emit `error`;



## Events
### `error`
It's strongly recommended to add a listener to the error event, such as the following.

```
boss.on('error', error => console.error(error));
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

