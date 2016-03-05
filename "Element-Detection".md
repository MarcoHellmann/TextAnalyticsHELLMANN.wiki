The idea of this pipeline is to search for positive and negative connoted elements in the given twitter message. If a tweet has more negative elements than positive it is detected as negative and vice versa. If there is the same number of positive and negative elements it is detected as neutral. So in this particular idea elements are not distinguished by any valence. So all elements are considered equally.

The default data in this project come from the official SemEval-2015 task 10 which are the same as for SemEval-2013 task 2.  
***
NewAnnotationPipeline: 
* Reader: (specially created) 
  * reads "Tweets"  from textfile (.txt) into seperated documents
  * the source of the textfile is given as input parameter and can be changed
  * the file must be correctly formated: _\<ID>\<TAB>\<GoldSentiment>\<TAB>\<DocumentText(Tweet)>_
* Tokenizer: (_ArktweetTokenizer_ from tudarmstadt arktools)
  * splitts the document into tokens
  * detects emoticons like :-) or :( as seperated tokens
* Emoticons:
* DictCompare:
* SentiElementsEvaluator:
* Printer:
* PipelineEvaluator:
 
***
Output:
consol gives the status of the programm and the scoring 