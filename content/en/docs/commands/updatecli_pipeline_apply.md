---
title: updatecli pipeline apply
description: Documentation for the command `updatecli pipeline apply`
lead: Documentation for the command `updatecli pipeline apply`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli pipeline apply

apply checks if an update is needed then apply the changes

```
updatecli pipeline apply NAME[:TAG|@DIGEST] [flags]
```

### Options

```
      --clean[=true|false]                   Remove updatecli working directory like '--clean=true'
      --clean-git-branches[=true|false]      Remove updatecli working git branches like '--clean-git-branches=true'
      --commit[=true|false]                  Record changes to the repository, '--commit=false' (default true)
  -c, --config stringArray                   Sets config file or directory. By default, Updatecli looks for a file named 'updatecli.yaml' or a directory named 'updatecli.d'
      --disable-changelog[=true|false]       Disable changelog retrieval to avoid unnecessary requests (env: UPDATECLI_DISABLE_CHANGELOG)
      --disable-tls[=true|false]             Disable TLS verification like '--disable-tls=true'
      --disable-udash-report[=true|false]    Disable publishing pipeline reports to Udash
      --existing-only[=true|false]           Skip targets when pipeline has no existing remote branch '--existing-only=true'
      --export-report-to-yaml[=true|false]   Export pipeline reports to YAML files
  -h, --help[=true|false]                    help for apply
      --labels stringArray                   Filter pipelines to apply by their labels, accepted as a comma separated list (key:value)
      --pipeline-ids stringArray             Filter pipelines to apply by their IDs, accepted as a comma separated list
      --push[=true|false]                    Update remote refs '--push=false' (default true)
      --relative-paths string                What the relative paths of a manifest resolve against: "workingdirectory" or "manifest" (env: UPDATECLI_RELATIVE_PATHS) (default "workingdirectory")
      --secrets stringArray                  Sets Sops secrets file uses for templating
      --udash-api-url string                 Udash API URL selecting which service stored by udash login receives pipeline reports
      --validate-schema[=true|false]         Report manifest keys not matching the Updatecli schema as warnings (env: UPDATECLI_VALIDATE_SCHEMA)
  -v, --values stringArray                   Sets values file uses for templating
  -i, --values-inline stringArray            Sets inline values uses for templating, accepted valid json/yaml string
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

