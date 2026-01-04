You may find that you don't care about some of the tags that the AI produces and want to remove them or tune when they are present. This is easily achievable through a few configuration files in the AI Server.

# **If using AI Overhaul for tagging, [see instructions here instead](https://github.com/skier233/AIOverhaul_Plugin_Catalog_Official/blob/main/skier_aitagging/tagcustomization.md)**

# Configuring Tags
1. Navigate to ./config/post_processing/categories and choose the AI tag category with the tags you want to configure (ie actions.csv for Sexual Actions)
1. Open the csv file in an editor like Excel on Windows or a Linux equivalent such as [Modern CSV](https://www.moderncsv.com/)
## Editing the CSV File
Within this csv file, you'll see headers at the top row. Here is a description of what each of these columns is for:
|OriginalTag|RenamedTag |MinMarkerDuration |MaxGap |RequiredDuration |TagThreshold|
|----------|-----------|------------|---------|-------|----|
|DO NOT EDIT|Name of the tag that will be shown in stash or any other clients |Minimum time in seconds (or in percent of video duration by using a % like 10%) that a marker must be long for it to be created |Only used with Old V1 Marker Generation Engine |Required total duration a tag must be present in a video for it to be added to the video tags|Threshold used for images. Don't edit unless you know what you're doing. 
## Using a Tag only on the Video Tags but not for Markers/Timespans
If you want a tag to only be used on the video tags but not create timespans/markers, set `MinMarkerDuration` to -1.
## Disabling a Tag entirely
If you don't want a tag to show up in the video tags or in the timespans/markers, set `MinMarkerDuration` to -1 and `RequiredDuration` to -1 *or* remove the tag row from the csv entirely.