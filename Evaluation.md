## Evaluation of performance on HMDB and HT datasets
![](https://github.com/USCDataScience/hadoop-pot/blob/master/Performance%20Evaluation.png?raw=true)

### More observed performance of similarity jobs on 32 X 1 machine

```
MeanChiSquareDistanceCalculation 1000 videos -
"# M/R jobs"	"cores X machine"	"Time"
0.5 million			32 X 1			1hrs 36 mins

MeanChiSquareDistanceCalculation 6800 videos -
"# M/R jobs"	"cores X machine"	"Time"
23 million			32 X 1			30hrs, 35mins

```

```
SimilarityCalculation 1000 videos -
"# M/R jobs"	"cores X machine"	"Time"
0.5 million			32 X 1			4hrs 38 minutes

SimilarityCalculation 6800 videos -
"# M/R jobs"	"cores X machine"	"Time"
23 million			32 X 1			34hrs 3mins

```

## Evaluation of similarity output on HMDB and HT datasets
![](https://raw.githubusercontent.com/USCDataScience/hadoop-pot/master/Similarity%20Evaluation.png)

HMDB Dataset - http://serre-lab.clps.brown.edu/resource/hmdb-a-large-human-motion-database/
