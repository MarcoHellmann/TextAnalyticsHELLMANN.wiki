This project works on natural language processing (NLP) in particular on the example of the SemEval Task 10B ["Sentiment Analysis in Twitter"](http://alt.qcri.org/semeval2015/task10/) by using DKPro (UIMA-Framework).
***
##### Task "Message Polarity Classification":  
* classify whether a tweet is of positive, negative, or neutral sentiment 
* tweets conveying both a positive and negative sentiment, choose whichever is the stronger sentiment   
(refer to SemEval 2015)

##### Idea [["Element Detection"]]:
* count positive and negative elements in a tweet  
* elements represent positive or negative connoted _words_ and _emoticons_
* performed by _NewAnnotationPipeline_

##### Baseline [["Choose One"]]:
* choose the most commonly appearing sentiment
* (sentiment must be positive or negative because of the official scoring)
* performed by _AnnotationPipeline_


***
used data:
The default data in this project come from the official SemEval-2015 task 10 which are the same as for SemEval-2013 task 2. It contains 11338 Tweets with 4215 manually assigned as positive, 1798 as negative and 5325 as neutral   



