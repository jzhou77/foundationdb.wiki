A storage server persists its storage server interface in `\xff/serverList/` when starting up, and DD scans that part of the keyspace to read the set of old storage servers when it starts up (and periodically re-scans it in case too)

## `updateStorage()` persists data to disks

## byteSample
1 in every 200 keys is sampled and kept at `\xff\xff` key space. It is used by data distribution to make shard movement decisions. In 6.3, Xin added APIs to get sample data.

DD sends `WaitMetricsRequest` to SS with a min and max, both initialized to 0. SS knows the actual value, which is outside [min, max] range, and sends a reply. Now DD knows the actual number, and immediately sends another request with -5% as min, and +5% as max. This continues when actual size is outside the range, and SS sends a reply back. Essentially DD tracks per shard size this way.

`SplitMetricsRequest`: give a key range, SS returns split keys. The complication is the range spans more than one SS.

## checkBehind
Related to watch. If a SS is far behind, watch fires immediately so the watch goes to a different SS.

## `update()`: pulling data from tlogs
Parse each message twice:

* first time look for shard changes (metadata mutations), eager reads: atomic op for prefetching keys, clear ranges as large as possible (reason?) -- clear up to the next key in the DB, essentially expanding the range and adding a read .

* second time update data to disk

## MoveKey (Evan's DD Part1)

### Step 1: `startMoveKeys()`

Proxy applyMetadataMutation
SS applyPrivateMutation => addShard
* AddingShard builds mutations in memory

`fetchKeys()`: fetchComplete.send(Void())

on SS, after the fetch, need to wait MVCC (5s) to persist data.

FetchInjectionInfo: a fetched shard needs to be injected. `update()` vanilla batch, `fk.send(&fii)` injects the rest of `fetchKeys()`, i.e., adding `batch` data to the beginning of the version data.

`AddingShard` phase transitions, done by `fetchKeys()` actor (i.e., `AddingShard::fetchClient`):
* `WaitPrevious`
* `Fetching`: fetches data before fetchVersion and write it to storage, then let updater know it is ready to update the deferred updates
* `Waiting`: sends updater the deferred updates, and wait until they are durable.
* The shard's state is changed from adding to readWrite then.

During the Fetching phase, `AddingShard::updates` saves newer mutations whose version is greater or equal to fetchClient's
`fetchVersion`, while the shard is still busy catching up with fetchClient. It applies these updates after fetching completes.

`ShardInfo`: A shard has 3 mutual exclusive states: adding, readWrite and notAssigned.

### Step 2: `waitForShardReady()`

### Step 3: `finishMoveKeys()`: wait shard readable,