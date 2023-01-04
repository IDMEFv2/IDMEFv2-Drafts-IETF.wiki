This page details choices justifications for the IDMEFv2 classes and attributes. During the tuning phase it will also contains remarks and open questions 

Abreviation :  
* TBD : To be define/done 
* TBC : To be confirmed

Please refer first to the "[IDMEFv2 Principles](https://github.com/IDMEFv2/IDMEFv2-Specification/wiki/IDMEFv2-principles)" wiki page for more general definition principles of IDMEFv2.

# Global

## Purpose and coverage of the format

IDMEFv2 is planned to be a standard format that all Incident Detection Systems could use for reporting what they have deemed to be suspicious or of interest.

Few precisions : 
* IDMEFv1 was cyber-security oriented, IDMEFv2 still covers cyber incidents but also includes physical incidents
* The I of IDMEFv1 was for Intrusion, IDMEFv2 is larger and covers Incident (which includes Intrusion)
* IDMEFv2 is not a universal log or event format, IDMEFv2 is restricted to event suspicious or "of interest". Definition of suspicious or of interest events depends partially on the Security Policy of the organisation but it's not "all" the events.
* In IDMEFv2, security is considered globally, this includes the tryptich Confidentiality Integrity and Availability

## Event vs Incident

An event is something that triggered a notice. Any incident starts off as an event or a combination of events, but not all events result in an incident. Although IDMEFv2 is made for incident detection system, it can describe an event "of interest" but not yet considered as an incident. 

Example : 
A successful authentication should usually be considered as an event. But there are some situation when it becomes an incident :  
 * authentication successful in the middle of the night, 
 * authentication successful after thousands of failure, 
 * authentication successful with the account of someone who has left the company,
 * ...
To identify such scenarios incident detection system needs to correlate "event of interest" with external information (e.g. business hour, HR information, etc.)

Defining which events are considered "of interest" is closely dependant of the organisation security policy.

## Locations

Three location attributes are available : 
* Geolocation : GPS Coordinates (e.g. "48.858370, 2.174081, +330") Used for distance calculation or object display on a 2D or 3D map, this information is not easily readable for the operator
* Unlocation :   United Nations Economic Commission for Europe (UNECE) Codes for Trade (e.g. "FR PAR") Used to differentiate origin of the alert in case of muti-sites, multi-countries organisations or if the alert is meant to be sent to an external centralized security center for example.
* Location : String (e.g. "Buiding A, Room 506" "Room Archimede") This is a local description of a location in the organisation. This should be the term used by the organisation people to designated the place so the operator can identify the location very easily.

Depending on your organisation and your incident detection system architecture one may use or not each location attribute. A small business, located in a single place deploying only cyber detection system (no physical detection) might not need geolocation and unlocation. Location might still be useful to rapidly spot where a server is physically located in the building for example.

Remarks : 
* In theory, the location attributes of the analyser or the target could have been stored else where in the organisation internal data (e.g. CMDB) and IDMEFv2 would only contains an ID pointing toward those information, but it seems to be more effective for them to be directly stored in the alert for better analysis/computing in the detection system  and information to the operator.
* Before deploying a new IDMEFv2 architecture, if the location attribute is needed one has to define a location dictionary/taxonomy for every place where incident can be detected. This taxonomy has to be inspired from the day-to-day language in the organisation. 

## Category

Defining Category attribute is a challenging task.

First choice is to leave a free string attribute. Everyone can define his own category taxonomy in relation with his private needs and security policy. It sounds easier but it's the opposite choice of a standard. Without using a closed list of choice it is very difficult to compare, analyse, correlate alerts together with generic rules and algorithms. The same category incident will have a different signification depending on the team deploying the system, etc. This was the choice in IDMEFv1 and experimentation showed it's not a good choice.

Thus, there is obviously a need for a closed list (enumeration) of categories.

Incident categories can be very numerous, the best choice is to build a hierarchic tree of categories with classes, sub-classes and so on.

Then comes a second difficulty. There are so many categories of incident that it is complicated to define a closed list without hundreds of elements. It's even more difficult if you want to have the same single list for all types of cyber and physical incidents. A mistake would then to be too exhaustive with a very complex category tree with different and limitless depth on each branches. Trying to be too exhaustive could even lead to misinterpretation as the category tree would be very difficult to learn and master.

Due to this analysis, we ended with four "consensus" limits : 
* No more than two levels of depth for the classification tree
* Approximately no more than 20 to 30 "master classes"
* Approximately no more than 100 sub classes.
* optional : If possible some balance between the sub-classes (i.e. not one master class with 80 sub classes and one with only three)
* TBD : Keeping an optional third level class for "private" use ?

Finally, to avoid the "NIH" syndrome we tried to find existing categories classification we could re-use. Here is a short summary of this analysis : 
* [MISP](https://www.misp-project.org/taxonomies.html) : Although quite popular in cyber detection communities, MISP is essentially oriented "Cyber Threat Intelligence" sharing. It's not an incident taxonomy and it's only cyber. Last but not least the MISP taxonomy is very exhaustive with a steep learning curve. MISP can be related to certain cyber incident but it's not the same goal.
* [Elastic event category](https://www.elastic.co/guide/en/ecs/current/ecs-allowed-values-event-category.html) Elastic search is a nosql database. It proposes a taxonomy for cyber events. Still to far from the need of IDMEFv2.
* [eCSIRT.net (Incident)](https://www.trusted-introducer.org/Incident-Classification-Taxonomy.pdf) : A real incident taxonomy with an interesting structure (class and subclass) but it's still cybersecurity oriented (and quite old 2012)
* [ENISA 2016 : Threat Taxonomy (Cyber/Physical/Legal)] (https://www.enisa.europa.eu/topics/cyber-threats/threats-and-trends/enisa-threat-landscape/threat-taxonomy/@@download/file/Threat%20taxonomy%20v%202016.xlsx) : Same format as eCSIRT.net but adding physical and legal threats. But the taxonomy is very exhaustive and looks complex ( ~ 200 categories and 3 level of classes)
* [ENISA, "Reference Incident Classification Taxonomy", 26 January 2018,](https://github.com/enisaeu/Reference-Security-Incident-Taxonomy-Task-Force/blob/master/working_copy/humanv1.md] More condensed taxonomy with cyber and physical incidents and threats. Managed in GitHub although not very active. Lack of natural hazards but can be used as a good start.
* [CRED Natural Hazards Classification](https://cred.be/downloadFile.php?file=sites/default/files/DisCatClass_264.pdf) One of many natural hazards classifications, same format as RIST ENISA so can be easily added.

Conclusion

* The RFC will included an incident taxonomy based on ENISA and CRED taxonomies to cover all the needs. 
* This taxonomy will be tuned during the standardisation process (TBD)  attributes, subclasses, etc. 
* The AltCategory attributes offers the possibility to use an external category based on alternate taxonomy (e.g. MITRE, MISP, etc.) 

## Immutability

During the lifetime of an alert some complementary informations can be added or modified in the original alert object. This could be the result of correlation, external enrichment, operator analysis, etc. 

Two choices are possible : 
* Alerts are immutable : If an alert needs to be completed/modified a new alert needs to be generated (with a new UUID)
  * The new alert might contains only the modified/information with a pointer toward the original alert or a complete copy of the original alert.
* Alerts are mutable : Alerts can be modified without generating new alerts and new UUID. The new alert can contains a pointer to the original alert, indicating it obsoletes it.

Each choice have pros and cons.

TBD : Leave the choise to the integretors ? 

# Alert Class

## Class Alert Name

An alert is a notification/message that a particular event/incident (or series of events/incidents) has occurred. 

The Alert Class could have been named Message or even Event. We have kept the name Alert which is already used in IDMEFv1. Alert implies that IDMEFv2 should not be used for all events but only events of interest.

"Event" could lead to a misunderstanding on the goal of IDMEFv2. It's goal is Incident detection, not Event logging.

"Message" could be used but it doesn't implies the "specificity" of the events being described, it's not a plain event, it's an event that need to be notified and potentially further analysed.

Remark : In physical incident detection systems, the term "Alarm" is often preferred. But the two terms Alert and Alarm are close enough for no misinterpretation.

## Version

The IDMEF version, here 2.0 

Remark : During the definition/standardisation process we might use a version number including the version of the draft so 2.00 for IDMEFv2 Draft V00.

## ID attributes

The alert has to be unique in the organisation but possibly out of the organisation if the alert is sent to some centralised security central for deeper analysis, forensic or storage. This explains the use of UUIDs.

## Entity

Security is often managed by centralised teams in MSSP architecture. Entity attributes is a free string to differentiate the multiple entities sending alerts to the centralised MSSP.

Remark : It can be the name of the organisation/client being monitored specially if displayed in the GUI for the operators.

## Category

Category is a multi-purpose attributes. It helps automate computation of the alert (correlation, aggregation, etc.) and it quickly gives an information to the operator about what kind of incident is going on (though helping him to decide if an action or a further analysis is needed)

## Cause

Origin, rootcause of the event/incident : error, malfunction, malicious, etc. 

It can possibly be added by an analyser or later by the operator or the analyst. If this information is known it's important for the operator as well as for the analyst. In general it's important to know if the organisation is under a volontary attack or if it's "only" a malfunction or an error. Although, human errors can sometime lead to more dammages than malicious attacks.

## Description 

Any complementary information helping understand what is going on. Can be added/completed by an analyser or operator/analyst.

TBD : Should Description be replaced by "Notes" or "Information" (wider)

## Severity 

Closed list indicating the severity of the potential incident. Ideally the severity of the alert might depend on multiple criteria : classification, target, source, cause, etc. The severity of alerts should also be defined in the organisation security policy. Indeed, two similar alerts may have different severity depending on many factors.

Examples : 
* Multiple failed authentication detected by a SIEM may not have the same severity if the target is a "public" file server or a very sensitive financial server.
* A server scan attempt detected by an IDS is problematic in the local network but "normal" on a DMZ
* For the same situation, an MSSP may have different "Guaranteed fault repair time" depending on the clients contracts
* High temperature in a server detected by a network monitoring console is more severe is it happens in the middle of summer during a heatwave
* An unknown person entering a building detected by a CCTV may be more problematic if the building is the cafeteria or the ammunition depot 




