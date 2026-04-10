### Prerequisites

1. For GPU support, ensure you have the NVIDIA Container Toolkit installed. Follow the steps below to install it:

   - **Ubuntu:**

     ```sh
     sudo apt-get update
     sudo apt-get install -y nvidia-container-toolkit
     sudo systemctl restart docker
     ```

   - **Windows:**

     Follow the instructions [here](https://docs.docker.com/desktop/gpu/) to set up the GPU support for Windows.

### Building the Docker Container

1. Navigate to the directory where you unzipped the release.

1. Build the Docker image using the following command:

   ```sh
   docker build -t ai_model_server .
1. Edit the docker-compose.yml by adding the path to your stash media at the bottom: `device: <your-stash-media>`
1. Download any models you want to use from the [models page](https://github.com/skier233/nsfw_ai_model_server/wiki/AI-Models) and unzip and copy the contents (the config and models folders) into the AI Server folder created in the previous step. Then add the model name to the config/active_ai.yaml file to make it active.
1. Start the docker container using the following command: `docker compose up`
1. (If using a Patreon exclusive model) The first time you run the server, it'll give you a link to download a license.
      Save the license file to your models folder.
1. The server will expect paths in the format of `/media` (the second part of the first line in `volumes` in the docker-compose file). If you send paths to the server that are paths from the host operating system it will not be able to see them. If you're using the official stash plugin, you can use the path_mutation value in the config.py file in the plugin directory to mutate paths from stash that are sent to the server. If stash is also running in a docker container then you can use the same path instead of `/media` as in the stash container and then mutation will not be needed. If stash is not running in a docker container then you'll want to add each path you defined above to the path_mutation dictionary like so:
   ```sh
   path_mutation = {"C:/Example/Media/Images/Folder": "/media/images/folder", "C:/Example/Media/Images/Folder2", "/media/images/folder2"}
   ```
 
### Docker Updating Instructions
To update from a previous version run (windows) `.\install\update.ps1` or (linux) `source .\install\update.sh`.
Then, rebuild the docker container again using step 2 above.