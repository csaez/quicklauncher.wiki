This module implements the core functionality of quicklauncher.

`Manager()`
-----------

    from quicklauncher.manager import Manager
    
    man = Manager()
    items = man.find("launcher")
    if len(items):
        man.execute(items[0])

### Manager.`data`
Gives read access to all the gathered by `scan()`. `data` implements a cache system to speedup calculations so we must access to the commands/scripts via this attribute and call `scan()` only to refresh the cache.

### Manager.`script_dir`
Gives read/write access to the directory where `scan()` looks for scripts, by default it's assigned to `HOME`/quicklauncher/scripts directory.

This value is internally stored on `HOME`/quicklauncher/preferences.json file.

> `HOME` = user's home directory.

### Manager.`limit`
Gives read/write access to the maximum number of items listed on quicklauncher menu.

This value is internally stored on `HOME`/quicklauncher/preferences.json file.

> `HOME` = user's home directory.

### Manager.`scan()`:
Scans softimage commands (without arguments or with default values) and the scripts located at `script_dir`.

### Manager.`find(word)`
Returns a `list` of keys containing `word`, it's used to filter out items on the menu.

### Manager.`execute(key)`
Look at the script/command associated to the key on `data` and execute it.