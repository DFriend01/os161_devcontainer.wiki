# Prerequisites

1. In my experience, at least 16GB of RAM is required to run the devcontainer without any issues on Windows and Mac. You might get away with using less
if you are running on native Linux since it seems to manage memory better when using Docker 🤷

2. Docker must be installed. The installation process looks different depending on the operating system:
    - Windows 11
        - [Install WSL and Ubuntu](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview)
        - [Install Docker Desktop](https://docs.docker.com/desktop/install/windows-install/)
    - MacOS
        - [Install Docker Desktop](https://docs.docker.com/desktop/install/mac-install/)
    - Linux
        - [Install Docker Engine](https://docs.docker.com/engine/install/)
        - [Manage Docker as a Non-Root User](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
        - [Configure to Start on Boot](https://docs.docker.com/engine/install/linux-postinstall/#configure-docker-to-start-on-boot) (Optional)

3. [VS Code must be installed](https://code.visualstudio.com/download) to take full advantage of all the devcontainer's features. Once VS Code
is installed, be sure to install the [Remote Development Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack).

![Screenshot 2024-05-03 010632](https://github.com/DFriend01/os161_devcontainer/assets/69879126/f261c9ad-5544-487b-a92f-e6e852650a19)

# Devcontainer Setup Steps

1. Ensure that the docker daemon is running. You can check that `docker --version` returns an error-free
output in the CLI. If you installed docker desktop for Windows or MacOS, starting it will start the
docker daemon.

2. Clone this repository:

```
git clone https://github.com/DFriend01/os161_devcontainer.git
```

> [!IMPORTANT]
> If you are in Windows WSL, make sure that the devcontainer is cloned within the WSL network! If you
> clone in the Windows partition, docker will not work as expected. You can tell if you are in the
> Windows partition if:
>
> - The path outputed by the command `pwd` starts with `/mnt/c` if you are using the Ubuntu terminal
> - The current directory starts with `C:` or `/c` if you are using the command prompt, git bash, or powershell
>
> It is recommended that you install [Windows Terminal](https://learn.microsoft.com/en-us/windows/terminal/install)
> and use the Ubuntu profile when working in WSL. Also make sure that the starting directory is your home directory
> `~`. If not, you will need to change the starting directory field for the Ubuntu profile to
> `//wsl.localhost/<DISTRO NAME>/home/<USERNAME>`.
> See the [windows terminal documentation](https://learn.microsoft.com/en-us/windows/terminal/customize-settings/profile-general#starting-directory).

3. Clone your OS161 source code into the devcontainer:

```
cd os161_devcontainer/os161
git clone <REPO URL> src
```

If you do not have a GitHub repository for OS161, follow the instructions [here](https://people.ece.ubc.ca/~os161/os161-site/git-use.html)
to set up your own repository.

> [!IMPORTANT]
> Your os161 code must be contained inside `os161_devcontainer/os161/src`. Otherwise, you may get unexpected
> results when attempting to build.

4. Start VS Code with the `os161_devcontainer` as the project directory:

```
cd ..
code .
```

5. VS Code should prompt you to reopen in the devcontainer. Accept the prompt.

![Screenshot 2024-05-03 012924](https://github.com/DFriend01/os161_devcontainer/assets/69879126/b33e10c3-3106-4407-bdf7-23fd49db2879)

If VS Code does not prompt anything, then open the VS Code command palette with `ctrl + shift + p` (you should see the `>` character) then
search for `Dev Containers: Rebuild and Reopen in Container` and select that option.

![Screenshot 2024-05-03 013433](https://github.com/DFriend01/os161_devcontainer/assets/69879126/b5e37075-8a4b-43ad-88b7-c6dc755a80e2)

Wait for the devcontainer to finish building. Subsequent builds should be quicker due to layer caching.

> [!NOTE]
> If you experience the error "Missing GCLIB >= 2.28" (or something similar) when building the devcontainer, this is a result of a
> breaking change that was made in recent updates to VS Code. There was a GitHub issue related to this problem
> [here](https://github.com/microsoft/vscode/issues/203375). However, the easiest workaround is to downgrade to VS Code 1.85 and disable
> auto updates.

6. Open the `os161.code-workspace` file and click the "Open Workspace" button. You should see a purple border on your VS Code window.

![Screenshot 2024-05-03 015724](https://github.com/DFriend01/os161_devcontainer/assets/69879126/097edd24-7a9c-4a8f-8cc1-d4292a380ff4)

![Screenshot 2024-05-03 020037](https://github.com/DFriend01/os161_devcontainer/assets/69879126/097c1615-02af-49db-a392-696b65ba54fe)

This will provide access to VS Code settings and configurations
specific to the devcontainer. You can learn more about [VS Code Workspaces](https://code.visualstudio.com/docs/editor/workspaces) which are
an alternative to having a `.vscode` directory.

7. Build your kernel with `ctrl + shift + b` and selecting a kernel to configure (i.e. `DUMBVM`). You can also do it yourself by following the [instructions here](https://people.ece.ubc.ca/~os161/os161-site/build-os161.html).

> [!WARNING]
> Don't be surprised if you get some build errors on the first attempt. This devcontainer utilizes more modern linkers than were used
> during the development of the OS161 skeleton code. In my experience so far, resolving these errors is relatively trivial.

8. Open a new terminal `Terminal > New Terminal` and then run your kernel:

```
cd $WORKSPACE_DIR/os161/root
sys161 kernel
```