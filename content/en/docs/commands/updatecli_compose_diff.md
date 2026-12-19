---
title: updatecli compose diff
description: Documentation for the command `updatecli compose diff`
lead: Documentation for the command `updatecli compose diff`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli compose diff

diff show changes defined by the compose file

```
updatecli compose diff [flags]
```

### Options

```
      --clean[=true|false]                   Remove updatecli working directory like '--clean=true'
      --disable-changelog[=true|false]       Disable changelog retrieval to avoid unnecessary requests (env: UPDATECLI_DISABLE_CHANGELOG)
      --disable-tls[=true|false]             Disable TLS verification like '--disable-tls=true'
      --disable-udash-report[=true|false]    Disable publishing pipeline reports to Udash
      --export-report-to-yaml[=true|false]   Export pipeline reports to YAML files
  -f, --file string                          Define the Updatecli compose file name (default "updatecli-compose.yaml")
  -h, --help[=true|false]                    help for diff
      --ignored-policy-ids stringArray       Filter policies to ignore by their policy IDs, accepted as a comma separated list
      --labels stringArray                   Filter pipelines to apply by their labels, accepted as a comma separated list (key:value)
      --local-checkout[=true|false]          Every scm describing the git repository of the current directory, as one of its git remotes tells, reads its local checkout, uncommitted changes included, instead of a fresh clone. The branch is ignored. Other scms are cloned as usual. No report is published to Udash
      --only-policy-ids stringArray          Filter policies to apply by their policy IDs, accepted as a comma separated list
      --pipeline-ids stringArray             Filter pipelines to apply by their IDs, accepted a comma separated list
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

