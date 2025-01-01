If when installing or using the AI Server, you hit issues, here are some common issues and solutions:

## In the AI Server, you see an error like:
`Error processing video: 400: Error reading ...`

Solution:
This is most likely occurring because the path from stash is not valid where the AI Server is running. This is likely due to stash running on a different computer from stash or running in Docker. To solve, ensure you've setup a path_mutation in the AI Tagger plugin:
[Docker Setup](https://github.com/skier233/nsfw_ai_model_server/wiki/Installation-Instructions-(Docker)#building-the-docker-container)
[Separate Computer Setup](https://github.com/skier233/nsfw_ai_model_server/wiki/Using-the-AI-Server-on-a-different-computer-from-the-Stash-Server)

# Still Having Issues?
If you're problem doesn't seem similar to one above or you're still having issues, reach out on [discord](https://discord.gg/GBYYzRGg4Z) and I'll be happy to help!