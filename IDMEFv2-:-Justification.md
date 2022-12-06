This page details choices justifications for the IDMEFv2 classes and attributes.

Please refer first to the "Principle" wiki page for more general principle of definition.

# Global

## Purpose and coverage of the format

IDMEFv2 is planned to be a standard format that all Incident Detection Systems could use for reporting what they have deemed to be suspicious or of interest.

Few precisions : 
* IDMEFv1 is cybersecurity oriented, IDMEFv2 includes physical incidents
* The I of IDMEFv1 is for Intrusion, IDMEFv2 is larger and covers Incident (which include intrusion)
* IDMEFv2 is not a universal log or event format, IDMEFv2 is restricted to event suspicious or of interest. Definition of suspicious or of interest events depends partially on the Security Policy of the organisation
* In IDMEFv2 security is considered globally, this includes the tryptich Confidentiality Integrity and Availability

## Event vs Incident

An event is something that triggered a notice. Any incident starts off as an event or a combination of events, but not all events result in an incident. Although IDMEFv2 is made for incident detection system, it can describe an event which is "of interest" but not yet considered as an incident. 

Example : 
A successful authentication should usually be considered as an event. But there are some situation when it becomes an incident :  
 * authentication in the middle of the night, 
 * authentication successful after thousands of failure, 
 * authentication with the account of someone who has left the company,
 * ...
To identify such scenarios incident detection system needs to correlate "event of interest" with external information.

Defining which events are considered "of interest" is closely dependant of the organisation security policy.

## Locations

Three location attributes are available : 
* Geolocation : GPS Coordinates (e.g. "48.858370, 2.174081, +330") Used for distance calculation or object display on a 2D or 3D map, not easily readable for the operator
* Unlocation :   United Nations Economic Commission for Europe (UNECE) Codes for Trade (e.g. "FR PAR") Used to differentiate origin of the alert in case of muti-sites, multi-countries organisations or if the alert is meant to be sent to a centralized security center.
* Location : String (e.g. "Buiding A, Room 506" "Room Archimede") This is a local description of a location in the organisation. This should be the term used by the organisation people to designated the place so the operator can identify the location very easily.

Depending on your organisation and your incident detection system architecture one may use or not each location attribute. A small business, located in a single place deploying only cyber detection system (no physical detection) might not need geolocation and unlocation. Location might still be useful to rapidly spot where a server is physically connected for example.

Remarks : 
* The location attributes of the analyser or the target could be stored else where in the organisation but it seems to be more effective for them to be directly stored in the alert for better analysis/computing in the detection system  and information to the operator.
* Before deploying a new IDMEFv2 architecture, if the location attribute is needed one has to define a location dictionary for every place where incident can be detected.

## Category

Defining Category attribute is always a complex task.

First choice is to leave a free string attribute. Everyone can define his own category taxonomy in relation with his private needs and security policy. It sounds easier but it's the opposite choice of a standard. Without using a closed list of choice it is very difficult to compare, analyse, correlate alerts together with generic rules and algorithm. The same category incident will have a different signification depending on the team deploying the system, etc.

There is obviously a need for a closed list (enumeration) of categories.

As incident categories can be very numerous, the best choice is to build a hierarchic tree of categories with classes, sub-classes and so on.

Then comes a second difficulty. There are so many categories of incident that it is complicated to define a closed list. It's even more difficult if you want to have a single list for cyber and physical incidents. A mistake would then to be too exhaustive with a very complex category tree with different and limitless depth on each branches. Trying to be too exhaustive could even lead to misinterpretation as the category tree would be very difficult to learn and master.

Due to this analysis, we ended with four "subjective" limits : 
* No more than two levels of depth for the classification tree
* No more than 20 to 30 "master classes"
* No more than 100 sub classes.
* optional : If possible some balance between the sub-classes (i.e. not one master class with 80 sub classes and one with only three)

Finally, to avoid the "NIH" syndrome we tried to find an existing category classification we could re-use.

The closest taxonomy including physical and cyber threat and respecting the subjective limits we had fixed is the [ENISA, "Reference Incident Classification Taxonomy", 26 January 2018,](<https://www.enisa.europa.eu/publications/reference-incident-classification-taxonomy>) 

This taxonomy is the base of the IDMEFv2 incident category incident which can be adapted if needed.

## Immutability

During the lifetime of an alert some complementary informations can be added to the original alert. This could be the result of correlatio, external enrichment, operator analysis, etc. 

Two choices are possible : 
* Alerts are immutable : If an alert needs to be completed/modified a new alert needs to be generated (with a new UUID)
  * The new alert might contains only the modified/information with a pointer toward the original alert or a complete copy of the original alert.
* Alerts are mutable : Alerts can be modified without generating new alerts and new UUID. The new alert can contains a pointer to the original alert.

Each choice has pros and cons.

TBD : FIXME

# Alert Class

## Class Alert Name

An alert is a notification/message that a particular event/incident (or series of events/incidents) has occurred. 

The Alert Class could have been named Message or even Event. We have kept the name Alert which is already used in IDMEFv1. Alert implies that IDMEFv2 should not be used for all events but only events of interest. 

Remark : In physical environment, the term Alarm is often preferred. But the two terms are close enough for no misinterpretation.

## Version

The IDMEF version, here 2.0 

Remark : During the definition/standardisation process we might use a version number including the version of the draft so 2.00 for IDMEFv2 Draft V00.

## ID attributes

The alert has to be unique in the organisation but possibly out of the organisation if the alert is sent to some centralised security central for deeper analysis, forensic or storage. This explains the use of UUIDs.

## Entity

Security is often managed by centralised teams in MSSP architecture. Entity attributes is a free string to differentiate the multiple entities sending alerts to the centralised MSSP.

Remark : It can be the name of the organisation specially if displayed in the GUI for the operators.

## Category

Category is a multi-purpose attributes. It helps automate computation of the alert (correlation, aggregation, etc.) and it 




