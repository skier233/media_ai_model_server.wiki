> [!IMPORTANT]
> The MacOS-Support is currently on Beta-Status and not well tested. Please report any issues here on GitHub or on Discord!
>


1. Download the newest release from the [releases tab](https://github.com/skier233/nsfw_ai_model_server/releases) in this GitHub repository.

1. Unzip the contents of the release and place them where you want to run the server from.

1. Download any models you want to use from the [models page](https://github.com/skier233/nsfw_ai_model_server/wiki/AI-Models) and unzip and copy the contents (the config and models folders) into the AI Server folder created in the previous step.

1. Install Conda by running `source ./install/install-conda-mac.sh`

1. Run `source ./install/install-mac.sh`

1. [Download and install an AI model](https://github.com/skier233/nsfw_ai_model_server/wiki/AI-Models) and then ,to switch which AI models are currently active, run (windows) .\select_models.ps1 or (linux) ./select_models.sh.
   
1. (If using a patreon exclusive model) On the first time running the server, it will open a browser window to login with patreon to get your license.

1. Proceed with [installing the stash plugin](https://github.com/skier233/nsfw_ai_model_server/wiki/Stash-Plugin-Guide), or you can run the example client from the `example_client` folder.

1. To start the server again in the future, use `source ./start.sh`
## Updating Instructions

To update from a previous version run `source ./install/update.sh --mac`
