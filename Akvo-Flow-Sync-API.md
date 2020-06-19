# Akvo Flow Sync API

The Akvo Flow Sync API _(Sync API)_ provides a way of getting _changes_ that happened in the system. This is useful for synchronizing data changes out of Akvo Flow to an external system in near real-time fashion.

## What problem it solves?

Before the _Sync API_ an Akvo Flow user that wanted to synchronize data out of the system had to read **all** its data every single time and then try to _"detect"_ what has changed. This process is onerous on both ends: For the server serving API requests but also for the client getting repetitive data and implementing the logic of change
detection.

With the _Sync API_ a client can obtain _"events"_ of relevant entities that have changed in the system. It is even possible to detect entities that have been deleted. Something that is not easy with the other approach.

## Published events

The _Sync API_ publishes change and delete events for:

* Survey
* Form
* Form Instance
* Data Point


## The contract

The _Sync API_ has the following properties that must be understood:

* Eventual consistency
* At-least-once delivery
* Data authorization
* Authentication and request headers

### Eventual consistency

Due to the nature on how the system records the _data change events_ we can only guarantee that a _Sync API_ client will eventually be "in sync" with the state of the database in Akvo Flow.  That is, a client starts with some subset of the Akvo Flow data, consumes the published changes, and at some point, it will reach the same state of Akvo Flow datastore.
More info: https://en.wikipedia.org/wiki/Eventual_consistency

:warning: There is a delay of _at least_ 60 seconds between an event happening in the Flow system and the event showing in the Sync API

### At-least-once delivery

Akvo Flow publishes the changes that happen in the system (A new survey was created, new form instance was ingested, etc) but a particular event can show up more than once in the list of published changes. The client **must** be prepared to process possible _duplicated_ events.

### Data authorization

The _Sync API_ follows the exact same authorization model of Akvo Flow.  Users of the _Sync API_ will only see changes that are authorized. There are 2 important points to highlight:

* Due to data authorization is possible that a client can get an _"empty batch"_ (The user is not allowed to "see" any of the changes in that batch).  In this case the client should continue with the next batch.
* Events related to object deletions (`surveyDeleted`, `formDeleted`, `formInstanceDeleted`, `dataPointDeleted`) can't be authorized. So the client can get ids for entities it doesn't know. The client must ignore those ids.


### Authentication and request headers

* The _Sync API_ uses the same [authentication](https://github.com/akvo/akvo-flow-api/wiki/Akvo-SSO-login) method than the _Akvo Flow REST API_.
* The same [request headers](https://github.com/akvo/akvo-flow-api/wiki/Akvo-Flow-REST-API#request-headers) requirements apply

## The process


The steps in more detail:

### Step 1

A client must obtain and **store** a _Sync URL_ by making a initial request:

    https://api-auth0.akvo.org/flow/orgs/<org>/sync?initial=true

Example response:

```
{
  "nextSyncUrl": "https://api.akvo.org/flow/orgs/<org>/sync?next=true&cursor=6534"
}
```

* `<org>` is the organization subdomain
* `nextSyncurl` is a unique and _"use as is"_ URL that a client must store and use for consuming change events. NOTE: The client must not try to _interpret_ it. The server is entitled to change its structure.

### Step 2

Using the [Akvo Flow REST API](https://github.com/akvo/akvo-flow-api/wiki/Akvo-Flow-REST-API) the client reads and process its _current_ data.

### Step 3

Once the client has read and processed its data from the _Akvo Flow REST API_, the client is _"ready"_ to start consuming change events.
Using the `nextSyncUrl` from **Step 1** the client makes a GET request to know what has changed in the system.

Example response:

````
{
  "changes": {
    "dataPointDeleted": [],
    "dataPointChanged": [],
    "formChanged": [],
    "surveyChanged": [
      {
        "id": "203260001",
        "name": "Survey test - Sync API",
        "registrationFormId": "",
        "createdAt": "2020-02-10T20:55:42.645Z",
        "modifiedAt": "2020-02-10T20:56:04.037Z"
      }
    ],
    "formDeleted": [],
    "surveyDeleted": [],
	"formInstanceChanged": [],
	"formInstanceDeleted": []
  },
  "nextSyncUrl": "https://api-auth0.akvotest.org/flow/orgs/uat2/sync?next=true&cursor=6805"
}
````

The response contains 2 keys:

* `changes`: It's an object with a predefined set of keys: `surveyChanged`, `surveyDeleted`, `formChanged`, `formDeleted`, `dataPointChanged`, `dataPointDeleted`, `formInstanceChanged`, `formInstanceDeleted`
  * Each entity use the same representation of the _Akvo Flow REST API_ except they don't contain _"URL links"_, only data.
	* [`surveyChanged`](https://github.com/akvo/akvo-flow-api/wiki/Akvo-Flow-REST-API#survey-elements) - no `dataPointsUrl`
	* [`formChanged`](https://github.com/akvo/akvo-flow-api/wiki/Akvo-Flow-REST-API#form-elements) - no `formInstancesUrl`
	* [`dataPointChanged`](https://github.com/akvo/akvo-flow-api/wiki/Akvo-Flow-REST-API#datapoints-elements)
	* [`formInstanceChanged`](https://github.com/akvo/akvo-flow-api/wiki/Akvo-Flow-REST-API#forminstances-elements)
  * For `Deleted` events, only entity ids are presented
  * Notice the `"Changed"` suffix in some keys. The _Sync API_ makes no distinction between _new_ and _updated_ entities. The client can deal with this by using an [upsert](https://en.wikipedia.org/wiki/Merge_(SQL)#upsert) strategy.
* `nextSyncUrl`: Similar to the initial request. A _"use as is"_ URL to be used for getting the next batch of changes.

### Step 4

The client continues reading the changes using `nextSyncUrl` until no changes are available. When a client reaches the end of the list of changes:

* The server returns `HTTP 204 (No Content)`
* The server returns a response header `Cache-Control:
  max-age=<value>`
* The client **must** wait the value of `max-age` (e.g. 60 seconds) before attempting to get more changes using the last `nextSyncUrl` available

## FAQ

### Why do we need that initial extra call with `/sync?initial=true`?

Fetching data using Akvo Flow REST API takes time and is a _forward only_ process. Consider the following scenario:
* The time spent to fetch all data is the interval between 2 timestamps (`ts0` and `ts1`).
* Your process starts at `ts0` and has processed more than half of the stored data
* Some user(s) submit data for processing to an **already** processed Survey.
* In this scenario you **lost** some Form Instances, due to the _forward only_ nature of the processing. That new data will be only available until the next full synchronization of the data.

![Akvo Flow Sync API - 1](https://user-images.githubusercontent.com/178474/77991685-d18e4400-7324-11ea-94c3-e98d7684f542.png)

With the call `/sync?initial=true`, your start a _"Synchronization session"_, a **mark** in the full log of events. Then when your process finishes processing at `ts1`, you can make a request to know what has changed since `ts0`, which is to say, give me all change events *after* the mark.

![Akvo Flow Sync API - 2](https://user-images.githubusercontent.com/178474/77991684-d18e4400-7324-11ea-8aa7-e64a7dc65cb4.png)

## What happens if the client loses the `nextSyncUrl` URL?

In order to have a reliable synchronization process the client **must** store the `nextSyncUrl`. If the client has lost the value, it must start from scratch. From _Step 1_ in the described process.

