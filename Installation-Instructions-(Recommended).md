1. Download the newest release from the [releases tab](https://github.com/skier233/nsfw_ai_model_server/releases) in this GitHub repository.

1. Unzip the contents of the release and place them where you want to run the server from.

1. Download any models you want to use from the [models page](https://github.com/skier233/nsfw_ai_model_server/wiki/AI-Models) and unzip and copy the contents (the config and models folders) into the AI Server folder created in the previous step.

1. Install Conda by running (windows) `.\install\install-conda.ps1` or (linux) `source ./install/install-conda-linux.sh`

1. Run (windows) `.\install\install.ps1` or (linux) `source ./install/install-linux.sh`

1. [Download and install an AI model](https://github.com/skier233/nsfw_ai_model_server/wiki/AI-Models) and then ,to switch which AI models are currently active, run (windows) .\select_models.ps1 or (linux) ./select_models.sh.
   
1. (If using a patreon exclusive model) On the first time running the server, it will open a browser window to login with patreon to get your license.

1. Proceed with [installing the stash plugin](https://github.com/skier233/Stash-AIServer/wiki/AI-Overhaul-Installation-Instructions), or you can run the example client from the `example_client` folder.

1. To start the server again in the future, use (windows) `.\start.ps1` or (linux) `source ./start.sh`
## Updating Instructions

To update from a previous version run (windows) `.\install\update.ps1` or (linux) `source ./install/update.sh`
