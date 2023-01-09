This page describes issues and limitations of the original IDMEFv1 format [[RFC4765](https://www.ietf.org/archive/id/draft-lehmann-idmefv2-00.html#RFC4765)] and major evolutions proposed in IDMEFv1.

# Limitations 

## Intrusion oriented

IDMEFv1  was specifically designed to describe alerts related to cyber intrusions. As such, its data model makes it is sometime hard to describe other types of (cyber) incidents.

## Complexity 

With the aim of being exhaustive, IDMEF v1 defines many classes and attributes, adding a lot of complexity. Some constructs (e.g. use of recursive Analyzer instances, unlimited usage of the Linkage class, etc.) make the implementators' job hard. The learning curve is steep. In practice, many attributes ends up empty for a lot of objects as some of them are very specific.

## Heartbeat class

" Analyzers use Heartbeat messages to indicate their current status to managers.  Heartbeats are intended to be sent in a regular period,
say, every ten minutes or every hour." In practice the use of heartbeats generates a lot of messages and traffic. The information given by the heartbeats is poor as it's binary (On / Off) and doesn't anticipate possible problems of connection. Nowadays a "good" security management architecture needs to be monitored with a dedicated tool.

## Lack of implementation concerns

Some concepts in IDMEFv1 are difficult and complex to implement. It is the case for example for the storage of the alerts. The model is complex and leads to poor performances.   

## Use of XML

XML and JSON have pros and cons but JSON has some advantages in the field of incident detection : 
* JSON is already implemented in many log management tools
* JSON is also used has an alternative to syslog in different probes, cyber and physical
* JSON is used in NoSQL database which are probably an interesting technology for alerts storage

RFC 4765 uses the Extensible Markup Language (XML) to describe IDMEF classes and attributes, using an XML Document Type Definition. It does not specify however if the XML representation of IDMEF messages must be used when exchanging messages with other systems/tools. In practice, this lack of a requirement means that competiting implementations may use incompatible protocols to do so.In addition, XML suffers from a number of specific flaws which can be easy to overlook and difficult to address depending on the tooling used:
* XML External Entity (XXE) vulnerabilities may be used to include external (potentially remote) content inside the XML document during processing. This may impact the integrity of the IDMEF messages, result in unintentional information disclosure, etc.
* XInclude processing may result in the inclusion of potentially remote content, similar to the XXE vulnerability above.
*XML Entity bombs like the so-called "Billion laughs" attack can result in a denial of service against IDMEF processors by exhausting the system's CPU and memory resources.
As such, the use of XML as an exchange format can be problematic.

# Evolutions

## Incident detection

The first version of IDMEF (i.e. the Intrusion Detection Message Exchange Format) was specifically designed to describe only alerts related to cyber intrusions. This document redefines IDMEF as the "Incident Detection Message Exchange Format".

## Physical and cyber incidents

This change is made to include other sources of incidents that may impact a company's security. For instance, the failure of a service may be due to a physical intrusion followed by sabotage, some hardware failure, a natural disaster, etc., or to a combination of several types of incidents. As an intrusion is only part of the incidents that IDMEF v2 intends to describe, it makes sense to allow IDMEF to address a broader scope.

## JSON implementation

The use of XML, or other format, is possible but the IDMEFv2 draft describes a JSON implementation. 

Simplicity and ease of adoption have been preferred over completeness and complexity. As a result of this simplification, the number of classes and attributes has been reduced. Moreover, the model has been reworked to limit the depth of classes to two levels.

## Changes in classes

* A "Sensor" class has been added to help distinguish detection systems made of a separate detector and analyzer (e.g. a camera recording a video feed and the backend server/software component analyzing this feed).
* An "Attachment" class has been added to attach additional data to the alert (e.g. a video clip, a malware sample, etc.).
* The "Observable" and "Vector" classes have been added to describe the attack vectors and observable effects/measurements related to the incident.
* The Hearbeat class has been abandonned.