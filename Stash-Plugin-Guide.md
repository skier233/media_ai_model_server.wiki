# Prerequisites
* [stash](https://github.com/stashapp/stash) is installed with something to tag registered with it (images or scenes)
* [python](https://www.python.org/downloads/) is installed in whatever environment stash is installed from (directly on the computer, docker, virtualenv, etc)
* AI Server is up and running. See [AI Quickstart Guide](https://github.com/skier233/nsfw_ai_model_server/wiki/NSFW-AI-Tagging-Quickstart-Guide)
# Installation

1. In Stash, go to **Settings** -> **Plugins** -> **Available Plugins** -> **Community (stable)**.
2. Search for `AI Tagger` at the top.
3. Select `AI Tagger` and hit **Install**.

# Setup

1. Ensure that the AI server is running.
2. Navigate to **Settings** -> **Tasks**.
3. Scroll down to the bottom to find **Plugin Tasks**.
4. Select **AI Tagger** -> **Tag Scenes**.
5. Run this task twice to install any necessary dependencies and set up required tags in Stash to use the plugin.
   * If you run into any errors in the stash logs during this installation, they can likely be fixed by going to the folder where the plugin is installed `<your-stash-directory>/plugins/community/ai_tagger` and running `pip install -r requirements.txt`

# Using the Plugin

1. To mark scenes or images for AI tagging, add the `AI_TagMe` tag to those scenes or images in Stash.
2. You can tag in large batches to select thousands of scenes or images for AI processing.
3. Navigate to **Settings** -> **Tasks** -> **AI Tagger**.
4. Run `Tag Images` to tag images with the `AI_TagMe` tag, or `Tag Scenes` to tag scenes with the `AI_TagMe` tag.

* After tagging images or scenes, those scenes or images will be tagged with `AI_Tagged` and any tags that were applied. 
* If the file wasn't readable or hit an error, they will instead be tagged with `AI_Errored`

# Customizing the Plugin (Optional)

To customize the plugin, navigate to the plugin directory located at `<your-stash-directory>/plugins/community/ai_tagger`. Inside this folder, you can customize two files:

1. **`config.py`**:
   - Contains the link to the AI server (if changed).
   - Includes performance options.
   - Lists names of special tags like `AI_TagMe`.

2. **`tag_mappings.csv`**:
   - **First Column:** Tag name as referred to by the server.
   - **Second Column:** Name of the tag to be applied in Stash if returned from the server. By default, tags have an `_AI` suffix to indicate AI-generated tags. You may want to make these tags children of existing tags in Stash so that searching for the existing tag also finds the AI-generated ones.
   - **Third Column:** Minimum marker duration (in seconds) that a tag needs to consecutively appear in a video to be recognized as a timespan/marker with that tag. **If you don't set a value for a specific tag or set the value to -1, then the tag will never be used to create markers (but can still be applied as a scene tag)**
   - **Fourth Column:** Maximum gap (in seconds) allowed between appearances of a tag before declaring the timespan/marker ended. For example, if you have a scene with `Kissing` for 5 seconds, a 2-second cutaway, and then `Kissing` for another 5 seconds, setting this value (MaxGap) to 2 seconds would mark the entire 12-second timespan as `Kissing`.
   - **Fifth Column:** Required duration that a tag needs to be present in the entire video to be added to the scene tags. You can specify a value like `10s` or `20%`. For instance, if you have 12 seconds of `Kissing` in a scene and this column's value is set to `10s`, then the `Kissing` tag would be applied to the scene itself. **If you don't set a value for a specific tag or set a value higher than 100%, then the tag will never be applied to scene tags (but can still be applied as a marker)**
   - **Sixth Column:** Threshold on how confident the model needs to be for this particular tag to apply it as a marker/tag to the scene. 0.5 is the default but if you raise this value, the tag will be applied less frequently but will have less false positives and the reverse will happen if you lower it.
