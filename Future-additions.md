##Preprocessing -
* Sometimes first few seconds are just black banner with music/title. We can remove these frames from all videos as they act as noise when we compare them with videos without banners.
* Clip all videos to first few seconds
  * Can be a static value like first 10 secs.
  * Can be half the size of shorter video while doing pairwise similarity.
* Divide videos into smaller scenes
