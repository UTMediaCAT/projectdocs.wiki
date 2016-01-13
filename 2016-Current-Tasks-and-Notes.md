# Open Issues in Github
https://github.com/UTMediaCAT/Voyage/issues

# IITS Server Move
* clear out VMs on Digital Ocean--Roger will check with Jai & Yuya
* decided on VM type and size

# Optimization
* Roger is working on WARC and Crawl processes that take up so much memory, and can cause crashes

# UI:
* Roger will check with Jai about implementing Source/Referring split for data, and ensure that we are WARCing source URLs
* adding a language column to the database
* 

# Database
* William started it, need to do speed tests, and what happens when visit queues get large. Issue for how Django issues queries. Speed test will start Jan 6, and take 2-3 weeks.
* Yuya can help migrate the database to Django.
* Dec 13: William started test with full log, and on a few websites, with paging-version, to discover what procedures, and then will get the logs to test an instance with paging versus an instance with the database.


#Github issues
* did we resolve duplicates, #43 & 31? if not, how long?
* Dec 13: Vinnie is finding a lot of duplicates.
* going over Github issues, and prioritize them; make product roadmap with necessary features and deadlines
* get data sets from ahRefs, Factiva, Proquest (and mark these datasets, so that can query them specifically in future)
* make timeline for staged ingesting
* make good documentation