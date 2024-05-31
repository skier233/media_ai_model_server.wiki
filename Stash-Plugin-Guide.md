# Installation
To install, in stash go to Settings->Plugins->Available Plugins->Community (stable) and search AI at the top and choose `AI Tagger` and hit `Install`.

# Setup
Once installed, ensure that the AI server is running and then go to Settings->Tasks and scroll down to the bottom to plugin tasks and then choose
AI Tagger->Tag Scenes
Run this twice. This will install any necessary dependencies and setup needed tags in Stash to use the plugin.

# Using the plugin
To mark scenes or images that you want the AI to tag, simply add the `AI_TagMe` tag to those scenes or images in Stash. This can be done in large batches to select thousands of scenes or images that you want the AI to process.
Then go to Settings->Tasks->AI Tagger as in the Setup and run `Tag Images` to tag Images with the `AI_TagMe` tag or `Tag Scenes` to tag scenes with the `AI_TagMe` tag.

# Customizing the plugin (Optional)
There are several customizable options for the plugin. For these you will need to navigate to the plugin directory manually which will be at `<your-stash-directory>/plugins/community/ai_tagger`
Inside this folder, there are 2 files you can customize:
1. `config.py`
2. `tag_mappings.csv`

`config.py` contains the link to the server (if you changed it), some performance options, and the names of some of the tags that will get generated and used as special tags like `AI_TagMe`

`tag_mappings.csv` contains some useful information that you may want to change to your liking:
* The first column of this file contains the tag name as the server refers to it
* The second column is the name of the tag that should be applied in stash if that tag was returned from the server. By default the tags have a _AI suffix which will help to indicate what is tagged by AI. You may want to make these tags children of any existing tags you have in stash and then if you search for the existing tag it will also find the AI generated ones.
* The third column is for videos and is basically the minimum duration of time that a tag needs to consecutively appear for it to be recognized as a timespan with that tag in it. 
* The fourth column allows a bit of leeway with the timespans that the AI recognizes as mentioned above. This value lets you set the max amount of time that the tag hasn't been seen before declaring the timespan ended with that tag. Or more simply with an example:
If you had a scene with `Kissing` for 5 seconds and then the camera cuts to a different angle for 2 seconds and then cuts back to the `Kissing` for another 5 seconds, if you had set this value "MaxGap" to 2 seconds then the whole 12 second timespan would be marked as `Kissing` rather than 2 separate 5s timespans separated by 2 seconds.
* The fifth column is the required duration that the particular tag needs to be present in the entire video for it to get added to the tags for the scene itself. You can either specify a value like 10s or 20% and then using the example from above, if you had 12 seconds of `Kissing` in the scene and had this column's value set to 10s then the `Kissing` tag would be applied to the scene itself.