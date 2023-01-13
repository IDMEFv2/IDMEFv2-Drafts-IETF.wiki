This page describes issues and limitations of the original IDMEFv1 format [[RFC4765](https://www.ietf.org/archive/id/draft-lehmann-idmefv2-00.html#RFC4765)] and major evolutions proposed in IDMEFv2.

# Limitations

## Obsolete

IDMEFv1 has been designed by the IDWG (Intrusion Detection Working Group) between 1998 and 2007. Some part of the format definition and some implementation choices are now a little obsoletes and need to be refresh.

## Intrusion oriented

IDMEFv1 (Intrusion Detection Message Exchange Format), as indicated in its name, was specifically designed to describe alerts related to cyber intrusions. As such, its data model makes it is sometime very difficult to describe other types of (cyber) incidents.

## Complexity 

With the aim of being exhaustive, IDMEF v1 defines many classes and attributes. This exhaustivity lead to a complex format. Some constructs (e.g. use of recursive Analyzer instances, unlimited usage of the Linkage class, etc.) make the implementators' job hard. It is very difficult to create an IDMEfv1 object without using a specialised library. The learning curve is steep. In practice, many attributes ends up empty for a lot of objects as some of them are very specific to specialised intrusion. 

## Heartbeat class

RFC 4765 : "Analyzers use Heartbeat messages to indicate their current status to managers.  Heartbeats are intended to be sent in a regular period,
say, every ten minutes or every hour." 

In practice the use of heartbeats generates a lot of messages and traffic. The information given by the heartbeats is poor as it's binary (On / Off) and doesn't anticipate possible problems of connection. Nowadays a "good" security management architecture needs to be monitored with a dedicated tool.

## Lack of implementation concerns

Some concepts in IDMEFv1 are difficult and complex to implement. It is the case for example for the storage of the alerts. The model is complex and leads to poor performances. 

## Transport RFC never used

The RFC 4765 does not impose any transport and encoding to implement the IDMEF data model. The working group also proposed a dedicated transport protocol (IDXP) based on he Blocks Extensible Exchange Protocol Core (Beep). To the best of our knowledge, this protocol has not been used by any existing implementation. 

## Use of XML

The RFC 4765 does not impose any transport and encoding to implement the IDMEF data model. However, an XML implementation is provided using a DTD.

XML and JSON have pros and cons but JSON has some advantages in the field of incident detection : 
* JSON is already implemented in many log management tools
* JSON is also used has an alternative to syslog in different probes, cyber and physical
* JSON is used in NoSQL database which are probably an interesting technology for alerts storage

RFC 4765 uses the Extensible Markup Language (XML) to describe IDMEF classes and attributes, using an XML Document Type Definition. It does not specify however if the XML representation of IDMEF messages must be used when exchanging messages with other systems/tools. In practice, this lack of a requirement means that competiting implementations may use incompatible protocols to do so.In addition, XML suffers from a number of specific flaws which can be easy to overlook and difficult to address depending on the tooling used:
* XML External Entity (XXE) vulnerabilities may be used to include external (potentially remote) content inside the XML document during processing. This may impact the integrity of the IDMEF messages, result in unintentional information disclosure, etc.
* XInclude processing may result in the inclusion of potentially remote content, similar to the XXE vulnerability above.
*XML Entity bombs like the so-called "Billion laughs" attack can result in a denial of service against IDMEF processors by exhausting the system's CPU and memory resources.
As such, the use of XML as an exchange format can be problematic.

Format extensibility

Format extensibility is natively handled in IDMEF thanks to a dedicated class, AdditionnalData, which is an attribute of alert messages. Moreover, it is possible to extend the format in a non standard way by using inheritance or by extending existing dictionaries but this is quite complex.

# Evolutions

## Incident detection

The first version of IDMEF (i.e. the Intrusion Detection Message Exchange Format) was specifically designed to describe only alerts related to cyber intrusions. This document redefines IDMEF as the "Incident Detection Message Exchange Format".

## Physical and cyber incidents

This change is made to include other sources of incidents that may impact a company's security. For instance, the failure of a service may be due to a physical intrusion followed by sabotage, some hardware failure, a natural disaster, etc., or to a combination of several types of incidents. As an intrusion is only part of the incidents that IDMEF v2 intends to describe, it makes sense to allow IDMEF to address a broader scope.

## JSON implementation

The use of XML, or other format, is possible but the IDMEFv2 draft describes a JSON implementation. 

This choice is motivated by the following factors:
* The format is already largely used inside the cybersecurity community, e.g. to replace the syslog format for log shopping. It thus lowers the level of entry for implementors.
* JSON is often seen as a simpler format compared to XML, from both an implementor's and user's point of view. Because of the way XML works, XML documents are usually larger than JSON ones when representing the same content, due for example to the use of namespaces and the repetition of the elements' tag name inside the markup.
* An effort has been made to make IDMEFv2 useable from end to end, i.e. from the incident detectors to the operator. IDMEF messages must therefore be easy to store in a database, especially NoSQL databases which are often used to store very large amounts of data. JSON is a good format for native NoSQL storage.

In contrast, the authors acknowledge that:
* JSON may suffer from issues of its own. For instance, string processing may require additional normalization steps (e.g. when comparing two JSON strings). and two JSON parsers may handle duplicate members inside a JSON object differently. These concerns are largely covered in [RFC8259] and in the IDMEFv2 draft Security Considerations (Section 6).
* Other formats similar to JSON could also fit this role (e.g. YAML, TOML). Those formats are less widely used by incident management tools and operators. They may also introduce vulnerabilities and incompatibilities of their own (e.g. there are multiple versions of YAML, a YAML document may call implementation-specific functions used "tags", etc.). In addition, most of those formats focus on human-readability, while for the purpose of IDMEF, the main objectives are performance and security.

## HTTPS Transport

IDMEFv2 messages can be transported by any protocol. 

We have choosen to describe an implementation over HTTPs. This is today from our point of view the best compromise between technical suitability and ease of use and adoption. This choice is also compatible with the JSON implementation. 

## Changes in classes

* A "Sensor" class has been added to help distinguish detection systems made of a separate detector and analyzer (e.g. a camera recording a video feed and the backend server/software component analyzing this feed).
* An "Attachment" class has been added to attach additional data to the alert (e.g. a video clip, a malware sample, etc.).
* The "Observable" and "Vector" classes have been added to describe the attack vectors and observable effects/measurements related to the incident.
* The Hearbeat class has been abandonned.