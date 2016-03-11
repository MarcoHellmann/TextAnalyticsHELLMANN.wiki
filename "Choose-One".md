The idea of this pipeline is to ascribe each document (Tweet) the same sentiment. To get the best result choose the most occuring sentiment. 

The **"Choose One"** is executed by the **AnnotationPipeline** found at `../src/main/java/de.unidue.langtech.teaching.pp.pipelines`.

The following section gives a short overview of the pipeline structure. In consideration of the simplicity of this idea no detailed information are needed. For detailled information on the Reader, PipelineEvaluator or Printer look at the [[details]] section of "Element Detection" since they are the same classes. 
***
**NewAnnotationPipeline:**
   
1. _**Reader:**_
  * reads "Tweets" into seperated documents  
  * sets all needed annotation types to default
  * used data come from the official SemEval-2015 task 10      

2. _**[Baseline:](https://github.com/MarcoHellmann/TextAnalyticsHELLMANN/blob/master/de.unidue.langtech.teaching.pp.hellmann/src/main/java/de/unidue/langtech/teaching/pp/sentiment/Baseline.java)**_
  * ascribe each document (Tweet) the same sentiment
  * the sentiment to ascribe can be defined by the input parameter (not mandatory)
    * so there are more positive than negative Tweets the dafault value is positive 

3.  _**PipelineEvaluator:**_
  * evaluates the Element Detection (NewAnnotationPipline) according to the official SemEval scoring   

4.  _**Printer:**_
  * prints the results of the Word Detection, the Emoticon Detection and its evaluation in a textfile 

 
***
**Output:**
* the consol gives the status of the programm and the scoring
* the printed textfile gives detailed information on every processed document (Tweet), please refer _6. Printer_