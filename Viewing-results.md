### Formatting output

First you need to format similarity output in a form of 2D matrix. [FormatOutput.java](https://github.com/USCDataScience/hadoop-pot/blob/e6a614be7902476b9aea739305265672d5a02a5b/src/main/java/org/pooledtimeseries/FormatOutput.java) does it for you taking below arguments

argument 1 - path to CSV file to write the formatted similarity calc csv<br/>
argument 2 - Video pairs with similarity score<br/>
argument 3 - List of all videos<br/>

Sample command-
```
java -cp target/pooled-time-series-1.0-SNAPSHOT-jar-with-dependencies.jar org.pooledtimeseries.FormatOutput path/to/output/matrix/ path/to/similarity/pair path/to/video-names
```

### Generating heatmap image

After this you can use [similarity_heatmap.py](https://github.com/USCDataScience/hadoop-pot/blob/e6a614be7902476b9aea739305265672d5a02a5b/src/main/bin/similarity_heatmap.py) to generate a heatmap image. It requires numpy and pylab python libraries and take below arguments -<br/>

argument 1 - path to formatted similarity 2D matrix csv file<br/>
argument 2 - number of videos<br/>

Sample command-
```
python similarity_heatmap.py path/to/similarity/matrix/ 100
```
Sample heatmap using [similarity_heatmap.py](https://github.com/USCDataScience/hadoop-pot/blob/e6a614be7902476b9aea739305265672d5a02a5b/src/main/bin/similarity_heatmap.py) -

![](https://raw.githubusercontent.com/USCDataScience/hadoop-pot/e6a614be7902476b9aea739305265672d5a02a5b/src/main/bin/similarity_heatmap.png)

### Using D3

If you want to see D3 heatmap you can copy similarity matrix to [d3/data/formatted_similarity_calc.csv](https://github.com/USCDataScience/hadoop-pot/blob/e6a614be7902476b9aea739305265672d5a02a5b/d3/data/formatted_similarity_calc.csv) and open [d3/index.html](https://github.com/USCDataScience/hadoop-pot/blob/e6a614be7902476b9aea739305265672d5a02a5b/d3/index.html) in any browser. You will have serve it through a HTTP server. For testing purpose python SimpleHTTPServer works well.

