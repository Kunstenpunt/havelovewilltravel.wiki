- [[Home]]
- [[Data input rules]]
- [[Kunstenpunt]]

Data model
- [[Concert|Model Concert]]
- [[Artist|Model Artist]]
- [[ConcertAnnouncement|Model ConcertAnnouncement]]
- [[Country|Model Country]]
- [[Genre|Model Genre]]
- [[GigFinder|Model GigFinder]]
- [[GigFinderURL|Model GigFinderUrl]]
- [[Location|Model Location]]
- [[Organisation|Model Organisation]]
- [[Organisation types model|Model OrganisationType]]
- [[Venue|Model Venue]]

Relations

- [[Relation Concert - Artist|Model RelationConcertArtist]]
- [[Relation Concert - Organisation|Model RelationConcertOrganisation]]
- [[Relation Concert - Concert|Model RelationConcertConcert]]
- [[Relation Artist - Artist|Model RelationArtistArtist]]
- [[Relation Organisation - Organisation|Model RelationOrganisationOrganisation]]
- [[Relation Organisation - External Identifier|Model RelationOrganisationIdentifier]]

Semantics
- [[Organisation types semantics|Semantics Object Type Organisation]]
- [[Concert - Organisation semantics|Semantics Relation Type RelationConcertOrganisation]]
- [[Concert - Artist semantics|Semantics Relation Type RelationConcertArtist]]
- [[Artist - Artist semantics|Semantics Relation Type RelationArtistArtist]]
- [[Concert - Concert semantics|Semantics Relation Type RelationConcertConcert]]
- [[Organisation - Organisation semantics|Semantics Relation Type RelationOrganisationOrganisation]]

Merge functionalities
- [[Merge Concerts|Model ConcertsMerge]]
- [[Merge Organisations|Model OrganisationsMerge]]
- [[Merge Locations|Model LocationsMerge]]

Automation
- [[Venue to Organisation|Automatization Venue to Organsiation Algorithm]]
- [[Venue to Location|Automatization Venue to Location]]
- [[Concert Announcement to Concert|Automatization ConcertAnnouncement to Concert Algorithm]]
- [[Delete concerts and ignore ConcertAnnouncements|Delete concerts and ignore ConcertAnnouncements]]
- [[Delete concerts and delete ConcertAnnouncements|Delete concerts and delete ConcertAnnouncements]]

QA Lists and procedures
- [[Concerts without Organisations]]
- [[Concerts without Artists]]
- [[Organisations without Concerts]]
- [[Concerts with multiple organisations in different locations]]
- [[Organisations without latitude and longitude]]
- [[Organisations without genre]]
- [[Organisations without disambiguation]]
- [[Concerts without latitude and longitude]]
- [[Concerts without genre]]
- [[Concerts without titles]]
- [[Artists without genre]]
- [[Announcements wo/ concert]]
- [[Concerts wo/ announcements]]
- [[Venues wo/ organisation]]
- [[Organisations wo/ venues]]
- [[Organisations without locations]]
- [[Organisations without concerts]]
- [[Cities without countries]]

Batch operations
- [[Remove duplicated relations]]

Development
- [[Keep production db in sync with development db]]
- [[Continuous Integration with GitHub Actions and Heroku]]