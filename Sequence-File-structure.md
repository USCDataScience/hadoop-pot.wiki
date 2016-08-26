Once Optical Time Series (OTS) and Gradient Time Series (GTS) are calculated for all videos we use them in similarity calculations. Each series is a 2D array of floating values. There can be thousands of numbers in one series and for pairwise similarity we need OTS,GTS for both videos which can be total of 70k (4 vectors for 2 videos, if one vector is 883 X 200). This requires lot of string to double conversion which slows down the process. 

To manage situation better we generate a sequence file with key as video name and value as computed [FeatureVector.java](https://github.com/USCDataScience/hadoop-pot/blob/6d5952620daf95f3e82548ad9b37023e0ce3afc2/src/main/java/org/pooledtimeseries/FeatureVector.java) after pooling OTS and GTS.

Better explained in below image-



![](https://cloud.githubusercontent.com/assets/14187172/17791965/1b4c73d4-6553-11e6-92dd-24c9b7192909.jpg)