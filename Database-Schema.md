## Basic Schema

### Source tables
These tables contain the imported source files, which have been converted from CSV and Excel format using a various scripts and techniques. The `src_all` and `src_all_doc` tables merge the other tables, using a reduced and standard set of columns. The `src_all_doi` table only pulls in sources that have a DOI field. The other tables preserve the columns of their source files.
* src_engineeringvillage
* src_ieee
* src_scopus
* src_ini
* src_all
* src_all_doi

### Corpus tables
* word
* doc
* docword
* bigram

### Model tables
* topic
* doctopic
* doctopic_long
* topicword
* topicword_long
* topicphrase
  