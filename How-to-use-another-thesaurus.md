Currently, the AgroTagger is used to work with AGROVOC and, especially, with the English version of the thesaurus. But, since it is based on MAUI, the AgroTagger can be used with any SKOS thesaurus, after some configurations. To use your own vocabulary you need two files:
- the SKOS file of your vocabulary
- the vocabulary model, build by MAUI during the training  

Then, when you run the AgroTagger, you have to specify the usage of a new thesaurus with some command line parameters (see [Java Applications](https://github.com/agrisfao/agrotagger/wiki/Java-Applications) to learn more).

***

About the SKOS file, it is a file containing only the following predicates: _rdf:Description_, _skos:prefLabel_, _skos:altLabel_, _rdf:type_, _skos:narrower_, _skos:broader_. SKOS-XL is not supported. As an example:  
  
`<rdf:Description rdf:about="http://aims.fao.org/aos/agrovoc/c_24900">  `  
 `<skos:prefLabel xml:lang="en">Shoeing</skos:prefLabel>  `  
`</rdf:Description>  `  
`<rdf:Description rdf:about="http://aims.fao.org/aos/agrovoc/c_3087">  `  
 `<skos:prefLabel xml:lang="en">Free range husbandry</skos:prefLabel>  `  
`</rdf:Description>   `  
`<rdf:Description rdf:about="http://aims.fao.org/aos/agrovoc/c_6162">  `  
 `<skos:altLabel xml:lang="en">Preying</skos:altLabel>  `  
 `<skos:altLabel xml:lang="en">Prey</skos:altLabel>  `  
`</rdf:Description>  `  
`<rdf:Description rdf:about="http://aims.fao.org/aos/agrovoc/c_24900">  `  
 `<rdf:type rdf:resource="http://www.w3.org/2004/02/skos/core#Concept"/>  `  
`</rdf:Description>  `  
  
The file should we saved with the extension _rdf.gz_. You can place the file in _data/vocabularies_ directory.


***

Now it is time to build a new model, in order to train MAUI and the AgroTagger to use the SKOS file you have provided. What you basically needs is:
- A set of documents as _.txt_ files
- For each document provided, a file _.key_ with the same name of the document must contain some keywords already generated for that file (probably, maually generated)
- Run MAUI model builder  

The Java code to run MAUI and the documentation are available on [Google Code](https://code.google.com/p/maui-indexer/). The generated model should be place at root level of the application (at the same position of the file _fao780_)




