1. Install Conda: You can download and install Conda from [here](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html). Follow the instructions based on your operating system.

1. Download the newest release from the [releases tab](https://github.com/skier233/nsfw_ai_model_server/releases) in this GitHub repository.

1. Unzip the contents of the release and place them where you want to run the server from.

1. Download any models you want to use from the [models page](https://github.com/skier233/nsfw_ai_model_server/wiki/AI-Models) and unzip and copy the contents into the AI Server folder created in the previous step.

1. Run (windows) `.\install.ps1` or (linux) `source .\install.sh`
   
1. (If using a patreon exclusive model) On the first time running the server, it will open a browser window to login with patreon to get your license.

1. To test the server, you can run the example client from the `example_client` folder or proceed with [installing the stash plugin](https://github.com/skier233/nsfw_ai_model_server/wiki/Stash-Plugin-Guide).

## Updating Instructions

To update from a previous version run (windows) `.\update.ps1` or (linux) `source .\update.sh`
