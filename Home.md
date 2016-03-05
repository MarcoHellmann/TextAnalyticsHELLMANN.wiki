This project works on natural language processing (NLP) in particular on the example of the SemEval Task 10B ["Sentiment Analysis in Twitter"](http://alt.qcri.org/semeval2015/task10/) by using DKPro (UIMA-Framework).
***
##### Task "Message Polarity Classification":  
* classify whether a tweet is of positive, negative, or neutral sentiment 
* tweets conveying both a positive and negative sentiment, choose whichever is the stronger sentiment   
(refer to SemEval 2015)

##### Idea [["Element Detection"]]:
performed by _NewAnnotationPipeline_  
* count positive and negative elements in a tweet  
* elements represent positive or negative connoted _words_ and _emoticons_

##### Baseline [["Choose One"]]:
performed by _AnnotationPipeline_ 
* choose the most commonly appearing sentiment
* (sentiment must be positive or negative because of the official scoring)



