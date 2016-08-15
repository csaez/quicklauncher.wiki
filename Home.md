Advanced usage.

```python
import quicklauncher as ql

# show menu
ql.show()

# repository dialog
ql.select_repo()

# ... or go deeper using the API
ql.api.get_repo()
ql.api.set_repo(repository_path)

ql.api.get_scripts()  # {script_name: script_fullpath, ...}
ql.api.list_scripts() # [script_name, ...]
ql.api.run_script(script_name)

ql.api.get_commands()  # {cmd_name: cmd_object, ...}
ql.api.list_commands() # [cmd_name, ...]
ql.api.run_cmd(cmd_name)
```