## Version Control

|Version|Date|Author|Comment|
|-----|-----------|------------|---------------------|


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
        * 5.1.1 [DNG.GUI.001 Responsive and compatible GUI](#511-dnggui001-responsive-and-compatible-gui-)
        * 5.1.2 [DNG.GUI.002 Download menu for SVG and PNG format](#512-dnggui002-download-menu-for-svg-and-png-format-)
        * 5.1.3 [DNG.GUI.003 Search functionality](#513-dnggui003-search-functionality-)
        * 5.1.4 [DNG.GUI.004 Navigation buttons](#514-dnggui004-navigation-buttons-)
        * 5.1.5 [DNG.GUI.005 QR-code generator](#515-dnggui005-qr-code-generator-)
        * 5.1.6 [DNG.GUI.006 Nameplate generator](#516-dnggui006-nameplate-generator-)
        * 5.1.7 [DNG.GUI.007 Error handling](#517-dnggui007-error-handling-)
    - 5.2 [Non-functional Requirements](#nfr)
        * 5.2.1 [DNG.USER.001 User-friendly](#521-dnguser001-user-friendly-)
        * 5.2.2 [DNG.PERF.001 Performance](#522-dngperf001-performance-)
        * 5.2.3 [DNG.REL.001 Reliability](#523-dngrel001-reliability-)
        * 5.2.4 [DNG.REL.001 Maintainability](#524-dngmain001-maintainability-)
        * 5.2.5 [DNG.LIC.001 License](#525-dngmain001-license-)

## 1 Introduction <a name="intro"></a>

The objective of this document is to provide a detailed overview of the product by outlining guidelines and requirements. Thus, setting the foundation of the project and creating a baseline of requirements for everyone involved in the project. Furthermore, it should specify the requirements for this software from a users and customers perspective, enabling the developing team to understand the idea and vision behind the product and are able to transform them into specific requirements for the final product.

## 2 Scope <a name="scope"></a>

The main objective of this project is to create a nameplate generator for an Asset Administration Shell, also known as “AAS”. It shall be developed as a server application providing a machine readable Interface. Data input will be in the form of a well known format and should not need additional training for users of the product to understand the format. For the interface with the application, documentation for the applications interface shall be written in a both human and machine readable format. Additional documentation shall be provided in a human readable format, giving more detail on using the application.  The application shall be tested to ensure compatibility with a diverse AAS server infrastructure.
The purpose of creating digital nameplates is to make nameplates environment-friendly due to a paper free solution. Moreover, it provides access to customers everywhere since it is not physically bound to a specific place. Not to mention the virtually unlimited space that can be used to display the information in more detail in reference to multiple assets. Furthermore, the information is dynamic. Thus, it can easily be changed and modified if necessary. 
The nameplate generator is for customers that not only want to generate and print the type plates but also use it as a modern solution to provide a better service for their company as well as their own customers. It guarantees a simpler information collection process as well as unlimited access from any place. 

## 3 Overall Description <a name="od"></a>

## 3.1 Product Perspective <a name="pp"></a>

the application will be a server side application receiving data and rendering a nameplate as defined by the received data. It shall be deployed on a server and accessed through the internet. 
The product relies on the AAS, which provides the information about the assets the product is going to display and utilize. The application shall be able to receive AAS data directly as input or as a reference and shall extract the needed AAS data from given reference.

## 3.2 Interfaces <a name="api"></a>

The applications interface shall be language independent and shall use widely adopted format. It should provide the user with a structured interface to specify nameplate layout and AAS data. The application shall be able to handle AAS data directly and through a reference to a external data source. It shall load externally referenced AAS data on its own and use it for rendering the nameplate generator.

## 4 Use Cases <a name="uc"></a>

## 4.1 UC01: render nameplate with AAS data

|Use Case ID|UC01|
|----------------|-----------------------------|
|Description|The user wants a rendered nameplate for given AAS data. The user sends the data to the applications interface and receives a rendered nameplate|
|Involved roles|User, AAS-Server|
|System boundary|AAS-Server|
|Precondition|The server address is known. The user has prepared input data including AAS data and nameplate layout|
|Postcondition on success|The application renders the nameplate according to the input data and returns it to the user|
|Triggering event|the user calls the applications interface specific to rendering a nameplate with given AAS data|

## 4.2 UC02: render nameplate with reference to AAS data

|Use Case ID|UC02|
|----------------|-----------------------------|
|Description|The user wants a rendered nameplate for a given reference to AAS data. The user sends the layout data for the nameplate and a reference to the AAS data to the application interface and receives a rendered nameplate|
|Involved roles|User, AAS-Server, external AAS storage|
|System boundary|AAS-Server, external AAS storage|
|Precondition|the user has defined the nameplate layout n the format needed bey the application and has a reference to the AAS data|
|Postcondition on success|The application loads the AAS data from the reference and renders the nameplate according to the input data and the referenced AAS data|
|Triggering event|the user calls the applications interface specific to rendering a nameplate with referencing AAS data|

## 5 System Requirements <a name="sr"></a>

The requirements shall be described using a requirement number, an overview describing the requirement, originator, fit criterion and a priority number. The requirements shall be ranked from 0 to 5. 0 being the least important and 5 being the highest priority. This enables the developers to determine which requirements, have a higher priority and therefore need to be dealt with first or which ones are rather optional.

## 5.1	Functional Requirements <a name="fr"></a>

The requirements shall be described using a requirement number, an overview describing the requirement, originator, fit criterion and a priority number. The requirements shall be ranked from 0 to 5. 0 being the least important and 5 being the highest priority. This enables the developers to determine which requirements, have a higher priority and therefore need to be dealt with first or which ones are rather optional.

## 5.1.1 DNG.GUI.001 Responsive and compatible GUI <a name="REQ1"></a>

|Requirement ID|DNG.GUI.001|
|----------------|-----------------------------|
|Overview|The interface is built on a responsive web design thus it can be accessed on phone and laptop and the view shall adjust according to the user’s device. It shall also be compatible with multiple browsers.|
|Priority|2|
|Originator|Customer|
|Fit Criterion|Testing whether there is a similar design on laptop and phone as well as on different Browsers, for instance Chrome, Firefox and Edge.|

## 5.1.2 DNG.GUI.002 Download menu for SVG and PNG format <a name="REQ3"></a>

|Requirement ID|DNG.GUI.002|
|----------------|-----------------------------|
|Overview|The nameplates are downloaded onto the user’s device.|
|Priority|4|
|Originator|Customer|
|Fit Criterion|A SVG or PNG version of the exact nameplate displayed on the page shall be on the user’s device and the user is notified about the successful download. The format depends on which button is pressed.|

## 5.1.3 DNG.GUI.003 Search functionality <a name="REQ4"></a>

|Requirement ID|DNG.GUI.003|
|----------------|-----------------------------|
|Overview|The search functions allow the user to search for a certain product or a server.|
|Priority|3|
|Originator|Customer|
|Fit Criterion|It requires a search bar where the user can type in the server or product name with the assistance of autocomplete. When clicking the search button, the right asset on server shall be displayed for the user. |

## 5.1.4 DNG.GUI.004 Navigation buttons <a name="REQ5"></a>

|Requirement ID|DNG.GUI.004|
|----------------|-----------------------------|
|Overview|When clicking the back button the user shall be led to the page, he previously viewed, while being directed to the following page when clicking the forward button.|
|Priority|1|
|Originator|Customer|
|Fit Criterion|With the back button the user shall be able to move to the previous page. Navigating to the root shall be possible, e.g., from detail page to table page to home page. The forward button shall forward the user to the next page.|

## 5.1.5 DNG.GUI.005 QR-code generator <a name="REQ6"></a>

|Requirement ID|DNG.GUI.005|
|----------------|-----------------------------|
|Overview|The application is able to generate QR-codes for the nameplates. |
|Priority|5|
|Originator|Customer|
|Fit Criterion|QR-codes shall be generated for every asset and visible on the detail page. They shall correspond to the DIN Standard and contain information in the following order: General Information, Technical Specification, Certificates and Patents.|

## 5.1.6 DNG.GUI.006 Nameplate generator <a name="REQ7"></a>

|Requirement ID|DNG.GUI.006|
|----------------|-----------------------------|
|Overview|It can create nameplates for the chosen asset.|
|Priority|5|
|Originator|Customer|
|Fit Criterion|Nameplates according to the DIN standard shall be generated out of the asset the user chose. It shall contain all the necessary information such as general Information, warning signs, certificates and a QR-code. A small version shall be displayed on the detail page. |

## 5.1.7 DNG.GUI.007 Error handling <a name="REQ9"></a>

|Requirement ID|DNG.GUI.007|
|----------------|-----------------------------|
|Overview|The system has an error handling.|
|Priority|4|
|Originator|Team|
|Fit Criterion|When the server is down or does not exist, the user shall be notified.|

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



