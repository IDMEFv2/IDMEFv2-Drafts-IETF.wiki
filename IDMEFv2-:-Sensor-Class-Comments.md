`The Sensor class describes the module that captured the data before sending it to an analyzer. The Sensor may be a subpart of the Analyzer.`

`+----------------------+`  
`|        Sensor        |`  
`+----------------------+`  
`| IP       IP          |`  
`| STRING   Name        |`  
`| STRING   Hostname    |`  
`| STRING   Model       |`  
`| UNLOCODE UnLocation  |`  
`| STRING   Location    |`  
`| STRING   CaptureZone |`  
`+----------------------+`  

# IP

`Mandatory. The sensor's IP address.`

# Name

`Mandatory. Name of the sensor, which must be reasonably unique, however still bear some meaningful sense.`
`This attribute usually denotes the hierarchy of organizational units the sensor belongs to and its own name. It MAY also be used to distinguish multiple sensors running with the same IP address.`

# Hostname

`Optional. The sensor's hostname.`
`This SHOULD be a fully qualified domain name, but may not conform exactly because values extracted from logs, messages, DNS, etc. may themselves be malformed.An empty string MAY be used to explicitly state that this value was inquired but not found (missing DNS entry).`

# Model

`Mandatory. The sensor model's description (usually its generic name, brand and version).`

# UnLocation

`Optional. Standard UN/Locode for the sensor.`

# Location

`Optional. Internal name for the location of the sensor.`

# CaptureZone

`Optional. A string that describes the "capture zone" of the sensor, as a JSON-serialized string.`
`Depending on the type of sensor, the capture zone may for instance refer to:`  
`A JSON object describing a camera's settings (elevation, horizontal and vertical field of view, azimuth, etc.)`  
`A description of the IP network where packet capture is taking place.`  