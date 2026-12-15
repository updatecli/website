---
title: updatecli compose apply
description: Documentation for the command `updatecli compose apply`
lead: Documentation for the command `updatecli compose apply`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli compose apply

apply checks and apply changes defined by the compose file

```
updatecli compose apply [flags]
```

### Options

```
      --clean[=true|false]                   Remove updatecli working directory like '--clean=true'
      --clean-git-branches[=true|false]      Remove git branches created by updatecli like '--clean-git-branches=true'
      --commit[=true|false]                  Record changes to the repository, '--commit=false' (default true)
      --disable-changelog[=true|false]       Disable changelog retrieval to avoid unnecessary requests (env: UPDATECLI_DISABLE_CHANGELOG)
      --disable-tls[=true|false]             Disable TLS verification like '--disable-tls=true'
      --disable-udash-report[=true|false]    Disable publishing pipeline reports to Udash
      --existing-only[=true|false]           Skip targets when pipeline has no existing remote branch '--existing-only=true'
      --export-report-to-yaml[=true|false]   Export pipeline reports to YAML files
  -f, --file string                          Define the update-compose file (default "updatecli-compose.yaml")
  -h, --help[=true|false]                    help for apply
      --ignored-policy-ids stringArray       Filter policies to ignore by their policy IDs, accepted as a comma separated list
      --labels stringArray                   Filter pipelines to apply by their labels, accepted as a comma separated list (key:value)
      --only-policy-ids stringArray          Filter policies to apply by their policy IDs, accepted as a comma separated list
      --pipeline-ids stringArray             Filter pipelines to apply by their pipeline IDs, accepted as a comma separated list
      --push[=true|false]                    Update remote refs '--push=false' (default true)
      --relative-paths string                What the relative paths of a manifest resolve against: "workingdirectory" or "manifest" (env: UPDATECLI_RELATIVE_PATHS) (default "workingdirectory")
      --udash-api-url string                 Udash API URL selecting which service stored by udash login receives pipeline reports
      --validate-schema[=true|false]         Report manifest keys not matching the Updatecli schema as warnings (env: UPDATECLI_VALIDATE_SCHEMA)
```

### Options inherited from parent commands

```
      --debug[=true|false]                   Debug Output
      --disable-version-check[=true|false]   Disable version check (env: UPDATECLI_DISABLE_VERSION_CHECK)
      --experimental[=true|false]            Enable Experimental mode
      --unique-tmp-dir[=true|false]          Use a unique temporary directory to allow running multiple Updatecli instances in parallel
```

### SEE ALSO

* [updatecli compose](/docs/commands/updatecli_compose)	 - compose executes specific Updatecli compose tasks such as diff or apply

