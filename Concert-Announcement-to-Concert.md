The bulk of the rule engine that cleans and deduplicates concert announcements is implemented in the save() model function for ConcertAnnouncement: https://github.com/Kunstenpunt/havelovewilltravel/blob/master/hlwtadmin/models.py#L155-L176

The algorithm in pseudo-code:

```
(1) given a concertannouncement (CA), with a date, an artist and a venue.

(2) if a (non-cancelled) concert (C) exists on the date and with the artist of the CA
  > relate the CA to the C
  (2.b) if the CA.venue is related to an organisation that is not yet related to the C
    > related CA.venue to the C
  (2.c) else (2.b)
    > relate first organisation related to C to CA.venue

(3) else (1)
  (3.1) if the CA.venue is not related to an organisation
    > create a new organisation and relate it to the CA.venue
  > create a new concert, and relate it to the CA and the organisation related to the CA.venue
```

Obviously, the outcome > of (2.c) is problematic: what if the first org is not the best choice?

We are also still struggling with festival announcements from songkick, where there is a date range instead of a precise date.