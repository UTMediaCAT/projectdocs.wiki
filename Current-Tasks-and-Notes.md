Image preservation and style sheets preservation
* WarC vs Zotero-like ability to snapshot? Jai: snapshot is possible. Kim writes why WARC is far preferable. Problem: not easy to WARC a javascript
* PhantomJS:  does a PDF of the webpage, but the "print-out" version, doesn't have selectable text (not good)
* WKHTMLtoPDF: renders most of the javascript, linux-version
* Chrome extension works but it is very dependent, one possibility is to have an auto-clicker that runs through Chrome--seems to work best, but would need to have an instance of chromium to handle it
* Selenium: another project -- checking into it. 
* Chrome javascript is available, but it isn't trivial to automate. Question: does the DSU have WARC'ing functionality they can give us? Maybe talk to Anya before going to all the trouble.
* Yuya/Roger also looking at Warc issue

Test plan B on NYT, CNN, BBC 
* dependent on upgrading python, perhaps by Sep 17th, if not Sep 24th
- unicode issue that needs to be tested, but it has been incorporated.
- upgrade is done, "crawler straying off" issue - crawler seems to get stuck in video or other path: Yuya will look for ways to produce a "regular expression" of URL (white/black list) 
-- Yuya has implemented a filter, so that user can manually insert black list: either normal string or reg ex.
- problem that the crawler is treating the same url as distinct urls - William has a solution (Sep 24th) - fixed
- code needs to be modified so it doesn't skip something - fixed
- question: does anyone get mad at us, kick out our user agent?

CSS Selectors
* Vinnie & Alejandro learned how to find css selectors, Vinnie will try to do a few for Sep 24th.
* Vinnie has done most of the sites, and had trouble with two sites
* in addition to CSS selector: need reg ex to identify the metadata, eg. if author says "by Name", need reg ex that can strip out "by". So Vinnie will eventually need to write the regex for each site where there's an issue. -- not for now.
* Alejandro will send a list of sites to add to Vinnie, and Yuya will run an instance that won't be infinite to find which sites are not working for author/date/timestamp pick up - Sep 24

Alias/Tags
* Jai has written code for scope alias and tags and cache, needs to be tested - OCt 1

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



Team
* Alejandro will email Paul for the possible other developer. -- leave it for now

Location
* when DSU takes over MediaCAT web app, then we will look into having a UTSC subdomain.