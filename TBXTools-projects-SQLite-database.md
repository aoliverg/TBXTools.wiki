TBXTools projects are stored as SQLite database. If we run the following code a sqlite database (project.sqlite) will be created.

`from TBXTools import *`

`extractor=TBXTools()`

`extractor.create_project("project.sqlite","eng",overwrite=True)`


As TBXTool projects are sqlite3 databases we can use sqlite3 to open them and inspect its content:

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