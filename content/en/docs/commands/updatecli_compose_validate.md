---
title: updatecli compose validate
description: Documentation for the command `updatecli compose validate`
lead: Documentation for the command `updatecli compose validate`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli compose validate

validate a compose file and the manifests of its policies

### Synopsis

validate checks a compose file and every compose file it includes. Unknown keys and
missing files are errors. A missing name, an empty policy or a policy id used twice are
warnings, which fail the command only with '--strict'.

It then pulls the policies and validates their manifests like 'updatecli manifest validate'.
Use '--compose-only' to check the compose files alone, without registry access.

```
updatecli compose validate [flags]
```

### Options

```
      --compose-only[=true|false]         Validate the compose files only, without pulling policies or validating their manifests
      --disable-templating[=true|false]   Disable manifest templating
      --disable-tls[=true|false]          Disable TLS verification like '--disable-tls=true'
  -f, --file string                       Define the Updatecli compose file name (default "updatecli-compose.yaml")
  -h, --help[=true|false]                 help for validate
      --ignored-policy-ids stringArray    Filter policies to ignore by their policy IDs, accepted as a comma separated list
      --only-policy-ids stringArray       Filter policies to validate by their policy IDs, accepted as a comma separated list
      --relative-paths string             What the relative paths of a manifest resolve against: "workingdirectory" or "manifest" (env: UPDATECLI_RELATIVE_PATHS) (default "workingdirectory")
      --strict[=true|false]               Report warnings as errors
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

