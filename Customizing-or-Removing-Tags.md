You may find that you don't care about some of the tags that the AI produces and want to remove them or tune when they are present. This is easily achievable through a few configuration files in the AI Server.

# Configuring Tags
1. Navigate to ./config/post_processing/categories and choose the AI tag category with the tags you want to configure (ie actions.csv for Sexual Actions)
1. Open the csv file in an editor like Excel on Windows or a Linux equivalent such as [Modern CSV](https://www.moderncsv.com/)
## Editing the CSV File
Within this csv file, you'll see headers at the top row. Here is a description of what each of these columns is for:
|OriginalTag|RenamedTag |MinMarkerDuration |MaxGap |RequiredDuration |TagThreshold|
|----------|-----------|------------|---------|-------|----|
|DO NOT EDIT|Name of the tag that will be shown in stash or any other clients |The minimum time in seconds (or in percent of the length of a video by using a % like 10% that a marker must be in length for it to be created | | | 
