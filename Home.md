Welcome to the OS161 Devcontainer wiki! The development of this repository began during my teaching assistantship at UBC for
the course CPEN 331 (Operating Systems).

The development of this repository has been inspired by [Sailbot Workspace](https://github.com/UBCSailbot/sailbot_workspace), which is a development
environment used by [UBC Sailbot](https://www.ubcsailbot.org/) to develop their software. Much of the configuration that the devcontainer employs
comes from the instructions from [OS161 at UBC](https://people.ece.ubc.ca/~os161/os161-site/index.html).

Check out the [setup instructions](https://github.com/DFriend01/os161_devcontainer/wiki/Setup) to get started.

# Overview

![os161_devcontainer_diagram](https://github.com/DFriend01/os161_devcontainer/assets/69879126/d6233387-f6f0-4dce-940c-0b638b75eaf0)
*Devcontainer architecture*

The devcontainer uses Ubuntu 22.04 as the base image. From there, additional dependencies
are installed as part of the docker image. Docker virtualizes the operating system, meaning
that when inside the devcontainer, it is almost like having the Ubuntu 22.04 distro installed
on your machine.

Docker containers by themselves are incapable of having persisting storage. Once a container is stopped,
the data inside is wiped. The devcontainer handles this issue by utilizing a [bind mount](https://docs.docker.com/storage/bind-mounts/).
The bind mount is mapped between the location of the `os161_devcontainer` clone on your host machine and the directory
specified by the environment variable `$WORKSPACE_DIR` inside the devcontainer (which is `/workspace` by default).
The changes made in the mounted directory are observed both in the local host and the devcontainer.

> [!WARNING]
> Any data that is not stored in `$WORKSPACE_DIR` or any of its subdirectories will be wiped out upon
> stopping the container. If you want to store data in another location inside the devcontainer,
> you will need to edit the `docker-compose.yml` file to add another volume and rebuild the container.
> Consult the [docker documentation](https://docs.docker.com/storage/volumes/#use-a-volume-with-docker-compose).


# Features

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
