The idea of this pipeline is to search for positive and negative connoted elements in the given twitter message. If a tweet has more negative elements than positive it is detected as negative and vice versa. If there is the same number of positive and negative elements it is detected as neutral. In this particular idea elements are not distinguished by any valence so all elements are considered equally.

The "Element Detection" is executed by the NewAnnotationPipeline

The section is followed by detailed descriptions of the pipeline structure. Specified are the funktion of each module and also the expected input values.
***
**NewAnnotationPipeline:** 
* _**Reader:**_ (specially created)
  * reads "Tweets"  from textfile (.txt) into seperated documents  
  * sets all needed annotation types to default
    * sets the goldsentiment to the given value from input textfile (String)
    * sets the detected sentiment to "" (String)
    * sets a list of detected positive and negative elemets to "" (String)
    * sets the number of detected positive and negative elemets to 0 (int)
  * used data come from the official SemEval-2015 task 10 which uses the same data as for SemEval-2013 task 2
    * it contains 11338 Tweets with 4215 manually assigned as positive, 1798 as negative and 5325 as neutral sentiment     
    * the default data is the official but differently formated and given in the project files
    * the source of the textfile is given as input parameter so both can be changed (the parameter is not mandatory)
    * the dafault value is _src/main/resources/tweets/tweets.txt_
      
  * the file must be correctly formated: _\<ID>\<TAB>\<GoldSentiment>\<TAB>\<DocumentText(Tweet)>_  

* _**Tokenizer:**_ (_ArktweetTokenizer_ from tu-darmstadt arktools)
  * splitts the document into tokens
  * detects emoticons like :-) or :( as seperated tokens

* _**Emoticon Detection:**_ (specially created) 
  * compares every token of a document (Tweet) with an dictionary textfile (.txt) of positive and negative connoted emoticons
  * counts and annotates the number of detected positive and negative elements
  * annotates the detected elemets so they can be read out 
  * this used dictionary is handmade refering to [wikipedia](https://de.wikipedia.org/wiki/Emoticon#Funktion_von_Emoticons)
    * the file is given in the project folder and contains 41 positive connoted and 37 negative connoted elements
    * the source of the dictionary is given as input parameter so both can be changed (the parameter is not mandatory)
    * the dafault value is _src/main/resources/emos/emoticons.txt_
    * the file must be correctly formated: _\<emoticon>\<TAB>\<connoted sentiment>_  

* _**Word Detection:**_ (specially created)
  * compares every token of a document (Tweet) twice. Once with an dictionary textfile (.txt) of positive and once another dictionary textfile of negative connoted words
  * counts and annotates the number of detected positive and negative elements
  * annotates the detected elemets so they can be read out 
  * this dictionary is a combination of existing dictionaries ([AFINN](http://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=6010), [NRC](http://saifmohammad.com/WebPages/NRC-Emotion-Lexicon.htm), [SentiWords](https://hlt-nlp.fbk.eu/technologies/sentiwords) with some handmade modifications  
    * the files are given in the project folder and contain 4783 negative connoted and 2004 positive connoted elements
    * the source of the dictionary is given as input parameter so both can be changed
    * the parameter is not mandatory
    * the dafault value is src/main/resources/emos/emoticons.txt
    * the file is given in the project folder an contains 41 positive connoted and 37 negative connoted elements
 * the file must be correctly formated: _\<emoticon>\<TAB>\<connoted sentiment>_  

* SentiElementsEvaluator:
* Printer:
* PipelineEvaluator:
 
***
Output:
consol gives the status of the programm and the scoring 