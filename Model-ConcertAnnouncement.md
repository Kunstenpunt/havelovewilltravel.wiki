# Attributes

## title
`title = models.CharField(max_length=200)`

### Description
A concertannouncement has a title, which is typically a text description of the artist(s) and venues where the concert took place. This title is not very important.

### Driver of automation
None

### Target of automation
If the title string from the concertannouncement source is NaN (or "nan"), the title is replace by a combination of Artist.name "at" Venue.raw_venue

## artist
`artist = models.ForeignKey("Artist", on_delete=models.PROTECT)`

### Description
A reference to the Artist to which this announcement is related. Note that when several artists perform at the same concert, that this will generate several concertannouncements, as only one artist can be related to a concertannouncement.

### Driver of automation
The [[logic for deduplicating Concerts|Automatization ConcertAnnouncement to Concert Algorithm]] is supported by the Artist object.

### Target of automation
None

## date
`date = models.DateField()`

### Description
It is crucial for ConcertAnnouncements to have a date, as this is one of the main characteristics of a Concert. Note that sometimes, dates can be misleading. Especially data coming from Songkick may refer to festivals by a start- and enddate, without providing an exact date of the concert. This vagueness of concertannouncement dates still needs to be modelled.

### Driver of automation
The [[logic for deduplicating Concerts|Automatization ConcertAnnouncement to Concert Algorithm]] is supported by the date of the concertannouncement.

### Target of automation
None

## until_date
`until_date = models.DateField()`

### Description
It is crucial for ConcertAnnouncements to have a date, as this is one of the main characteristics of a Concert. Note that sometimes, dates can be misleading. Especially data coming from Songkick may refer to festivals by a start- and enddate, without providing an exact date of the concert.

### Driver of automation
The [[logic for deduplicating Concerts|Automatization ConcertAnnouncement to Concert Algorithm]] is supported by the date of the concertannouncement. The until_date can be used to estimate concerts that stem from announcements with approximate days, such as festival announcements from Songkick.

### Target of automation
None

## time
`time = models.TimeField(null=True, blank=True)`

### Description
In some cases, a specific time of a concert is provided. This is rare.

### Driver of automation
None

### Target of automation
None

## is_festival
`is_festival = models.BooleanField()`

### Description
Songkick returns whether a concert took place at a festival, which often implies that there is a date range. By having this information readily available in a boolean, logic can be developed to handle such imprecise dates.

### Driver of automation
The [[logic for deduplicating Concerts|Automatization ConcertAnnouncement to Concert Algorithm]] is supported by the date of the concertannouncement. If the date is approximate, because it shows the period in which a festival ran, this boolean may help to make the automation efficient.

### Target of automation
None

## gigfinder
`gigfinder = models.ForeignKey("GigFinder", on_delete=models.PROTECT)`

### Description
The gigfinder field keeps track of which gigfinder is the source for the concertannouncement.

### Driver of automation
Some names of gigfinders (e.g. www.setlist.fm) are HARD CODED in template logic and in model functions, and should therefore be protected! Please consult https://github.com/Kunstenpunt/havelovewilltravel/search?q=www.setlist.fm&unscoped_q=www.setlist.fm and check also other gigfinder names via search.

### Target of automation
None

## gigfinder_concert_id
`gigfinder_concert_id = models.CharField(max_length=250, blank=True, null=True)`

### Description
As a matter of accountability, we try to keep the ID of the datapoint from the gigfinder, however there is no assurance that this ID is permament on the side of the gigfinder.

### Driver of automation
We use this ID to generate a link to the gigfinder, but the persistence of this link is not assured.

### Target of automation
None

## concert
`concert = models.ForeignKey("Concert", on_delete=models.PROTECT, blank=True, null=True)`

### Description
The reference to a concert is a crucial aspect of this application.

### Driver of automation
None

### Target of automation
The majority of the automation is built to generate this link automatically.

In [[Automatization ConcertAnnouncement to Concert Algorithm]], a masterconcert is generated an linked to the concertannouncement if no link is present.

With [[Delete concerts and ignore ConcertAnnouncements]] and [[Delete concerts and delete ConcertAnnouncements]], the link between a concert and concertannouncement is broken automatically.

## last_seen_on
`last_seen_on = models.DateField(auto_now=True)`

### Description
This datefield is used to keep track of the last time a concertannouncement was confirmed from the gigfinder platform. Currently, this implementation is faulty as the last_seen_on field gets incremented with every save, and not only exclusively with automatic updates from the gigfinder platforms.

### Driver of automation
This date is used in the frontend to show whether a concertannouncement is still fresh. The logic for this visualisation in the frontend still needs tweaking.

### Target of automation
This date should only be set by the gigfinder synchronization script, but currently, the value is updated automatically with every save (which is wrong).

## seen_count
`seen_count = models.IntegerField(default=1)`

### Description
In combination with the last_seen_on field, this counter should count everytime that the announcement is updated via the synchronisation scripts. However, currently, this value is incremented with every save.

### Driver of automation
Some visualisation in the frontend makes use of this counter to decide whether or not to indicate if the announcement is still fresh. This is not properly documented nor implemented for now.

### Target of automation
This counter is incremented with every save, but should actually only be incremented with every update via the synchronisation script.

## raw_venue
`raw_venue = models.ForeignKey("Venue", on_delete=models.PROTECT, blank=True, null=True)`

### Description
A reference to a string representation of the location of a concert.

### Driver of automation
The raw venue object contains a reference to the class organisations, and this link is used in automation.

### Target of automation
None

## ignore
`ignore = models.BooleanField()`

### Description
A boolean that can be set to instruct the application to ignore a certain announcement in automations.

### Driver of automation
This blocks the announcement from being considered in the creation of concerts with [[Concert Announcement to Concert]] and is also used in visualisation of the templates.

### Target of automation
ConcertAnnouncements are set to ignore with the [[Delete concerts and ignore ConcertAnnouncements]] automation.

## created_at
`created_at = models.DateTimeField(auto_now_add=True)`

### Description
Regular datetimefield for tracking creation moment.

### Driver of automation
None

### Target of automation
None

## updated_at
`updated_at = models.DateTimeField(auto_now=True)`

### Description
Regular datetimefield for tracking update moment.

### Driver of automation
None

### Target of automation
None

## latitude
`latitude = models.FloatField(blank=True, null=True)`

### Description
Gigfinders regularly also send gps coordinates with the concertannouncements, which we subsequently store here.

### Driver of automation
GPS coordinates of concertannouncements are used to derive GPS coordinates for concerts and organisations.

### Target of automation
None

## longitude
`longitude = models.FloatField(blank=True, null=True)`

### Description
Gigfinders regularly also send gps coordinates with the concertannouncements, which we subsequently store here.

### Driver of automation
GPS coordinates of concertannouncements are used to derive GPS coordinates for concerts and organisations.

### Target of automation
None

# Functions

## most_likely_clean_location

### Description
This function returns the most likely clean location in the database for the venue given with the concertannouncement. The function employs two strategies:

- All [[venues|Model Venue]] in the databases (these are raw string representations of the venue name that are given in the Concertannouncement) are ideally linked to cleaned Organisations, which have locations. By searching in the venues on the basis of the raw location string of the concertannouncement (a string representation of deictic information in the concertannouncement), we find a set of Organisations, and thus Locations. The most frequently appearing location is suggested as the most likely location for the concertannouncement

- The raw location string of the concertannouncement contains a string value for the city and the country. We also try a brute search for the country and the city in the Locationstable. If something is found, this is returned as a likely location.

### Driver of automation
The most likely location is a decisive parameter in the deduplication process [[Concert Announcement to Concert]]. We prefer to make a new concert (and new organisations and locations) than to take the risk of burying wrong data. It is easier to spot newly created objects and do QA than having to dig in the data.

### Target of automation
None

## save
The save function (and a number of related functions) contains the main logic for assigning concertannouncements to concerts. This is documented in [[Automatization ConcertAnnouncement to Concert Algorithm]].
