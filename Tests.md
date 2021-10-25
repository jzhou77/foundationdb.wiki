## Debugging Techniques

### `debugTransaction`

This is useful to track how a transaction is processed from client, i.e., NativeAPI, to server processes (e.g., proxy, tlog, and storage servers).

By calling `tr.debugTransaction(UID debugID)`, both reads and commits of the transaction will be logged. Just searching for the `debugID` in the log, and note this ID is attached to other IDs during the processing. 

Note: adding this can change random seed and you may not reproduce the problem.


### `DEBUG_MUTATION`

This is useful to tracking mutations of a specific version or a specific key (range). For example, in the data corruption example below, this technique is used to confirm a key (and a backup mutation) is modified (committed).

To enable this, change `MUTATION_TRACKING_ENABLED` to `1` and in `MutationTracking.h` and modify `MutationTracking.cpp` with the version or key (range). Then look for `MutationTracking` in trace events.

### Add More Trace Events

Adding trace events if better than `std::cout`, for additional information of simulation time and role. The trace log is also easier for repeated search/grep operations.

## Tests

### Cycle test (`Cycle.actor.cpp`): failing with error "Cycle got longer/shorter"

This means there is data corruption in the DB. The cycle test has a loop: e.g., `a->b->c->...->a`, and the test random choose 5 nodes and switch their pointers, but keep the loop structure. In the end of the test, check the number of nodes remains the same.

## Sample Debug Sessions

### Backup failure (data corruption) in VV

Branch: `version-vector-prototype`

Commit: `44fe89333`

Seed: `-r simulation --crash --logsize 1024MB -f ./foundationdb/tests/slow/ApiCorrectnessAtomicRestore.toml -s 600630827 -b off`

est complains data corruption:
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