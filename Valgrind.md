## Valgrind

`cmake -S ${HOME}/src/foundationdb -B ${HOME}/build_output -D USE_CCACHE=ON -D USE_WERROR=ON -D USE_VALGRIND=ON -D RocksDB_ROOT=/opt/rocksdb-6.27.3 -G Ninja && ninja -C ${HOME}/build_output -j 80 fdbserver`

`valgrind --track-origins=yes ./build_output/bin/fdbserver -r simulation --crash --logsize 1024MB -f ./foundationdb/tests/fast/ConfigureLocked.toml -s 93093841 -b on`

## ASAN

`cmake -S ${HOME}/src/foundationdb -B ${HOME}/asan_build_output -D USE_CCACHE=ON -D USE_WERROR=ON -D USE_ASAN=ON -D RocksDB_ROOT=/opt/rocksdb-6.27.3 -G Ninja && ninja -C ${HOME}/asan_build_output -j 80 fdbserver`

