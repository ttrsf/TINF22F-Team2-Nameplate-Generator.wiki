
## Version Control

|Version|Date|Author|Comment|
|-----|-----------|------------|---------------------|
|1.0|20.10.2023|Simon Luz|Initialize and create a first draft of the SAS|


## Table of contents
1. [Introduction](#intro)
2. [Scope](#scope)
3. [System Overview](#so)
    - 3.1 [System Environment](#sye)
    - 3.2 [Software Environment](#soe)
    - 3.3 [Quality Attributes](#qa)
        * 3.3.1 [Maintainability](#ma)
        * 3.3.2 [Performance](#pe)
        * 3.3.3 [Compatibility](#co)
        * 3.3.4 [Reliability](#re)
4. [Architecture](#ar)
    - 4.1 [Architectural Concept](#arc)
    - 4.2 [Architectural Model](#am)
5. [System design](#sd)
6. [Product Perspective](#pp)
    - 6.1 [User Interfaces](#ui)
    - 6.2 [Hardware Interface](#hi)
    - 6.3 [Software Interfaces](#si)
    - 6.4 [Communication Interface](#ci)
7. [Subsystem specification](#ss)
    - 7.1 [MOD01 Web interface](#71-mod01-web-interface-)
    - 7.2 [MOD02 Data Acquisition](#72-mod02-data-acquisition-)
    - 7.3 [MOD03 Nameplate generation](#73-mod03-nameplate-generation-)
8. [Technical Concept](#tc)
    - 8.1 [Single-page application](#spa)
    - 8.2 [Component-based development](#cbd)
    - 8.3 [Deployment](#d)
    - 8.4 [Data validation](#dv)
    - 8.5 [Exception handling](#eh)
9. [References](#ref)

## 1 Introduction <a name="intro"></a>

The purpose of this document is to provide a detailed description of the software architecture for the digital nameplate generator by focusing on four key quality attributes: Maintainability, performance, compatibility and reliability. These attributes were selected from the ISO/IEC 25010 quality model based on their importance in the design and development of the application

## 2 Scope <a name="scope"></a>

The digital nameplate generator creates nameplates for assets managed in an Asset Administration Shell, also known as “AAS”. Assets eligible for a nameplate, contain a section of data that describes the most important aspects of the asset including but not limited to information about the manufacturer, serial number, year of production and product markings. An AAS Server can be accessed via a REST-API to obtain the stored data.\
A application shall be created that can generate a digital nameplate according to the DIN standard . The user shall provide the AAS data directly or as a reference to an AAS Server. The application shall be able to fetch AAS data from given reference

## 3 System Overview <a name="so"></a>

## 3.1 System Environment <a name="sye"></a>

The application shall be implemented as server application. Services are Provided over Hypertext Transfer Protocol (Secure) (HTTPS). Therefore the application server shall be reacheble from the internet. A connection to an AAS Server is also needed, as a refernece to AAS Data can be provided, wich shall be fetched via the REST-API provided by a separate AAS-Server.

## 3.2 Software Environment <a name="soe"></a>

The application shall be developed with the programming Language JAVA and the framework SRPING BOOT.\
JAVA is a programming Language developed primaraly by Oracle. It follows the write once, run everywhere principle, therefore needing an execution environment, called Java Virtual Machine (JVM). JVMs are available from multiple vendors, both paid and open source versions.[3]\
SPRING BOOT is a open source framwork for JAVA, maintained by VMware Tanzu. It consists of multiple Modules, providing specific features most common used in JAVA applications, for Example Dependency Injection. SPRING BOOT is tailored on building server applications providing services with a HTTPS interface.[4]

## 3.3 Quality Attributes <a name="qa"></a>

![image](https://user-images.githubusercontent.com/96543571/200065988-093f5547-bb61-4ef3-bbbe-8630680f0a55.png)

*Figure 3.1 Software Product Quality Model*


## 3.3.1 Maintainability <a name="ma"></a>

This attribute describes how efficiently the software can be modified for its improvement or adaptation.

**Modularity**: How well the system is broken into discrete compartments to reduce complexity and ensure minimal impacts on other components, when changing one. This aspect can be facilitated by disintegrating the main objective into smaller subgoals, thus separating the system into subsystems.

**Modifiability**: Describes the degree to which a product or system can be effectively and efficiently modified without causing defects or decreasing the product quality. By creating modules, the code for the subsystems shall be a separate entity. Additionally, the code shall be divided into multiple classes hence changing one class shall have a minimal effect on other classes.

**Testability**: Describes how well test criteria can be established and applied to determine whether they were met.

## 3.3.2 Performance <a name="pe"></a>

Moving on to the next characteristic which represents the product’s performance relative to the amount of resources applied under predefined conditions.

**Time behaviour**: The latency, meaning the time spent responding to an event, for instance the average resonse time that should be well below seven seconds.

## 3.3.3 Compatibility <a name="co"></a>

The quality goal compatibility describes the degree to which the system can exchange information with the AAS-Server and the interaction with different execution environments and hardware. Meaning the applications interface should be usable from a mutlitue of clients .

**Interoperability**: Defines the degree of two or more systems exchanging information and using said information, e.g. generating nameplates and QR-codes based on the asset data acquired through the REST-API from the AAS-server.

## 3.3.4 Reliability <a name="re"></a>
 
Moreover, the criterion reliability defines the ability of the system to continue operating under predefined conditions for a specified period of time.

**Maturity**: It describes how well the software meets standards and requirements during regular operation.

**Availability**: This characteristic outlines whether the user can access the application that should be available at any given time.

## 4 Architecture <a name="ar"></a>

## 4.1 Architectural Concept <a name="arc"></a>

```mermaid
graph LR
	subgraph external server
	aas[AAS-Sever]
	end
	subgraph server
	app[Application]
	end
	subgraph client pc
	cli[Client]
	end
app --HTTPS--> aas
cli --HTTPS--> app
```

*Figure 4.1: Client Model Deployment Diagram*

The main objective of this project is a server application, serving a nameplate generator with a REST API. The application will be build with JAVA and SPRING BOOT. The client shall access the REST API over HTTPS. Asset data will be provided by the user with the request to the API in JavaScript Object Notation (JSON) or as URL as referece to AAS data.

## 4.2 Architectural Model <a name="am"></a>

```mermaid
flowchart LR
subgraph data layer
		fetch[AAS requests]
		end
subgraph business layer
		control[controller]
		validator[input validation]
		qr[qr code generation]
		generator[nameplate generation]
		end
subgraph presentation layer
	  api[REST api]
	  end
```

*Figure 4.2:  Layered Architecture Diagram*

The layered architecture diagram illustrates the logical architecture which describe the technical processes based on the system objectives and the user’s requirements. The presentation layer is responsible for any interaction between the user and the software. It provides the REST API to provide access to the application and it's functionality. The business layer contains objects that execute the business processes. It is the result of the project’s objectives. To get the information needed by the business layer, the persistence layer contains the AAS-Server requests to fetch the needed AAS Data from an external AAS Server.

## 5 System design <a name="sd"></a>

The following model 5.1 illustrates the technical architecture which outlines the implementation of the logical architecture. It provides a reference model for the implementation of the system in terms of components, classes and data storage. The figure is a class diagram of the system design. The diagram depicts the classes the system shall contain as well as their connections to each other. Components that only serve a design function are omitted from this diagram to not clutter it. Below the figure, a table containing the class name, a short description of its function is provided to further explain the diagram.

![image](https://user-images.githubusercontent.com/96543571/200066175-f46ee8fe-ff03-4f6c-9bd3-157c5dcb7db9.png)

*Figure 5.1: UI class diagram*

|Class name|Description|Covered Requirements and Use Cases|
|-----|--------------------|------------------------|---------------------|
|App|The Root of the frontend. It shall contain all further elements of the frontend. Additionally, it shall contain the current state of the application|DNG.USER.001 User-friendly|


## 6 Product Perspective <a name="pp"></a>

## 6.1 User Interface <a name="ui"></a>

A REST interface providing controll over the application shall be provided. It shall be consistent in naming and parameters, making it mor usable. Needed Data shall be provided as input when needed. Output shall be in a common format. The interface shall follow the REST API spec and shall be describable as openAPI spec.

## 6.2 Hardware Interface <a name="hi"></a>

Since the application is accessible the internet, it requires the aptitude to connect to it. 

## 6.3 Software Interface <a name="si"></a>

The inftercase shall use SPRING BOOT as framwork. For additional functionality, libraries from the SPRING project shall be preferred. 

## 6.4 Communication Interface <a name="ci"></a>

The communication architecture abides the client-server model thus employing a REST-compliant web service. The system shall use the HTTP(S) for communication over the internet.

## 7 Subsystem specification <a name="ss"></a>

## 7.1 MOD01 REST api <a name="MOD01"></a>

|Subsystem specification ID|MOD01|
|-------------|--------------------|
|System requirements covered|<p>DNG.GUI.001</p> <p>DNG.GUI.002</p> <p>DNG.GUI.003 </p> <p>DNG.USER.001</p> <p>DNG.GUI.004 </p> <p>DNG.GUI.007</p>|
|Service|<p>The web interface contains the dark and light mode button that enables the user to toggle between a dark and light color theme. A back button which the user can use to navigate to the previous view. Additionally, it contains a home and an about button. Thus, the user can directly be forwarded to the start page and about page.</p><p>Further Buttons and input fields allow the user to interact with the page according to the current state of the page</p>|
|Interfaces|UI, hardware, software, communication|
|External data|none|
|Module documentation|[MOD01 Web Interface](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/wiki/MOD01-Web-Interface)|

## 7.2 MOD02 Data Acquisition <a name="MOD02"></a>

|Subsystem specification ID|MOD02|
|-------------|--------------------|
|System requirements covered|<p>DNG.GUI.003</p> <p>DNG.GUI.005</p> <p>DNG.REL.001</p> <p>DNG.PERF.001</p>|
|Service|The application must request all asset data form an AAS-Server using its REST-API interface. The different datasets needed for the website to work are implemented in this module. On request the server sends more data than necessary to generate a digital nameplate. Therefore, the raw data from the server must be filtered and checked for completeness and errors to allow further processing in the generation of the nameplate and display of the data.|
|Interfaces|UI, hardware, software|
|External data|<p>Asset list</p> <p>Asset data</p>|
|Module documentation|[MOD02 Data Acquisition](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/wiki/MOD02-Data-Acquisition)|

## 7.3 MOD03 Nameplate generation <a name="MOD03"></a>

|Subsystem specification ID|MOD03|
|-------------|--------------------|
|System requirements covered|<p>DNG.GUI.005</p> <p>DNG.GUI.006</p>|
|Service|It generates a nameplate corresponding to the DIN standard . It contains general Information, warning signs, certificates and a QR-code.|
|Interfaces|UI, hardware|
|External data|Asset data|
|Module documentation|[MOD03 Nameplate Generation](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/wiki/MOD03-Nameplate-Generation)|

## 8 Technical Concept <a name="tc"></a>

## 8.1 REST  api<a name="spa"></a>

The application shall provide a REST api. The endpoints of the api shall be stateless. With the same input, they shall provide the same output, independent of the application state.

## 8.2 modularization <a name="cbd"></a>

SPRING BOOT allows an application to be divided in multiple Modules. This shall be used to divide the application in independent modules with a specific use. The modules shall be loosely coupled, allowing replacement with out changes to other modules.
 
## 8.3 Deployment <a name="d"></a>

The compiled project shall be hosted on a http(s) server, it does not require an extraordinary infrastructure except providing a Java Runtime Environment.

## 8.4 Data validation <a name="dv"></a>

The data is refined by structuring and filtering it. If a nameplate is generated while information is missing the user is notified about an incomplete nameplate.

## 8.5 Exception handling <a name="eh"></a>

To prevent errors by user input, user input is validated before it is processed. If an error occurs i.e., because the AAS-Server does not respond or the requested data contains errors, the user will be notified about the problem

## 9 References <a name="ref"></a>

[1] 	ISO25000, „ISO/IEC 25010,“ [Online]. Available: https://iso25000.com/index.php/en/iso-25000-standards/iso-25010. [ Accessed on 01.10.2022].\
[2] 	DIN, „DIN VDE V 0170-100 VDE V 0170-100:2021-02 Digitales Typenschild - Teil 100: Digitale Produktkennzeichnung,“ 02. 2021. [Online]. Available: https://www.vde-verlag.de/normen/0100615/din-vde-v-0170-100-vde-v-0170-100-2021-02.html. [ Accessed on 01.10.2022].\
[3] 	geeksforgeeks, „Introduction to Java,“ [Online]. Available: https://www.geeksforgeeks.org/introduction-to-java/. [Accessed on  20.010.2023].
[4] spring, „Overview of Spring Framework,“ [Online]. Available: https://docs.spring.io/spring-framework/docs/5.0.0.RC2/spring-framework-reference/overview.html. [Accessed on  20.010.2023].
