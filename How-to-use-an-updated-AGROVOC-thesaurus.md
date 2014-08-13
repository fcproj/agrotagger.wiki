The AgroTagger is used to work with AGROVOC and, especially, with the English version of the thesaurus (even if the package is already provided with a French and a Spanish versions). If you want to update AGROVOC (for instance, because the thesaurus itself has been updated) and/or if you want to re-train MAUI, you need:
- the SKOS file of the new AGROVOC version, in RDF/XML serialization
- the vocabulary model, build by MAUI during the training  

Then, when you run the AgroTagger, you have to specify the usage of the new AGROVOC/model with some command line parameters (see [Java Applications](https://github.com/agrisfao/agrotagger/wiki/Java-Applications) to learn more).

***

About the SKOS file, it is an RDF/XML file containing only the following predicates: _rdf:Description_, _skos:prefLabel_, _skos:altLabel_, _rdf:type_, _skos:narrower_, _skos:broader_. SKOS-XL is not supported. As an example of SPARQL query to extract it (in English):  
  
`PREFIX skos: <http://www.w3.org/2004/02/skos/core#>`  
`construct {?s ?p ?o}`  
`WHERE`  
`{?s ?p ?o`  
`FILTER ((((?p = skos:prefLabel) && (lang(?o)="en") )) || ((?p = skos:altLabel) && (lang(?o)="en")) || (?p = skos:broader) || (?p = skos:related) || ((?p = rdf:type) && (?o = skos:Concept)) || (?p = skos:narrower))`  
`}`  
  
The file should we saved with the extension _rdf.gz_ (so, it has to be compressed using the _gzip _command). You can place the file in _data/vocabularies_ directory.


***

If you want to re-train MAUI and build a new model, what you basically need is:
- A set of documents as _.txt_ files
- For each document provided, a file _.key_ with the same name of the document must contain some AGROVOC keywords already generated for that file (probably, maually generated)
- Run MAUI model builder  

The Java code to run MAUI and the documentation are available on [Google Code](https://code.google.com/p/maui-indexer/). The generated model should be place at root level of the application (at the same position of the file _fao780_)




