Welcome to the oneview-sdk-java wiki!

##Introduction
HP OneView is a fresh approach to converged infrastructure management, inspired by the way you expect to work, with a single integrated view of your IT infrastructure. While HP OneView provides an easy and intuitive web user interface, not all administrators like to manage their infrastructure with a GUI.

The Java SDK for HP OneView enables Java developers to easily build integration and scalable solutions with HP OneView. SDK provides client API's to consume OneView REST API's.

This version of SDK is built against HP OneView v1.20.

Features:

In summary, this version of SDK covers following 3 features:

1. REST API:

The most commonly used REST APIs of OneView are covered in this version of SDK. Resources like Network, Network Set, Logical Interconnect Group, Enclosure Group, Enclosure, Storage System, Storage Pool, Storage Volume Template, Storage Volumes, Server Profiles and Firmware are part of SDK. Additionally, get calls for Logical Interconnect, Uplink Sets, Interconnects and Server Hardware are included .

2. Listening on SCMB messages and metrics Data:

SDK has APIs to listen on SCMB (State Change Message Bus) and MSMB (Metric Service Message Bus) messages and notify the consumers.

3. Sample programs:

To get started quickly, this SDK is bundled with sample programs under maven "samples" project. Users can leverage a majority of the code in sample programs to start using the SDK. The SDK includes sample programs for resources like Network, Network Set, Logical Interconnect Group, Enclosure Group, Enclosure, Storage System, Storage Pool, Storage Volume Template, Storage Volumes, Server Profiles, firmware, SCMB and MSMB modules.

Release Name:

SDK is packaged as maven project "oneview-sdk-java-lib" and delivered. The maven "samples" project contains SDK samples.

Software Requirement:

Jdk 1.7 to compile and run SDK APIs Openssl and maven

Steps to generate keystore and truststore:
<pre>
1. Fetch CA certificate of server
    openssl s_client -host <<IP_Address>> -port <<PortNumber>>
    Where port number is 443
    Example:
    openssl s_client –host 15.199.201.9 –port 443
    Save Server Certificate from -----BEGIN CERTIFICATE----- to -----END CERTIFICATE----- as default-server.crt   
2. Fetch client cert and key from rest API using rest client,
    https://<<IP_Address>>rest/certificates/client/rabbitmq/keypair/default
    store the base64SSLKeyData as default-client.key
    store the base64SSLCertData as default-client.crt
3. Added Server Cert as follows:
    keytool -import -v -trustcacerts -alias myservercert -file <<servercert>> -keystore <<TrustStorePath>>
    Example: keytool -import -v -trustcacerts -alias myservercert –file default-server.crt -keystore TrustStore
4. Added Client Cert as Follows:
    openssl pkcs12 -export -name myclientcert -in default-client.crt -inkey default-client.key -out myclient.p12
5. Generate Key Store for client
    keytool -importkeystore -destkeystore <<KeyStorePath>> -srckeystore <<SrcKeyStorePath .P12 file>> -srcstoretype pkcs12 -alias myclientcert 
    Example: keytool -importkeystore –destkeystore KeyStore – srckeystore myclient.p12 -srcstoretype 
</pre>

How to create SDK library:
<pre>
1. download the git projects to your local development environment
2. run "mvn clean install" from top level pom.xml directory
3. Above step creates SDK library as a jar file
</pre>

How to run samples:
<pre>
1. setup "samples" project as maven project. This is sub project. It has dependency has "oneview-sdk-java-lib" project.
2. Create truststore and keystore as mentioned above. These are currently placed in src/main/resource. But user is free to change the location
3. Edit SampleRestParam.java file to set appliance IP and credentials.
4. Run any of the sample programs.
</pre>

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