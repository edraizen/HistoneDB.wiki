Here is a TODO list as of 14 august.

Please, make a note near every TODO if you are working on it, or the TODO is done.

TODOs
=====

What's ready for testing
------

Summary tabs of histone types:
http://mwebdev2.ncbi.nlm.nih.gov/projects/histonedb/index-current.fcgi/type/H2A/
http://mwebdev2.ncbi.nlm.nih.gov/projects/histonedb/index-current.fcgi/type/H2B/
http://mwebdev2.ncbi.nlm.nih.gov/projects/histonedb/index-current.fcgi/type/H3/
http://mwebdev2.ncbi.nlm.nih.gov/projects/histonedb/index-current.fcgi/type/H4/
http://mwebdev2.ncbi.nlm.nih.gov/projects/histonedb/index-current.fcgi/type/H1/

Description at summary pages of variants, pages like
http://mwebdev2.ncbi.nlm.nih.gov/projects/histonedb/index-current.fcgi/type/H2A/variant/H2A.Z/

Sequence previews at Curated sequences tabs
http://mwebdev2.ncbi.nlm.nih.gov/projects/histonedb/index-current.fcgi/type/H3/
click "Curated sequences" tab

Data related
-----------
- Check/modify variant and canonical descriptions where lacking.
To do it modify these files
https://github.com/edraizen/HistoneDB/blob/master/static/browse/info/variants.json
https://github.com/edraizen/HistoneDB/blob/master/static/browse/info/types.json
- Add canonical histone for every organism having a variant. -ALEXEY WORKING on that
To do it, modify fasta files in subdirs of this dir
https://github.com/edraizen/HistoneDB/tree/master/static/browse/seeds
- Construct seed msa  for histone types from all variants - 1 day
To do it, modify H1.fasta, H3.fasta and so on in this dir
https://github.com/edraizen/HistoneDB/tree/master/static/browse/seeds
- Mine variant features data (software part not ready yet)
- Check all H1s. - some have only 1 sequence, write their description. (Checked there is only only 1 Ubiquitin ligase)
    - They all have at least 2 sequences now
- Update help

Software related
----------
- Add variant features functionality - 2 days - FIXED
    - Add features to https://github.com/edraizen/HistoneDB/blob/master/static/browse/info/features.json, following that format
    - Wrote a parser for that format and adds to a new Feature model
    - hist_ss has a new function called get_variant_features that takes in a Sequence model object and returns the dictionary of position based on the variant
    - Will test once we add variants using that format 
- Construct variant features sets for histones, add the functionality to summary page and msa annotations - 5 days 
- Fix Filters - 1 day
    - still some strange errors
- Fix MSA view - 1 day
    - Add consensus and annotate it.
    - Get rid of the modal and putting it below the table
- extract subsets from these MSAs instead of running muscle every time - 1 day

- Fix Basket - 1 day - FIXED
- Fix analyze seqs - 1 day - FIXED


Bugs
------------
- Check why H2A Zea maize is classified as unknown.



Current estimated time to completion
========
16 days