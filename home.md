Digital Scholarly Editions in the Humanities are the result of critical edition processes, in which analog documents are transcribed into a digital form mostly using markup languages. An essential part of these processes is recognizing entities in already digitized texts.

*NEISS TEI Entity Enricher* (NTEE), developed in the [NEISS project](https://www.neiss.uni-rostock.de), is a software intended to support this step by automatically finding specific entities in texts using neural networks. NTEE makes it possible to enrich text data in [XML-TEI format](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/index.html) with entity elements. 
Due to the fact that each Digital Edition project follows its own markup guidelines, pre-trained neural networks cannot always be used effectively for this named entity recognition task.
With the help of a few manually pre-marked texts, NTEE therefore allowes to train a specified neural network, which then determines entities following the respective edition guidelines.

In addition, NTEE supports the identification of the entities found. This is done on the one hand by the possibility to create and maintain an individual Entity lLibrary for different edition projects and on the other hand by providing suggestions for links to entity datasets retrieved from the wikidata.org and the German National Library databases. These links can then be easily incorporated into the TEI files as identifying references.

<ins>Update v.1.1.2 (21.10.2015): Due to software obsolescence, the installation routines have changed. See the updated instructions in the respective sections for Windows, Linux and Mac.</ins>

This wiki is still work in progress.