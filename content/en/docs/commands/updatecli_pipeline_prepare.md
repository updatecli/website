---
title: updatecli pipeline prepare
description: Documentation for the command `updatecli pipeline prepare`
lead: Documentation for the command `updatecli pipeline prepare`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli pipeline prepare

prepare run tasks needed for a run like `git clone`

```
updatecli pipeline prepare NAME[:TAG|@DIGEST] [flags]
```

### Options

```
      --clean[=true|false]          Remove updatecli working directory like '--clean=true
  -c, --config stringArray          Sets config file or directory. By default, Updatecli looks for a file named 'updatecli.yaml' or a directory named 'updatecli.d'
      --disable-tls[=true|false]    Disable TLS verification like '--disable-tls=true'
  -h, --help[=true|false]           help for prepare
      --labels stringArray          Filter pipelines to apply by their labels, accepted as a comma separated list (key:value)
      --pipeline-ids stringArray    Filter pipelines to apply by their pipeline IDs, accepted a comma separated list
      --relative-paths string       What the relative paths of a manifest resolve against: "workingdirectory" or "manifest" (env: UPDATECLI_RELATIVE_PATHS) (default "workingdirectory")
      --secrets stringArray         Sets Sops secrets file uses for templating
  -v, --values stringArray          Sets values file uses for templating
  -i, --values-inline stringArray   Sets inline values uses for templating, accepted valid json/yaml string
```

### Options inherited from parent commands

```
      --debug[=true|false]                   Debug Output
      --disable-version-check[=true|false]   Disable version check (env: UPDATECLI_DISABLE_VERSION_CHECK)
      --experimental[=true|false]            Enable Experimental mode
      --unique-tmp-dir[=true|false]          Use a unique temporary directory to allow running multiple Updatecli instances in parallel
```

### SEE ALSO

* [updatecli pipeline](/docs/commands/updatecli_pipeline)	 - pipeline executes specific pipeline tasks such as diff or apply

