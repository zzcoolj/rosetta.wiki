I've tried to annotate the translation techniques in the first available French corpus. It comes from [here](https://fr.wikisource.org/wiki/Les_Aventures_de_Huck_Finn/Texte_entier) and was published in 1886. There are 34 chapters inside (the English version has 43 chapters). As Ronald said, it's very hard to work on this version, since it's a rewriting/recreation instead of a translation. I've seen that the German translation also has 34 chapters, perhaps it's the same case? 

Ronald sent us the more recent French version (not in the public domain yet), translated by Bernard Hœpffner and published in 2008. 
I transformed the corpus from epub to txt and annotated the first chapter. 

I've also annotated the first Chinese chapter. The corpus was extracted from a pdf, then transformed into a tagged text. The paragraph counts are very similar to English ones. (translator and year: Rao Jianhua, 1995)

I used Yawat to work on the annotation. You can check the results on this [website](https://pakin.limsi.fr/cgi-bin/cgi/yawat.cgi), **the login and password are both "huck"**. 
If you want to annotate, you should use **Firefox** (version 67 or before). 
There is a Yawat tutorial at the end of this [pdf](https://yumingzhai.github.io/files/Annotation_guide_EN_FR.pdf).  

The older French version (1886) has many rewritings, and this could also happen for other languages. Yawat is not a suited tool anymore since it's designed for conducting word alignment. To simplify the annotation work, I suggest the following list of specifications, which we can regularly update: 

* each annotator has an account to save their annotations. 

* should we allow annotators to view other annotators' annotation?  

* annotator can select a span of text (instead of doing word-for-word alignment), then give a label. The selection and alignment should be easy because some aligned spans could be long.  

* it's possible to conduct discontinuous alignment.  

* the label should be visible when the mouse hovers on a chosen span of text.  

* the saved format of sentence/phrase alignments is important to consider, which should be easy for automatic processing to constitute a machine learning dataset. 

* Yawat only works on specific versions of Firefox. The new tool should not have this constraint. 

* annotators could have the need to modify certain tokenizations when they annotate, and this will have an impact on the alignment indices. It's important to handle this. 

* annotators could want to correct misspellings in the corpus. But attention: some "misspellings" could be used on purpose to imitate Mark Twain's style.  



 






 