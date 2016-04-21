#Searching

##Overview
We struggled to find a way to implement searching for our website's particular stack (Docker, Carina, Python+Flask, MySQL+SQLAlchemy). Unfortunately the best "out of the box" solution for Python and SQLAlchemy currently only works for PostgreSQL databases. Eventually we chose to use [Whoosh](http://whoosh.readthedocs.org/en/latest/intro.html) to index our databases data and allow it to be searchable. 

##Whoosh
Whoosh is a pure Python search engine library for implementing fast searching capabilities for any server that runs Python. Whoosh provides a rich API for creating a directory on which to store indexed data in a compressed way. It isn't a full search engine application itself however it provides the ability to build search engine capabilities. The library allows for designing multiple index schema for how data should stored and an easy to use Writer object on which to add documents (data) to an index based on a provided schema. It also provides multiple flavors of very customizable Query objects on which do query the indexed document data. Furthermore, it offers the machinery of parsing query results and retrieving document information as well as the context (highlight information) for how the documents were found. Whoosh provides a lot more (like way more) capabilities than what is described above but we mainly made use of what is described above. 

##Implementation details