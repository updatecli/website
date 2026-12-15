---
title: updatecli manifest pull
description: Documentation for the command `updatecli manifest pull`
lead: Documentation for the command `updatecli manifest pull`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli manifest pull

pull manifest(s) from an OCI registry

```
updatecli manifest pull NAME[:TAG|@DIGEST] [flags]
```

### Options

```
      --disable-tls[=true|false]   Disable TLS verification like '--disable-tls=true'
  -h, --help[=true|false]          help for pull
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

