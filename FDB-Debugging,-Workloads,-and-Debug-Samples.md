## Debugging Techniques

### Look for Severity 40 Events

### `debugTransaction`

This is useful to track how a transaction is processed from client, i.e., NativeAPI, to server processes (e.g., proxy, tlog, and storage servers).

By calling `tr.debugTransaction(UID debugID)`, both reads and commits of the transaction will be logged. Just searching for the `debugID` in the log, and note this ID is attached to other IDs during the processing. 

Note: adding this can change random seed and you may not reproduce the problem.


### `DEBUG_MUTATION`

This is useful to tracking mutations of a specific version or a specific key (range). For example, in the [data corruption example](#backup-failure-data-corruption-in-vv) below, this technique is used to confirm a key (and a backup mutation) is modified (committed).

To enable this, change `MUTATION_TRACKING_ENABLED` to `1` and in `MutationTracking.h` and modify `MutationTracking.cpp` with the version or key (range). Then look for `MutationTracking` in trace events.

### Add More Trace Events

Adding trace events if better than `std::cout`, for additional information of simulation time and role. The trace log is also easier for repeated search/grep operations.

### `fdbdecode` for Parsing Backup Mutation Logs

Sometimes we need to know mutations in the backup, then `fdbdecode` becomes handy.

The following is an example of using this tool. Note the mutation log starts at version `MinLogBeginVersion` and ends at `MaxLogEndVersion`. If the target mutation is within this range, then the tool should find it.

```
./cbuild_output/bin/fdbdecode -r file:///root/simfdb/backups/backup-1970-01-01-00-01-48.793374/ 
Params: ContainerURL: file:///root/simfdb/backups/backup-1970-01-01-00-01-48.793374/, FileFilter: , list_only: false

URL: file:///root/simfdb/backups/backup-1970-01-01-00-01-48.793374/
Restorable: true
Partitioned logs: false
Snapshot:  startVersion=299866656 (maxLogEnd -0.00 days)  endVersion=301988136 (maxLogEnd -0.00 days)  totalBytes=10647884  restorable=true  expiredPct=0.00
SnapshotBytes: 10647884
MinLogBeginVersion:      298765213 (maxLogEnd -0.00 days)
ContiguousLogEndVersion: 338765213 (maxLogEnd -0.00 days)
MaxLogEndVersion:        338765213 (maxLogEnd -0.00 days)
MinRestorableVersion:    301988136 (maxLogEnd -0.00 days)
MaxRestorableVersion:    338765212 (maxLogEnd -0.00 days)

Relevant files are:  2 log files
beginVersion:298765213 endVersion:318765213 blockSize:1048576 filename:logs/0000/0000/log,298765213,318765213,e0f3e48993e59f5d28b677c352640d30,1048576 fileSize:24159023 tagId: (None)
beginVersion:318765213 endVersion:338765213 blockSize:1048576 filename:logs/0000/0000/log,318765213,338765213,c0b471ad226e5ff4f95a85cd04aa823e,1048576 fileSize:2441829 tagId: (None)

304663277 code: ClearRange param1: 0000000000j param2: 0000000000nrhvkfdmjstonitcacfetcxklqxzjdxmwlqkvcoyyruvbzrvjnshatxzbu
... (elided)
```
Note each mutations is printed with their commit versions, followed by the actual mutation data.

### Gocha's

`BinaryReader` returned objects share the `Arena` created insider the `BinaryReader` object, which means the lifetime of the returned objects can't exceed the `BinaryReader` object. Be careful about memory corruption issues if the `BinaryReader` object goes out of scope.


## Test Workloads

### `ApiCorrectness.actor.cpp`
### `ApiWorkload.actor.cpp`
### `AsyncFileCorrectness.actor.cpp`
### `AsyncFileRead.actor.cpp`
### `AsyncFileWrite.actor.cpp`
### `AtomicOps.actor.cpp`

Atomic operations.

### `AtomicOpsApiCorrectness.actor.cpp`
### `AtomicRestore.actor.cpp`
### `AtomicSwitchover.actor.cpp`
### `BackgroundSelectors.actor.cpp`

### `BackupAndParallelRestoreCorrectness.actor.cpp`

Backup the database and use FastRestore to restore cluster data.

### `BackupCorrectness.actor.cpp`

Backup the database and restore the cluster data.

### `BackupToBlob.actor.cpp`
### `BackupToDBAbort.actor.cpp`
### `BackupToDBCorrectness.actor.cpp`
### `BackupToDBUpgrade.actor.cpp`
### `BulkLoad.actor.cpp`
### `Cache.actor.cpp`
### `ChangeConfig.actor.cpp`
### `ClientTransactionProfileCorrectness.actor.cpp`
### `CommitBugCheck.actor.cpp`
### `ConfigureDatabase.actor.cpp`
### `ConflictRange.actor.cpp`
### `ConsistencyCheck.actor.cpp`
### `CpuProfiler.actor.cpp`

### Cycle test (`Cycle.actor.cpp`): failing with error "Cycle got longer/shorter"

This means there is data corruption in the DB. The cycle test has a loop: e.g., `a->b->c->...->a`, and the test random choose 5 nodes and switch their pointers, but keep the loop structure. In the end of the test, check the number of nodes remains the same.

### `DDBalance.actor.cpp`
### `DDMetrics.actor.cpp`
### `DDMetricsExclude.actor.cpp`
### `DataDistributionMetrics.actor.cpp`
### `DifferentClustersSameRV.actor.cpp`
### `DiskDurability.actor.cpp`
### `DiskDurabilityTest.actor.cpp`
### `Downgrade.actor.cpp`
### `DummyWorkload.actor.cpp`
### `ExternalWorkload.actor.cpp`
### `FastTriggeredWatches.actor.cpp`
### `FileSystem.actor.cpp`
### `FuzzApiCorrectness.actor.cpp`
### `GetRangeStream.actor.cpp`
### `HealthMetricsApi.actor.cpp`
### `Increment.actor.cpp`
### `IncrementalBackup.actor.cpp`
### `IndexScan.actor.cpp`
### `Inventory.actor.cpp`
### `KVStoreTest.actor.cpp`
### `KillRegion.actor.cpp`
### `LocalRatekeeper.actor.cpp`
### `LockDatabase.actor.cpp`
### `LockDatabaseFrequently.actor.cpp`
### `LogMetrics.actor.cpp`
### `LowLatency.actor.cpp`
### `MachineAttrition.actor.cpp`
### `Mako.actor.cpp`
### `MemoryLifetime.actor.cpp`
### `MetricLogging.actor.cpp`
### `ParallelRestore.actor.cpp`
### `Performance.actor.cpp`
### `Ping.actor.cpp`
### `PopulateTPCC.actor.cpp`
### `ProtocolVersion.actor.cpp`
### `PubSubMultiples.actor.cpp`
### `QueuePush.actor.cpp`
### `RYWDisable.actor.cpp`
### `RYWPerformance.actor.cpp`
### `RandomClogging.actor.cpp`
### `RandomMoveKeys.actor.cpp`
### `RandomSelector.actor.cpp`
### `ReadAfterWrite.actor.cpp`
### `ReadHotDetection.actor.cpp`
### `ReadWrite.actor.cpp`
### `RemoveServersSafely.actor.cpp`
### `ReportConflictingKeys.actor.cpp`
### `RestoreBackup.actor.cpp`
### `RestoreFromBlob.actor.cpp`
### `Rollback.actor.cpp`
### `RyowCorrectness.actor.cpp`
### `SaveAndKill.actor.cpp`
### `SelectorCorrectness.actor.cpp`
### `Serializability.actor.cpp`
### `Sideband.actor.cpp`
### `SimpleAtomicAdd.actor.cpp`
### `SlowTaskWorkload.actor.cpp`
### `SnapTest.actor.cpp`
### `SpecialKeySpaceCorrectness.actor.cpp`
### `StatusWorkload.actor.cpp`
### `Storefront.actor.cpp`
### `StreamingRead.actor.cpp`
### `SubmitBackup.actor.cpp`
### `SuspendProcesses.actor.cpp`
### `TPCC.actor.cpp`
### `TagThrottleApi.actor.cpp`
### `TargetedKill.actor.cpp`
### `TaskBucketCorrectness.actor.cpp`
### `ThreadSafety.actor.cpp`
### `Throttling.actor.cpp`
### `Throughput.actor.cpp`
### `TimeKeeperCorrectness.actor.cpp`
### `TriggerRecovery.actor.cpp`
### `UDPWorkload.actor.cpp`
### `UnitPerf.actor.cpp`
### `UnitTests.actor.cpp`
### `Unreadable.actor.cpp`
### `VersionStamp.actor.cpp`
### `WatchAndWait.actor.cpp`
### `Watches.actor.cpp`
### `WatchesSameKeyCorrectness.actor.cpp`
### `WorkerErrors.actor.cpp`
### `WriteBandwidth.actor.cpp`
### `WriteDuringRead.actor.cpp`
### `WriteTagThrottling.actor.cpp`


## Sample Debug Sessions

### Backup failure (data corruption) in VV

* Branch: `version-vector-prototype`
* Commit: `44fe89333`
* Seed: `-r simulation --crash --logsize 1024MB -f ./foundationdb/tests/slow/ApiCorrectnessAtomicRestore.toml -s 600630827 -b off`

The test complains data corruption:
```
DB Range:
7: 0000000000lfp 713
8: 0000000000lfvnnyyhhbpwdgoackhmfmytftucedqhgaccfeczajfuvpkaqihjuwuieifpnwyitsstypdoiixxoilcxyzyrzjsofkelnnyjhavlnoxjewbmdwwlhvq 980

Memory Range:
7: 0000000000lfn 164
8: 0000000000lfp 713
```

So apparently key `0000000000lfn` is missing from DB.
Enabled mutation tracking for this key and found 5 clears at versions: 303674707  304036118  304488242  304663277  307827805

1 set at version: 314985785.

All these are within the backup files' range, but using `fdbdecode` didn't find the last set mutation.

Then I confirmed proxy added backup mutations with key `\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&amp;\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x00` to `\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&amp;\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x04`.
I also confirmed these backup mutations are persisted at storage servers with customized mutation tracking of the above keys.

Backup mutation is at:
```
125.538085 BackupM ID=0000000000000000 Key=\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x00
125.538085 BackupM ID=0000000000000000 Key=\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x01
125.538085 BackupM ID=0000000000000000 Key=\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x02
125.538085 BackupM ID=0000000000000000 Key=\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x03
125.538085 BackupM ID=0000000000000000 Key=\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x04
```
These mutations appear in `TLogCommitMessages` that have tags `0:0 0:9`
Then at `MutationTracking ID=a2b4b46f9d9a406c Label=BackupM At=fetchKeysFinalCommitInject Version=315120917 Tag=0:9`

SS applied the mutation:
```
Time="125.542238" DateTime="2021-10-22T03:50:50Z" Type="MutationTracking" Machine="2.0.1.3:1" ID="a4b37511d365cb0e" Label="BackupM" At="applyMutation" Version="314985785" Mutation="code: SetValue param1: \xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x00 param2: \x01\x00\x01b\xb0
\x00..." ShardBegin="\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&]\x00\x00\x00\x00\x12J\xf8H\x00\x00\x00\x0f" ShardEnd="\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x8d\x00\x00\x00\x00\x12b|v\x00\x00\x00\x16"

ID=a4b37511d365cb0e Label=BackupM At=applyMutation Version=314985785
```

**Backup process**
`BackupLogRangeTaskFunc::_execute`, which divides the range into smaller ones, each calls `readCommitted()`.
Read range:
```
\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xb7\x42\x80
\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6\x84\xc0
```
Version 314000000 to 315000000

Key is missing from range read above:
`\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xc6\x4d\x39\x00\x00\x00\x00`

The last key read is smaller than the missing key:
```
Time="129.662813" DateTime="2021-10-22T03:50:52Z" Type="TransactionDebug" ID="0000000000000001" Location="storageserver.getKeyValues.AfterReadRange"
...
129.664422 RCD ID=0000000000000000 Key=\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xbfp\x8e\x00\x00\x00\x1b Idx=5
Time="129.664422" DateTime="2021-10-22T03:50:52Z" Type="TransactionDebug" ID="0000000000000001" Location="NativeAPI.getRange.After"
```

SS reads at `314536078 < 314985785 -- the applied version < 318803044`
```
ReqSS="[{0:0,314536078} maxversion: 314536078] calculates: CommitVersion="314536078"
Time="129.483760" DateTime="2021-10-22T05:34:56Z" Type="GetRangeInfo" Machine="2.0.1.3:1" ID="a4b37511d365cb0e" Begin="\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xb7B\x80" End="\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&\x80\x00\x00\x00\x00\x12\xba\xd6" Version="314536078" ReqVersion="318803044" More="1" SizeOf="9"
```

The problem is apparent, the range read is not returning the correct data. After adding some trace events,
the problem was identified at `getKeyValuesQ()` at SS, specifically these two lines:
```
		Version commitVersion = getLatestCommitVersion(req.ssLatestCommitVersions, data->tag);
		state Version version = wait(waitForVersion(data, commitVersion, req.version, span.context));
```
In the test, `req.ssLatestCommitVersions="[{0:0,314536078} maxversion: 314536078]`  CommitVersion="314536078", and `req.version=318803044`
So the SS reads at `314536078 < 314985785 ( the applied mutation version at the SS) < 318803044 (read version)`. As a result, the mutation is not sent back to backup agent, causing mutations being missing from backup files.

The reason of the wrong VV is because proxy doesn't count backup mutations. See the fix is in [PR 5830](https://github.com/apple/foundationdb/pull/5830).