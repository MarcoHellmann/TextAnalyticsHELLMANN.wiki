The idea of this pipeline is to search for positive and negative connoted elements in the given twitter message. If a tweet has more negative elements than positive it is detected as negative and vice versa. If there is the same number of positive and negative elements it is detected as neutral. In this particular idea elements are not distinguished by any valence so all elements are considered equally.

The "Element Detection" is executed by the NewAnnotationPipeline
***
**NewAnnotationPipeline:** 
* Reader: (specially created) 
  * reads "Tweets"  from textfile (.txt) into seperated documents
  * the source of the textfile is given as input parameter so both can be changed
    * the parameter is not mandatory
    * the dafault value is src/main/resources/tweets/tweets.txt
    * the default data containing 11338 Tweets is official but differently formated and given in the project files  
  * the file must be correctly formated: _\<ID>\<TAB>\<GoldSentiment>\<TAB>\<DocumentText(Tweet)>_  

* Tokenizer: (_ArktweetTokenizer_ from tu-darmstadt arktools)
  * splitts the document into tokens
  * detects emoticons like :-) or :( as seperated tokens

* Emoticon Detection: (specially created) 
  * compares every token of a document (Tweet) with an dictionary textfile (.txt) of positive and negative emoticons
  * this dictionary is handmade refering to [wikipedia](https://de.wikipedia.org/wiki/Emoticon#Funktion_von_Emoticons)
  * the source of the dictionary is given as input parameter so both can be changed
    * the parameter is not mandatory
    * the dafault value is src/main/resources/emos/emoticons.txt

* Word Detection:
* SentiElementsEvaluator:
* Printer:
* PipelineEvaluator:
 
***
Output:
consol gives the status of the programm and the scoring 