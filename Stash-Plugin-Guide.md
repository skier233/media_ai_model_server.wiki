# Prerequisites

- [Stash](https://github.com/stashapp/stash) is installed with images or scenes registered with it.
- [Python](https://www.python.org/downloads/) is installed in the same environment as Stash (directly on the computer, Docker, virtualenv, etc).
- The AI Server is up and running. See the [AI Quickstart Guide](https://github.com/skier233/nsfw_ai_model_server/wiki/NSFW-AI-Tagging-Quickstart-Guide).

# Installation

1. In Stash, go to **Settings** -> **Plugins** -> **Available Plugins** -> **Community (stable)**.
1. Search for `AI Tagger` at the top.
1. Select `AI Tagger` and hit **Install**.
1. Ensure the AI server is running.
1. Navigate to **Settings** -> **Tasks**.
1. Scroll down to the bottom to find **Plugin Tasks**.
1. Select **AI Tagger** -> **Tag Scenes**.
1. Run this task twice to install necessary dependencies and set up required tags in Stash for the plugin.
   - If you encounter any errors in the Stash logs during installation, navigate to the plugin directory `<your-stash-directory>/plugins/community/ai_tagger` and run `pip install -r requirements.txt`.

# Docker Installation (For when running stash inside docker)

1. In Stash, go to **Settings** -> **Plugins** -> **Available Plugins** -> **Community (stable)**.
1. Search for `AI Tagger` at the top.
1. Select `AI Tagger` and hit **Install**.
1. Launch a shell on your computer (outside docker)
1. Create a new python virtual environment: `python -m venv ./stash_venv`. Save this path for later `<stash-venv-path>`
1. Activate the virtual environment: `source /root/.stash/venv/bin/activate`
    You should see the (stash_venv) prefix in your shell
1. Install the AI Tagger Dependencies: `pip install -r <stashfolder>/plugins/community/ai_tagger/requirements.txt`
1. Open Stash -> Settings -> System
1. Edit **Python Executable Path**: `<stash-venv-path>/bin/python`
1. In Stash click Settings -> Plugins -> Reload Plugins

# Using the Plugin

1. **Marking for AI Tagging**:
   - To mark scenes or images for AI tagging, add the `AI_TagMe` tag to those scenes or images in Stash.
   - You can tag large batches, selecting thousands of scenes or images for AI processing.

2. **Running the AI Tagger**:
   - Navigate to **Settings** -> **Tasks** -> **AI Tagger**.
   - Choose `Tag Images` to tag images with the `AI_TagMe` tag or `Tag Scenes` to tag scenes with the `AI_TagMe` tag.

*After tagging, the scenes or images will be updated as follows:*
- Successfully tagged items will have the `AI_Tagged` tag and any other applied tags.
- Items that encountered errors or were unreadable will have the `AI_Errored` tag.

## Updating Previously Tagged Scenes

Scenes previously tagged by the AI server can be updated in Stash to generate different markers or scene tags with new settings without reprocessing the entire scene in the AI server.

**To update a scene**:
1. Add the `AI_TagMe` tag to a scene that was already tagged and has the `AI_Tagged` tag.
2. The existing markers and scene tags will be replaced with ones generated from the stored AI results using the new settings.

**Exceptions**:
- If the active AI model on the server is a more accurate/newer version from the one used previously.
- If the `frame_interval` in `config.py` (which defines how often frames in the scene should be processed by the AI) is lower than when the scene was originally tagged.

In these cases, the AI will reprocess the scene.

# Customizing the Plugin (Optional)

To customize the plugin, navigate to the plugin directory located at `<your-stash-directory>/plugins/community/ai_tagger`. Inside this folder, you can customize two files:

1. **`config.py`**:
   - Contains the link to the AI server (if changed).
   - Includes performance options.
   - Lists names of special tags like `AI_TagMe`.

2. **`tag_mappings.csv`**:
   - **First Column:** Tag name as referred to by the server.
   - **Second Column:** Name of the tag to be applied in Stash if returned from the server. By default, tags have an `_AI` suffix to indicate AI-generated tags. You may want to make these tags children of existing tags in Stash so that searching for the existing tag also finds the AI-generated ones.
   - **Third Column:** Minimum marker duration (in seconds) that a tag needs to consecutively appear in a video to be recognized as a timespan/marker with that tag. **If you don't set a value for a specific tag or set the value to -1, then the tag will never be used to create markers (but can still be applied as a scene tag).**
   - **Fourth Column:** Maximum gap (in seconds) allowed between appearances of a tag before declaring the timespan/marker ended. For example, if you have a scene with `Kissing` for 5 seconds, a 2-second cutaway, and then `Kissing` for another 5 seconds, setting this value (MaxGap) to 2 seconds would mark the entire 12-second timespan as `Kissing`.
   - **Fifth Column:** Required duration that a tag needs to be present in the entire video to be added to the scene tags. You can specify a value like `10s` or `20%`. For instance, if you have 12 seconds of `Kissing` in a scene and this column's value is set to `10s`, then the `Kissing` tag would be applied to the scene itself. **If you don't set a value for a specific tag or set a value higher than 100%, then the tag will never be applied to scene tags (but can still be applied as a marker).**
   - **Sixth Column:** Threshold on how confident the model needs to be for this particular tag to apply it as a marker/tag to the scene. 0.5 is the default but if you raise this value, the tag will be applied less frequently but will have fewer false positives. The reverse will happen if you lower it.
