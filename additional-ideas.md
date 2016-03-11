One of the most obvious problems the NewAnnotationPipeline ("Element Detection") exhibits is the fact that there is no evaluation of the detected elements. 

So it is not guaranteed that a scaling or weighting of the detected elements improves the scroring this approach is neglected here. Instead this section gives a short view on a pseudocode which could improve the DictCompare by detecting negations. The idea is to count postive and negative elements just like before but if there is a negation in the same sentence as the detected element invert its value.   

***
**Improve DictCompare / Emoticons**  

* program betterDetection (search for elements and negation in the same sentence)
  * ReadElementDictionary()
  * ReadNegationsDictionary()
  * for all sentences:
    * search for positive or negative element
    * search for negations
    * if (element == positive):
      * if (negation found == true): count negative++
      * else: count positive++
    * if (element == negative):
      * if (negation found == true): count positive++
      * else: count negative++   
* end program betterDetection

***
So there is no dictionary of negations it must be created manually. Because of this it seems also appropriate to use a lemmatizer, allowing to find more negations even with a smaler dictionary.

A lemmatizer could also improve the detection of the positive and negative elements. In this project it was not used yet since it caused some errors.