For each contribution that is submitted via the Contribution Tool, a basic set of core metadata needs to be provided. These core metadata are publicly visible on the main page of the Contribution Tool, except for the 'cost (total)' field and the 'cost (description)' field. In the table below, each core metadata field is described in more detail.

# Field table

field name (API) | description | field name (web interface) | data type | multiplicity | kind
--- | --- | --- | --- | --- | ---
title | Title of the contribution | Title | string | `1` | CM
year | year in which the contribution was published/delivered | Year | [year](https://dariah-beta.dans.knaw.nl/data/year/list) | `1` | CM
country | country where the contribution is "owned"/administered | Country | [country](https://dariah-beta.dans.knaw.nl/data/country/grid) | `1` | CM
vcc | Virtual Competence Centres (a division within DARIAH) under whose competence the contribution is classified | VCC | [vcc](https://dariah-beta.dans.knaw.nl/data/vcc/list) | `+` | CM
typeContribution | the type of the contribution, i.e. the type of activity or resource that is performed/delivered by the contribution | Type | [typeContribution](https://dariah-beta.dans.knaw.nl/data/typeContribution/list) only green ones are currently valid | `1` | CM
description | full-text description of the contribution |Description | markdown | `1` | CM
costTotal | the cost in € incurred to create the contribution |cost (total) | number | `1` | CM
costDescription | full-text derivation of the cost of thge contribution  | cost (description) | markdown | `1` | CM
contactPersonName | full name of the person who acts as primary point of contact for the contribution. This may be a someone different from the author of this contribution record. | contact person | string | `1` | CM
contactPersonEmail | a list of emails through which the contact person can be reached | contact email | email | `+` | CM
urlContribution | a list of urls that point to the contribution online | Contribution url | url | `+` | CM
urlAcademic | a list of urls of academic publications that are central to the contribution | Academic url | url | `+` | CM
tadirahObject | [TADIRAH classifier for research objects](http://tadirah.dariah.eu/vocab/index.php). | Object(s) | [tadirahObject](https://dariah-beta.dans.knaw.nl/data/tadirahObject/filter) | `*` | CM
tadirahActivity | [TADIRAH classifier for research activities](http://tadirah.dariah.eu/vocab/index.php). | Activity(ies) | [tadirahActivity](https://dariah-beta.dans.knaw.nl/data/tadirahActivity/filter) | `*` | CM
tadirahTechnique | [TADIRAH classifier for research techniques](http://tadirah.dariah.eu/vocab/index.php). | Technique(s) | [tadirahTechnique](https://dariah-beta.dans.knaw.nl/data/tadirahTechnique/filter) | `*` | CM
discipline | Disciplines associated with the contribution. This is an open list. You can add a new discipline if the one you are looking for is not in the list. Please use with restraint! | Disciplines | [discipline](https://dariah-beta.dans.knaw.nl/data/discipline/filter) | * | CM
keyword | Keywords associated with the contribution. This is an open list. Add new keywords freely. | Keywords | [keyword](https://dariah-beta.dans.knaw.nl/data/keyword/filter) | * | CM
creator | the internal ID of a DARIAH-authenticated user. This is the person who entered the contribution data into the system which is not necessarily the author of the contribution. Cannot be supplied in an import serialization. | creator | user in DARIAH | `1` | SYS
editors | the internal ID of DARIAH-authenticated users. These are persons to which the modification of contribution records have been delegated. Cannot be supplied in an import serialization. | editors | users in DARIAH | `*` | SYS
created on | date and time when a contribution record has been created in this system.  | dateCreated | datetime | `1` | SYS
created on | date and time when a contribution record has been created in this system.  | dateCreated | datetime | `1` | SYS
modified | a string summarizing the modifications that have happened to the contribution. It is basically a list of datetimes and people that have applied a modification. The persons have been consolidated (i.e. their ID has been replaced by their name). The list has been weeded out: only the last modification of days before today will be preserved. | modified | string | `1` | SYS

# Legend

## field name (API)

The field name that should be used in import/export scripts.

## field name (web interface)

How the field name appears on the web interface of the contribution tool.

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

* CM = Core Metadata: essential metadata of the contribution; in import scripts: only supply these fields;
* SYS = system information: the system manages these fields, they cannot be imported.
