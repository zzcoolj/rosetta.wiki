I've tried to annotate the translation techniques in the French translation. The corpus comes from [here](https://fr.wikisource.org/wiki/Les_Aventures_de_Huck_Finn/Texte_entier), which was published in 1886. There are 34 chapters inside (the English version has 43 chapters). As Ronald said, it's very hard to work on this version, since it's a rewriting/recreation instead of a translation. I've seen that the German translation also has 34 chapters, perhaps it's the same case? 

I've also annotated the first Chinese chapter. The corpus was extracted from a pdf, then transformed into a tagged text. The paragraph counts are very similar with English ones. 

I used Yawat to work on the annotation. You can check the readOnly and handsOn versions on this [website](https://pakin.limsi.fr/cgi-bin/cgi/yawat.cgi), **the login and password are both "huck"**. 
In readOnly version, you can only see the alignments that I did. 
In handsOn version, you'll need **Firefox** (version 67 or before). You can right click on aligned spans to see the labels in the pop-up menu. You can also try to do your own annotation. 

The French version has many rewritings, and this could also happen for other languages. Yawat is not a suited tool anymore, since it's designed for conducting word alignment. To simplify the annotation work, I suggest the following list of specifications, which we can regularly update: 

* each annotator has an account to save their annotations. 

* should we allow annotators to view other annotators' annotation?  

* annotator can select a span of text (instead of doing word-for-word alignment), then give a label. The selection and alignment should be easy, because some aligned spans could be long.  

* it's possible to conduct discontinuous alignment.  

* the label should be visible when the mouse is hovered on a chosen span of text.  

* the saved format of sentence/phrase alignments is important to consider, which should be easy for automatic processing to constitute a machine learning dataset. 

* Yawat only works on specific versions of Firefox. The new tool should not have this constraint. 

* annotators could have the need to modify certain tokenizations when they annotate, and this will have an impact on the alignment indices. It's important to handle this. 

* annotators could want to correct misspellings in the corpus 



 






 