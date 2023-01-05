`The Analyzer class describes the module that has analyzed the data captured by the sensors, identified an event of interest and decided to create an alert.`

`+----------------------+`  
`|       Analyzer       |`  
`+----------------------+`  
`| IP       IP          |`  
`| STRING   Name        |`  
`| STRING   Hostname    |`  
`| STRING   Model       |`  
`| ENUM[]   Type        |`  
`| ENUM[]   Category    |`  
`| ENUM[]   Data        |`  
`| ENUM[]   Method      |`  
`| GEOLOC   GeoLocation |`  
`| UNLOCODE UnLocation  |`  
`| STRING   Location    |`  
`+----------------------+` 

# IP
`Mandatory. Analyzer IP address.`

# Name

`Mandatory. Name of the analyzer, which must be reasonably unique, however still bear some meaningful sense.`
`This attribute usually denotes the hierarchy of organizational units the detector belongs to and its own name. It MAY also be used to distinguish multiple analyzers running with the same IP address.`

# Hostname

`Optional. Hostname of this analyzer.`
`SHOULD be a fully-qualified domain name.`

# Model

`Mandatory. Analyzer model description (usually its generic name, brand and version).`

# Type

`Optional. Analyzer type. ( Cyber, Physical, Availability, Combined)`

# Category

`Mandatory. Analyzer categories. (1DLiS, 2DLiS, HAR, NIDS, etc.)`

# Data

`Mandatory. Type of data analyzed during the detection.`

# Method

`Mandatory. Detection method.`

# GeoLocation

`Optional. GPS coordinates for the analyzer.`

# UnLocation

`Optional. Standard UN/Locode for the analyzer.`

# Location

`Optional. Internal name for the location of the analyzer.`

