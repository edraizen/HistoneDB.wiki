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
- Add canonical histone for every organism having a variant.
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
- Add variant features functionality - 2 days
- Construct variant features sets for histones, add the functionality to summary page and msa annotations - 5 days 
- Fix Filters - 1 day
    - What errors are you getting?
- Fix MSA view - 1 day
    - Logo now displays
    - The next step is to figure out which sequence should have the features. The BioJS has the bug where features have to be displayed underneath a sequence, not on top of the the msa for all sequences. I got around this by adding the canonical on top and adding the features to it. Should it be added back at least on the popup page?
    - What about getting rid of the modal and putting it below the table or on a new page?
- Fix Basket - 1 day - FIXED
- Fix analyze seqs - 1 day - FIXED
    - MSA now works, what else do you think would be useful on that page?
    I also cannot reproduce the csrf error.
- extract subsets from these MSAs instead of running muscle every time - 1 day

Bugs
------------
- Check why H2A Zea maize is classified as unknown.



Current estimated time to completion
========
16 days