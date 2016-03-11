This project works on natural language processing (NLP) in particular on the example of the SemEval task 10B ["Sentiment Analysis in Twitter"](http://alt.qcri.org/semeval2015/task10/) by using DKPro (UIMA-Framework). The following pages present some information on structure and using the applications. 

On the on hand there is the baseline which describes a very easy way of solving the task. On the other hand "Element Detection" describes a more elaborate idea of analysing Tweets and there covered sentiment. To perfom these applications the project must be imported in a Maven compatible IDE (e.g. Eclipse for Java Developers) but all necessary files are contained in the project itself. An evaluation and comparison can be found in the [[evaluation]] section.

Executable applications are the _AnnotationPipeline_ and the _NewAnnotationPipeline_ which can be found at `...src/main.java/de.unidue.lantech.teaching.pp.pipelines`   

***
##### Task "Message Polarity Classification":  
* classify whether a tweet is of positive, negative, or neutral sentiment 
* tweets conveying both a positive and negative sentiment, choose whichever is the stronger sentiment   
* data for this this project come from the official SemEval-2015 task 10 which are the same as for SemEval-2013 task 2. It contains 11338 Tweets with 4215 manually assigned as positive, 1798 as negative and 5325 as neutral.   
(refer to SemEval 2015)

##### Idea [["Element Detection"]]:
* count positive and negative elements in a tweet  
* elements represent positive or negative connoted _words_ and _emoticons_
* performed by _NewAnnotationPipeline_ 

##### Baseline [["Choose One"]]:
* choose the most commonly appearing sentiment
* (chosen sentiment must be positive or negative because of the official scoring)
* performed by _AnnotationPipeline_