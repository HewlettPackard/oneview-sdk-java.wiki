## Contents

* 1. [Overview](https://github.com/HewlettPackard/oneview-sdk-java/wiki#1-overview)
* 2. [Getting Started](https://github.com/HewlettPackard/oneview-sdk-java/wiki#2-getting-started)
* 3. [SDK API Reference](https://github.com/HewlettPackard/oneview-sdk-java/wiki#3-sdk-api-reference)
    * 3.1 [Network](https://github.com/HewlettPackard/oneview-sdk-java/wiki#31-network)
        * 3.1.1 [getNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#311-getnetwork)
        * 3.1.2 [getAllNetworks](https://github.com/HewlettPackard/oneview-sdk-java/wiki#312-getallnetwork)
        * 3.1.3 [createNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#313-createnetwork)
        * 3.1.4 [updateNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#314-updatenetwork)
        * 3.1.5 [deleteNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#315-deletenetwork)
    * 3.2 [NetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#32-networkset)
        * 3.2.1 [getNetworkSets](https://github.com/HewlettPackard/oneview-sdk-java/wiki#321-getnetworksets)
        * 3.2.2 [getAllNetworkSets](https://github.com/HewlettPackard/oneview-sdk-java/wiki#322-getallnetworksets)
        * 3.2.3 [createNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#323-createnetworkset)
        * 3.2.4 [updateNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#324-updatenetworkset)
        * 3.2.5 [deleteNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#325-deletenetworkset)
    * 3.3 [LogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#33-logicalinterconnectgroup)
        * 3.3.1 [getLogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#331-getlogicalinterconnectgroup)  
        * 3.3.2 [getAllLogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#332-getalllogicalinterconnectgroup)
        * 3.3.3 [createLogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#333-createlogicalinterconnectgroup)
        * 3.3.4 [updateLogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#334-updatelogicalinterconnectgroup)
        * 3.3.5 [deleteLogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#335-deletelogicalinterconnectgroup)
    * 3.4 [EnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#34-enclosuregroup)
        * 3.4.1 [getEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#341-getenclosuregroup)  
        * 3.4.2 [getAllEnclosuresGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#342-getallenclosuregroups)
        * 3.4.3 [createEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#343-createenclosuregroup)
        * 3.4.4 [updateEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#344-updateenclosuregroup)
        * 3.4.5 [deleteEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#345-deleteenclosuregroup)
    * 3.5 [Enclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#35-enclosure)
        * 3.5.1 [getEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#351-getenclosure)  
        * 3.5.2 [getAllEnclosures](https://github.com/HewlettPackard/oneview-sdk-java/wiki#352-getallenclosures)
        * 3.5.3 [createEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#353-createenclosure)
        * 3.5.4 [updateEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#354-updateenclosure)
        * 3.5.5 [deleteEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#355-deleteenclosure)
    * 3.6 [ServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#36-serverprofile)
        * 3.6.1 [getServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#361-getserverprofile)
        * 3.6.2 [getAllServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#362-getallserverprofile)
        * 3.6.3 [createServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#363-createserverprofile)
        * 3.6.4 [updateServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#364-updateserverprofile)
        * 3.6.5 [deleteServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#365-deleteserverprofile)                     
* 4. [Listening on messages](https://github.com/HewlettPackard/oneview-sdk-java/wiki#4-listening-on-messages)
    * 4.1 [State change message bus (SCMB)](https://github.com/HewlettPackard/oneview-sdk-java/wiki#41-state-change-message-bus-scmb)
    * 4.2 [Metric streaming message bus (MSMB)](https://github.com/HewlettPackard/oneview-sdk-java/wiki#42-metric-streaming-message-bus-msmb)
* 5. [Exceptions and Logging](https://github.com/HewlettPackard/oneview-sdk-java/wiki#5-exceptions-and-logging)
* 6. [Samples](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6-samples)
    * 6.1 [Common APIs and Objects](https://github.com/HewlettPackard/oneview-sdk-java/wiki#61-common-apis-and-objects)
        * 6.1.1 [RestParams](https://github.com/HewlettPackard/oneview-sdk-java/wiki#611-restparams)
    * 6.2 [Network](https://github.com/HewlettPackard/oneview-sdk-java/wiki#62-network)
        * 6.2.1 [getNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#621-getnetwork)
        * 6.2.1.1 [getNetworkById](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6211-getnetworkbyid)
        * 6.2.1.2 [getNetworkByName](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6212-getnetworkbyname)
        * 6.2.2 [getAllNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#622-getallnetwork)
        * 6.2.3 [createNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#623-createnetwork)
        * 6.2.4 [updateNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#624-updatenetwork)
        * 6.2.5 [deleteNetwork](https://github.com/HewlettPackard/oneview-sdk-java/wiki#625-deletenetwork)
    * 6.3 [NetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#63-networkset)
        * 6.3.1 [getNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#631-getnetworkset)
        * 6.3.1.1 [getNetworkSetByID](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6311-getnetworksetbyid)
        * 6.3.1.2 [getNetworkSetByName](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6312-getnetworksetbyname)
        * 6.3.2 [getAllNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#632-getallnetworkset)
        * 6.3.3 [createNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#633-createnetworkset)
        * 6.3.4 [updateNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#634-updatenetworkset)
        * 6.3.5 [deleteNetworkSet](https://github.com/HewlettPackard/oneview-sdk-java/wiki#635-deletenetworkset)
    * 6.4 [LogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#64-logicalinterconnectgroup)
        * 6.4.1 [getLogicalInterconnectGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#641-getlogicalinterconnectgroup)
        * 6.4.1.1 [getLogicalInterconnectGroupById](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6411-getlogicalinterconnectgroupbyid)
        * 6.4.1.2 [getLogicalInterconnectGroupByName](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6412-getlogicalinterconnectgroupbyname)
        * 6.4.2 [getAllLogicalInterconnectGroups](https://github.com/HewlettPackard/oneview-sdk-java/wiki#642-getalllogicalinterconnectgroups)
        * 6.4.3 [createLogicalInterconnectGroups](https://github.com/HewlettPackard/oneview-sdk-java/wiki#643-createlogicalinterconnectgroups)
        * 6.4.4 [updateAllLogicalInterconnectGroups](https://github.com/HewlettPackard/oneview-sdk-java/wiki#644-updatealllogicalinterconnectgroups)
        * 6.4.5 [deleteAllLogicalInterconnectGroups](https://github.com/HewlettPackard/oneview-sdk-java/wiki#645-deletealllogicalinterconnectgroups)
    * 6.5 [EnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#65-enclosuregroup)
        * 6.5.1 [getEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#651-getenclosuregroup)
        * 6.5.1.1 [getEnclosureGroupById](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6511-getenclosuregroupbyid)
        * 6.5.1.2 [getEnclosureGroupByName](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6512-getenclosuregroupbyname)
        * 6.5.2 [getAllEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#652-getallenclosuregroup)
        * 6.5.3 [createEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#653-createenclosuregroup)
        * 6.5.4 [updateEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#654-updateenclosuregroup)
        * 6.5.5 [deleteEnclosureGroup](https://github.com/HewlettPackard/oneview-sdk-java/wiki#655-deleteenclosuregroup)
    * 6.6 [Enclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#66-enclosure)
        * 6.6.1 [getEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#661-getenclosure)
        * 6.6.1.1 [getEnclosureById](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6611-getenclosurebyid)
        * 6.6.1.2 [getEnclosureByName](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6612-getenclosurebyname)
        * 6.6.2 [getAllEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#662-getallenclosure)
        * 6.6.3 [createEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#663-createenclosure)
        * 6.6.4 [updateEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#664-updateenclosure)
        * 6.6.5 [deleteEnclosure](https://github.com/HewlettPackard/oneview-sdk-java/wiki#665-deleteenclosure)
    * 6.7 [ServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#67-serverprofile)
        * 6.7.1 [getServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#671-getserverprofile)
        * 6.7.1.1 [getServerProfileById](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6711-getserverprofilebyid)
        * 6.7.1.2 [getServerProfileByName](https://github.com/HewlettPackard/oneview-sdk-java/wiki#6712-getserverprofilebyname)
        * 6.7.2 [getAllServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#672-getallserverprofile)
        * 6.7.3 [createServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#673-createserverprofile)
        * 6.7.4 [updateServerProfile](https://github.com/HewlettPackard/oneview-sdk-java/wiki#674-updateserverprofile)
        * 6.7.5 [deleteServerProfile ](https://github.com/HewlettPackard/oneview-sdk-java/wiki#675-deleteserverprofile)   

## 1. Overview
HP OneView is a fresh approach to converged infrastructure management, inspired by the way you expect to work, with a single integrated view of your IT infrastructure.

##### Java SDK for HP OneView:

The Java SDK for HP OneView enables Java developers to easily build integration and scalable solutions with HP OneView. The SDK provides client APIs to consume OneView REST APIs.

This version of SDK is built against HP OneView v1.20.

##### Features:

In summary, this version of SDK covers the following three features:

##### 1.REST API:

The most commonly used REST APIs of OneView are covered in this version of SDK. Resources like Network, Network Set, Logical Interconnect Group, Enclosure Group, Enclosure, Storage System, Storage Pool, Storage Volume Template, Storage Volumes, Server Profiles, and Firmware are part of SDK. Additionally, get calls for Logical Interconnect, Uplink Sets, Interconnects, and Server Hardware are included.

##### 2.Listening on SCMB messages and metrics data:

SDK has APIs to listen on SCMB (State Change Message Bus) and MSMB (Metric Service Message Bus) messages and notify the consumers.

##### 3.Sample programs:

To get started quickly, this SDK is bundled with sample programs under maven "samples" project. Users can leverage a majority of the code in the sample programs, to start using the SDK. The SDK includes sample programs for resources like Network, Network Set, Logical Interconnect Group, Enclosure Group, Enclosure, Storage System, Storage Pool, Storage Volume Template, Storage Volumes, Server Profiles, firmware, SCMB, and MSMB modules.

##### Release Name:

SDK is packaged as maven project "oneview-sdk-java-lib" and delivered. The maven "samples" project contains SDK samples.

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
## 2. Getting Started
##### Software Requirement:

Jdk 1.7 to compile and run SDK APIs OpenSSL and Maven.

##### Steps to generate keystore and truststore:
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
4. Added Client Cert as follows:
    openssl pkcs12 -export -name myclientcert -in default-client.crt -inkey default-client.key -out myclient.p12
5. Generate Key Store for client
    keytool -importkeystore -destkeystore <<KeyStorePath>> -srckeystore <<SrcKeyStorePath .P12 file>> -srcstoretype pkcs12 -alias myclientcert 
    Example: keytool -importkeystore –destkeystore KeyStore – srckeystore myclient.p12 -srcstoretype 
</pre>

##### How to create SDK library:
<pre>
1. Download the git projects to your local development environment.
2. Setup Maven.
2. Run "mvn clean install" from the root directory. This creates SDK library as a jar file.
</pre>

##### How to run samples:
<pre>
1. Setup "samples" project as maven project. This is a sub project. It has dependency on the "oneview-sdk-java-lib" project.
2. Create truststore and keystore as mentioned above. These are currently placed in src/main/resource. But user is free to change the location.
3. Edit SampleRestParam.java file to set appliance IP and credentials.
4. Run any of the sample programs.
</pre>

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
## 3. SDK API Reference
Connecting to OneView:
The following code generates a  connection to HP OneView using SSL certificate-based authentication.
It fetches and validates the version.
It validates the user and gets the sessionId for the established session.
The sessionId fetched is then updated to the RestParam object containing other connection details and returned.

<pre>
// OneView credentials 
params = HPOneViewCredential.createCredentials();
</pre>
The RestParam Object obtained(params) can be further used while making calls to HPOneView appliance.

###  3.1 Network
The "Network.java" is a data transfer object (DTO) that contains the information used to represent a vlan in the system. It is passed to the add/update network REST api, and the add/update network through java client api.
The "NetworkClient.java" is an interface which exposes the list of java APIs for accessing Network REST Resource. The following is a list of APIs for the user.

#### 3.1.1 getNetwork
The API aids in fetching the network details for the specified network resourceId.
<pre>
public Network getNetwork(final RestParams params, final String resourceId);
                                                
where, 
params - is RestParams object containing the connection details
resourceId  - is the resourceId for Network as seen in HP OneView

returns  - networkDto, which is an object containing the Network details
</pre>
#### 3.1.2 getAllNetworks
The API aids in fetching the Network details for all the Networks found under the current HP OneView. 
<pre>
public NetworkCollection getAllNetworks(final RestParams params);

where,
params - is RestParams object containing the connection details

returns - networkCollectionDto, which is an object containing the collection of Network details
</pre>
#### 3.1.3 createNetwork
The API aids in creation of Network when provided with the Network details as Network object or JsonRequest. It can process the request asynchronously or synchronously based on flag input. 

<pre>
public TaskResourceV2 createNetwork(final RestParams params, final Network networkDto, final boolean aSync, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
networkDto - is an object containing the Network details used to create a Network
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - JsonRequest body is part of Network Object which takes in a String containing the update to be made, which is converted to Network Object using an adaptor and processed 

returns - taskResource, which returns the task status for the process
</pre>
#### 3.1.4 updateNetwork
The API takes an Network object or JsonRequest and updates the existing Network based on resource Id. It can process the request asynchronously or synchronously based on flag input. 

<pre>
public TaskResourceV2 updateNetwork(final RestParams params, final String resourceId, final Network networkDto, final boolean aSync, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
resourceId  - is the resourceId for Network as seen in HP OneView
networkDto - is an object containing the Network details used to update a Network
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - JsonRequest body is part of Network Object which takes in a String containing the update to be made, which is converted to Network Object using an adaptor and processed 

returns - taskResource, which returns the task status for the process
</pre>

#### 3.1.5 deleteNetwork
The API aids in deleting a Network for the specified Network resourceId. It can process the request asynchronously or synchronously based on flag input. 

<pre> 
public TaskResourceV2 deleteNetwork(final RestParams params, final String resourceId, final boolean aSync); 

where,
params - is RestParams object containing the connection details
resourceId  - is the resourceId for Network as seen in HP OneView
aSync - is the flag input to process request asynchronously or synchronously

returns - taskResource, which returns the task status for the process
</pre>
[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
### 3.2 NetworkSet
"NetworkSet.java" is a data transfer object (DTO) that contains the information used to represent a collection of network that represents a network set in the system. It is passed in to the add/update networkSet REST api, and the add/update networkSet through the java client api. 


#### 3.2.1 getNetworkSets
The API aids in fetching the NetworkSets details for the specified NetworkSets resourceId. 

<pre>
public NetworkSets getNetworkSets(final RestParams params, final String resourceId);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for NetworkSet as seen in HP OneView

returns - networkSetDto, which is an object containing the NetworkSet details.
</pre>

#### 3.2.2 getAllNetworkSets
The API aids in fetching the NetworkSet details for all the NetworkSets found under the current HP OneView. 

<pre>
public NetworkSetCollection getAllNetworkSets(final RestParams params);

where,
params - is RestParams object containing the connection details

returns - networkSetCollectionDto, which is an object containing a collection of NetworkSet details. 
</pre>

#### 3.2.3 createNetworkSet
The API aids in creation of NetworkSet when provided with the NetworkSet details as NetworkSet object or JsonRequest. It can process the request asynchronously or synchronously based on flag input.

<pre> 
public TaskResourceV2 createNetworkSet(final RestParams params, final NetworkSets networkSet, final boolean aSync, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
networkSet - is an object containing the NetworkSet details, used to create a NetworkSet
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - is the JsonRequest body is part of NetworkSet Object which takes in a String containing the new NetworkSet details, which is converted to NetworkSet Object using adaptor and processed. 

returns - taskResource, which returns the task status for the process
</pre>

#### 3.2.4 updateNetworkSet
The API takes in an NetworkSet object or JsonRequest and updates the existing NetworkSet based on resource Id. It can process the request asynchronously or synchronously based on flag input. 
 
<pre>
public TaskResourceV2 updateNetworkSet(final RestParams params, final String resourceId, final NetworkSets networkSetDto, final boolean aSync, final boolean useJsonRequest);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for NetworkSet as seen in HP OneView
networkSetDto - is a object containing the NetworkSet details, used to update a NetworkSet
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - the JsonRequest body is part of NetworkSet Object which takes in a String containing the update to be made, which is converted to NetworkSet Object using adaptor and processed.

returns - taskResource, which returns the task status for the process
</pre>

#### 3.2.5 deleteNetworkSet 
The API aids in deleting a NetworkSet for the specified NetworkSet resourceId. It can process the request asynchronously or synchronously based on flag input.

<pre>  
public TaskResourceV2 deleteNetworkSet(final RestParams params, final String resourceId, final boolean aSync);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for NetworkSet as seen in HP OneView
aSync - is the flag input to process request asynchronously or synchronously

returns - taskResource, which returns the task status for the process
</pre>
[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
### 3.3 LogicalInterconnectGroup
"LogicalInterconnectGroups.java" is a data transfer object (DTO) that contains the information used to represent LogicalInterconnectGroups in the system. The LogicalInterconnectGroups DTO is a generic specification of a group of uplink set. The uplink set is used to channel the data (both vlan and fiber channel network) and the type of interconnect that is used in virtual connect. It is passed to the add/update logicalInterconnectGroups REST api, and the add/update logicalInterconnectGroups through java client api.

#### 3.3.1 getLogicalInterconnectGroup
The API aids in fetching the LogicalInterconnectGroups details for the specified LogicalInterconnectGroups resourceId.

<pre>
 public LogicalInterconnectGroups getLogicalInterconnectGroup(RestParams params, String resourceId);

where,
params - is RestParams object containing the connection details
resourceId - The resourceId for LogicalInterconnectGroups as seen in HP OneView

returns - logicalInterconnectGroupsDto, which is a object containing the LogicalInterconnectGroups details
</pre>

#### 3.3.2 getAllLogicalInterconnectGroup
The API aids in fetching the LogicalInterconnects details for all the LogicalInterconnectGroups found under the current HP OneView. 

<pre>
public LogicalInterconnectGroupCollectionV2 getAllLogicalInterconnectGroups(final RestParams params);

where,
params - is RestParams object containing the connection details

returns - logicalInterconnectGroupsCollectionDto, which is a object containing a collection of LogicalInterconnectGroups details
</pre>

#### 3.3.3 createLogicalInterconnectGroup
The module aids in creation of enclosure when provided with the enclosure details as AddEnclosure object or JsonRequest. It can process the request asynchronously or synchronously based on flag input. 

<pre> 
public TaskResourceV2 createLogicalInterconnectGroup(final RestParams params, final LogicalInterconnectGroups logicalInterconnectGroupDto, final boolean aSync, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
logicalInterconnectGroupDto - is a object containing the LogicalInterconnectGroups details, used to create a LogicalInterconnectGroups
aSync - Flag input to process request asynchronously or synchronously
useJsonRequest - The JsonRequest body is part of LogicalInterconnectGroups Object which takes in a String containing the new LogicalInterconnectGroups details, which is converted to LogicalInterconnectGroups Object using adaptor and processed

returns - taskResource which returns the task status for the process
</pre>

#### 3.3.4 updateLogicalInterconnectGroup
The API takes an UplinkSet object or JsonRequest and updates the existing LogicalInterconnect based on resource Id. It can process the request asynchronously or synchronously based on flag input. 

<pre>
public TaskResourceV2 updateLogicalInterconnectGroup(final RestParams params, final String resourceId, final List<UplinkSet> uplinkSetDto, final boolean aSync, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
resourceId - The resourceId for LogicalInterconnectGroups as seen in HP OneView
uplinkSetDto - is an object containing the UplinkSet details. It is used to update a LogicalInterconnectGroups 
aSync - Flag input to process request asynchronously or synchronously
useJsonRequest - the JsonRequest body is part of LogicalInterconnectGroups object which takes in a String containing the update to be made, which is converted to LogicalInterconnectGroups object using adaptor and processed

returns - taskResource which returns the task status for the process
</pre>

#### 3.3.5 deleteLogicalInterconnectGroup
The API aids in deleting a LogicalInterconnectGroup for the specified LogicalInterconnectGroup resourceId. It can process the request asynchronously or synchronously based on flag input. 

<pre>  
public TaskResourceV2 deleteLogicalInterconnectGroup(final RestParams params, final String resourceId, final boolean aSync);

where,
params - is RestParams object containing the connection details
resourceId - The resourceId for LogicalInterconnectGroups as seen in HP OneView
aSync - Flag input to process request asynchronously or synchronously

returns - taskResource which returns the task status for the process
</pre>
[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
### 3.4 EnclosureGroup
"EnclosureGroup.java" is a data transfer object (DTO) that contains the information used to represent a enclosure group in the system. It is used to pass details about the LIG that the enclosure group uses while adding an enclosure. It is passed to the add/update enclosureGroup REST api, and the add/update enclosureGroup through java client api.

#### 3.4.1 getEnclosureGroup
The API aids in fetching the enclosure group details for the specified enclosure resourceId.

<pre>
public EnclosureGroups getEnclosureGroup(final RestParams params, final String resourceId);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for Enclosure group as seen in HP OneView

returns - enclosureGroupsDto, which is a object containing the enclosure group details
</pre>

#### 3.4.2 getAllEnclosureGroups
The API aids in fetching the Enclosure group details for all Enclosure groups registered under current HP OneView .

<pre>
public EnclosureGroupCollectionV2 getAllEnclosureGroups(final RestParams params);

where,
params - is RestParams object containing the connection details

returns - enclosureGroupsCollectionDto, which is a object containing a collection of enclosure group details
</pre>

#### 3.4.3 createEnclosureGroup
The module aids in creation of enclosure group when provided with the enclosure group details as enclosure group object or JsonRequest. 
 
<pre> 
public EnclosureGroups createEnclosureGroup(final RestParams params, final EnclosureGroups enclosureGroupsDto, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
enclosureGroupsDto - is a object containing the EnclosureGroup details, used to create a Enclosure group
useJsonRequest - the JsonRequest body is part of EnclosureGroup Object which takes in a String containing the new EnclosureGroup details, which is converted to EnclosureGroup Object using adaptor and processed

returns - enclosureGroupsDto, which is an object that contains the created enclosure group details
</pre>

#### 3.4.4 updateEnclosureGroup
The API takes in an Enclosure group object or JsonRequest and updates the existing enclosure group based on resource Id.

<pre>
public EnclosureGroups updateEnclosureGroup(final RestParams params, final String resourceId, final EnclosureGroups enclosureGroup, final boolean useJsonRequest);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for enclosure group as seen in HP OneView
enclosureGroup - is an object containing the update to be made to existing EnclosureGroup pointed to by the above mentioned resourceId
useJsonRequest - the JsonRequest body is part of EnclosureGroup Object which takes in a String containing the update to be made, which is converted to EnclosureGroup Object using adaptor and processed

returns - enclosureGroupsDto, which is a object containing the updated enclosure group details
</pre>

#### 3.4.5 deleteEnclosureGroup 
The API aids in deleting an enclosure group for the specified enclosure group resourceId. 
 
<pre>
public String deleteEnclosureGroup(final RestParams params, final String resourceId);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for enclosure group as seen in HP OneView

returns - an empty string on successful deletion or else an error message
</pre>
[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
### 3.5 Enclosure
"Enclosure.java" is a data transfer object (DTO) that contains the information used to represent an enclosure in the system. It is passed in to the add/update enclosure REST api, and the add/update enclosure through java client api. 

#### 3.5.1 getEnclosure
The API aids in fetching the enclosure details for the specified enclosure resourceId.

<pre>
public Enclosures getEnclosure(final RestParams params, final String resourceId);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for Enclosure as seen in HP OneView

returns - enclosuresDto, which is an object containing the enclosure details 
</pre>
#### 3.5.2 getAllEnclosures
The API aids in fetching the Enclosure details for all Enclosure registered under current HP OneView .

<pre>
public EnclosureCollectionV2 getAllEnclosures(final RestParams params);

where,
params - is RestParams object containing the connection details

returns - enclosureCollectionDto, which is a object containing the collection of enclosure. 
</pre>
#### 3.5.3 createEnclosure
The module aids in creation of enclosure when provided with the enclosure details as AddEnclosure object or JsonRequest. It can process the request asynchronously or synchronously based on flag input. 

<pre> 
public TaskResourceV2 createEnclosure(final RestParams params, final AddEnclosureV2 addEnclosureDto, final boolean aSync, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
addEnclosureDto - the connection details to fetch enclosure
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - the JsonRequest body is part of AddEnclosure Object which takes in a String containing the new Enclosure details, which is converted to AddEnclosure Object using adaptor and processed

returns - taskResource, which returns the task status for the process
</pre>
#### 3.5.4 updateEnclosure
The API takes an Enclosure object or JsonRequest and updates the existing enclosure based on resource Id. It can process the request asynchronously or synchronously based on flag input. 

<pre>
public TaskResourceV2 updateEnclosure(final RestParams params, final String resourceId, final Enclosures enclosureDto, final boolean aSync, final boolean useJsonRequest); 

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for enclosure as seen in HP OneView
enclosureDto - is an object that contains the update to be made to existing Enclosure pointed to by the above mentioned resourceId 
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - the JsonRequest body is part of Enclosure object which takes in a String containing the update to be made, which is converted to Enclosure object using adaptor and processed

returns - taskResource, which returns the task status for the process
</pre>
#### 3.5.5 deleteEnclosure 
The API aids in deleting a enclosure for the specified enclosure resourceId. It can process the request asynchronously or synchronously based on flag input. 

<pre>  
public TaskResourceV2 deleteEnclosure(final RestParams params, final String resourceId, final boolean aSync);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for enclosure as seen in HP OneView
aSync - is the flag input to process request asynchronously or synchronously

returns - taskResource, which returns the task status for the process
</pre>
[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
### 3.6 ServerProfile
"ServerProfile.java" is a data transfer object (DTO) that contains the information used to represent a server profile in the system. The server profile DTO specifies the connections, the bios setting, the storage details, and firmware details to the server hardware. It is also used in creation of templates which are to be applied to servers. It is passed in to the add/update server profile REST api, and the add/update server profile through java client api. 

#### 3.6.1 getServerProfile
The API aids in fetching the ServerProfile details for the specified ServerProfile resourceId. 

<pre>
public ServerProfile getServerProfile(final RestParams params, final String resourceId);

where,
params - is RestParams object containing the connection details

returns - serverProfileDto, which is an object containing the ServerProfile details
</pre>
#### 3.6.2 getAllServerProfile
The API aids in fetching the ServerProfileCollection details for all the ServerProfileCollection found under the current HP OneView. 

<pre>
public ServerProfileCollection getAllServerProfile(final RestParams params);

where,
params - is RestParams object containing the connection details

returns - serverProfileCollectionDto, which is a object containing a collection of ServerProfile details
</pre>
#### 3.6.3 createServerProfile
The API aids in creation of ServerProfile when provided with the ServerProfile details such as ServerProfile object or JsonRequest. It can process the request asynchronously or synchronously based on flag input. 

<pre>
public TaskResourceV2 createServerProfile(final RestParams params, final ServerProfile serverProfileDto, final boolean aSync, final boolean useJsonRequest);

where,
params - is RestParams object containing the connection details
serverProfileDto -  is an object containing the ServerProfile details, used to create a ServerProfile
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - the JsonRequest body is part of ServerProfile Object which takes in a String containing the new ServerProfile details which is converted to ServerProfile Object using adaptor and processed

returns - taskResource, which returns the task status for the process
</pre>
#### 3.6.4 updateServerProfile
The API takes in an ServerProfile object or JsonRequest and updates the existing ServerProfile based on resource Id. It can process the request asynchronously or synchronously based on flag input. 

<pre>
public TaskResourceV2 updateServerProfile(final RestParams params, final String resourceId, final ServerProfile serverProfileDto, final boolean aSync, final boolean useJsonRequest);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for ServerProfile as seen in HP OneView
serverProfileDto -  is an object containing the ServerProfile details, used to create a ServerProfile
aSync - is the flag input to process request asynchronously or synchronously
useJsonRequest - the JsonRequest body is part of ServerProfile Object which takes in a String containing the update to be made, which is converted to ServerProfile Object using adaptor and processed

returns - taskResource, which returns the task status for the process
</pre>
#### 3.6.5 deleteServerProfile
The API aids in deleting a ServerProfile for the specified ServerProfile resourceId. It can process the request asynchronously or synchronously based on flag input. 

<pre>
public TaskResourceV2 deleteServerProfile(final RestParams params, final String resourceId, final boolean aSync);

where,
params - is RestParams object containing the connection details
resourceId - is the resourceId for ServerProfile as seen in HP OneView
aSync - is the flag input to process request asynchronously or synchronously

returns - taskResource, which returns the task status for the process
</pre>
[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents) 
          
## 4. Listening on messages
OneView SDK has APIs that listen to the SCMB (State Change Message Bus) and MSMB (Metric Streaming Message Bus) messages and notify the consumers.
<BR><BR>
Using HP OneView REST APIs, you can obtain certificates to access these two message buses.
Before you can set up subscription to the messages, you must create and download an AMQP (Advanced Message Queuing Protocol ) client certificate from the appliance using REST APIs. 
After that you can connect to the message bus using an AMQP client configured for certificate-based authentication and the TLS 1.2 protocol. After connecting to the message bus, you should set up a queue with the queue name empty, and the AMQP generates a unique queue name. Use this queue name to bind your client to exchanges and receive messages.
<BR><BR>
HP OneView supports asynchronous messaging to notify subscribers of the changes to the managed resources - both logical and physical – and the changes to metrics on managed resources. 
For example, you can program applications to receive notifications when new server hardware is added to the managed environment or when the health status of physical resources changes. You can stream power, thermal, and CPU metrics for managed resources. 

### 4.1 State change message bus (SCMB)

ScmbConnection Manager is a connection object which maintains connection, state, and channel.
<pre>
startScmb 
                input param: RestParam
                creates an SCMB connection by fetching the rabbitMQ certificate given the hostname removeScmbConnection
                input param: RestParams
                close and remove connection data
processConsumer
                input param: RestParams 
                                                                RoutingKey as string value specifying the type of alert to capture example "scmb.alerts.#"
                                                                ScmbMessageExecutionQueue
                creates an scmb process thread that contains the ScmbMessageExecutionQueue, connection details. 
                The ScmbMessageExecutionQueue has a ScmbAlertsHandler which passes messages to the respective listener. 
                The interface of Listener is in SDK, the implementation to listener is based on user needs.
stopScmb
                input param: RestParams
                interrupt to stop queue. call to removeScmbConnection to close and remove connection data.
</pre>

### 4.2 Metric streaming message bus (MSMB)
MsmbConnection Manager is a connection object which notifies the user about the metrics of the managed resources.
<pre>
startMsmb 
                input param: RestParam
                creates the MSMB connection by fetching the rabbitMQ certificate given the hostname removeMsmbConnection
                input param: RestParams
                close and remove connection data
processConsumer
                input param: RestParams 
                                                                RoutingKey as string value specifying the type of alert to capture example "msmb.alerts.#"
                                                                MsmbMessageExecutionQueue
                creates an msmb process thread that contains the MsmbMessageExecutionQueue, connection details. 
                The MsmbMessageExecutionQueue has the MsmbAlertsHandler which passes messages to the respective listener. 
                The interface of Listener is in SDK, the implementation to listener is based on user needs.
stopMsmb
                input param: RestParams
                interrupt to stop queue. call to removeMsmbConnection to close and remove connection data.
</pre>

## 5. Exceptions and Logging
### 5.1 Exceptions
There are some exceptions that are defined in OneView SDK. These exceptions help us understand why the code fails. And whether the failure is due to the data provided.<BR>
For example, a SDKFileNotFoundException exception is received if input file is required and if this specified file is not provided.<BR>
The exceptions defined in SDK are as follows:
<BR>
* SDKApiVersionMismatchException
* SDKApplianceNotReachableException
* SDKBadRequestException
* SDKCertificateException
* SDKConflictDueToStateException
* SDKDuplicateResourceException
* SDKException
* SDKFileNotFoundException
* SDKForbiddenException
* SDKInternalException
* SDKInternalServerErrorException
* SDKInvalidArgumentException
* SDKMsmbConnectionNotFoundException
* SDKNoResponseException
* SDKNoSuchUrlException
* SDKPreconditionFailedException
* SDKResourceNotFoundException
* SdkRuntimeException
* SDKScmbConnectionNotFoundException
* SDKServiceUnavailableException
* SDKSocketException
* SDKSSLHandshakeException
* SDKTasksException
* SDKUnauthorizedException
* SDKUnsupportedMediaTypeException

### 5.2 Logging
Logging is the process of writing log messages during the execution of a program to a central place. This logging allows you to report and persist error and warning messages and info messages (e.g., runtime statistics) so that the messages can later be retrieved and analyzed.

## 6. Samples
### 6.1 Common APIs and Objects
#### 6.1.1 RestParams
RestParams object holds appliance credential properties. This object needs to be populated before making any SDK API calls.
Below sample line of code creates and returns the RestParams object.
<pre>                                                                
params = HPOneViewCredential.createCredentials();
</pre>                                                                
You can see this line of code before invoking any SDK APIs.

### 6.2 Network
NetworkClientSample is a sample program to consume ethernet networks resource of HP OneView.
It invokes APIs of NetworkClient which is in sdk library to perform GET/PUT/POST/DELETE operations on ethernet networks resource.
#### 6.2.1 getNetwork
User can get the Network DTO by using resourceId or name.
##### 6.2.1.1 getNetworkById
<pre>
networkDto = networkClient.getNetwork(params, resourceId);

where,
resourceId - is the network resource id
</pre>

##### 6.2.1.2 getNetworkByName
<pre>
networkDto = networkClient.getNetworkByName(params, resourceName);

where,
resourceName - is the network name
</pre>

#### 6.2.2 getAllNetwork
<pre>
networkCollectionDto = networkClient.getAllNetworks(params);

where,
networkCollectionDto - is the list of network DTO
</pre>

#### 6.2.3 createNetwork

OneView credentials:
<pre>
params = HPOneViewCredential.createCredentials();
</pre> 
Create network request body:
<pre>
final Network networkDto = buildNetworkDto();
</pre> 
Then make sdk service call to get resource aSync parameter. Sync vs async useJsonRequest parameter indicates whether json input request is present or not.
<pre>
taskResourceV2 = networkClient.createNetwork(params, networkDto, false, false);

where,
taskResourceV2 - is the task resource object. Most of the POST, PUT, and DEL API returns taskResource to user.
NetworkDto - is the network DTO
params - is the Connection Object
resourceId - is the network resource ID
</pre>

#### 6.2.4 updateNetwork
Before updating, get the network resource that you are planning to update by using:
<pre>
networkDto = networkClient.getNetworkByName(params, resourceName);
</pre>
then make some changes to DTO

Example:
<pre>
networkDto.setName(resourceName + "_updated");
</pre>
then invoke updateNetwork API by calling:
<pre>
taskResourceV2 = networkClient.updateNetwork(params, resourceId, networkDto, false, false);
</pre>                                                                
Most asynchronous methods return task resource object to the user. More details about task resource can be
found in the HP OneView online documentation.
SDK will monitor the task resource to check whether update task is completed or not.
User then can make GET call to retrieve the updated Network resource.

#### 6.2.5 deleteNetwork
<pre>
taskResourceV2 = networkClient.deleteNetwork(params, resourceId, false);

where,
resourceId - is the network resource ID
</pre>

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)

### 6.3 NetworkSet
NetworkSetClientSample is a sample program to consume a consolidated set of ethernet network resource of HP OneView. It invokes APIs of NetworkSetClient which is in sdk library to perform GET/PUT/POST/DELETE operations network set resource.

#### 6.3.1 getNetworkSet
User can get the NetworkSet DTO by using resourceId or name.
##### 6.3.1.1 getNetworkSetByID
<pre>
networkSetDto = networkSetClient.getNetworkSets(params, resourceId);

where,
resourceId - is the network resource id
</pre>
##### 6.3.1.2 getNetworkSetByName
<pre>
networkSetDto = networkSetClient.getNetworkSetsByName(params, resourceName);

where,
resourceName - is the network name
</pre>

#### 6.3.2 getAllNetworkSet
<pre>
networkSetCollectionDto = networkSetClient.getAllNetworkSets(params);

where,
networkSetCollectionDto - is list of Network Set DTO
</pre>

#### 6.3.3 createNetworkSet
Create network set request body: 
<pre>
final NetworkSets networkSetDto = resourceDtoUtils.buildNetworkSetDto(params, resourceName, networkNames); 
</pre>
Then make sdk service call to get resource aSync parameter, sync vs async useJsonRequest parameter indicates whether json input request is present or not.
<pre>
taskResourceV2 = networkSetClient.createNetworkSet(params, networkSetDto, false, false); 

where, 
taskResourceV2 - is TaskResource object. Most of the POST, PUT, and DEL API return TASKResource to user.
networkSetDto - is the Network Set DTO
params - is Connection Object
resourceId - is Network Set resource ID
</pre>

#### 6.3.4 updateNetworkSet
Before updating, get the Network Set resource that you are planning to update by using
<pre>
networkSetDto = networkSetClient.getNetworkSetsByName(params, resourceName);
</pre>
then make some changes to DTO
Example:
<pre>
networkSetDto.setName(resourceName + "_updated");
</pre>
then invoke updateNetworkSet API by calling:
<pre>
taskResourceV2 = networkSetClient.updateNetworkSet(params, resourceId, networkSetDto, false, false);
</pre>                                                                
Most asynchronous methods return task resource object to user. More details about task resource can be
found the HP OneView online documentation.
SDK will monitor the task resource to check whether update task is completed or not.
User then can make GET call to retrieve the updated Network resource.

#### 6.3.5 deleteNetworkSet
<pre>
taskResourceV2 = networkSetClient.deleteNetworkSet(params, resourceId, false);

where,
resourceId - is the network resource id
</pre>

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)

### 6.4 LogicalInterconnectGroup
LogicalInterconnectGroupClientSample is a sample program, acts as a recipe for representing the available networks, uplink sets, stacking links, and interconnect settings for a set of physical interconnects in a single enclosure of HP OneView to a logical interconnect group. It invokes APIs of LogicalInterconnectGroupClient which is in sdk library to perform GET/PUT/POST/DELETE operations on logical interconnect group resource.

#### 6.4.1 getLogicalInterconnectGroup
#### 6.4.1.1 getLogicalInterconnectGroupById
<pre>
logicalInterconnectGroupDto = logicalInterconnectGroupClient.getLogicalInterconnectGroup(params, resourceId);
</pre>

#### 6.4.1.2 getLogicalInterconnectGroupByName
<pre>
logicalInterconnectGroupDto = logicalInterconnectGroupClient.getLogicalInterconnectGroupByName(params, resourceName);
</pre>

#### 6.4.2 getAllLogicalInterconnectGroups
<pre>
logicalInterconnectGroupCollectionDto = logicalInterconnectGroupClient.getAllLogicalInterconnectGroups(params);
</pre>

#### 6.4.3 createLogicalInterconnectGroups
<pre>
// create logicalInterconnectGroup request body 
final LogicalInterconnectGroups logicalInterconnectGroupDto = buildTestLogicalInterconnectGroup(); 
/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
taskResourceV2 = logicalInterconnectGroupClient.createLogicalInterconnectGroup(params, logicalInterconnectGroupDto, false, false); 

</pre>

#### 6.4.4 updateAllLogicalInterconnectGroups
<pre>
// get resource Id using resource name 
logicalInterconnectGroups = logicalInterconnectGroupClient.getLogicalInterconnectGroupByName(params, resourceName); 
// create uplinksetDto request body 
final List<UplinkSet> uplinkSetDto = buildUplinkSetGroupDto(); 
/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
taskResourceV2 = logicalInterconnectGroupClient.updateLogicalInterconnectGroup(params, resourceId, uplinkSetDto, false, false); 

</pre>
#### 6.4.5 deleteAllLogicalInterconnectGroups
<pre>
taskResourceV2 = logicalInterconnectGroupClient.deleteLogicalInterconnectGroup(params, resourceId, false);
</pre>

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)

### 6.5 EnclosureGroup
EnclosureGroupClientSample is a sample program enables/consume to set a common configuration across the enclosure resources of HP OneView. It invokes APIs of EnclosureGroupClient which is in sdk library to perform GET/PUT/POST/DELETE operations on enclosure group resource.

#### 6.5.1 getEnclosureGroup

#### 6.5.1.1 getEnclosureGroupById
<pre>
enclosureGroupDto = enclosureGroupClient.getEnclosureGroup(params, resourceId);
</pre>
#### 6.5.1.2 getEnclosureGroupByName
<pre>
enclosureGroupDto = enclosureGroupClient.getEnclosureGroupByName(params, resourceName);
</pre>
#### 6.5.2 getAllEnclosureGroup
<pre>
enclosureGroupCollectionDto = enclosureGroupClient.getAllEnclosureGroups(params);
</pre>
#### 6.5.3 createEnclosureGroup
<pre>
// OneView credentials 
params = HPOneViewCredential.createCredentials(); 

// create enclosure group request body 
final EnclosureGroups enclosureGroupDto = buildTestEnclosureGroupDto(); 
/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
enclosureGroupReturnDto = enclosureGroupClient.createEnclosureGroup(params, enclosureGroupDto, false); 

</pre>
#### 6.5.4 updateEnclosureGroup
<pre>
// OneView credentials 
params = HPOneViewCredential.createCredentials(); 
 
// fetch resource Id using resource name 
enclosureGroupDto = enclosureGroupClient.getEnclosureGroupByName(params, resourceName); 
/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
enclosureGroupReturnDto = enclosureGroupClient.updateEnclosureGroup(params, resourceId, enclosureGroupDto, false); 

</pre>
#### 6.5.5 deleteEnclosureGroup
<pre>
deleteMsg = enclosureGroupClient.deleteEnclosureGroup(params, resourceId);
</pre>

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)

### 6.6 Enclosure
EnclosureClientSample is a sample program to consume the REST API of c7000 enclosure managed by HP OneView. It invokes APIs of EnclosureClient which is in sdk library to perform GET/PUT/POST/DELETE operations on the enclosure resource.

#### 6.6.1 getEnclosure
#### 6.6.1.1 getEnclosureById
<pre>
enclosureDto = enclosureClient.getEnclosure(params, resourceId);
</pre>

#### 6.6.1.2 getEnclosureByName
<pre>
enclosureDto = enclosureClient.getEnclosureByName(params, resourceName);
</pre>

#### 6.6.2 getAllEnclosure
<pre>
enclosureCollectionDto = enclosureClient.getAllEnclosures(params);
</pre>

#### 6.6.3 createEnclosure
<pre>
// create network request body 
final AddEnclosureV2 addEnclosureDto = buildTestEnclosureDto(); 
/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
taskResourceV2 = enclosureClient.createEnclosure(params, addEnclosureDto, false, false); 

</pre>
#### 6.6.4 updateEnclosure
<pre>
// fetch resource Id using resource name 
enclosureDto = enclosureClient.getEnclosureByName(params, resourceName); 
enclosureDto.setName(resourceName);
/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
taskResourceV2 = enclosureClient.updateEnclosure(params, resourceId, enclosureDto, false, false); 

</pre>
#### 6.6.5 deleteEnclosure
<pre>
taskResourceV2 = enclosureClient.deleteEnclosure(params, resourceId, false);
</pre>

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)

### 6.7 ServerProfile
ServerProfileClientSample is a sample program to capture or consume the entire server configuration managed by HP OneView. It invokes APIs of ServerProfileClient which is present in the SDK library to perform the GET/PUT/POST/DELETE/COPY operations on the server profile resource.

#### 6.7.1 getServerProfile
You can get the Server Profile using the resource ID or the resource name.
#### 6.7.1.1 getServerProfileById
<pre>
serverProfileDto = serverProfileClient.getServerProfile(params, resourceId);
</pre>
#### 6.7.1.2 getServerProfileByName
<pre>
serverProfileDto = serverProfileClient.getServerProfileByName(params, templateName);
</pre>

#### 6.7.2 getAllServerProfile
<pre>
// OneView credentials 
params = HPOneViewCredential.createCredentials(); 

// then make sdk service call to get resource 
serverProfileCollectionDto = serverProfileClient.getAllServerProfile(params); 
</pre>

#### 6.7.3 createServerProfile
<pre>
// create serverProfile request body 
final ServerProfile serverProfileDto = buildTestServerProfileDto(params); 
/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
taskResourceV2 = serverProfileClient.createServerProfile(params, serverProfileDto, false, false); 
</pre>

#### 6.7.4 updateServerProfile
<pre>
// fetch resource Id using resource name 
serverProfileDto = serverProfileClient.getServerProfileByName(params, templateName); 

serverProfileDto.setName(templateName); 

/** 
* then make sdk service call to get resource aSync parameter 
* indicates sync vs async useJsonRequest parameter indicates 
* whether json input request present or not 
*/ 
taskResourceV2 = serverProfileClient.updateServerProfile(params, resourceId, serverProfileDto, false, false);
</pre>
#### 6.7.5 deleteServerProfile
<pre>
taskResourceV2 = serverProfileClient.deleteServerProfile(params, resourceId, false);
</pre>

[Back to Top](https://github.com/HewlettPackard/oneview-sdk-java/wiki#contents)
