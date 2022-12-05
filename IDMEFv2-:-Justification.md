This page details choices justifications for the IDMEFv2 classes and attributes.

Please refer first to the "Principle" wiki page for more general principle of definition.

# Global choices and principles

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

# IDMEFv2 Classes

# Alert 

## Class Alert Name

An alert is a notification/message that a particular event/incident (or series of events/incidents) has occurred. 

The Alert Class could have been named Message or even Event. We have kept the name Alert which is already used in IDMEFv1. Alert implies that IDMEFv2 should not be used for all events but only events of interest. 




