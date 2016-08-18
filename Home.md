Advanced usage.

```python
import quicklauncher as ql

# show menu
ql.show()

# repository dialog
ql.select_repo()

# ... or go deeper using the API
ql.get_repo()
ql.set_repo(repository_path)

ql.get_scripts()  # {script_name: script_fullpath, ...}
ql.list_scripts() # [script_name, ...]
ql.run_script(script_name)

ql.get_commands()  # {cmd_name: cmd_object, ...}
ql.list_commands() # [cmd_name, ...]
ql.run_cmd(cmd_name)
```