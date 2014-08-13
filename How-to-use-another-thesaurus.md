Currently, the AgroTagger is used to work with AGROVOC and, especially, with the English version of the thesaurus. But, since it is based on MAUI, the AgroTagger can be used with any SKOS thesaurus, after some configurations. To use your own vocabulary you need two files:
- the SKOS file of your vocabulary
- the vocabulary model, build by MAUI during the training  

About the SKOS file, it is a file containing only the following predicates: _rdf:Description_, _skos:prefLabel_, _skos:altLabel_, _rdf:type_, _skos:narrower_, _skos:broader_. SKOS-XL is not supported. As an example:  
  
`<rdf:Description rdf:about="http://aims.fao.org/aos/agrovoc/c_24900">  `  
\t`<skos:prefLabel xml:lang="en">Shoeing</skos:prefLabel>  `  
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
  
The file should we saved with the extension _rdf.gz_.



