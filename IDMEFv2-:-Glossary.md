### Aggregation
Aggregation is the consolidation of similar events into a single event.
### Alert
An alert is a notification/message that a particular event/incident (or series of events/incidents) has occurred. In IDMEFv2 the alert is represented by a JSON file being send from an analyser to another analyser or a manager.
### Analyser
The Analyzer describes the module/device that analyzes the data captured by the sensors, identified an event of interest and decided to create an alert. Analyzer can also analyse alert sent by other analysers and enrich existing alerts or create new ones (e.g. correlation, aggregation)
### Attack
An attack is an attempt to destroy, expose, alter, disable, steal or gain unauthorized access to or make unauthorized use of a cyber or physical asset. An attack is one or many kinds of incidents.
### Correlation
Correlation is the identification of relationships between two or more events.
### CPS
### CTI : Cyber Threat Intelligence
(Cyber) Threat information that has been aggregated, transformed, analyzed, interpreted, or enriched to provide the necessary context for decision-making processes.
### Event
An event is something that triggered a notice. Any incident starts off as an event or a combination of events, but not all events result in an incident. An event need not be an indication of wrongdoing. E.g. someone successfully logging in or entering a building is an event.
### Incident
An incident is an event that compromises or has a significant probability of compromising at least one of the organization's security criteria such as Confidentiality, Integrity or Availability. An incident may affect a production tool, personnel, etc. It may be logical, physical or organizational in nature. Last but not least, an incident may be caused on purpose or by accident.
### Manager
### IoT
### IIoT
### PTI : Physical Threat Intelligence
(Physical) Threat information that has been aggregated, transformed, analyzed, interpreted, or enriched to provide the necessary context for decision-making processes.
PTI can concern human (e.g. activist, thief, intruder, ...), human activities (e.g. attack, sabotage, bombing, ...) as well as natural hazard (e.g. storm, heat wave, flood, wildfire, ...) 
### Sensor
The Sensor class describes the module that captured the data before sending it to an analyzer. The Sensor may be a subpart of the Analyzer.  
Example : A set of external IP CCTV capturing pictures and sending the pictures to a central management console which analyse the pictures to recognise human activity for example.
### Threat
Threat : A threat is anything that has the potential to cause an incident. It can be a person, a server, an object, the weather, etc.