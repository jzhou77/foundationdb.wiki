commit 402b463a2 and earlier at fe0c137

## ConsistencyCheck timeout

-r simulation --crash --logsize 1024MB -f ./foundationdb/tests/rare/SwizzledLargeApiCorrectness.toml -s 220943799 -b on

In `repairDeadDatacenter()`, the first ChangeConfig finished. But the recovery only reached "accepting_commits" 11, and didn't reach the `RecoveryState::STORAGE_RECOVERED` state. Thus blocking `waitForQuietDatabase()` from completing.



## ConsistencyCheck timeout

-r simulation --crash --logsize 1024MB -f ./foundationdb/tests/fast/KillRegionCycle.toml -s 343565765 -b on

The workload kills the primary region, and DB starts with `usable_regions:1` on the originally remote region. The test timeout because QuietDatabase tries to getMaxStorageServerQueueSize from SS in the killed region
The machine was killed and thus QuietDatabase can't reach the Worker 2.0.1.1:1.

```
517.016568 KillMachineProcess ID=0000000000000000 KillType=0 Process=name: Server address: 2.0.1.1:1 zone: ee2ab9a490f3c19bbe10203fe03c0e66 datahall: 0 class: storage excluded: 0 cleared: 0 StartingClass=storage Failed=0 Excluded=0 Cleared=0 Rebooting=0 TS 
517.016568 FailMachine ID=0000000000000000 Name=Server Address=2.0.1.1:1 ZoneId=ee2ab9a490f3c19bbe10203fe03c0e66 Process=name: Server address: 2.0.1.1:1 zone: ee2ab9a490f3c19bbe10203fe03c0e66 datahall: 0 class: storage excluded: 0 cleared: 0 Rebooting=0 Protected=0 Backtrace=addr2line -e fdbserver.debug -p -C -f -i 0x32f1ab9 0x31d2683 0x31a54b3 0x31a7a06 0x25d4608 0x25d694a 0x1035748 0x31d0936 0x31d0774 0x31d03f4 0x31d07c2 0x31d0e8c 0x1035748 0x32a0c16 0x3290fad 0x31a1ddf 0x188d495 0x7f8f6bdfe555 TS 

543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=2.3.1.1:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=2.1.1.0:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=2.5.1.1:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=2.5.1.0:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=3.4.3.1:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=3.4.3.6:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=3.4.3.4:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=3.4.3.2:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=3.4.3.5:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=2.4.1.1:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=2.1.1.1:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=2.3.1.0:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=3.4.3.3:1 TS 
543.357291 QuietDatabaseWorker ID=0000000000000000 Addr=3.4.3.7:1 TS 
543.357291 QuietDatabaseFailure ID=0000000000000000 Reason=Could not find worker for storage server SS=c70f451fa0d30ea4 TS 
543.357291 QuietDatabaseConsistencyCheckStartError ID=0000000000000000 Error=attribute_not_found ErrorDescription=Attribute not found ErrorCode=2014 TS 
543.357291 QuietDatabaseConsistencyCheckStartRetry ID=0000000000000000 Error=attribute_not_found ErrorDescription=Attribute not found ErrorCode=2014 NotReady0=storageQueueSize TS 
...
20533.496186 QuietDatabaseFailure ID=0000000000000000 Reason=Could not find worker for storage server SS=c70f451fa0d30ea4 TS 
20533.496186 QuietDatabaseConsistencyCheckStartError ID=0000000000000000 Error=attribute_not_found ErrorDescription=Attribute not found ErrorCode=2014 TS 
20533.496186 QuietDatabaseConsistencyCheckStartRetry ID=0000000000000000 Error=attribute_not_found ErrorDescription=Attribute not found ErrorCode=2014 NotReady0=storageQueueSize TS 
```

11.999627 Role ID=c70f451fa0d30ea4  Machine="2.0.1.1:1" As=StorageServer Transition=Begin Origination=Recruited OnWorker=172fee3d8abd0df9 IsTSS=0 StorageEngine=ssd-2 SS  

514.274568 Last `StorageMetrics` event.

```
504.148461 2.0.1.0:1 ID=9c32fad3248da583 12 all_logs_recruited 
521.035861 2.1.1.0:1 ID=5f4ac01671b8c109 0 reading_coordinated_state 
521.036061 2.1.1.0:1 ID=5f4ac01671b8c109 1 locking_coordinated_state  TLogs=2 ActiveGenerations=4 MyRecoveryCount=16 ForceRecovery=0
526.006188 2.1.1.0:1 ID=282524297a0788b3 0 reading_coordinated_state 
526.006388 2.1.1.0:1 ID=282524297a0788b3 1 locking_coordinated_state  TLogs=2 ActiveGenerations=4 MyRecoveryCount=17 ForceRecovery=1
526.013814 2.1.1.0:1 ID=282524297a0788b3 3 reading_transaction_system_state 
526.020392 2.1.1.0:1 ID=282524297a0788b3 7 recruiting_transaction_servers  Conf={"backup_worker_enabled":0,"log_spill":2,"log_version":7,"logs":3,"perpetual_storage_wiggle":0,"perpetual_storage_wiggle_locality":"data_hall:3","redundancy_mode":"single","regions":[{"datacenters":[{"id":"1","priority":1},{"id":"3","priority":1,"satellite":1,"satellite_logs":4},{"id":"5","priority":1,"satellite":1,"satellite_logs":6}]},{"datacenters":[{"id":"0","priority":-1},{"id":"2","priority":1,"satellite":1},{"id":"4","priority":1,"satellite":1,"satellite_logs":3}],"satellite_logs":4}... RequiredCommitProxies=1 RequiredGrvProxies=1 RequiredResolvers=1
526.020392 2.1.1.0:1 ID=282524297a0788b3 8 initializing_transaction_servers  CommitProxies=2 GrvProxies=1 TLogs=2 Resolvers=1 SatelliteTLogs=0 OldLogRouters=1 StorageServers=0 BackupWorkers=0 PrimaryDcIds=1 RemoteDcIds=0
526.030265 2.1.1.0:1 ID=282524297a0788b3 9 recovery_transaction  PrimaryLocality=-1 DcId=1 ClusterId=a10b741ac53f2775
526.045199 2.1.1.0:1 ID=282524297a0788b3 10 writing_coordinated_state  TLogList=0: deee4e8847f592e9e9fe79123f4655c6, b4ff06e4416a12093266f19033babc0a 
526.045599 2.1.1.0:1 ID=282524297a0788b3 11 accepting_commits  StoreType=ssd-2 RecoveryDuration=0.0394102
526.098814 2.1.1.0:1 ID=282524297a0788b3 12 all_logs_recruited 
535.051277 2.1.1.0:1 ID=282524297a0788b3 14 fully_recovered  FullyRecoveredAtVersion=-1 ClusterId=a10b741ac53f2775
```

FullyRecoveredAtVersion=-1 looks suspicious.


## Assertion failure at NativeAPI.actor.cpp Line=230

-r simulation --crash --logsize 1024MB -f ./foundationdb/tests/slow/DDBalanceAndRemoveStatus.toml -s 559021579 -b on

221.599731 2.0.1.1:1 ID=a4d6ee6aa90f08e7 11 accepting_commits  StoreType=ssd-redwood-1-experimental RecoveryDuration=1.20294
225.000635 2.0.1.1:1 ID=0f89a860f81fa1b7 0 reading_coordinated_state 
225.008237 2.0.1.1:1 ID=0f89a860f81fa1b7 1 locking_coordinated_state  TLogs=2 ActiveGenerations=9 MyRecoveryCount=27 ForceRecovery=0
225.019047 2.0.1.1:1 ID=0f89a860f81fa1b7 3 reading_transaction_system_state 
225.021363 2.0.1.1:1 ID=0f89a860f81fa1b7 7 recruiting_transaction_servers  Conf={"backup_worker_enabled":0,"commit_proxies":1,"grv_proxies":1,"log_routers":3,"log_spill":2,"log_version":7,"perpetual_storage_wiggle":0,"perpetual_storage_wiggle_locality":"0","proxies":2,"redundancy_mode":"double","regions":[{"datacenters":[{"id":"0","priority":2},{"id":"2","priority":1,"satellite":1},{"id":"4","priority":1,"satellite":1,"satellite_logs":3}],"satellite_redundancy_mode":"two_satellite_fast"},{"datacenters":[{"id":"1","priority":-1},{"id":"3","priority":1,"satellite":1},{"i... RequiredCommitProxies=1 RequiredGrvProxies=1 RequiredResolvers=1
225.021363 2.0.1.1:1 ID=0f89a860f81fa1b7 8 initializing_transaction_servers  CommitProxies=1 GrvProxies=1 TLogs=2 Resolvers=1 SatelliteTLogs=4 OldLogRouters=1 StorageServers=0 BackupWorkers=0 PrimaryDcIds=0 RemoteDcIds=1
225.042557 2.0.1.1:1 ID=0f89a860f81fa1b7 9 recovery_transaction  PrimaryLocality=0 DcId=0 ClusterId=d7a1d81209da25ee
225.052305 2.0.1.1:1 ID=0f89a860f81fa1b7 10 writing_coordinated_state  TLogList=0: f0912f5214e38a75b85fa6f39439504c, 1469451238ecb02065b9131ea6a9b902 1: 0b4a2c239c25017be45dbfafed43f415, 7b52f2ba69d8dcd5adbcbd5f43bcab84, de5d10bf205dd1fea64a6fcf9ba87587, 1a63ea4f046628cc77834153816645c6 
225.062368 2.0.1.1:1 ID=0f89a860f81fa1b7 11 accepting_commits  StoreType=ssd-redwood-1-experimental RecoveryDuration=0.0617324

225.062368 MasterRecoveryCommit ID=0f89a860f81fa1b7 TLogs=0: f0912f5214e38a75b85fa6f39439504c, 1469451238ecb02065b9131ea6a9b902 1: 0b4a2c239c25017be45dbfafed43f415, 7b52f2b69d8dcd5adbcbd5f43bcab84, de5d10bf205dd1fea64a6fcf9ba87587, 1a63ea4f046628cc77834153816645c6  RecoveryCount=27 RecoveryTransactionVersion=1010030061 CC,CP,RV,SS,TL 

225.105047 SSPrivateMutation ID=4566b55785b9a4c2 Mutation=code: SetValue param1: \xff\xff/globals/lastEpochEnd param2: \xed\xf4=6\x00\x00\x00\x00 Version=1010030061 CC,CP,R,SS,TL 
225.105047 SSPrivateMutation ID=4566b55785b9a4c2 Mutation=code: SetValue param1: \xff\xff/globals/primaryLocality param2: \x00 Version=1010030061 CC,CP,RV,SS,TL 
1,010,030,061

226.326914 GetLatestCommitVersions ID=0000000000000000 ReadVersion=906655772 Version vector=[{0:0,906651408}{0:1,906651408}{1:0,906651408}{1:1,906651408} maxversion: 906651408] TS
906,655,772  906,651,408

GRV read version 906,655,772 < RecoveryTransactionVersion=1,010,030,061
GRV 7d9676587c594617 is the old one:

221.467340 GrvProxyServerCore ID=7d9676587c594617 MasterId=a4d6ee6aa90f08e7 MasterLifetime=d73b001c36134fe9#1 RecoveryCount=24 CD,DD,GP,MS,RK,SS,TL 
225.013383 RoleRemove ID=0000000000000000 Address=2.0.1.0:1 Role=GrvProxyServer NumRoles=9 Value=0 Result=Removed Role CD,DD,GP,LR,MS,RK,SS,TL 

221.645999 VVGrv ID=7d9676587c594617 Delta=[{0:0,906651408}{0:1,906651408}{1:0,906651408}{1:1,906651408} maxversion: 906651408] ReqMaxVersion=906600958 CD,DD,GP,LR,MS,RK,SS,TL 
221.667009 VVGrv ID=7d9676587c594617 Delta=[{0:0,906651408}{0:1,906651408}{1:0,906651408}{1:1,906651408} maxversion: 906651408] ReqMaxVersion=906600958 CD,DD,GP,LR,MS,RK,SS,TL

225.052305 BWToCore ID=0000000000000000 Epoch=25 TotalTags=2 BeginVersion=805618443 EndVersion=909995022 CC,CP,RV,SS,TL 

New GRV:
225.022051 GrvProxyServerCore ID=51a0eb458dcf5bf1 MasterId=0f89a860f81fa1b7 MasterLifetime=d73b001c36134fe9#2 RecoveryCount=26 CD,DD,GP,MS,RK,SS,TL 


Many txn started, some get ReadVersion1, some get ReadVersion2.
Recovery happened.
GRV proxy change detected and version cache is cleared.
Old GRV respond with ReadVersion1, version cache is updated to ReadVersion1.
A txn starts reading with ReadVersion2, triggering the assertion.

