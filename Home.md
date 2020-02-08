# Havelovewilltravel documentation

Havelovewilltravel is a project to automatically aggregate [[ConcertAnnouncements|Model ConcertAnnouncement]] from gigfinder platforms such as Facebook, SongKick, BandsInTown and Setlist.fm. [[Artists|Model Artist]] and their references to these gigfinder platforms are maintained via Musicbrainz.

These platforms contain many ConcertAnnouncements, some of which are duplicated across the platforms. Havelovewilltravel does a best effort to automatically de-duplicate such ConcertAnnouncements into [[Concerts|Model Concert]], which refer to the (multiple) ConcertAnnouncement(s).

Simultaneously, other information is also subjected to automatic best efforts to maintain data quality, i.e. [[Venue|Model Venue]] and [[Organisation|Model Organisation]] information and [[Location|Model Location]] information.

However, despite these automatic data quality rules, some manual quality assurance is needed. The speed and quantity with which the information can be aggregated prohibits us from maintaining the data in spreadsheets. Therefore, we are developing a Data Management Tool for ConcertAnnouncements.

"hlwtadmin" is a Python on Django web application that handles 
- the automatic aggregation of concert announcements (via APIs and screenscraping), 
- the rule engine to improve data quality semi-automatically, and 
- a dashboard and tooling for manual Quality Assurance.

This tool is being developed by Tom and Quinten at Kunstenpunt, Belgium.

We are working on the data model
- Model Concert
- Model Artist
- Model ConcertAnnouncement
- Model Country
- Model Genre
- Model GigFinder
- Model GigFinderUrl
- Model Location
- Model Organisation
- Model Venue

Relations between these models
- Model RelationArtistArtist
- Model RelationConcertArtist
- Model RelationConcertConcert
- Model RelationConcertOrganisation
- Model RelationOrganisationOrganisation

Some semantics for these models and relations
- Model OrganisationType see also Semantics Object Type Organisation
- Model RelationConcertOrganisationType see also Semantics Relation Type RelationConcertOrganisation
- Model RelationArtistArtistType see also Semantics Relation Type RelationArtistArtist
- Model RelationConcertConcertType see also Semantics Relation Type RelationConcertConcert
- Model RelationOrganisationOrganisation see also Semantics Relation Type RelationOrganisationOrganisation

Some merge functionalities
- Model ConcertsMerge
- Model OrganisationsMerge

The automated rule engine
- Automatization ConcertAnnouncement to Concert Algorithm

