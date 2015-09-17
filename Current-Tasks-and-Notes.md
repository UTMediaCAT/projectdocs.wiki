Image preservation and style sheets preservation
* WarC vs Zotero-like ability to snapshot? Jai: snapshot is possible.
* Jai (Sept 24th) will look into having a more robust WARC file for each item

Upgrade Newspaper/Python
* newspaper: upgrading python and then this will run, and moved to digital ocean -- done 
* hope to have the IP address for the MedCAT -- Yuya emailed.

Optimizing plan b crawler:
* multi-thread on single site: where one process is downloading/queuing and one process is analyzing metadata 
* multi-threading for multiple sites: leave for later
* question regarding regular expressions, and whether there should be some kind of automated interface to alert user of url patterns or subdomains that are not bringing up hits - we'll think about this.
* remember what's not an article - Not yet assigned
* a way to discover new articles, eg "this week's stories"  - Not yet assigned
* 3rd party search - Not yet assigned

Test plan B on NYT, CNN, BBC 
* dependent on upgrading python, perhaps by Sep 17th, if not Sep 24th
** upgrade is done, "crawler straying off" issue - crawler seems to get stuck in video or other path: Yuya will look for ways to produce a "regular expression" of URL (white/black list) 
** problem that the crawler is treating the same url as distinct urls - William has a solution (Sep 24th) 
** code needs to be modified so it doesn't skip something
** question: does anyone get mad at us, kick out our user agent.

Alias/Tags
* Jai has written code for scope alias and tags, needs to be tested, leave for now.

CSS Selectors
* Vinnie & Alejandro learned how to find css selectors, Vinnie will try to do a few for Sep 24th.

Team
* Alejandro will email Paul for the possible other developer. -- leave it for now

Location
* when DSU takes over MediaCAT web app, then we will look into having a UTSC subdomain.