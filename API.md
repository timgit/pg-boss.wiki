Following is the API documentation for pg-boss. When options are specified in arguments for various methods, refer to the [Configuration](https://github.com/timgit/pg-boss/wiki/Configuration) page for documentation.

## Initialization

####`new PgBoss(string | object);`

* The string argument is a PostgreSQL connection string in one of the formats specified by the [pg](https://github.com/brianc/node-postgres) package, one of the dependencies of this library.  Some examples are currently posted in the [pg docs](https://github.com/brianc/node-postgres/wiki/pg).

* The object argument contains database as well as other advanced initialization options.

Since the new() operator is used, this method is synchronous and used primarily for option parsing and validation.  Any errors in configuration are thrown.

####*promise* `start()`
Calling `start()` is required in order to use pg-boss.  `start()` will begin monitoring the job storage to expire and archive jobs on the configured intervals.

If the job schema objects are not detected in the specified database, **pg-boss will automatically create them**. In order for this step to be successful, the user account will need the [CREATE](http://www.postgresql.org/docs/9.5/static/sql-grant.html) privilege. For example, the following command grants this privilege.

```
GRANT CREATE ON DATABASE ReallyImportantDb TO mostvaluableperson;
```

If the CREATE privilege is not an option (so sad), you can still use the static function `PgBoss.getConstructionPlans()` method to export the SQL required to manually create the objects in the target database.  Keep in mind you will also need to monitor future releases for schema changes (schema property in [version.json](https://github.com/timgit/pg-boss/blob/master/version.json)) and manually apply them via the static function `PgBoss.getMigrationPlans()`.


####*promise* `stop()`
The opposite of `start()`.  All job monitoring will be stopped and workers will no longer raise job events.


####*promise* `connect()`
`connect()` succeeds if the required schema is present in the database.  `connect()` is used for secondary workers running in other processes or servers.


####*promise* `disconnect()`
The opposite of `connect()`.  All workers will no longer raise job events.


## Jobs
####*promise* `publish(string name, object data, object options)`
####*promise* `publish(object)`


####*promise* `cancel(string id)`

`cancel()` will cancel a pending job.  This would likely only be used for delayed jobs.

The promise will resolve on a successful cancel, or reject if the job could not be cancelled.

####*promise* `subscribe(string name, [object options,] function(job, callback) handler)`

handler will have 2 args, job and callback. The job object will have id, name and data properties, and the callback function should be used to mark the job as completed in the database.  If you forget to use the callback to mark the job as completed, it will expire after the configured expiration period.

subscribe() will resolve on a successful subscription, or reject if the request failed for any reason.


## Events
#### `error`
While not required, adding a listener to the error event in strongly encouraged. Ideally, code such as the following should be the first line of code you write after creating or starting your instance. It's there to let you know if anything bad happens during background job fetching, monitoring and archiving.

```
boss.on('error', error => logger.error(error));
```

**Error events are not raised for direct calls to the API. They do not take away the need for catch() handlers, which is also strongly encouraged.**

#### `job`
The job event is raised each time a subscriber is called for global tracking or logging purposes.  The payload is the same job object that the subscriber will receive with id, name and data properties.