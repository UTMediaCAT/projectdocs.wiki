# Image preservation and style sheets preservation
* Oct 1: Roger figure out how to use PhantomJS & WPull to get an html output, which runs javascript. This week Jai/Roger will look to see if it's possible to do direct to WARC (preferable to having an export to WARC or conversion from HTML). If so, that's what we'll use.

## OLD:
* WarC vs Zotero-like ability to snapshot? Jai: snapshot is possible. Kim writes why WARC is far preferable. Problem: not easy to WARC a javascript
* PhantomJS:  does a PDF of the webpage, but the "print-out" version, doesn't have selectable text (not good)
* WKHTMLtoPDF: renders most of the javascript, linux-version
* Chrome extension works but it is very dependent, one possibility is to have an auto-clicker that runs through Chrome--seems to work best, but would need to have an instance of chromium to handle it
* Selenium: another project -- checking into it. 
* Chrome javascript is available, but it isn't trivial to automate. Question: does the DSU have WARC'ing functionality they can give us? Maybe talk to Anya before going to all the trouble.
* Yuya/Roger also looking at Warc issue

# Crawler (Plan B) Test on NYT, CNN, BBC  
* Oct 1st: NYT crashed, cnn.com stuck on transcript.cnn.com, BBC going about half the speed of cnn.com. Next week: figure out an average rate per hour or day. 
* Oct 1st: three instances running. We'll add exception handler to deal with normal breakdowns so that the crawl continues.

# Optimizing plan b crawler:
## multi-threading for multiple sites: 
* Oct 1: William will implement newspaper code for analysis, and Yuya will test it; William/Yuya will also implement a log per web domain per crawl (instead of all together)
* Oct 1: fixes that were implemented to crawler need to be implemented in the multi-thread crawler, needs to be done manually - William

## multi-threading on single site: 
* where one process is downloading/queuing and one process is analyzing metadata 
* leave until later, need to iron out bugs with crawler first.

## notes
* Oct 1: readability issue was implemented over the summer, and this makes the crawl faster, but that also leads to greater instability, the source of the errors we saw this week.
 
* question regarding regular expressions, and whether there should be some kind of automated interface to alert user of url patterns or subdomains that are not bringing up hits - we'll think about this.
* remember what's not an article - Not yet assigned
* a way to discover new articles, eg "this week's stories"  - Not yet assigned
* 3rd party search - Not yet assigned
 
* dependent on upgrading python, perhaps by Sep 17th, if not Sep 24th
- unicode issue that needs to be tested, but it has been incorporated.
- upgrade is done, "crawler straying off" issue - crawler seems to get stuck in video or other path: Yuya will look for ways to produce a "regular expression" of URL (white/black list) 
-- Yuya has implemented a filter, so that user can manually insert black list: either normal string or reg ex.
- problem that the crawler is treating the same url as distinct urls - William has a solution (Sep 24th) - fixed
- code needs to be modified so it doesn't skip something - fixed
- question: does anyone get mad at us, kick out our user agent?

# CSS Selectors
* Oct 1: Vinnie will start looking at the old article database, when available (Yuya setting up), in order to start comparing column entries with timestamp/date and Author and (1) generate a list of problems (like Eldiflor's) and (2) then start to find CSS Selectors.
* Vinnie & Alejandro learned how to find css selectors, Vinnie will try to do a few for Sep 24th.
* Vinnie has done most of the sites, and had trouble with two sites
* in addition to CSS selector: need reg ex to identify the metadata, eg. if author says "by Name", need reg ex that can strip out "by". So Vinnie will eventually need to write the regex for each site where there's an issue. -- not for now.
* Alejandro will send a list of sites to add to Vinnie, and Yuya will run an instance that won't be infinite to find which sites are not working for author/date/timestamp pick up - Sep 24

# Alias/Tags
* Jai has written code for scope alias and tags and cache, needs to be tested - OCt 1

# Upgrade Newspaper/Python
* newspaper: upgrading python and then this will run, and moved to digital ocean -- done 
* hope to have the IP address for the MedCAT -- Yuya emailed.

# Team
* Alejandro will email Paul for the possible other developer. -- leave it for now

# Location
* when DSU takes over MediaCAT web app, then we will look into having a UTSC subdomain.