As an example of the AgroTagger output, we can consider the following NTRIPLE file. To get it, the three JAVA cores application were executed using the following parameters:  
  
- `java org.fao.oekc.autotagger.main.DownloadFiles data/sources/crawler_result.txt data/documents nutchOutput`  
- `java org.fao.oekc.autotagger.main.MauiAutoTaggerKey data/documents`   
- `java org.fao.oekc.autotagger.main.ProduceMappingTable data/sources/crawler_result.txt data/documents rdfnt`  
  
As it is clear, since the _DownloadFiles_ was executed without setting the optional parameter "extractTitles" to FALSE, the AgroTagger extracted not only AGROVOC URIs, but also titles and descriptions. This is the output:  
  
`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://semagrow.eu/rdf#CrawledDocument> .`
  
`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/title> "Word Pro - Hoshizaki.lwp" .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_24778> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_27496> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_12332> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_2724> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_331243> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_4268> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_7280> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_3673> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_8504> .`  

`<http://www.eje.cz/pdfs/eje/2008/04/01.pdf> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_5449> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://www.w3.org/1999/02/22-rdf-syntax-ns#type> <http://semagrow.eu/rdf#CrawledDocument> .`  
  
`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_24026> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_5739> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_3032> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_33995> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_2807> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_15911> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_6662> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_15974> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_3131> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_2809> .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/title> "Mythbusting 101: Organic Farming &gt; Conventional Agriculture | Science Sushi, Scientific American Blog Network" .`  

`<http://blogs.scientificamerican.com/science-sushi/2011/07/18/mythbusting-101-organic-farming-conventional-agriculture/> <http://purl.org/dc/terms/description> "People believe a lot of things that we have little to no evidence for, like that vikings wore horned helmets or that you can see the ... " .`  
