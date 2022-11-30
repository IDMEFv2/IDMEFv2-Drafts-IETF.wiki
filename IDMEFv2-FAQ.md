Frequently Asked Questions:

* [What does IDMEF stands for ?](https://github.com/IDMEFv2/IDMEFv2-Specification/wiki/IDMEFv2-FAQ#what-does-idmef-stands-for-)
* [What are the main differences between IDMEFv1 and IDMEFv2 ?](https://github.com/IDMEFv2/IDMEFv2-Specification/wiki/IDMEFv2-FAQ#what-are-the-main-differences-between-idmefv1-and-idmefv2-)
* Why did you mix security incidents and availibility incidents ?
* Why did you mix cyber and physical alerts in the same format ?
* Can you give me a simple use case illustrating the need or the benefit for convergency ? 
* What is the operational benefit of using IDMEFv2 ?
* Has IDMEFv2 been used in real life ?
* I am a security tool editor, what do I have to do to make my tool IDMEFv2 compliant ?
* Where can I get help to transform my alert format in IDMEFv2 ?
* Where can I find librairies and software implementing IDMEFv2 ?
* What is the relationship between IDMEFv2 and IODEFv2 ?
* What is the relationship between IDMEFv2 and IODEFv2 ?
* Where can I find librairies and software implementing IDMEFv2 ?

## What does IDMEF stands for ?

IDMEF v1 stands for Intrusion Detection Message Exchange Format. IDMEF v2 has been extented to all kind of incidents, not only intrusion, so IDMEF v2 stands for **Incident Detection Message Exchange Format**.

## What are the main differences between IDMEFv1 and IDMEFv2 ?

Here is a list of the main differences :

* V2 is designed for Incident detection (larger than Intrusion)
* V1 dealt only with cyber intrusion, V2 deals with Cyber AND physical incident and cyber / physical Threat Intelligence, it includes "performance monitoring" incidents.
* VI implementation format was XML, V2 preferred format for V2 is JSON (XML stays possible)
* V2 preferred transport protocol is HTTPs
* V1 had 32 main classes, V2 focuses on 8 main classes : Alert, Analyser, Sensor, Source, Target, Vector, Attachment, Observable

## Why security incidents and availability incidents are mixed ?

The question should be "why are they usually separated" and monitored in different tools ?

Security expert often define security with the CIA triad (Confidentiality, Integrity and Availability)

Confidentiality means that data, objects and resources are protected from unauthorized viewing and other access.  Integrity means that data is protected from unauthorized changes to ensure that it is reliable and correct. Availability means that authorized users have access to the systems and the resources they need.

Without availability there is no security. If a server is broken or hacked, it doesn't make huge difference for the company, the people can't work (and the company looses money). Some security incidents (i.e. DDos) can have effect on availability. Some performance incident (i.e. anti-virus process is down) can have effects on integrity.

## Why did you mix cyber and physical alerts in the same format ?

As mentioned below, the need for security and performance monitoring (availability) convergence is old now. The need for cyber and physical convergency is newer and accelerating with the massive use of IoT.

Some major reasons for this convergency : 
* IoT ubiquity. All devices are now connected may they be "cyber" or "physic"
* Physical monitoring devices are also connected. Cameras have IPs, OS, etc.
* Cameras also have "vulnerabilities" and can be the target of cyber attacks as well as performance malfunction
* Attacks are more and more complex and can be cyber and physicaly combined (i.e. : CCTV cyber attack before entering a building)
* The frontier between cyber and physical is more and more slight. As an example, it is not clear if a smart car is a car with a computer inside or a computer with four wheels ? What is the difference between hacking a regular server or hacking a "driving" server on wheels ? 

## Can you give me a simple use case illustrating the need or the benefit for convergency ? 

If a server is not working, people can't work. Whatever is the reason the company is loosing money. 

But there are many reasons why a server might be not working : 
- the cpu is broken
- the power supply is broken
- the power supply has been accidentally disconnected
- someone entered the server room and intentionally disconnected the server
- someone hacked the badger system then entered the server room ... 
- a suicide drone has crashed on the server room
- the server has been stolen
- there is an accidental (or intentional) fire in the server room
- the server broke because there is a strong heat wave outside and the air conditioning in the datacenter is not working
- heavy storm, someone left the window open and the floor is flooded and created a short circuit
- the server has been hacked, from inside the room, after breaking the window, or remotely
- the router in front of the server has been hacked or has a network card problem or has been stolen,
- etc.

Those incidents are of different nature and are detected by different tools (cyber, physical or availability) but at the end of the day the result is the same and the server is not working. IDMEFv2 gives the possibility to detect, analyse, correlate all those type of incidents all together to improve security (securities).

## What is the operational benefit of using IDMEFv2 ?

Unifying all securities management and monitoring around IDMEFv2 can : 
- reduce cost by mutualising security informations,
- improve capacities of detection through corelation of multiple signals,
- improve capacities of prevention by anticipating certain risks,
- improve capacity of forensic by access to all type of events/incidents in the same tool,
- etc.

## Has IDMEFv2 been used in real life ?

IDMEFv2 is still an Internet Draft, but it has been designed during a large research project with collaboration of physical and cyber security tools as well as security management. During this project IDMEv2 has been deployed and tested on real scale on large architecture.

IDMEFv2 inherits also from IDMEFv1 which has been around for 15 years.

## I am a security tool editor, what do I have to do to make my tool IDMEFv2 compliant ?

IDMEFv2 is a JSON alert format. To be IDMEFv2 compliant your tool must be able to generate IDMEFv2 alerts. 

There will be a dedicated page on this wiki to help you. (TBD)

## Where can I get help to transform my alert format in IDMEFv2 ?

After reaading the Internet Draft and the document, the IDMEFv2 mailing list is a good place to ind help. 

## Where can I find librairies and software implementing IDMEFv2 ?

The IDMEFv2 official github is : https://github.com/IDMEFv2

## What is the relationship between IDMEFv2 and IODEFv2 ?

IDMEF and IODEF are complementary. IDMEF is used upstream in probes and monitoring management tools to detect incident. IODEF is used after detection to describe and transmit information about incidents. IDMEF can be attached to IODEF message for describing in details technical information about incidents.

## What is the relationship between IDMEFv2 and SNMP ?

SNMP pools informations from devices and application toward performance/observability monitoring systems. Those systems are then able to detect malfunction or incidents. Using IDMEFv2 they can transmit those information to downstream global management systems.




***
