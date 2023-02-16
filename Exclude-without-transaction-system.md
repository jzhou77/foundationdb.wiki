```
const KeyRangeRef configKeys("\xff/conf/"_sr, "\xff/conf0"_sr);

const KeyRangeRef excludedServersKeys("\xff/conf/excluded/"_sr, "\xff/conf/excluded0"_sr);

```

EmergencyTransactionMutation

Provisional master is started in parallel with recruitment (`recruitEverything()`). So if recruitment is stalled, the provisional master can accept configuration changes and perform a new recruitment.


Simulation starts DB with initial configuration https://github.com/jzhou77/foundationdb/blob/2983dfe860d8cd8cfb705c528a48d3c1256128a6/fdbserver/tester.actor.cpp#L1773
```
			wait(timeoutError(changeConfiguration(cx, testers, startingConfiguration), 2000.0));
```
This creates a new `ChangeConfig` workload, which perform the configuration change.


Normal `fdbcli`'s `exclude` command goes through management API to special key space: 
```
const KeyRangeRef excludedServersSpecialKeyRange("\xff\xff/management/excluded/"_sr,
                                                 "\xff\xff/management/excluded0"_sr);
```
