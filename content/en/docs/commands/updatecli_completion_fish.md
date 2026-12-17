---
title: updatecli completion fish
description: Documentation for the command `updatecli completion fish`
lead: Documentation for the command `updatecli completion fish`
draft: false
images: []
menu:
  docs:
    parent: "commands"
weight: 130
toc: true
---

## updatecli completion fish

Generate the autocompletion script for fish

### Synopsis

Generate the autocompletion script for the fish shell.

To load completions in your current shell session:

	updatecli completion fish | source

To load completions for every new session, execute once:

	updatecli completion fish > ~/.config/fish/completions/updatecli.fish

You will need to start a new shell for this setup to take effect.


```
updatecli completion fish [flags]
```

### Options

```
  -h, --help[=true|false]              help for fish
      --no-descriptions[=true|false]   disable completion descriptions
```

### Options inherited from parent commands

```
      --debug[=true|false]                   Debug Output
      --disable-version-check[=true|false]   Disable version check (env: UPDATECLI_DISABLE_VERSION_CHECK)
      --experimental[=true|false]            Enable Experimental mode
      --unique-tmp-dir[=true|false]          Use a unique temporary directory to allow running multiple Updatecli instances in parallel
```

### SEE ALSO

* [updatecli completion](/docs/commands/updatecli_completion)	 - Generate the autocompletion script for the specified shell

