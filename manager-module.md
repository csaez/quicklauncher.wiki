`Manager()`
-----------
This class implements the core methods of quicklauncher.

### Manager.`data`
Gives read access to all the gathered by `scan()`. `data` implements a cache system to speedup calculations so we must access to the commands/scripts via this attribute and call `scan()` only to refresh the cache.

### Manager.`script_dir`
Gives read/write access to the directory where `scan()` looks for scripts. By default is assigned to `HOME`/quicklauncher/scripts (where `HOME` is your OS user directory).

### Manager.`limit`
Gives read/write access to the maximum number of items listed on quicklauncher menu.

### Manager.`scan()`:
Scans softimage commands (without arguments or with default values) and the scripts located at `script_dir`.

### Manager.`find(word)`
Returns `data` keys than contain `word`, it's used to filter out items on the menu.

### Manager.execute(key)
Look at the script/command associated to the key on `data` and execute it.