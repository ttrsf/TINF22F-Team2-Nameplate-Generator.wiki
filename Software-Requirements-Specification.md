## Version Control

|Version|Date|Author|Comment|
|-----|-----------|------------|---------------------|
|1.0|13.10.2023|Tristan Kopp |first version|


## Table of contents
1. [Introduction](#intro)
2. [Scope](#scope)
3. [Overall Description](#od)
    - 3.1 [Product Perspective](#pp)
        * 3.1.1 [User Interfaces](#ui)
        * 3.1.2 [Hardware Interfaces](#hi)
        * 3.1.3 [Software Interfaces](#si)
        * 3.1.4 [Communication Interfaces](#314-communication-interface-)
4. [Use Cases](#uc)
    - 4.1 [UC01 Select a Server](#41-uc01-select-a-server-)
    - 4.2 [UC02 Browse the Server](#42-uc02-browse-the-server-)
    - 4.3 [UC03 Select and view an asset](#43-uc03-select-and-view-an-asset-)
    - 4.4 [UC04 Download in SVG format](#44-uc04-download-in-svg-format-)
    - 4.5 [UC05 Download in PNG format](#45-uc05-download-in-png-format-)
5. [System Requirements](#sr)
    - 5.1 [Functional Requirements](#fr)
        * 5.1.1 [FR.001 Application type](#REQ1)
        * 5.1.2 [FR.002 Widely adapted format for application interface](#REQ2)
        * 5.1.3 [FR.003 Data for nameplate generaton](#REQ3)
        * 5.1.4 [FR.004 QR-code generator](#REQ4)
        * 5.1.5 [FR.005 Nameplate generator](#REQ5)
        * 5.1.6 [FR.006 Error handling](#REQ6)
    - 5.2 [Non-functional Requirements](#nfr)
        * 5.2.1 [DNG.USER.001 User-friendly](#521-dnguser001-user-friendly-)
        * 5.2.2 [DNG.PERF.001 Performance](#522-dngperf001-performance-)
        * 5.2.3 [DNG.REL.001 Reliability](#523-dngrel001-reliability-)
        * 5.2.4 [DNG.REL.001 Maintainability](#524-dngmain001-maintainability-)
        * 5.2.5 [DNG.LIC.001 License](#525-dngmain001-license-)
6. [UI sketches](#uis)
7. [Prototype](#prot)
8. [Bug fixes](#bf)

## 1 Introduction <a name="intro"></a>

The objective of this document is to provide a detailed overview of the product by outlining guidelines and specifications. Thus, setting the foundation of the project and creating an agreement for all the stakeholders involved. Furthermore, it should operate as a bridge between product management development. Therefore, helping the technical team to design and develop the software. 

## 2 Scope <a name="scope"></a>

The main objective of this project is to create a nameplate generator for an Asset Administration Shell, also known as “AAS”. Furthermore, a user-friendly front-end application shall be designed and implemented utilizing React. This includes a home page where the user can enter a server address. After selecting the server, the user shall be directed to a user interface (UI) listing all the components available on the server. Additionally, the interface shall display the data regarding the asset chosen by the user in an organized and clear structure. Both search functions contain autocomplete. The interface allows the communication between any AAS server through REST-API as well as the ability to generate QR codes according to the DIN standard. Additionally, there shall be an option to download the data in SVG or PNG format. The application shall be tested to ensure compatibility with a diverse AAS server infrastructure.
The purpose of creating digital nameplates is to make nameplates environment-friendly due to a paper free solution. Moreover, it provides access to customers everywhere since it is not physically bound to a specific place. Not to mention the virtually unlimited space that can be used to display the information in more detail in reference to multiple assets. Furthermore, the information is dynamic. Thus, it can easily be changed and modified if necessary. 
The nameplate generator is for customers that not only want to generate and print the type plates but also use it as a modern solution to provide a better service for their company as well as their own customers. It guarantees a simpler information collection process as well as unlimited access from any place. 

## 3 Overall Description <a name="od"></a>

## 3.1 Product Perspective <a name="pp"></a>

As visible in figure 2.1, the front-end application is a React based project built using HyperText Markup Language (HTML), JavaScript (JS) and Cascading Style Sheets (CSS). It shall be deployed on a server and accessed through the internet with a web browser. 
The product relies on the AAS, which provides the information about the assets the product is going to display and utilize. This is accomplished with requests using the REST-API. 
The user’s web browser acts as the execution environment loading the application through Hypertext Transfer Protocol (Secure), also known as HTTP(S), as well as acquiring the data through REST-API from the AAS-Server.

![image](https://user-images.githubusercontent.com/96543571/200067955-e98e19cf-fb89-4739-b3d5-405ca32a5257.png)

*Figure 2.1:  Client Model Deployment Diagram*


## 3.1.1 User Interfaces <a name="ui"></a>

A graphical user interface (GUI) consisting of a home, table and detail page need to be designed and created. It shall be coherent, e.g., using terminology effortlessly understood by the intended users or rather the target group as well as consisting of a dynamic design meaning it shall adapt to different screen sizes, e.g. smart phone and laptop. Users shall be able to search for a server or a certain product in 30 sec-onds. The user shall easily recognize sections of the GUI with the assistance of vis-ual cues such as arrows, bold fonts and highlighting.
The interface has to be consistent, e.g., the buttons and formulations have to be the same throughout the pages. Additionally, the interface shall be compatible to multiple browsers, e.g., Chrome, Firefox and Edge.

## 3.1.2 Hardware Interface <a name="hi"></a>

Since the application runs using the internet, it requires the aptitude to connect to it. Additionally, it shall support most devices by running on smart phone as well as computers. 

## 3.1.3 Software Interfaces <a name="si"></a>

The system shall use React v18.2.0 and request the data using HTML5 fetch API. The single page front-end application shall be built using HTML, JS and CSS. Source and destination format of data include JSON. 

## 3.1.4 Communication Interface <a name="ui"></a>

The communication architecture abides the client-server model thus employing a REST-compliant web service. The system shall use the HTTP(S) for communication over the internet. 

## 4 Use Cases <a name="uc"></a>

|Use Case ID|UC01|
|----------------|-----------------------------|
|Description|The user wants a rendered nameplate for given AAS data. The user sends the data to the applications interface and receives a rendered nameplate|
|Involved roles|User, AAS-Server|
|System boundary|AAS-Server|
|Precondition|The server address is known. The user has prepared input data including AAS data and nameplate layout |
|Postcondition on success|The application renders the nameplate according to the input data and returns it to the user|
|Triggering event|The user calls the applications interface specific to rendering a nameplate with given AAS data|

|Use Case ID|UC02|
|----------------|-----------------------------|
|Description|The user wants a rendered nameplate for a given reference to AAS data. The user sends the layout data for the nameplate and a reference to the AAS data to the application interface and receives a rendered nameplate|
|Involved roles|User, AAS-Server, external AAS storage|
|System boundary|AAS-Server, external AAS storage|
|Precondition|The user has defined the nameplate layout n the format needed bey the application and has a reference to the AAS data |
|Postcondition on success|The application loads the AAS data from the reference and renders the nameplate according to the input data and the referenced AAS data|
|Triggering event|The user calls the applications interface specific to rendering a nameplate with referencing AAS data|


## 5 System Requirements <a name="sr"></a>

The requirements shall be described using a requirement number, an overview describing the requirement, originator, fit criterion and a priority number. The requirements shall be ranked from 0 to 5. 0 being the least important and 5 being the highest priority. This enables the developers to determine which requirements, have a higher priority and therefore need to be dealt with first or which ones are rather optional.

## 5.1	Functional Requirements <a name="fr"></a>

The requirements shall be described using a requirement number, an overview describing the requirement, originator, fit criterion and a priority number. The requirements shall be ranked from 0 to 5. 0 being the least important and 5 being the highest priority. This enables the developers to determine which requirements, have a higher priority and therefore need to be dealt with first or which ones are rather optional.

## 5.1.1 FR.001 Application Type <a name="REQ1"></a>

|Requirement ID|FR.001|
|----------------|-----------------------------|
|Overview|The application shall be developed as server application. It should be usable on all common OS. The application shall provide a machine readable interface.|
|Originator|Customer|
|Fit Criterion|The application shall compile on Linux on windows. It shall run on Linux and Windows. The application interface should be testable with automated tests.|

## 5.1.2 FR.002 Widely adapted format for application interface <a name="REQ2"></a>
|Requirement ID|FR.002|
|----------------|-----------------------------|
|Overview|The interface is built on a widely adopted format. It shall be language independent. The interface should not limit the choice of clients. It shall be accessible by a wide range of clients.|
|Originator|Customer|
|Fit Criterion|The interface shall not require a specific language or client. Client libraries for the chosen interface format should be available an major platforms and programming languages.|

## 5.1.3 FR.003 Data source for nameplate generation <a name="REQ3"></a>
|Requirement ID|FR.003|
|----------------|-----------------------------|
|Overview|The application shall use AAS data for nameplate generation. The user shall be able to choose how AAS data is provided. It shall be possible to provide AAS data directly as input or provide a reference to AAS data. When a reference to AAS data is given, the application shall use the referenced AAS data for nameplate generation|
|Originator|Customer|
|Fit Criterion|Generated output shall not differ if AAS data is provided directly or via a reference. It shall contain only data from given AAS data|

## 5.1.4 FR.004 QR-Code generator <a name="REQ4"></a>
|Requirement ID|FR.004|
|----------------|-----------------------------|
|Overview|The application is able to generate QR-codes for the nameplates.|
|Originator|Customer|
|Fit Criterion|Generated QR-codes shall correspond to the DIN Standard and contain information in the following order: General Information, Technical Specification, Certificates and Patents|

## 5.1.5 FR.005 Nameplate generator <a name="REQ5"></a>
|Requirement ID|FR.005|
|----------------|-----------------------------|
|Overview|It can create nameplates for the chosen asset.|
|Originator|Customer|
|Fit Criterion|Nameplates according to the DIN standard shall be generated out of the asset the user chose. It shall contain all the necessary information such as general Information, warning signs, certificates and a QR-code.|

## 5.1.6 FR.006 Error handling <a name="REQ6"></a>
|Requirement ID|FR.006|
|----------------|-----------------------------|
|Overview|The system has sufficient error handling.|
|Originator|Customer|
|Fit Criterion|The application shall handle malformed input data gracefully. In case of malformed input data or other circumstances preventing the application to render a nameplate, it shall fail gracefully and return an appropriate error message to the user. It shall not stop working without a detailed error message.|

## 5.2	Non-functional Requirements <a name="nfr"></a>
## 5.2.1 DNG.USER.001 User-friendly <a name="NREQ1"></a>

|Requirement ID|DNG.USER.001|
|----------------|-----------------------------|
|Overview|The application should be user-friendly, thus, a user with no experience with the website shall be able to use it effortlessly.|
|Priority|5|
|Originator|Customer|
|Fit Criterion|An inexperienced user shall be able to navigate through the page in two minutes and use search functions in 30 seconds. If the user knows the right server and product name, it shall take them one minute to get to the detail page of the asset they were trying to look at and 20 seconds to download a SVG or PNG version of the nameplate.|

## 5.2.2 DNG.PERF.001 Performance <a name="NREQ2"></a>

|Requirement ID|DNG.PERF.001|
|----------------|-----------------------------|
|Overview|The software should maintain a high performance in terms of how fast a website loads including the time fetching data from the server and displaying it.|
|Priority|3|
|Originator|Customer|
|Fit Criterion|The standard loading time of websites is one to two seconds. However, taken into consideration that it depends on the internet connection as well, the pages will load in a duration of well below seven seconds.|

## 5.2.3 DNG.REL.001 Reliability <a name="NREQ3"></a>

|Requirement ID|DNG.REL.001|
|----------------|-----------------------------|
|Overview|The application needs to be reliable in terms of containing the right information. |
|Priority|4|
|Originator|Customer|
|Fit Criterion|The nameplates and QR-codes have to be generated according to the DIN standard. The information must belong to the chosen asset meaning there shall not be a false exchange of data regarding different assets.|

## 5.2.4 DNG.MAIN.001 Maintainability <a name="NREQ4"></a>

|Requirement ID|DNG.MAIN.001|
|----------------|-----------------------------|
|Overview|The website requires a high maintainability.|
|Priority|3|
|Originator|Team|
|Fit Criterion|Each team member shall be able to read and understand the code as well as knowing how to make changes. Additionally, developers not belonging to the team shall be able to do so as well after reading the code for five hours. |

## 5.2.5 DNG.MAIN.001 License <a name="NREQ5"></a>

|Requirement ID|DNG.MAIN.001|
|----------------|-----------------------------|
|Overview|The product is an open source software thus a license for publishing it is required.|
|Priority|5|
|Originator|Team|
|Fit Criterion|The product is published under the MIT license and it is added to the GitHub.|

## 6 UI sketches <a name="uis"></a>

A high fidelity prototype of the front end application has been designed using the tool Figma and can be found under the following link: [Figma Prototype](https://www.figma.com/proto/txYBDE6dJya51ZhB1Um5bT/UI_sketch?node-id=38%3A509&starting-point-node-id=38%3A509&scaling=scale-down)

The current illustration on the homepage is only a placeholder and will therefore be replaced with a nameplate later on. 
At the top of the page there is a navigation bar containing a back button. Through the back button the user can navigate to the previous page. Furthermore, the home link leads to the home page. 
After searching for a server by clicking on the magnifying glass the user is led to an asset list where they can search for an asset. When clicking on the last row the table expands and a scrolling function is activated. This is simply for sketch purposes since the table will be generated dynamically. 

## 7 Prototype <a name="prot"></a>

This chapter is written based on the [User Manual](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/wiki/User-Manual) in the GitHub Wiki and serves as a foundation for the implementation of the project as well as the prototype.
As described in the previous chapter a [Figma Prototype](https://www.figma.com/proto/txYBDE6dJya51ZhB1Um5bT/UI_sketch?node-id=38%3A509&starting-point-node-id=38%3A509&scaling=scale-down) has been created for the UI concept, however, the design is an objective of the fourth semester. Therefore, the proof of concept shall mostly contain the functional aspects. 
The application shall be a single page application, thus, the current web page is dynamically rewritten with new data so the user never switches to another page unless they click on a link to an external website. 
The home page contains a navigation bar consisting of a back button that enables the user to return to the previous page. This is accomplished by using the "React Router" library . The library writes into the browser history, which allows for naviga-tion using the navigation buttons of the browser as well as buttons in the application itself. On the right side of the bar there shall be a home button, which directs the user to the start page and an about  button, that displays fur-ther information about the project including but not limited to license information. Lastly, there is a link to the GitHub project. Furthermore, the start page contains a search bar, where the user can enter a server address. By clicking on the button illustrated as a magnifying glass the application connects to the server with the given address. If the server with the address responds, the user shall be forwarded to a list of assets that the server contains. 
The asset list is generated dynamically and shall therefore contain as many rows as assets exist on the server as well as one header row. If the list is too long to fit on the screen completely, a scrolling function is activated to enable the user to browse the list. Additionally, the user can search for the asset name in the search bar above the table. Next to the search bar the server address is be displayed to ensure easier navigation. 
If the user clicks on a row, the page shall asynchronously load the information of the chosen asset as well as generate a nameplate with a QR-code. The user can click on the nameplate to view it in full screen. Furthermore, the user can click on the download buttons to download the nameplate in either SVG or PNG format to their device.


## 8 Bug Fixes <a name="bf"></a>
[BUG10: Images not loading properly](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/issues/115)\
[BUG20: Unreliable server selection and strange loading behaviour](https://github.com/mk28/TINF21C_Team2_AAS_digital_nameplate/issues/123)



