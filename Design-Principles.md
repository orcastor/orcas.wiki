1. meta & data be stored separately
- provider storage adapter that implementation can be change as you want

2. leveled storage by size
- small size stored into `rocksdb(default)`
- large size stored into individual files

3. designed as append-only
- for WORM scenario(write once read many)
- support low-erase-cycle devices
- ref local files without copy

4. compress inside by default
- support `snappy(default)`, `lzma`, `lz4`, `zip` and etc.

5. file deduplication
- same file stores meta only

6. support encryption