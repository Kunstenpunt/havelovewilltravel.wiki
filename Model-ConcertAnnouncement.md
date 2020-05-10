# Attributes

## title
title = models.CharField(max_length=200)

### Description
bla

### Driver of automation
bla

### Target of automation
bla
If string "nan", the title is replace by a combination of Artist.name "at" Venue.raw_venue

## artist
artist = models.ForeignKey("Artist", on_delete=models.PROTECT)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## date
date = models.DateField()

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## time
time = models.TimeField(null=True, blank=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## gigfinder
gigfinder = models.ForeignKey("GigFinder", on_delete=models.PROTECT)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## gigfinder_concert_id
gigfinder_concert_id = models.CharField(max_length=250, blank=True, null=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## concert
concert = models.ForeignKey("Concert", on_delete=models.PROTECT, blank=True, null=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## last_seen_on
last_seen_on = models.DateField(auto_now=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## seen_count
seen_count = models.IntegerField(default=1)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## raw_venue
raw_venue = models.ForeignKey("Venue", on_delete=models.PROTECT, blank=True, null=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## ignore
ignore = models.BooleanField()

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## created_at
created_at = models.DateTimeField(auto_now_add=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## updated_at
updated_at = models.DateTimeField(auto_now=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## latitude
latitude = models.FloatField(blank=True, null=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

## longitude
longitude = models.FloatField(blank=True, null=True)

### Description
bla

### Driver of automation
bla

### Target of automation
bla

# Functions

## function 1

### Description
bla

### Driver of automation
bla

### Target of automation
bla
