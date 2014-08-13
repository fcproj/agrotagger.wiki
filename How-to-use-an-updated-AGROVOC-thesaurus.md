The AgroTagger is used to work with AGROVOC and, especially, with the English version of the thesaurus (even if the package is already provided with a French and a Spanish versions). If you want to update AGROVOC (for instance, because the thesaurus itself has been updated) and/or if you want to re-train MAUI, you need:
- the SKOS file of the new AGROVOC version/language, in RDF/XML serialization 
- in case you are using AGROVOC in a language different from English, Spanish, French, Italian, and Portugese, you need to generate a mapping file to link an AGROVOC string to a URI.
- in case you want to re-train MAUI, you need the vocabulary model built by MAUI during the training 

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

In case you are using AGROVOC in a language different from English, Spanish, French, Italian, and Portugese, you need to generate a mapping file to link an AGROVOC string to a URI. The mapping file is located in _data/vocabularies_ and its named _agrovocURILabelMappings.txt_. It is used by the Java application **ProduceMappingTable** to generate an RDF file as output, since MAUI generates only labels. The file provided in the package contains mappings for English, Spanish, French, Italian, and Portugese. To use another language, simply update this file or substitute it with a new one (it is important that the filename is _agrovocURILabelMappings.txt_). This file is a TAB separator file, where the first column is an AGROVOC URI, and the others are AGROVOC labels in different languages. As an example:  
`http://aims.fao.org/aos/agrovoc/c_4788|methods|Metodi|Métodos|Método|Méthode|`
`http://aims.fao.org/aos/agrovoc/c_2208|design|Progetto|Diseño|Design|Conception|`  
You can add  another column, or create a new file (also with only two coumns: URI and label).



***

If you want to re-train MAUI and build a new model, what you basically need is:
- A set of documents as _.txt_ files
- For each document provided, a file _.key_ with the same name of the document must contain some AGROVOC keywords already generated for that file (probably, maually generated)
- Run MAUI model builder  

The Java code to run MAUI and the documentation are available on [Google Code](https://code.google.com/p/maui-indexer/). The generated model should be place at root level of the application (at the same position of the file _fao780_)




