# TBXTools

## Introduction

TBXTools ([Oliver, 2015](https://www.aclweb.org/anthology/R15-1062.pdf)) is a Python class that provides methods to perform a set of terminology extraction and management tasks. Using this class, Python programs performing state-of-the art terminology extraction tasks can be written with few lines of code. A completely new version of TBXTools have been developed. The old version stored most of the data in memory and this provoked memory problems when working with large corpora. The new version of TBXTools uses a SQLite database to store all the data of a given terminology extraction project, allowing to work with very big corpora in standard computers with no available memory restrictions. Using this database we can open again a project and we can continue to work in the project.

To use TBXTools in our scripts we simply have to import TBXTools in our scripts (TBXTools.py should be in the Python path or in the same folder than our script). In the following example (program0.py) we can see an example on how to import TBXTools, create an extractor object and create a new project:

`from TBXTools import *`

`extractor=TBXTools()`

`extractor.create_project("project.sqlite","eng",overwrite=True)`

## TBXTools projects SQLite database

TBXTools projects are stored as SQLite database. If we run the above program a sqlite database (project.sqlite) will be created. As TBXTool projects are sqlite3 databases we can use sqlite3 to open them and inspect its content:

`sqlite3 project.sqlite`

If we write:

`.tables`

We can see the different tables:

`configuration         sl_exclusion_regexps  tl_exclusion_regexps`

`evaluation_terms      sl_inner_stopwords    tl_inner_stopwords `

`exclusion_noterms     sl_morphonorm_rules   tl_morphonorm_rules`

`exclusion_terms       sl_stopwords          tl_stopwords       `

`index_pt              sl_tagged_corpus      tl_tagged_corpus   `

`linguistic_patterns   tagged_ngrams         tokens             `

`ngrams                term_candidates    `

`sl_corpus             tl_corpus`