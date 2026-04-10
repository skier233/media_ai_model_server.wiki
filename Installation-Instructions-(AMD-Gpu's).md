> [!IMPORTANT]
> The AMD-Support is currently on Beta-Status and not well tested. Please report any issues here on GitHub or on Discord!
>
> Not every AMD-Card is supported! Check the [AMD Compatibility Chart](https://rocm.docs.amd.com/projects/radeon/en/latest/docs/compatibility/wsl/wsl_compatibility.html)!

> [!WARNING]
> To use an AMD-GPU on Windows, you need WSL (Windows Subsystem for Linux).

> [!NOTE]
> The scripts are tested on Ubuntu 24.04 WSL.

1. If you use Windows, install WSL, the compatible drivers and the WSL usecase, as described in the [official WSL Documentation from AMD](https://rocm.docs.amd.com/projects/radeon/en/latest/docs/install/wsl/install-radeon.html).
1. Download the newest release from the [releases tab](https://github.com/skier233/nsfw_ai_model_server/releases) in this GitHub repository.

1. Unzip the contents of the release and place them where you want to run the server from.

1. Download any models you want to use from the [models page](https://github.com/skier233/nsfw_ai_model_server/wiki/AI-Models) and unzip and copy the contents (the config and models folders) into the AI Server folder created in the previous step. Then,to switch which AI models are currently active, run (windows) .\select_models.ps1 or (linux) ./select_models.sh.

1. Install Conda by running `source ./install/install-conda-linux.sh`

1. Run `source ./install/install-linux.sh --amd`

1. If you use WSL: Open a Powershell as Admin, and create a Proxy for the Port, where the server runs. This is only necessary, if stash does not run on the same PC as the AI Server. Use this Command: `netsh interface portproxy add v4tov4 listenport=<YourPort> listenaddress=0.0.0.0 connectport=<YourPort> connectaddress=(wsl hostname --distribution <YourDistro> -I)`. For Distribution, use "ubuntu" if you use the default. You can find more information [here](https://learn.microsoft.com/en-us/windows/wsl/networking).

1. (If using a patreon exclusive model) On the first time running the server, it will open a browser window to login with patreon to get your license. If there is no browser installed in your environment, it will give you a link to download a license. Save the license file to your models folder.

1. Proceed with [installing the stash plugin](https://github.com/skier233/nsfw_ai_model_server/wiki/Stash-Plugin-Guide), or you can run the example client from the `example_client` folder.

1. To start the server again in the future, use `source ./start.sh`
## Updating Instructions
To update from a previous version run (linux) `source ./install/update.sh --amd`