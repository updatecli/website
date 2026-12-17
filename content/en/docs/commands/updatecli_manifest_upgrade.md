---
title: updatecli manifest upgrade
description: Documentation for the command `updatecli manifest upgrade`
lead: Documentation for the command `updatecli manifest upgrade`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli manifest upgrade

upgrade executes manifest upgrade task

```
updatecli manifest upgrade [flags]
```

### Options

```
  -c, --config stringArray         Sets config file or directory. By default, Updatecli looks for a file named 'updatecli.yaml' or a directory named 'updatecli.d'
  -h, --help[=true|false]          help for upgrade
  -i, --in-place[=true|false]      Write updated Updatecli manifest back to the same file instead of stdout
      --labels stringArray         Filter pipelines to apply by their labels, accepted as a comma separated list (key:value)
      --pipeline-ids stringArray   Filter pipelines to apply by their IDs, accepted a comma separated list
```

### Options inherited from parent commands

```
      --debug[=true|false]                   Debug Output
      --disable-version-check[=true|false]   Disable version check (env: UPDATECLI_DISABLE_VERSION_CHECK)
      --experimental[=true|false]            Enable Experimental mode
      --unique-tmp-dir[=true|false]          Use a unique temporary directory to allow running multiple Updatecli instances in parallel
```

### SEE ALSO

* [updatecli manifest](/docs/commands/updatecli_manifest)	 - manifest executes specific manifest task such as upgrade

