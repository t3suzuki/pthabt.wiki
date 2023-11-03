
* build argobots
* python run.py (for RocksDB)
  * MYFS_SUPERBLOCK_PATH : superblock path for my filesystem
  * db_path : the location of database file
  * drive_ids : PCIe drives (enabled uio drivers beforehand)
  * MYLIB_PATH : path for this library (compiled in run.py script)
  * n_core : number of usable CPU cores (enabled/disabled by chcpu command within this script)
  * n_th : total number of user-level threads (total, not per CPU core)
  * versions
     * "native" : normal unmodified version
     * "abt" : argobots + hooked systemcall version
     * "pthpth" : pthread + hooked systemcall version
  * default RocksDB parameters
     * key = 32B
     * value = 512B
     * N item = 400M (about 220GB in total)
     * duration : 240s
  * run "set" once. it takes about 2 hours.
