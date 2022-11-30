### Aggregation
Aggregation is the consolidation of similar events into a single event.  
Example : 
* A server connexion moving successively from up to down 
* The same drone moving in the sensor capture zone
### Alert
An alert is a notification/message that a particular event/incident (or series of events/incidents) has occurred. In IDMEFv2 the alert is represented by a JSON file being send from an analyser to another analyser or a manager.
### Analyser
The module/device that analyzes the data captured by the sensors, identified an event of interest and decided to create an alert. Analyzer can also analyse alert sent by other analysers and enrich existing alerts or create new ones (e.g. correlation, aggregation)
### Attack
An attempt to destroy, expose, alter, disable, steal or gain unauthorized access to or make unauthorized use of a cyber or physical asset. An attack is one or many kinds of incidents.
### Correlation
The identification of relationships between two or more events usually following a scenario.
### CPS
Cyber-Physical Systems (CPS) are systems composed of physical systems (hardware), software systems and potentially other types of systems (e.g., human systems).  These are closely integrated and networked to deliver some global behaviour.
### CTI : Cyber Threat Intelligence
(Cyber) Threat information that has been aggregated, transformed, analyzed, interpreted, or enriched to provide the necessary context for decision-making processes.
### Event
An event is something that triggered a notice. Any incident starts off as an event or a combination of events, but not all events result in an incident. An event need not be an indication of wrongdoing. E.g. someone successfully logging in or entering a building is an event.
### Incident
An incident is an event that compromises or has a significant probability of compromising at least one of the organization's security criteria such as Confidentiality, Integrity or Availability. An incident may affect a production tool, personnel, etc. It may be logical, physical or organizational in nature. Last but not least, an incident may be caused on purpose or by accident.
### Manager

### IoT
The Internet of things (IoT) describes physical objects (or groups of such objects) with sensors, processing ability, software and other technologies that connect and exchange data with other devices and systems over the Internet or other communications networks (e.g. LAN)
Example : 
* camera, badger, drone, 
### IIoT
The industrial (IIoT) refers to the extension and use of the internet of things (IoT) in industrial sectors and applications. The IIoT encompasses industrial applications, including robotics, medical devices, and software-defined production processes. IIOT can 
### PTI : Physical Threat Intelligence
(Physical) Threat information that has been aggregated, transformed, analyzed, interpreted, or enriched to provide the necessary context for decision-making processes.
PTI can concern human (e.g. activist, thief, intruder, ...), human activities (e.g. attack, sabotage, bombing, ...) as well as natural hazard (e.g. storm, heat wave, flood, wildfire, ...) 
### Sensor
The Sensor class describes the module that captured the data before sending it to an analyzer. The Sensor may be a subpart of the Analyzer.  
Example : A set of external IP CCTV capturing pictures and sending the pictures to a central management console which analyse the pictures to recognise human activity for example.
### Threat
Threat : A threat is anything that has the potential to cause an incident. It can be a person, a server, an object, the weather, etc.