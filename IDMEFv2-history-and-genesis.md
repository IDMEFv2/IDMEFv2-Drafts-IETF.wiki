## 2007 : RFCs IDMEFV1

IDMEFv1 (Intrusion detection message exchange format) has been specified between 1998 and 2006 in the IDWG (Intrusion Detection Work Group) at IETF.

Among others, companies like Boeing, Mitre, Nokia, Cisco and MIT participate to the elaboration of the RFC 4765.

In 2007, the standardization has not been completely achieved but three experimental RFCs were published :

* RFC 4765 : The Intrusion Detection Message Exchange Format (IDMEF)
* RFC 4766 : Intrusion Detection Message Exchange Requirements
* RFC 4767 : The Intrusion Detection Exchange Protocol (IDXP)

IDMEFv1 has been adopted in open-source probes ( suricata, ossec, samhain, snort, etc.) and in [Prelude OSS]( https://github.com/Prelude-SIEM).

## 2015 SECEF1 Consortium : IDMEFv1 improvement

In 2015 the SECEF (SECurity Exchange Format) consortium was created to improve and promote IDMEFv1. The SECEF consortium was composed of people who wrote the RFC 4765 as well as people who implemented IDMEFv1 in [Prelude OSS](https://www.prelude-siem.org/) and  [Prelude SIEM](https://www.prelude-siem.com/) (the former development team)

After two years of analysis and test, the conclusion was that the format needed more than just few modifications. The base was solid but needed to be totally re-thinked.

Although it has proven it's efficacy, IDMEFv1 has defaults among which:
* Too much exhaustivity and recursivity : IDMEFv1 offers a lot of possibilities for describing alerts in details and a lot of classes. But this exhaustivity can be seen as a weakness. Learning curve is very long as well as tool and library coding.
* Many attributes lack enumeration : enumeration is essential for a smart analysis of events
* IDMEFv1 messages are complex and hard to manipulate, tools (SIEMs and probes) need a specific IDMEFv1 library to do so.
* RFC 4765 focuses on probes and manager communication. The storage or the human notification has not been enough treated and present implementation difficulties.
* RFC 4767 (transport) is based on the BEEP protocol which has never really been deployed.
* IDMEFv1 is very "XML dependent"


## 2020 SECEF2 : IDMEFV2 new version and standardization goal

In 2020 the SECEF2 (SECurity Exchange Format) consortium was created to create a new version of the format and standardize it.

SECEF2 consortium is an enlargement of the SECEF1 consortium with new industrial members.

The first step of the project was to experiment a new version of IDMEFv2 for protection of combined and complex threat on cyber and physical infrastructures.

This experimentation has been done on real scale in five different prototypes in the [H2020 7SHIELD research project](https://www.7shield.eu/) 

The major results and decisions for IDMEFv2 were:
* favor simplicity over exhaustivity
* work on end-to-end messages, from the sensor to the operator
* enlarge the use of IDMEF to incident not only intrusion
* ability to treat any kind of incident may they be cyber or physical
* JSON will be the preferred format and HTTPs will be the preferred transport
* Limited number of classes (less than 10), attributes and depth

IDMEFv2 draft is also based on some ideas and concepts of the [IDEA (Intrusion Detection Extensible Alert)](https://idea.cesnet.cz/en/index) format (which is also based on IDMEFv1) 

## 2022 First IETF Drafts submission

After two years of experimentation, the 15th of October 2022, two Internet Drafts were published defining a new version of the format and it's transport over HTTPs : 

* https://datatracker.ietf.org/doc/draft-lehmann-idmefv2/
* https://datatracker.ietf.org/doc/draft-poirotte-idmefv2-https-transport/


***
