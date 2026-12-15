---
title: updatecli compose
description: Documentation for the command `updatecli compose`
lead: Documentation for the command `updatecli compose`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli compose

compose executes specific Updatecli compose tasks such as diff or apply

### Options

```
  -h, --help[=true|false]   help for compose
```

### Options inherited from parent commands

```
      --debug[=true|false]                   Debug Output
      --disable-version-check[=true|false]   Disable version check (env: UPDATECLI_DISABLE_VERSION_CHECK)
      --experimental[=true|false]            Enable Experimental mode
      --unique-tmp-dir[=true|false]          Use a unique temporary directory to allow running multiple Updatecli instances in parallel
```

### SEE ALSO

* [updatecli](/docs/commands/updatecli)	 - Updatecli is a declarative dependency manager command line tool
* [updatecli compose apply](/docs/commands/updatecli_compose_apply)	 - apply checks and apply changes defined by the compose file
* [updatecli compose diff](/docs/commands/updatecli_compose_diff)	 - diff show changes defined by the compose file
* [updatecli compose show](/docs/commands/updatecli_compose_show)	 - show manifest(s) defined by the compose file that should be executed
* [updatecli compose validate](/docs/commands/updatecli_compose_validate)	 - validate a compose file and the manifests of its policies

