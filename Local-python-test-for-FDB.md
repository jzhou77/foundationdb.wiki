## Spawn a cluster locally and run `fdbcli` to init it
../foundationdb/tests/loopback_cluster/run_cluster.sh ../cbuild_output/ 1 "../cbuild_output/bin/fdbcli -C loopback-cluster-1/fdb.cluster"

## Run `fdb_c_unit_tests`
/opt/rh/rh-python38/root/usr/bin/python3.8 "/root/src/foundationdb/tests/TestRunner/tmp_cluster.py" "--build-dir" "/root/build_output" "--" "/root/build_output/bin/fdb_c_unit_tests" "@CLUSTER_FILE@" "fdb"

## Local manual setup
/opt/rh/rh-python38/root/usr/local/lib64/python3.8/site-packages/

```
# pip install foundationdb==7.1.3

# cat fdb.cluster 
abc:def@127.0.0.1:4500

# mkdir -p /root/cluster/data/s1 /root/cluster/log/s1 /root/cluster/data/s2 /root/cluster/log/s2

# ./fdbserver -p auto:4500 -d /root/cluster/data/s1/ -L /root/cluster/log/s1/ &
# ./fdbserver -p auto:4501 -d /root/cluster/data/s2/ -L /root/cluster/log/s2/ &

FDB_NETWORK_OPTION_TRACE_ENABLE="." LD_LIBRARY_PATH=/root/cluster/ python client.py
```

pip install foundationdb==7.1.2

### Client.py
```
import fdb
import os
import random
fdb.api_version(710)
db = fdb.open()
counter = 0
for i in range(100):
    key = b"test_%d" % random.randrange(0, 100000000)
    val = b"value_%d" % random.randrange(0, 10000000)
    print("Writing: ", key, val, db)
    db[key] = val
    assert val == db[key]
```

### Create database
`fdbcli --exec "configure new ssd single"`

### Run client
`FDB_NETWORK_OPTION_TRACE_ENABLE="." LD_LIBRARY_PATH=/root/cluster/ python client.py`