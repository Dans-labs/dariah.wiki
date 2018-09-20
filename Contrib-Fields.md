Here are the descriptions of the fields of a contribution record.

# Legend

## Label

How the field name appears on the web interface of the contribution tool.

## field name

The field name that should be used in import/export scripts.

## data type

The digital type of the field contents:

* string = UNICODE-UTF8 text string
* markdown = UNICODE-UTF8 text string, will be interpreted as Markdown
* email = a syntactically valid email address
* url = a syntactically valid url
* number = integer
* datetime = date and time in [ISO 8601 format](https://en.wikipedia.org/wiki/ISO_8601)
* *table* = a value that is enumerated in a related table; click the link to see its values

## multiplicity

How many values the field can take: 

* `?` zero values or one value
* `1` exactly one value
* `*` zero or more values
* `+` one or more values

## kind

The kind of data in a field:

* CM = Core Metadata: essential metadata of the contribution
* SYS = system information

# Field table

Label | field name in API | data type | multiplicity | kind | description&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;.
--- | --- | --- | --- | --- | ---
title | Title | string | `1` | CM | Title of the contribution
year | Year | [year](https://dariah-beta.dans.knaw.nl/data/year/list) | `1` | CM | year in which the contribution was published/delivered
country | Country | [country](https://dariah-beta.dans.knaw.nl/data/country/grid) | `1` | CM | country where the contribution is "owned"/administered
vcc | VCC | [vcc](https://dariah-beta.dans.knaw.nl/data/vcc/list) | `+` | CM | Virtual Competence Centres (a division within DARIAH) under whose competence the contribution is classified
typeContribution | Type | [typeContribution](https://dariah-beta.dans.knaw.nl/data/typeContribution/list) only green ones are currently valid | `1` | CM | the type of the contribution, i.e. the type of activity or resource that is performed/delivered by the contribution
description |Description | markdown | `1` | CM | full-text description of the contribution
costTotal |cost (total) | number | `1` | CM | the cost in € incurred to create the contribution
costDescription | cost (description) | markdown | `1` | CM | full-text derivation of the cost of thge contribution 
contactPersonName | contact person | string | `1` | CM | full name of the person who acts as primary point of contact for the contribution. This may be a someone different from the author of this contribution record.
contactPersonEmail | contact email | email | `+` | CM | a list of emails through which the contact person can be reached
urlContribution | Contribution url | url | `+` | CM | a list of urls that point to the contribution online
urlAcademic | Academic url | url | `+` | CM | a list of urls of academic publications that are central to the contribution
tadirahObject | Object(s) | [tadirahObject](https://dariah-beta.dans.knaw.nl/data/tadirahObject/filter) | `*` | CM | [TADIRAH classifier for research objects](http://tadirah.dariah.eu/vocab/index.php).
tadirahActivity | Activity(ies) | [tadirahActivity](https://dariah-beta.dans.knaw.nl/data/tadirahActivity/filter) | `*` | CM | [TADIRAH classifier for research activities](http://tadirah.dariah.eu/vocab/index.php).
tadirahTechnique | Technique(s) | [tadirahTechnique](https://dariah-beta.dans.knaw.nl/data/tadirahTechnique/filter) | `*` | CM | [TADIRAH classifier for research techniques](http://tadirah.dariah.eu/vocab/index.php).
discipline | Disciplines | [discipline](https://dariah-beta.dans.knaw.nl/data/discipline/filter) | * | CM | Disciplines associated with the contribution. This is an open list. You can add a new discipline if the one you are looking for is not in the list. Please use with restraint!
keyword | Keywords | [keyword](https://dariah-beta.dans.knaw.nl/data/keyword/filter) | * | CM | Keywords associated with the contribution. This is an open list. Add new keywords freely.
creator | creator | user in DARIAH | `1` | SYS | the internal ID of a DARIAH-authenticated user. This is the person who entered the contribution data into the system which is not necessarily the author of the contribution. Cannot be supplied in an import serialization.
editors | editors | users in DARIAH | `*` | SYS | the internal ID of DARIAH-authenticated users. These are persons to which the modification of contribution records have been delegated. Cannot be supplied in an import serialization.
created on | dateCreated | datetime | `1` | SYS | date and time when a contribution record has been created in this system. 
created on | dateCreated | datetime | `1` | SYS | date and time when a contribution record has been created in this system. 
modified | modified | string | `1` | SYS | a string summarizing the modifications that have happened to the contribution. It is basically a list of datetimes and people that have applied a modification. The persons have been consolidated (i.e. their ID has been replaced by their name). The list has been weeded out: only the last modification of days before today will be preserved.
