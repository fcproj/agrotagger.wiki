As an example of the AgroTagger output, we can consider the following NTRIPLE file. To get it, the three JAVA cores application were executed using the following parameters:  
  
- `java org.fao.oekc.autotagger.main.DownloadFiles data/sources/crawler_result.txt data/documents nutchOutput`  
- `java org.fao.oekc.autotagger.main.MauiAutoTaggerKey data/documents`   
- `java org.fao.oekc.autotagger.main.ProduceMappingTable data/sources/crawler_result.txt data/documents rdfnt`  
  
As it is clear, since the _DownloadFiles_ was executed without the optional parameter "extractTitles", the AgroTagger extracted not only AGROVOC URIs, but also titles and descriptions. This is the output:  
  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_25804> .
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_4420> .
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_330966> .
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_3678> .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_1118> .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_3861> .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_4054> .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_3032> .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_6491> .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/subject> <http://aims.fao.org/aos/agrovoc/c_32380> .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/description> " International Journal on Food System Dynamics  " .  
<http://131.220.45.179/ojs/index.php/fsd/information/readers > <http://purl.org/dc/terms/title> "Information For Readers"  