The Analyzer class describes the module that has analyzed the data captured by the sensors, identified an event of interest and decided to create an alert.
<pre>
                                   +----------------------+  
                                   |       Analyzer       |  
                                   +----------------------+  
                                   | IP       IP          |  
                                   | STRING   Name        |  
                                   | STRING   Hostname    |  
                                   | STRING   Model       |  
                                   | ENUM[]   Type        |  
                                   | ENUM[]   Category    |  `
                                   | ENUM[]   Data        |  
                                   | ENUM[]   Method      |  
                                   | GEOLOC   GeoLocation |  
                                   | UNLOCODE UnLocation  |  
                                   | STRING   Location    |  
                                   +----------------------+ 
</pre>
Comments : 
* `TBD : If the CaptureZone Attribute is kept in Sensor there should be a way of defining this CaptureZone for an analyser-sensor "all in one". Should we add a CaptureZone attribute to Analyser class. Note that their are interrogation about the CaptureZone (see Sensor Class)`

# IP
Mandatory. Analyzer IP address.

# Name

Mandatory. Name of the analyzer, which must be reasonably unique, however still bear some meaningful sense.
This attribute usually denotes the hierarchy of organizational units the detector belongs to and its own name. It MAY also be used to distinguish multiple analyzers running with the same IP address.

`Examples : DMZ1 Firewall, Hyper Correlator, CP CCTV Manager, Mail Anti-virus`

# Hostname

Optional. Hostname of this analyzer.
SHOULD be a fully-qualified domain name.

# Model

Mandatory. Analyzer model description (usually its generic name, brand and version).

Comments : 
* `In a large organisation, it might be difficult to me memorize all the analyser model by their IP address or even their hostname. This attribute is informational for the operator thus it's a free string. At first glance, there is no need at the incident detection stage for more structured information.`
* `The analyser model could be deducted from the hostname/IP and interrogation of a CMDB. On the other hand, the information might be obsolete in centralised database and the analyser is the best place to find an up to date information.`

`Examples : "Cisco 6504 IOS 10", "Palo-Alto 200", "Suricata 4.0", "Nagios 5.2", "SolarWinds 2022.2", "Genetec Security Center 5.10" `

# Type

Optional. Analyzer type. ( Cyber, Physical, Availability, Combined)

Comments:
* `IDMEFv2 is an incident detection convergence format. As for now, even if cyber and physical convergence has begun, there are still different analyser for each domain. `

# Category

Mandatory. Analyzer categories. (1DLiS, 2DLiS, HAR, NIDS, etc.)

Comments: 
* `TBM : This list needs to be verified/commented/completed. (ex : VMS (Video Management System), etc.)`
* `TBM : This attribute should probably not be mandatory but recommended`

# Data

Mandatory. Type of data analyzed during the detection.

Comments: 
* `TBM : This list needs to be verified/commented/completed.`
* `TBM : This attribute should probably not be mandatory but recommended`

`Data & Method can be useful informations for better detection. As an example, two analyser detecting a similar incident but each based on different data/method detection would confirm the confidence on this detection. But those attributes need closed list and enumeration that might be difficult to create/manage/update/define/use/etc. compare to the value of the information it supplies.` `**We need more use cases to confirm that those two attributes are necessary.**`

# Method

Mandatory. Detection method.

Comments: 
* `TBM : This list needs to be verified/commented/completed.`
* `TBM : This attribute should probably not be mandatory but recommended`

# GeoLocation

Optional. GPS coordinates for the analyzer.

`More about Geolocation `[here](https://github.com/IDMEFv2/IDMEFv2-Specification/wiki/IDMEFv2-:-Format-comments#locations).

# UnLocation

Optional. Standard UN/Locode for the analyzer.

`More about Unlocation` [here](https://github.com/IDMEFv2/IDMEFv2-Specification/wiki/IDMEFv2-:-Format-comments#locations).

# Location

Optional. Internal name for the location of the analyzer.

`More about Location `[here](https://github.com/IDMEFv2/IDMEFv2-Specification/wiki/IDMEFv2-:-Format-comments#locations).

