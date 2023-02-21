Welcome to the SEC-440-01-Systems-Security wiki!

- Find (or write) a tiered Web Application that makes use of a remote relational database (Wordpress, Django, wiki.js or similar).  Your job is to make your application's presentation and business/logic redundant.  You have been provided three new Ubuntu Server Virtual machines with which to make this happen (hooray for netplan).  Here's two sample demos.

![](https://github.com/Derekbouvia/SEC-440-01-Systems-Security/blob/main/wiki_images/Week%206%2C7%20snip%201.PNG)

## Requirements

- Your presentation layer (the website) should be redundant across web1 and web2 (you did this with an index page in week 3 on web1 and web2)
- Your application should be integrated with a remote and redundant database that can still operate with an outage of one or more of its database servers.
- Your architecture should make use of redundant addresses such that your application is not pinned to an IP address that is liable to be unavailable if the server goes down.  For instance, your remote database IP should be virtual.

## Wordpress