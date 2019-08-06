For each contribution that is submitted via the [Contribution Tool](https://dariah-beta.dans.knaw.nl/docs/about.md), a basic set of core metadata needs to be provided. These core metadata are publicly visible on the main page of the Contribution Tool, except for the 'cost (total)' field and the 'cost (description)' field. In the table below, each core metadata field is described in more detail.


***

field name | description | data type 
--- | --- | ---
Title | Title of the contribution. | string 
Year | Year in which the contribution was submitted. | [year](https://dariah-beta.dans.knaw.nl/data/year/list) 
Country | Country that submits the contribution. It is not (yet) possible to enter multiple countries. If a contributions is an international collaboration, please enter the country that administers the project. Alternatively, each country could submit a sub-part of the collaborative project as a separate contribution. | [country](https://dariah-beta.dans.knaw.nl/data/country/grid) 
VCC | [Virtual Competency Centre](https://www.dariah.eu/about/organisation-and-governance/) whose competence corresponds to the contribution. The value in this field is used by the CIO to assign reviewers with the adequate expertise to review this particular contribution. If the contribution concerns the time invested in a Working Group (e.g. by Working Group Chairs), choose 'Working Group'. If the contribution concerns DARIAH Coordination in general (e.g. the work of VCC Chairs, participation in one of the central bodies, etc.), choose 'Coordination'. | [vcc](https://dariah-beta.dans.knaw.nl/data/vcc/list) 
Type | Contributions break down into two main categories – activities and services – each of which is further subdivided into specific types. The main difference between the two categories is that services are iterative or continuous actions, while activities have a unique or one-time character. The different types of contributions are specified in detail in the DARIAH Integrated Service Reference Architecture, available as Annex 1 of De Leeuw et al 2017). | [typeContribution](https://dariah-beta.dans.knaw.nl/data/typeContribution/list) (only types marked in green are currently valid)
Description | full-text description of the contribution | markdown 
cost (total) | the cost in € incurred to create the contribution | number 
cost (description) | full-text derivation of the cost of thge contribution  | markdown 
contact person | full name of the person who acts as primary point of contact for the contribution. This may be a someone different from the author of this contribution record. | string 
contact email | a list of emails through which the contact person can be reached | email 
Contribution url | a list of urls that point to the contribution online | url 
Academic url | a list of urls of academic publications that are central to the contribution | url 
Object(s) | [TADIRAH classifier for research objects](http://tadirah.dariah.eu/vocab/index.php). | [tadirahObject](https://dariah-beta.dans.knaw.nl/data/tadirahObject/filter) 
Activity(ies) | [TADIRAH classifier for research activities](http://tadirah.dariah.eu/vocab/index.php). | [tadirahActivity](https://dariah-beta.dans.knaw.nl/data/tadirahActivity/filter) 
Technique(s) | [TADIRAH classifier for research techniques](http://tadirah.dariah.eu/vocab/index.php). | [tadirahTechnique](https://dariah-beta.dans.knaw.nl/data/tadirahTechnique/filter) 
Disciplines | Disciplines associated with the contribution. This is an open list. You can add a new discipline if the one you are looking for is not in the list. Please use with restraint! | [discipline](https://dariah-beta.dans.knaw.nl/data/discipline/filter) 
Keywords | Keywords associated with the contribution. This is an open list. Add new keywords freely. | [keyword](https://dariah-beta.dans.knaw.nl/data/keyword/filter)
editors | the internal ID of DARIAH-authenticated users. These are persons to which the modification of contribution records have been delegated. Cannot be supplied in an import serialization. users in DARIAH