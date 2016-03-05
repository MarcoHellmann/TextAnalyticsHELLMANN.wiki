The idea of this pipeline is to search for positive and negative connoted elements in the given twitter message. If a tweet has more negative elements than positive it is detected as negative and vice versa. If there is the same number of positive and negative elements it is detected as neutral. In this particular idea elements are not distinguished by any valence so all elements are considered equally.

The **"Element Detection"** is executed by the **NewAnnotationPipeline**.

The following section gives a short overview of the pipeline structure. For detailled information like the funktion of each module, expected input values etc. look at the [[details]] section. Furthermore there are some [[additional ideas ideas]] of improving the "Element Detection" which could not be implemented yet. 
***
**NewAnnotationPipeline:**
   
1. _**Reader:**_ (specially created)
  * reads "Tweets" into seperated documents  
  * sets all needed annotation types to default
  * used data come from the official SemEval-2015 task 10      

2. _**Tokenizer:**_ (_ArktweetTokenizer_ from tu-darmstadt arktools)
  * splitts the document into tokens
  * detects emoticons like :-) or :( as seperated tokens

3. _**Emoticon Detection:**_ (specially created) 
  * compares every token of a document (Tweet) with an dictionary of positive and negative connoted emoticons
  
4.  _**Word Detection:**_ (specially created)
  * compares every token of a document (Tweet) twice. Once with an dictionary textfile of positive and once another dictionary textfile of negative connoted words

5.  _**Detection Evaluator:**_ (specially created)
  * checks the number of positive and negative detected elements
   
6.  _**Printer:**_ (specially created)
  * prints the results of the Word Detection, the Emoticon Detection and its evaluation in a textfile
  
7.  _**PipelineEvaluator:**_ (specially created)
  * evaluates the Element Detection (NewAnnotationPipline) according to the official SemEval scoring
 
***
**Output:**
* the consol gives the status of the programm and the scoring
* the printed textfile gives detailed information on every processed document (Tweet)