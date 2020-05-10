# Havelovewilltravel documentation

Havelovewilltravel is a project to extract, automatically aggregate (deduplication, data normalisation, ...) and manually clean [[ConcertAnnouncements|Model ConcertAnnouncement]] from gigfinder platforms such as Facebook, SongKick, BandsInTown and Setlist.fm. [[Artists|Model Artist]] and their references to these gigfinder platforms are maintained via Musicbrainz.

The aforementioned gigfinder platforms contain ConcertAnnouncements in great amounts. Some of the announcements are duplicated across the platforms as artists, their management or the concert halls promote the event. Havelovewilltravel does a best effort to automatically de-duplicate and normalise such ConcertAnnouncements into [[Concerts|Model Concert]], which may then refer to (multiple) ConcertAnnouncement(s).

Simultaneously, other information is also subjected to automatic best efforts to maintain data quality, i.e. [[Venue|Model Venue]], [[Organisation|Model Organisation]] and [[Location|Model Location]] information. However, despite these automatic data quality rules, some manual quality assurance is needed.

The speed and quantity with which the information can be aggregated prohibits us from maintaining the data in spreadsheets. Therefore, we are developing a Data Management Tool for ConcertAnnouncements.

"hlwtadmin" is a Python on Django web application that handles 
- the automatic aggregation of concert announcements (via APIs and screenscraping), 
- the rule engine to improve data quality semi-automatically, and 
- a dashboard and tooling for manual Quality Assurance.

This tool is being developed by Tom and Quinten at Kunstenpunt, Belgium. Any help is greatly appreciated.
