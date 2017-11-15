# A Geez Lexicon

## target groups
same as the GETA tool. 

## general structure of the resources of HLCES
![Model](https://docs.google.com/drawings/d/1hTlhaG9gYfpRJT2iE9gIFZJVva0VrjFNWTLSIKjhp2U/pub?w=1312&h=716)

The tool developed in this repo is the lexicon software component, querying and serving different APIs, especially the Dillmann and the Beta Masaheft APIs as resources.

The intereface to this tool is a self standing app querying the lexicon tool api.

## products list
* lexicon tool : needs to perform analysis of strings and patterns, query source data annotated and not and return meaningfull results ready for display in a website.
* lexicon app : offers the services of the lexicon api and displays the results returned.
* [Geez dictionaries online](https://github.com/SChAth/dillmann)
* definition of BM API for interrogation from Lexicon tool
* definition of Dillmann API for interrogation from lexicon tool
* definition of Lexicon API for interrogatio from lexicon app

![Lexicon API interaction with sources](https://docs.google.com/drawings/d/1YPHs8YHgxUwVE-CEQPJsS3FdHur7ph6S-oqaXY8DKio/pub?w=960&h=720)

### lexicon tool

Responsible: [@sdruskat](http://github.com/users/sdruskat/)

Specifications: <https://swaggerhub.com/apis/sdruskat/traces-lexicon-api/1.0.0-SNAPSHOT>

The lexicon app will enforce a structure on the data, doing computation to analyze strings and patterns and to return alternatives and results 

[lexicon model](https://github.com/TraCES-Lexicon/lexicon/row/master/LexiconModell.pdf)

* This tool should take as input any single word and split it into parts determining as much as possible of its structure and possible roots. 
* It should output this information as a list of possible matching roots and as well as the result of the analysis performed.
* The geez or transcription string should be mapped to an alphanumeric pattern in a dictionary of arrays representing the fidel.
* The vocalic patterns should be stored separately
* The possible prefixes and suffixes should be stored separately as patterns
* The returned alphanumeric representation should be parsed to be split in any possible units of meaning
* Each unit with meaning should be analyzed to recognize the vocalic schema (numeric series) and the letter series used to compose the expected lemma
* computed patterns from source texts should be analyzable

### lexicon interface website

On a set of different imputs will display: 
* results from the lexicon which will contain links to relevant API calls to the Dictionary and Texts sources
* will visualize and allow interaction with the API results returned. 

On the input of any geez or normalized/transcribed string will return using the morphological tool a series of possible matches. This will be used from the lexicon tool to query The Digital Dillmann (and eventually other dictionaries) to get definitions and links to selected examples in the dictionaries
BM to return a KWIC list of text records containing the string or alternative morphological variations of it
Interrogate for quantities the BM corpus
The Traces annotated corpus
It will interrogate these data sources and mash up the returned results to offer the use the views needed in the lexicon.
On request it will use the ROOT TOOL to compute variants and derivated forms from a given root as in https://sedra.bethmardutho.org/lexeme/paradigm 
The visualization will be presented as in http://cal.huc.edu/oneentry.php?lemma=ktb%20V&cits=all
And query again the above mentioned data sources
The lexicon will allow users to add further annotations not directly editing the data but adding a layer of annotations in a format and with a method to be defined 



## roadmap 
TraCES annotated data should be moved to Beta Masahefts
logic of the tool should be set in place and start to be testable.
BM and Dillmann API to be defined
Lexicon API defined
LExicon Website development

### timeline

## roles and responsibilities

## requirements

lexicon backend and frontend requirement are listed in this repo as issues with appropriate labels.
[Dictionary requirements are here](https://github.com/SChAth/dillmann/issues)
