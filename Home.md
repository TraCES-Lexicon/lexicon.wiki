# A Geez Lexicon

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

### lexicon app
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

### 

## roadmap 

## timeline

## roles and responsibilities

## requirements

lexicon backend and frontend requirement are listed in this repo as issues with appropriate labels.
[Dictionary requirements are here](https://github.com/SChAth/dillmann/issues)
