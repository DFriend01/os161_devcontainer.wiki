# OS161 Devcontainer Wiki
Welcome to the os161_devcontainer wiki!

Getting started? Check out the [setup instructions](https://github.com/DFriend01/os161_devcontainer/wiki/Setup).

## Features

Check out the VS Code documentation on [developing inside containers](https://code.visualstudio.com/docs/devcontainers/containers).
The devcontainer is able to take advantage of many VS Code configuration options, so feel free to play around with it yourself!

### Multi-root Workspace

[Multi-root workspaces](https://code.visualstudio.com/docs/editor/multi-root-workspaces) essentially
pin multiple root directories to the VS Code project while enabling workspace-specific configuration. Workspace configuration is handled by
[`os161.code-workspace`](https://github.com/DFriend01/os161_devcontainer/blob/main/os161.code-workspace).

### Intellisense and Syntax Highlighting

Intellisense is supported by utilizing [Clangd](https://clangd.llvm.org/) and [Bear](https://github.com/rizsotto/Bear). Syntax highlighting for
source and header files for C code, makefiles, and OS161 files (i.e. `sys161.conf`) are supported through various VS Code extensions, configured as part of the devcontainer.

### Task Automation

[Custom tasks](https://code.visualstudio.com/Docs/editor/tasks#_custom-tasks) and [launch configurations](https://code.visualstudio.com/docs/cpp/launch-json-reference) are leveraged to automate various tasks. Such tasks mainly consist of building, running, and debugging OS161. Check out
[`os161.code-workspace`](https://github.com/DFriend01/os161_devcontainer/blob/main/os161.code-workspace) to see what is available. OS161
can be built using the hotkey `ctrl + shift + b`.
