### How the tagging models compare to popular general-purpose taggers. Last updated: October 2026.

# Overall Accuracy
F1 across every tag each model supports.

|Model|Tags|Overall F1|
|-----|----|----------|
|actions_40|36|89.1%|
|body_20|37|92.5%|
|JoyTag|5,813|57.8%¹|
|WD EVA02-Large Tagger v3|10,861|47.7%¹|

¹ As published by each model's author, measured on their own test images (mostly anime). WD's figure is the average F1 across its tags.

General taggers list thousands of tags, but on average a tag from them is wrong or missed far more often than it is with a specialized model. It is my view that thousands of tags, that are very very often wrong, is not a benefit but a detriment, and if your collection ends up with lots of incorrect or missed tags, then what was the point of running AI tagging in the first place?

# Head to Head on Shared Tags
Here all models are tested on the same images and the same tags: the tags that every model can detect. Each model uses its own tuned settings, the way you would actually run them.

**Sexual Actions** (28 shared tags, 2,558 test images)

|Model|F1|Tags given that are correct|Real tags found|
|-----|--|---------------------------|---------------|
|actions_40|88.9%|92%|86%|
|WD EVA02-Large Tagger v3|60.5%|64%|57%|
|JoyTag|50.3%|64%|42%|

**Body Parts** (20 shared tags, 370 test images)

|Model|F1|Tags given that are correct|Real tags found|
|-----|--|---------------------------|---------------|
|body_20|94.2%|95%|94%|
|WD EVA02-Large Tagger v3|74.5%|84%|67%|
|JoyTag|77.5%|84%|72%|

# What the Difference Means
F1 combines two things: how often a tag the model gives is correct, and how many of the real tags it finds. As a rule of thumb, 100% minus the F1 is roughly the share of tags that are wrong or missing.

On the sexual action test images there are 5,016 real tags to find:
* **actions_40** makes 1,083 mistakes in total: 389 wrong tags and 694 missed tags.
* **WD** makes 3,756 mistakes, **3.5x as many**: 1,619 wrong tags and 2,137 missed tags. **More than 1 in 3 of the tags it gives is wrong**, and it misses more than 4 in 10 of the real ones.
* **JoyTag** makes 4,123 mistakes, **3.8x as many**: 1,193 wrong tags and 2,930 missed tags. **It misses almost 6 in 10 of the real ones**.

On the body part test images there are 1,881 real tags to find:
* **body_20** makes 219 mistakes: 102 wrong tags and 117 missed tags.
* **WD** makes 862 mistakes (**3.9x as many**) and **JoyTag** 785 (**3.6x as many**), mostly by missing tags: **WD misses 1 in 3 real tags**, JoyTag more than 1 in 4.

One thing to keep in mind when comparing numbers. Small F1 gains matter too (especially as F1 gets closer to 100%). Going from 90% to 93% F1 removes about 3 in every 10 mistakes.

# Speed
Images per second on the same GPU (RTX 3090), same batch size (32), model only.

|Model|Images per Second|
|-----|-----------------|
|actions_40 / body_20|56|
|WD EVA02-Large Tagger v3|49|

JoyTag was not timed.

# How this was measured
* **Test images:** labeled images that were never used to train any of these models. They are real photos and video frames, the content these models are made for.
* **Shared tags:** each general tagger tag was matched to the closest equivalent tag (for example `fellatio` for Blowjob). Tags without an equivalent were left out.
* General taggers come close on the most basic nudity tags (pussy, nipples, penis, breasts). The large gaps are on anything with more nuance such as sexual acts and details such as squirting, cunnilingus, cum, fingering, etc.
