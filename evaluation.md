The following table compares the Baseline, the Element Detection with and without the Emoticon Detection and the best result from the official SemEval 2015 based on the dafault value given in the project. The scoring is based on the positive and negative [recall](https://en.wikipedia.org/wiki/Precision_and_recall#Recall) and [precision](https://en.wikipedia.org/wiki/Precision_and_recall#Precision) which are used to calculate test's accuracy [F1 measures](https://en.wikipedia.org/wiki/Precision_and_recall#F-measure) 

***

|   | Baseline      | Element Detection without Emoticons | Element Detection with Emoticons | SemEval 2015 |
| ----------: |----------:| -----:|-----:|---:|
| Recall_Positive | 100.00 | 59.31 |63.96|n/a|
| Recall_Negative | 00.00 | 50.95 |53.11|n/a|
| Precision_Positive | 37.18 | 64.07 |64.59|n/a|
| Precision_Negative | 00.00 | 43.72 |44.86|n/a|
| F1_Positive | 54.02 |61.60|64.27|n/a|
| F1_Negative | 00.00 |47.06|48.64|n/a|
| Score | 27.01 |54.33|**56.46**|**64.84**|

As can be seen in the table the NewAnnotationPipeline perfomes much better than the simple Baseline. The best results (56.46) are achieved by a combination of the DictCompare.class and the Emoticons.class even though the latter only improves the result by 02.13. Furthermore the official SemEval result is another 08.38 points higher so "Element Detection" needs further improvements.

Another finding is the fact that the "Element Detection" works better on positive than negative sentiments. This is interesting since the dictionary contains more negative than positive words so the results were expected conversely.