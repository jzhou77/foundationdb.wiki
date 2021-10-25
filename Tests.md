## Debugging Techniques

### `debugTransaction`

This is useful to track how a transaction is processed from client, i.e., NativeAPI, to server processes (e.g., proxy, tlog, and storage servers).

By calling `tr.debugTransaction(UID debugID)`, both reads and commits of the transaction will be logged. Just searching for the `debugID` in the log, and note this ID is attached to other IDs during the processing. 

Note: adding this can change random seed and you may not reproduce the problem.


### `DEBUG_MUTATION`

This is useful to tracking mutations of a specific version or a specific key (range). For example, in the [data corruption example](#backup-failure-data-corruption-in-vv) below, this technique is used to confirm a key (and a backup mutation) is modified (committed).

To enable this, change `MUTATION_TRACKING_ENABLED` to `1` and in `MutationTracking.h` and modify `MutationTracking.cpp` with the version or key (range). Then look for `MutationTracking` in trace events.

### Add More Trace Events

Adding trace events if better than `std::cout`, for additional information of simulation time and role. The trace log is also easier for repeated search/grep operations.

## Test Workloads

### `ApiCorrectness.actor.cpp`
### `ApiWorkload.actor.cpp`
### `AsyncFileCorrectness.actor.cpp`
### `AsyncFileRead.actor.cpp`
### `AsyncFileWrite.actor.cpp`
### `AtomicOps.actor.cpp`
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
Enabled mutation tracking and found 5 clears at versions: 303674707  304036118  304488242  304663277  307827805

1 set at version: 314985785.

All these are within the backup files' range, but using `fdbdecode` didn't find the last set mutation.

Then I confirmed proxy added backup mutations with key `\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&amp;\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x00` to `\xff\x02/blog/S{\xf3\xa6a5v\xa3VB\xd8Wn\xf8f&amp;\x80\x00\x00\x00\x00\x12\xc6M9\x00\x00\x00\x04`.
I also confirmed these backup mutations are persisted at storage servers.

The problem is apparent, the range read is not returning the correct data. After adding some trace events,
the problem was identified at `getKeyValuesQ()` at SS, specifically these two lines:
```
		Version commitVersion = getLatestCommitVersion(req.ssLatestCommitVersions, data->tag);
		state Version version = wait(waitForVersion(data, commitVersion, req.version, span.context));
```
In the test, `req.ssLatestCommitVersions="[{0:0,314536078} maxversion: 314536078]`  CommitVersion="314536078", and `req.version=318803044`
So the SS reads at `314536078 < 314985785 ( the applied mutation version at the SS) < 318803044 (read version)`. As a result, the mutation is not sent back to backup agent, causing mutations being missing from backup files.

The reason of the wrong VV is because proxy doesn't count backup mutations. See the fix is in [PR 5830](https://github.com/apple/foundationdb/pull/5830).