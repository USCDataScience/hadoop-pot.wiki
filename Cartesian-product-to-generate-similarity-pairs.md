If there are N videos we have a total of [ ( N * (N-1)/2 ) + N ] video pairs. 

With new sequence file format we needed to create a new FileFormat to calculate cartesian splits and then provide pairs to mapper jobs for each split. This is done in -
* [CartesianInputFormat.java](https://github.com/USCDataScience/hadoop-pot/blob/6d5952620daf95f3e82548ad9b37023e0ce3afc2/src/main/java/org/pooledtimeseries/cartesian/CartesianInputFormat.java)
* [CartesianRecordReader.java](https://github.com/USCDataScience/hadoop-pot/blob/6d5952620daf95f3e82548ad9b37023e0ce3afc2/src/main/java/org/pooledtimeseries/cartesian/CartesianRecordReader.java)

Better explained in - 
![](https://cloud.githubusercontent.com/assets/14187172/17791976/2f5ea702-6553-11e6-94f8-60f9c33108b0.jpg)