Welcome to the oneview-sdk-java wiki!

##Introduction
HP OneView is a fresh approach to converged infrastructure management, inspired by the way you expect to work, with a single integrated view of your IT infrastructure. While HP OneView provides an easy and intuitive web user interface, not all administrators like to manage their infrastructure with a GUI.

The Java SDK for HP OneView enables Java developers to easily build integration and scalable solutions with HP OneView. SDK provides client API's to consume OneView REST API's.

This version of SDK is built against HP OneView v1.20.

Features:

In summary, this version of SDK covers following 3 features:

1.REST API:

The most commonly used REST APIs of OneView are covered in this version of SDK. Resources like Network, Network Set, Logical Interconnect Group, Enclosure Group, Enclosure, Storage System, Storage Pool, Storage Volume Template, Storage Volumes, Server Profiles and Firmware are part of SDK. Additionally, get calls for Logical Interconnect, Uplink Sets, Interconnects and Server Hardware are included .

2.Listening on SCMB messages and metrics Data:

SDK has APIs to listen on SCMB (State Change Message Bus) and MSMB (Metric Service Message Bus) messages and notify the consumers.

3.Sample programs:

To get started quickly, this SDK is bundled with sample programs under maven "samples" project. Users can leverage a majority of the code in sample programs to start using the SDK. The SDK includes sample programs for resources like Network, Network Set, Logical Interconnect Group, Enclosure Group, Enclosure, Storage System, Storage Pool, Storage Volume Template, Storage Volumes, Server Profiles, firmware, SCMB and MSMB modules.

Release Name:

SDK is packaged as maven project "oneview-sdk-java-lib" and delivered. The maven "samples" project contains SDK samples.

Software Requirement:

Jdk 1.7 to compile and run SDK APIs Openssl and maven

Steps to generate keystore and truststore:


##Sample Scripts
Text here

##Additional resources
####HP OneView Python Library
* [HP OneView Python library source code, updates and issues tracker](https://github.com/HewlettPackard/python-hpOneView)

####HP OneView Documentation on the HP Enterprise Information Library
* [HP OneView Release Notes](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFWWnnou1s)
* [HP OneView Support Matrix](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFWnnnou1s)
* [HP OneView Installation Guide](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFWu3nou1s)
* [HP OneView User Guide](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFW8Xnou1s)
* [HP OneView Online Help](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFXB3nou1s)
* [HP OneView REST API Reference](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFXJ3nou1s)
* [HP OneView Firmware Management White Paper](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFXQXnou1s)
* [HP OneView Deployment and Management White Paper](http://h17007.www1.hp.com/us/en/enterprise/converged-infrastructure/info-library/index.aspx?solution=oneview#.VfFXYnnou1s)

####HP Virtual Connect Documentation
* [Virtual Connect Command Line User Guide](http://www8.hp.com/us/en/products/servers/bladesystem/virtual-connect.html)
* [Virtual Connect Enterprise Manager User Guide](http://www8.hp.com/us/en/products/servers/bladesystem/virtual-connect.html)
* [Virtual Connect Enterprise Manager Command Line User Guide](http://www8.hp.com/us/en/products/servers/bladesystem/virtual-connect.html)

#### HP OneView Community
* [HP OneView Community Forums](http://www.hp.com/go/oneviewcommunity)

Learn more about HP OneView at [hp.com/go/HPOneView](hp.com/go/HPOneView)