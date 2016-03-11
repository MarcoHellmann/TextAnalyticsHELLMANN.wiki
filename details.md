The following page gives an detailled view on "Element Detection" which trys to find positive and negative connoted words and emoticons in a given document. Most of the used classes in the pipeline are own applications and tested by junit-tests. Own classes can be found at `...src/main/java/de.unidue.langtech.teaching.pp.sentiment`. Tests can be found at `...src/test/java/de.unidue.langtech.teaching.pp.tests` and be executed severaly.

***
**NewAnnotationPipeline:** 

***Input Data*** 

* **Tweets:** used data come from the official SemEval-2015 task 10 which uses the same data as for SemEval-2013 task 2
  * it contains 11338 Tweets with 4215 assigned as positive, 1798 as negative and 5325 as neutral sentiment     
  * the [default data](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/tree/master/de.unidue.langtech.teaching.pp.hellmann/src/main/resources/tweets) is the official but differently formated and given in the project files    

* **emoticon dictionary:** this dictionary contains positive and negative connoted emoticons for the Emoticons.class  
  * it is handmade refering to [wikipedia](https://de.wikipedia.org/wiki/Emoticon#Funktion_von_Emoticons)
  * the file is given in the project folder and contains 41 positive connoted and 37 negative connoted elements

* **positive and negative dictionaries:** this dictionaries contain positive respectively negative connoted words for the DictCompare.class   
  * this dictionary files are combinations of existing dictionaries ([AFINN](http://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=6010), [NRC](http://saifmohammad.com/WebPages/NRC-Emotion-Lexicon.htm), [SentiWords](https://hlt-nlp.fbk.eu/technologies/sentiwords)) with some handmade modifications  
  * the files are given in the project folder and contain 4783 negative connoted and 2004 positive connoted elements
      * the elemets are unigrams only und not rated



***Used Types:*** 
* ID: gives the ID of the Tweet
* GoldSentiment: gives the correct sentiment of a tweet which is supposed to be detected
* DetectedSentiment: gives the sentiment detected by the pipeline
* PosNegElements: gives a list of positive and negative elements detetced by the pipeline
* Sentiments: gives the number of counted positive and negative elements detected by the pipeline

***[Structure:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/pipelines/NewAnnotationPipeline.java)*** 

1.  _**[Reader:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/sentiment/Reader.java)**_ (specially created)
  * reads "Tweets"  from textfile (.txt) into seperated documents  
    * the source of the textfile is given as input parameter so both can be changed (the parameter is not mandatory)
    * the dafault input source is `...src/main/resources/tweets/tweets.txt`  
    * the file must be correctly formated: _\<ID>\<TAB>\<GoldSentiment>\<TAB>\<DocumentText(Tweet)>_ 
  * sets all needed annotation types to default
    * sets the goldsentiment to the given value from input textfile (String)
    * sets the detected sentiment to "" (String)
    * sets a list of detected positive and negative elemets to "" (String)
    * sets the number of detected positive and negative elemets to 0 (int)

2.  _**[Tokenizer:](https://zoidberg.ukp.informatik.tu-darmstadt.de/jenkins/job/DKPro%20Core%20Documentation%20%28GitHub%29/de.tudarmstadt.ukp.dkpro.core$de.tudarmstadt.ukp.dkpro.core.doc-asl/doclinks/3/#engine-ArktweetTokenizer)**_ (_ArktweetTokenizer_ from tu-darmstadt arktools)
  * splitts the document into tokens
  * detects emoticons like :-) or :( as seperated tokens

3.  _**[Emoticons:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/sentiment/Emoticons.java)**_ (specially created) 
  * compares every token of a document (Tweet) with an dictionary textfile (.txt) of positive and negative connoted emoticons
  * counts and annotates the number of detected positive and negative elements
  * annotates the detected elemets so they can be read out 
    * the source of the dictionary is given as input parameter so both can be changed (the parameter is not mandatory)
      * the dafault value is `...src/main/resources/emos/emoticons.txt`
      * the file must be correctly formated: _\<emoticon>\<TAB>\<connoted sentiment>_  

4.  _**[DictCompare:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/sentiment/DictCompare.java)**_ (specially created)
  * compares every token of a document (Tweet) twice. Once with an dictionary textfile (.txt) of positive and once another dictionary textfile of negative connoted words
  * counts and annotates the number of detected positive and negative elements
  * annotates the detected elemets so they can be read out 
  * the source of the dictionary is given as input parameter so both can be changed (the parameter is not mandatory)
    * the first parameter gives the negative dictionary 
    * the second parameter gives the positive dictionary
    * the dafault values are `...src/main/resources/dict/negative.txt` and `.../dict/positive.txt`
    * the files are not much formated: every element needs to be in a seperate line  

5.  _**[SentiElementsEvaluator:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/sentiment/SentiElementsEvaluator.java)**_ (specially created)
  * checks the number of positive and negative detected elements
    * if number of positive elements < number of negative elements it annotates negative as detected sentiment
    * if number of positive elements > number of negative elements it annotates positve as detected sentiment
    * if number of positive elements == number of negative elements it annotates neutral as detected sentiment
   
6.  _**[Printer:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/sentiment/Printer.java)**_ (specially created)
  * prints the results of the Word Detection, the Emoticon Detection and its evaluation in a textfile (.txt)
    * gives out the ID and the coverd document text
    * gives out the number of detected negative elements and a list of these
    * gives out the number of detected positive elements and a list of these
    * gives out the goldsentiment and the detetcted sentiment
  * the outputfile can be found at `...src/main/resources/output/outputElementDetection.txt` 

7.  _**[PipelineEvaluator:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/sentiment/PipelineEvaluator.java)**_ (specially created)
  * evaluates the Element Detection (NewAnnotationPipline) according to the official SemEval scoring
  * the evaluation is given in the console
    * given are the scores for the positive/negative [recall](https://en.wikipedia.org/wiki/Precision_and_recall#Recall) and [precision](https://en.wikipedia.org/wiki/Precision_and_recall#Precision)
    * given are also the [F1 measures](https://en.wikipedia.org/wiki/Precision_and_recall#F-measure)
    * finaly the official score is given

***
**Output:**
* the consol gives the status of the programm and the scoring
* the printed textfile gives detailed information on every processed document (Tweet), please refer _6. Printer_