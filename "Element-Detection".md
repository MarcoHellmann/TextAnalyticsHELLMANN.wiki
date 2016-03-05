The idea of this pipeline is to search for positive and negative connoted elements in the given twitter message. If a tweet has more negative elements than positive it is detected as negative and vice versa. If there is the same number of positive and negative elements it is detected as neutral. So in this particular idea elements are not distinguished by any valence. So all elements are considered equally.
***
NewAnnotationPipeline: 
* Reader:
  * reads Tweets into seperated documents
  * 
* Tokenizer:
* Emoticons:
* DictCompare:
* SentiElementsEvaluator:
* Printer:
* PipelineEvaluator: 
***
Output:
consol gives the status of the programm and the scoring 