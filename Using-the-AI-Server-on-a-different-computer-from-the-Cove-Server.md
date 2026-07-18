A common setup is to run the AI Server on a different computer than the stash server to be able to take advantage of a more powerful GPU than what is available on the stash server. Here is how to configure this setup:

1. Ensure the computer that will be running the AI Server can access the files from stash's server
    1. For example, if the videos for stash are in C:\stash\scenes, ensure you have the stash server's drive mapped to the computer that will run the AI Server so you could access those files at `F:\stash\scenes` for example. You can add your folders [to the docker compose file](https://github.com/skier233/nsfw_ai_model_server/blob/main/docker-compose.yml#L42).
1. [Install the AI Server](https://github.com/skier233/nsfw_ai_model_server/wiki/NSFW-AI-Tagging-Quickstart-Guide#setup) on the desired computer.
1. [Install the Stash Plugin](https://github.com/skier233/Stash-AIServer/wiki/AI-Overhaul-Installation-Instructions).
1. In the AI Overhaul settings page, install `Skier AI Tagging`
1. In the AI Overhaul settings page, under `Installed Plugins` ->`Skier AI Tagging`, click `Configure` and set the `Remote Service URL` to the url pointing to the nsfw_ai_model_server
1. In the AI Overhaul settings page, under `Installed Plugins` ->`Skier AI Tagging`, click `Configure` and create a `Path Mapping` as described in [further detail here](https://github.com/skier233/Stash-AIServer/wiki/AI-Overhaul-Installation-Instructions#path-mappings-when-and-how).
