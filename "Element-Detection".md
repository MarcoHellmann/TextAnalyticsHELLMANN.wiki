The idea of this pipeline is to search for positive and negative connoted elements in the given twitter message. If a tweet has more negative than positive elements it is detected as negative and vice versa. If there is the same number of positive and negative elements it is detected as neutral. In this particular idea elements are not distinguished by any valence so all elements are considered equally.

The **"Element Detection"** is executed by the **NewAnnotationPipeline** found at `../src/main/java/de.unidue.langtech.teaching.pp.pipelines`.

The following section gives a short overview of the pipeline structure. For detailled information like the funktion of each module, expected input values etc. look at the [[details]] section. Furthermore there are some [[additional ideas]] of improving the "Element Detection" which could not be implemented yet. 
***
**NewAnnotationPipeline:**
   
1. _**Reader:**_
  * reads "Tweets" into seperated documents  
  * sets all needed annotation types to default
  * used data come from the official SemEval-2015 task 10      

2. _**Tokenizer:**_
  * splitts the document into tokens
  * detects emoticons like :-) or :( as seperated tokens

3. _**Emoticons:**_
  * compares every token of a document (Tweet) with an dictionary of positive and negative connoted emoticons
  
4.  _**DictCompare:**_
  * compares every token of a document (Tweet) twice. Once with an dictionary (text file) containing positive and once with another dictionary containing negative connoted words

5.  _**SentiElementsEvaluator:**_
  * checks the number of positive and negative detected elements
  * annotates the relevant sentiment
   
6.  _**Printer:**_
  * prints the results of the word detection, the emoticon detection and its evaluation in a text file
  
7.  _**PipelineEvaluator:**_
  * evaluates the Element Detection (NewAnnotationPipline) according to the official SemEval scoring
 
***
**Output:**
* the consol gives the status of the programm (ID of processed documents) and the scoring, please refer to [[evaluation]]
* the printed text file gives detailed information on every processed document (Tweet), please refer to _6. Printer_
* the output file can be found at `...src/main/resources/output/outputElementDetection.txt`