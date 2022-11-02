Frequently Asked Questions:

* What does IDMEF stands for ?
* What are the main differences between IDMEFv1 and IDMEFv2 ?
* What is the relationship between IDMEFv2 and IODEFv2 ?
* What is the relationship between IDMEFv2 and IODEFv2 ?
* Where can I find librairies and software implementing IDMEFv2 ?

## What does IDMEF stands for ?

IDMEF v1 stands for Intrusion Detection Message Exchange Format. IDMEF v2 has been extented to all kind of incidents, not only intrusion, so IDMEF v2 stands for Incident Detection Message Exchange Format.

## What are the main differences between IDMEFv1 and IDMEFv2 ?

Here is a list of the main differences :

* V2 is designed for Incident detection (larger than Intrusion)
* V1 dealt only with cyber intrusion, V2 deals with Cyber AND physical incident and cyber / physical Threat Intelligence, it includes "performance monitoring" incidents.
* VI implementation format was XML, V2 preferred format for V2 is JSON (XML stays possible)
* V2 preferred transport protocol is HTTPs
* V1 had 32 main classes, V2 focuses on 8 main classes : Alert, Analyser, Sensor, Source, Target, Vector, Attachment, Observable

## Why did you mix security incidents and availibility incidents 

The question should be "why are they usualy separated" and monitored in different tools ?

Security expert often define security with the CIA triad (Confidentiality, Integrity and Availibility)

Confidentiality means that data, objects and resources are protected from unauthorized viewing and other access.  Integrity means that data is protected from unauthorized changes to ensure that it is reliable and correct. Availability means that authorized users have access to the systems and the resources they need.

Whitout availibility there is security. If a server is broken or hacked, it doesn't make huge difference for the company, the people can't work (and the company loose money). Some security incidents (i.e. DDos) can have effect on availibility. Some performance incident (i.e. anti-virus process is down) can have effects on integrity.

Although IDMEFv2 doesn't force the abandon of older "separated" monitoring technics it offers the possibility to unify those technics around one single universal incident format.

## Why did you mix cyber and physical alerts in the same format ?

The need for security and performance monitoring convergency is old now. Cyber and physical convergency is younger. It appears with the 

The major concept behing this convergence is based on very simple real life use cases.

Security teams are not monitoring security incidents for the pleasure of it (unless some deep geeks).
Let's study the life and death of an hard disk. 

## What is the relationship between IDMEFv2 and IODEFv2 ?

IDMEF and IODEF are complementary. IDMEF is used upstream in probes and monitoring management tools to detect incident. IODEF is used after detection to describe and transmit information about incidents. IDMEF can be attached to IODEF message for describing in details technical information about incidents.

## What is the relationship between IDMEFv2 and SNMP ?

SNMP pools informations from devices and application toward performance/observability monitoring systems. Those systems are then able to detect malfunction or incidents. Using IDMEFv2 they can transmit those information to downstream global management systems.

## Where can I find librairies and software implementing IDMEFv2 ?

The IDMEFv2 official github is : https://github.com/IDMEFv2


***
