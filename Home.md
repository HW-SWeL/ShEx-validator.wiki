Welcome to the ShExDemo wiki!

Please feel free to add more detail and add more pages.

# Project Description Links
* [Project Document: HCLS Dataset Description Validator](https://docs.google.com/document/d/1jZqdd05qmA8fFMllpc4faVLFXHEBxm5CScU-nXRP2Lk/edit) (Requires author's permission to view)
* [Most up to date HCLC Dataset Description GitHub branch](https://github.com/joejimbo/HCLSDatasetDescriptions/tree/WorkingExample)
* [Most up to date HCLC Dataset Description HTML](http://htmlpreview.github.io/?https://github.com/joejimbo/HCLSDatasetDescriptions/blob/master/Overview.html)
* [OLD W3C Dataset Descriptions: HCLS Community Profile](http://www.w3.org/2001/sw/hcls/notes/hcls-dataset/)
* [Shape Expressions Primer](http://www.w3.org/2013/ShEx/Primer) - A general introduction to the Shape Expressions language

# Past Implementations
* [Eric Prud'hommeaux's](http://www.w3.org/People/Eric/) Version 
    * [ShEx demo GitHub Repo](https://github.com/ericprud/ShExDemo) - We forked this!
    * [Simple ShEx demo] (http://www.w3.org/2013/ShEx/SimpleShExDemo)
    * [Fancy ShEx demo](http://www.w3.org/2013/ShEx/FancyShExDemo) 
    * [ShExDemo.js](https://github.com/ericprud/ShExDemo/blob/master/demobits/ShExDemo.js) - Important part of the system
* Alasdair Gray's 
    * [HCLS Validator GitHub Repo](https://github.com/AlasdairGray/HCLSValidator)
    * [Online stable demo](http://www.macs.hw.ac.uk/~ajg33/HCLSValidator)
    * [Online latest demo](http://htmlpreview.github.io/?https://github.com/AlasdairGray/HCLSValidator/blob/master/index.html)
    * [hcls-validator.shex](https://github.com/AlasdairGray/HCLSValidator/blob/master/hcls-validator.shex)
* OpenPHACTS Validator (supports almost all syntaxes)
    * [GitHub Repo](https://github.com/openphacts/Validator)
    * [Online Validator](http://openphacts.cs.man.ac.uk:9091/QueryExpander/validate)
* RDF syntax translator
    * [RDF Translator](http://rdf-translator.appspot.com/)
    * [BitBucket Source](https://bitbucket.org/alexstolz/rdf-translator/src)

# Syntaxes
* [Turtle (Terse RDF Triple Language)](http://en.wikipedia.org/wiki/Turtle_(syntax)) - Parsed by N3.js
* [TriG syntax](http://en.wikipedia.org/wiki/TriG_%28syntax%29) - Parsed by N3.js
* [N-Triples](http://en.wikipedia.org/wiki/N-Triples) - Parsed by N3.js
* [RDF/XML](http://en.wikipedia.org/wiki/RDF/XML) - Parsed by rdflib.js
* [Notation3](http://en.wikipedia.org/wiki/Notation3) - Parsed by rdflib.js
* [JSON-LD](http://en.wikipedia.org/wiki/JSON-LD) - Parsed by jsonld.js

# Parsers
* [N3.js](https://github.com/RubenVerborgh/N3.js) supports parsing Turtle, TriG, N-Triples and N-Quads
* [jsonld.js](https://github.com/digitalbazaar/jsonld.js) supports parsing JSON-LD
* [rdflib.js](https://github.com/linkeddata/rdflib.js) supports parsing RDF/XML, Turtle and N3

#Tools
* [protege ontology editor](http://protege.stanford.edu/products.php#web-protege) allows to to create an RDF schema in RDF/XML or Turtle

#OpenPHACTS Example
This can be used to generate test data which can be validated using the existing validator. We can then build a ShEx Schema for OpenPHACTS to test the same data against our own validator whilst developing.
* [W3C Dataset descriptor](http://www.openphacts.org/specs/2013/WD-datadesc-20130912/)
* [VoID OpenPHACTS RDF Data Generator](http://voideditor.cs.man.ac.uk/)
* [VoID OpenPHACTS Validator](http://openphacts.cs.man.ac.uk:9090/OPS-IMS/validateVoid)
