An idle application with an embedded Camunda 7 engine can be scaled to zero pods. While no pod runs,
something outside has to know when the engine has work again, for example a KEDA SQL trigger. The
engine keeps its jobs in the table `ACT_RU_JOB`, in the application's own database. So a scaler can
read the next due job there while no pod runs.

This page gives the queries and what they do not cover. The phase-two outbox of VanillaBP is the
other half: the platform page
[Scaling to zero](https://github.com/vanillabp/adapter-platform-integration/wiki/Scaling-to-zero)
has its queries. A scaler which wakes the application for the engine and not for the outbox, or the
other way round, misses work. Ask both.

1. [The queries](#the-queries)<br>
   The earliest due job, and the number of jobs due now.
1. [The time zone of `DUEDATE_`](#the-time-zone-of-duedate_)<br>
   The column has no zone. Compare it in the zone of the application.
1. [What the queries cost](#what-the-queries-cost)<br>
   No index helps them.
1. [What the queries do not promise](#what-the-queries-do-not-promise)<br>
   Locked jobs, a shared engine and more.

## The queries

There are two forms:

- the **earliest due moment**. Use it to see when the engine has work again.
- the **count of what is due now**. A KEDA SQL trigger accepts only a number, so this is the form a
  scaler uses.

```sql
-- the earliest due moment, a time of day in the zone of the application
SELECT MIN(COALESCE(DUEDATE_, localtimestamp)) FROM ACT_RU_JOB
 WHERE SUSPENSION_STATE_ = 1 AND RETRIES_ > 0;

-- what is due now
SELECT COUNT(*) FROM ACT_RU_JOB
 WHERE SUSPENSION_STATE_ = 1 AND RETRIES_ > 0
   AND COALESCE(DUEDATE_, localtimestamp) <= localtimestamp;
```

**Read the next section before you use them.**

What the conditions mean:

- `SUSPENSION_STATE_ = 1`: the job is active. A job of a suspended workflow or of a suspended job
  definition waits for somebody to resume it, not for a clock.
- `RETRIES_ > 0`: the job has retries left. A job without retries has an incident and waits for a
  person.
- `COALESCE(DUEDATE_, localtimestamp)`: a job without a due date is due at once. An asynchronous
  continuation is such a job.

Where you set [`table-prefix`](Configuration), put the prefix in front of `ACT_RU_JOB`. Where an
application runs more than one adapter id of this type on its own database, ask each of them.

`Camunda7NextDueJobQueryTest` runs both statements word for word against the tables the engine
creates. It

- compares the earliest due moment with the first job of the engine's own `JobQuery`,
- compares the count with what the engine's `JobQuery` calls executable now,
- runs the statements after the engine stopped,
- checks the count at its edges: a timer due a second ago counts, one due in an hour does not, an
  asynchronous continuation counts, a job of a suspended workflow never, a job without retries never,
- runs in a zone which is 5 hours and 45 minutes ahead of UTC, so a mistake about the zone shows,
- asks the database which columns of `ACT_RU_JOB` have an index.

## The time zone of `DUEDATE_`

**`DUEDATE_` holds a time of day without a zone, written with the clock of the application. A
scaler has to compare it with the current time in the zone of the application.**

The engine writes the due date as a JDBC timestamp, in the default zone of the application's JVM.
The database never fills it in. `localtimestamp` is the current time of day in the zone of the
database session. So the queries above are right only where the session of the scaler runs in the
zone of the application. In another zone, the count is wrong by the difference, and nothing tells
you. A scaler ahead of the application counts jobs which are not due yet, so pods start too early. A
scaler behind it misses jobs which are due, so work waits.

So set the zone of the scaler's session to the zone of the application, or write the zone into the
query. On PostgreSQL, with an application in `Europe/Vienna`:

```sql
SELECT COUNT(*) FROM ACT_RU_JOB
 WHERE SUSPENSION_STATE_ = 1 AND RETRIES_ > 0
   AND COALESCE(DUEDATE_, now() AT TIME ZONE 'Europe/Vienna')
       <= now() AT TIME ZONE 'Europe/Vienna';
```

This is not the rule of the outbox. The outbox writes its moments in UTC, the engine writes them in
the zone of the application. Run the application in UTC, and both compare with the same time.

## What the queries cost

`ACT_RU_JOB` has no index on `DUEDATE_`, `RETRIES_` or `SUSPENSION_STATE_`. The engine's own indexes
are on the process instance, the execution, the job definition, the handler, the exception and the
tenant. So each query reads the whole table.

With a few thousand jobs that costs nothing. A table with many timers, for example one timer per
workflow and a million workflows, is read in full on every poll. A scaler which polls every few
seconds then keeps the database busy while the application sleeps. Poll less often. KEDA checks its
triggers every 30 seconds by default, and a timer is rarely that urgent. An index of your own on
`ACT_RU_JOB(DUEDATE_)` helps the scaler, but it is a change to the engine's schema, and an engine
upgrade does not know about it.

## What the queries do not promise

- **A locked job counts as due.** The queries do not look at `LOCK_OWNER_` and `LOCK_EXP_TIME_`. At
  zero pods that is almost always right: no pod runs, so a lock which is left over belongs to a node
  which died. Its job is due again once the lock expires, and the application has to run for that.
  While pods run, a job a pod is working on counts as due as well. The count is meant for the step
  from zero to one, not for scaling a running application.
- **No shared engine.** The queries read every job in the table. An embedded engine whose tables
  another application uses as well, for example a second application with its own adapter id on the
  same tables, writes jobs this application does not run. Each of them would wake this application.
  Scaling to zero is supported only for an engine whose tables belong to one application.
- **A due job wakes nobody by itself.** The database only holds the moment. Something outside has to
  ask, and has to start a pod.
- **No wake-up latency.** How soon a pod runs after a job became due depends on the scaler and on the
  start of the pod.
- **A count of zero is not health.** It says that nothing is due. It does not say that the
  application works.
