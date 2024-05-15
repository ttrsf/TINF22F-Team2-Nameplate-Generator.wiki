## Version Control

<table style="border: none;width:509.25pt;margin-left:-29.0pt;border-collapse:collapse;">
    <tbody>
        <tr>
            <td style="width: 64.2pt;border: 1pt solid black;background: rgb(166, 166, 166);padding: 0cm 5.4pt;height: 21.95pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:0cm;margin-left:0cm;text-align:center;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">Version</span></p>
            </td>
            <td style="width: 106.3pt;border-top: 1pt solid black;border-right: 1pt solid black;border-bottom: 1pt solid black;border-image: initial;border-left: none;background: rgb(166, 166, 166);padding: 0cm 5.4pt;height: 21.95pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:0cm;margin-left:0cm;text-align:center;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">Date</span></p>
            </td>
            <td style="width: 78pt;border-top: 1pt solid black;border-right: 1pt solid black;border-bottom: 1pt solid black;border-image: initial;border-left: none;background: rgb(166, 166, 166);padding: 0cm 5.4pt;height: 21.95pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:0cm;margin-left:0cm;text-align:center;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">Author&nbsp;</span></p>
            </td>
            <td style="width: 260.75pt;border-top: 1pt solid black;border-right: 1pt solid black;border-bottom: 1pt solid black;border-image: initial;border-left: none;background: rgb(166, 166, 166);padding: 0cm 5.4pt;height: 21.95pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:0cm;margin-left:0cm;text-align:center;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">Comment</span></p>
            </td>
        </tr>
        <tr>
            <td style="width: 64.2pt;border-right: 1pt solid black;border-bottom: 1pt solid black;border-left: 1pt solid black;border-image: initial;border-top: none;background: rgb(217, 217, 217);padding: 0cm 5.4pt;height: 27.2pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:0cm;margin-left:0cm;text-align:center;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">1.0</span></p>
            </td>
            <td style="width: 106.3pt;border-top: none;border-left: none;border-bottom: 1pt solid black;border-right: 1pt solid black;background: rgb(217, 217, 217);padding: 0cm 5.4pt;height: 27.2pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:0cm;margin-left:0cm;text-align:center;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">04.05.2024</span></p>
            </td>
            <td style="width: 78pt;border-top: none;border-left: none;border-bottom: 1pt solid black;border-right: 1pt solid black;background: rgb(217, 217, 217);padding: 0cm 5.4pt;height: 27.2pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:0cm;margin-left:0cm;text-align:center;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">Thomas Ekhardt</span></p>
            </td>
            <td style="width: 260.75pt;border-top: none;border-left: none;border-bottom: 1pt solid black;border-right: 1pt solid black;background: rgb(217, 217, 217);padding: 0cm 5.4pt;height: 27.2pt;vertical-align: top;">
                <p style='margin-top:12.0pt;margin-right:0cm;margin-bottom:  0cm;margin-left:0cm;text-align:justify;line-height:150%;font-size:16px;font-family:"Arial",sans-serif;'><span style="font-size:11px;line-height:150%;color:black;">Initialized the STP and created a first version&nbsp;</span></p>
            </td>
        </tr>
    </tbody>
</table>

## 1. Objective:
The objective of this test plan is to thoroughly test all functions in all JavaScript files using unit tests, ensuring that each function works as expected and meets the specified requirements.

## 2. Test Environment:
- A Running Windows PC
- A Running Linux PC
- Postman installed on the environments
- Node installed on the environments

## 3. Test Strategy:
- **Test Coverage:** Aim to achieve as close to 100% test coverage as possible by writing tests for all functions.
- **Test Prioritization:** The priority of requirements is scaled from 0 to 5. While 5 represents necessary requirements, issues with 0 may be neglected.
- **Test Isolation:** Ensure that tests are isolated and independent of each other to avoid dependencies between tests.

## 4. Test Data
<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr class="header">
<th colspan="1">Test data:</th>
<th colspan="2">TD.001</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="1">Dataset</td>
<td colspan="1">JSON</td>
<td colspan="1">Expected result</td>
</tr>
<tr class="even">
<td colspan="1">01</td>
<td colspan="1">{
    "idShort": "Norgren_B84G_4GK_AP3_RME",
    "id": "https://www.norgren.com/ids/aas/4DEF2ED7",
    "num": 0,
    "Nameplate": {
        "idShort": "Nameplate",
        "id": "www.example.com/ids/sm/7002_0231_5022_3368",
        "semanticId": "https://admin-shell.io/zvei/nameplate/1/0/Nameplate",
        "ManufacturerName": "Norgren GmbH",
        "ManufacturerProductFamily": "Excelon Plus",
        "ManufacturerProductDesignation": "Filterregler, G3/8, 40µm, 0,3-10bar, automatische Entleerung",
        "OrderCode": "B84G-4GK-AP3-RME",
        "Address": {
            "Department": "Kontakt zu Norgren",
            "Street": "Bruckstr. 93",
            "ZipCode": "46519",
            "City_Town": "Alpen",
            "State_County": "Nordrhein Westfalen",
            "VATNumber": "DE191308280",
            "AddressOfAdditionalLink": "www.norgren.com",
            "Phone": {
                "TelephoneNumber": "+49 (0) 2802 49 0"
            }
        }
    }
}</td>
<td colspan="1">Status: 200 OK</td>
</tr>
<tr class="odd">
<td colspan="1">02</td>
<td colspan="1">{ "idShort": "Norgren_B84G_4GK_AP3_RME", "id": "https://www.norgren.com/ids/aas/4DEF2ED7", "num": 0, "Nameplate": { "idShort": "Nameplate", "id": "www.example.com/ids/sm/7002_0231_5022_3368", "semanticId" "https://admin-shell.io/zvei/nameplate/1/0/Nameplate", "ManufacturerName": "Norgren GmbH", "ManufacturerProductFamily": "Excelon Plus", "ManufacturerProductDesignation": "Filterregler, G3/8, 40µm, 0,3-10bar, automatische Entleerung", "OrderCode": "B84G-4GK-AP3-RME", "Address": { "Department": "Kontakt zu Norgren", "Street": "Bruckstr. 93", "ZipCode": "46519", "City_Town": "Alpen", "State_County": "Nordrhein Westfalen", "VATNumber": "DE191308280", "AddressOfAdditionalLink": "www.norgren.com", "Phone": { "TelephoneNumber": "+49 (0) 2802 49 0" } } } }</td>
<td colspan="1">Status: 400 Bad Request</td>
</tr>
<tr class="odd">
<td colspan="1">03</td>
<td colspan="1">{
    "idShort": "Norgren_B84G_4GK_AP3_RME",
    "num": 0,
    "Nameplate": {
        "idShort": "Nameplate",
        "id": "www.example.com/ids/sm/7002_0231_5022_3368",
        "semanticId": "https://admin-shell.io/zvei/nameplate/1/0/Nameplate",
        "ManufacturerName": "Norgren GmbH",
        "ManufacturerProductFamily": "Excelon Plus",
        "ManufacturerProductDesignation": "Filterregler, G3/8, 40µm, 0,3-10bar, automatische Entleerung",
        "OrderCode": "B84G-4GK-AP3-RME",
        "Address": {
            "Department": "Kontakt zu Norgren",
            "Street": "Bruckstr. 93",
            "ZipCode": "46519",
            "City_Town": "Alpen",
            "State_County": "Nordrhein Westfalen",
            "VATNumber": "DE191308280",
            "AddressOfAdditionalLink": "www.norgren.com",
            "Phone": {
                "TelephoneNumber": "+49 (0) 2802 49 0"
            }
        }
    }
}</td>
<td colspan="1">Status: 500 Internal Server Error</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col>
<col>
<col>
</colgroup>
<thead>
<tr class="header">
<th colspan="1">Test data:</th>
<th colspan="2">TD.002</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="1">Dataset</td>
<td colspan="1">URL</td>
<td colspan="1">Expected result</td>
</tr>
<tr class="even">
<td colspan="1">01</td>
<td colspan="1">
?https://v3.admin-shell-io.com/?shells/d3d3LmNvbXBhbnkuY29tL2lkcy9hYXMvOTQ2MF84MDQyXzAxOTFfNDQwNw
</td>
<td colspan="1">Status: 200 OK</td>
</tr>
<tr class="odd">
<td colspan="1">02</td>
<td colspan="1">
?https://v3.admin-shell-io.com/shells/d3d3LmNvbXBhbnkuY29tL2lkcy9hYXMvOTQ2MF84MDQyXzAxOTFfNDQwNw
</td>
<td colspan="1">Status: 500 Internal Server Error</td>
</tr>
</tbody>
</table>


## 5. In Scope
<table>
<colgroup>
<col style="width: 22%" />
<col style="width: 33%" />
<col style="width: 13%" />
<col style="width: 31%" />
</colgroup>
<thead>
<tr class="header">
<th>Requirement ID</th>
<th>Functionality</th>
<th>Priority</th>
<th>Testsuite ID or TCS Link</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>FR.001</td>
<td>Running server on Linux and Windows</td>
<td>5</td>
<td><p>TC.NP.001.F</p>
<p>TC.NP.002.F</p></td>
</tr>
<tr class="even">
<td>FR.002</td>
<td>Data source for nameplate generation</td>
<td>4</td>
<td><p>TC.NP.001.F</p>
<p>TC.NP.002.F</p></td>
</tr>
<tr class="odd">
<td>FR.003</td>
<td>QR-code generator</td>
<td>3</td>
<td><p>TC.CON.001.F</p>
<p>TC.CON.002.F</p>
<p>TC.PERF.001.F</p></td>
</tr>
<tr class="even">
<td>FR.004</td>
<td>Nameplate generator</td>
<td>3</td>
<td><p>TC.NAV.001.F</p>
<p>TC.NAV.002.F</p></td>
</tr>
<tr class="odd">
<td>FR.005</td>
<td>Error handling</td>
<td>2</td>
<td><p>TC.NP.001.F</p>
<p>TC.NP.002.F</p></td>
</tr>
</tbody>
</table>

## 6. Test Suites:

### 6.1. Testsuite <TS.APPF: Application Functionality>

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 31%" />
<col style="width: 46%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="4">Test case</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC.APPF.001&gt;</td>
</tr>
<tr class="even">
<td colspan="2">Name:</td>
<td colspan="2">Run server on Linux</td>
</tr>
<tr class="odd">
<td colspan="2">Req. -ID:</td>
<td colspan="2">FR.001</td>
</tr>
<tr class="even">
<td colspan="2">Description:</td>
<td colspan="2"><p><em>Verify that the server run successfully on Linux.</em></p>
</tr>
<tr class="odd">
<td colspan="4">Test steps</td>
</tr>
<tr class="even">
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
</tr>
<tr class="odd">
<td>1</td>
<td colspan="2">Open WSL on Windows</td>
<td>Linux console should be opened</td>
</tr>
<tr class="even">
<td>2</td>
<td colspan="2">Clone Repository with 'git clone https://github.com/TTRSF/TINF22F-Team2-Nameplate-Generator.git'</td>
<td>Github Repository should be cloned</td>
</tr>
<tr class="odd">
<td>3</td>
<td colspan="2">Navigate in the console to the 'SERVER' folder of the repository with the cd command</td>
<td>console should be navigated to the 'SERVER' folder of the repository</td>
</tr>
<tr class="even">
<td>4</td>
<td colspan="2">Run the following command 'npm install'</td>
<td>Node packages of the server should be installed</td>
</tr>
<tr class="odd">
<td>5</td>
<td colspan="2">Run the following command 'node src/index.js'</td>
<td>Node server should be started and listen on port 8080</td>
</tr>
</tr>
</tbody>
</table>


<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 31%" />
<col style="width: 46%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="4">Test case</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC.APPF.002&gt;</td>
</tr>
<tr class="even">
<td colspan="2">Name:</td>
<td colspan="2">Run server on Windows</td>
</tr>
<tr class="odd">
<td colspan="2">Req. -ID:</td>
<td colspan="2">FR.001</td>
</tr>
<tr class="even">
<td colspan="2">Description:</td>
<td colspan="2"><p><em>Verify that the server run successfully on Windows.</em></p>
</tr>
<tr class="odd">
<td colspan="4">Test steps</td>
</tr>
<tr class="even">
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
</tr>
<tr class="odd">
<tr class="odd">
<td>1</td>
<td colspan="2">Clone this Github Repository on a local Windows environment.</td>
<td>Github Repository shoud be on the Windows environment.</td>
</tr>
<tr class="even">
<td>2</td>
<td colspan="2">Open console</td>
<td>Console should be open</td>
</tr>
<tr class="odd">
<td>3</td>
<td colspan="2">Navigate in the console to the 'SERVER' folder of the repository with the cd command</td>
<td>console should be navigated to the 'SERVER' folder of the repository</td>
</tr>
<tr class="even">
<td>4</td>
<td colspan="2">Run the following command 'npm install'</td>
<td>Node packages of the server should be installed</td>
</tr>
<tr class="odd">
<td>5</td>
<td colspan="2">Run the following command 'npm start'</td>
<td>Node server should be started and listen on port 8080</td>
</tr>
</tr>
</tbody>
</table>

### 6.2. Testsuite <TS.DSI: Data Source Integration>

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 31%" />
<col style="width: 46%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="4">Test case</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC.DSI.001&gt;</td>
</tr>
<tr class="even">
<td colspan="2">Name:</td>
<td colspan="2">Nameplate Generation with Direct AAS Data Input</td>
</tr>
<tr class="odd">
<td colspan="2">Req. -ID:</td>
<td colspan="2">FR.002, FR.004, FR.005</td>
</tr>
<tr class="even">
<td colspan="2">Description:</td>
<td colspan="2"><p><em>Verifying the functionality of the REST API to create a nameplate from an AAS JSON object. This test uses the JSONs from TD01.</em></p>
</tr>
<tr class="odd">
<td colspan="4">Test steps</td>
</tr>
<tr class="even">
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
</tr>
<tr class="odd">
<td>1</td>
<td colspan="2">Open Postman.</td>
<td>Postman should be open.</td>
</tr>
<tr class="even">
<td>2</td>
<td colspan="2">Click on 'REST API basics'</td>
<td>The REST API page of Postman should be displayed.</td>
</tr>
<tr class="odd">
<td>3</td>
<td colspan="2">Click on 'Post data'</td>
<td>Post request page should be displayed.</td>
</tr>
<tr class="even">
<td>4</td>
<td colspan="2">Type in the URL textfield 'tinf-nameplate.ddns.net:54321/NameplateGenerateByData'</td>
<td>The URL of the REST API should be in the URL textfield.</td>
</tr>
<tr class="odd">
<td>5</td>
<td colspan="2">Navigate to the 'body' of the post request and select 'raw'.</td>
<td>The body of the post request should be displayed.</td>
</tr>
<tr class="even">
<td>6</td>
<td colspan="2">Type the test data in the body.</td>
<td>Test data should be in the body of the post request.</td>
</tr>
<tr class="odd">
<td>7</td>
<td colspan="2">Click on 'Send'.</td>
<td>The response should be displayed.</td>
</tr>
<tr class="even">
<td>8</td>
<td colspan="2">Compare the response with the expected result of the test data.</td>
<td>The response should be the same as the expected result of the test data.</td>
</tr>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 31%" />
<col style="width: 46%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="4">Test case</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC.DSI.002&gt;</td>
</tr>
<tr class="even">
<td colspan="2">Name:</td>
<td colspan="2">Nameplate Generation with AAS Data Reference</td>
</tr>
<tr class="odd">
<td colspan="2">Req. -ID:</td>
<td colspan="2">FR.002, FR.004, FR.005</td>
</tr>
<tr class="even">
<td colspan="2">Description:</td>
<td colspan="2"><p><em>Verifying the functionality of the REST API to create a nameplate from an AAS server reference. This test uses the reference links from TD02.</em></p>
</tr>
<tr class="odd">
<td colspan="4">Test steps</td>
</tr>
<tr class="even">
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
</tr>
<tr class="odd">
<td>1</td>
<td colspan="2">Open Postman.</td>
<td>Postman should be open.</td>
</tr>
<tr class="even">
<td>2</td>
<td colspan="2">Click on 'REST API basics'</td>
<td>The REST API page of Postman should be displayed.</td>
</tr>
<tr class="odd">
<td>3</td>
<td colspan="2">Click on 'Post data'</td>
<td>Post request page should be displayed.</td>
</tr>
<tr class="even">
<td>4</td>
<td colspan="2">Type in the URL textfield 'tinf-nameplate.ddns.net:54321/NameplateGenerateByReference'</td>
<td>The URL of the REST API should be in the URL textfield.</td>
</tr>
<tr class="odd">
<td>5</td>
<td colspan="2">Navigate to the 'body' of the post request and select 'raw'.</td>
<td>The body of the post request should be displayed.</td>
</tr>
<tr class="even">
<td>6</td>
<td colspan="2">Type the test data in the body.</td>
<td>Test data should be in the body of the post request.</td>
</tr>
<tr class="odd">
<td>7</td>
<td colspan="2">Click on 'Send'.</td>
<td>The response should be displayed.</td>
</tr>
<tr class="even">
<td>8</td>
<td colspan="2">Compare the response with the expected result of the test data.</td>
<td>The response should be the same as the expected result of the test data.</td>
</tr>
</tr>
</tbody>
</table>


### 6.3. Testsuite <TS.QRG: QR Code Generator>

<table>
<colgroup>
<col style="width: 10%" />
<col style="width: 11%" />
<col style="width: 31%" />
<col style="width: 46%" />
</colgroup>
<thead>
<tr class="header">
<th colspan="4">Test case</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td colspan="2">ID:</td>
<td colspan="2">&lt;TC.QRG.001&gt;</td>
</tr>
<tr class="even">
<td colspan="2">Name:</td>
<td colspan="2">QR Code Generation</td>
</tr>
<tr class="odd">
<td colspan="2">Req. -ID:</td>
<td colspan="2">FR.003</td>
</tr>
<tr class="even">
<td colspan="2">Description:</td>
<td colspan="2"><p><em>Verifying the functionality to create a QR Code from a String.</em></p>
</tr>
<tr class="odd">
<td colspan="4">Test steps</td>
</tr>
<tr class="even">
<td>Step</td>
<td colspan="2">Action</td>
<td>Expected result</td>
</tr>
<tr class="odd">
<td>1</td>
<td colspan="2">Open any browser.</td>
<td>A browser should be open.</td>
</tr>
<tr class="even">
<td>2</td>
<td colspan="2">Type following link in the url textfield. 'tinf-nameplate.ddns.net/testQrCode'</td>
<td>Website with QR Code should be displayed.</td>
</tr>
<tr class="odd">
<td>3</td>
<td colspan="2">Scan QR Code with smartphone camera.</td>
<td>The smartphone should scan the following text 'Test QR Code!'</td>
</tr>
</tr>
</tbody>
</table>

## 7. Test Reporting:
- Document test results, including passed and failed tests, along with any error messages or issues encountered.
- Maintain a record of test coverage metrics to track the code covered by tests.

## 8. Risks and Mitigation:
- Risk: Incomplete or inadequate test coverage may result in undiscovered bugs or regressions.
  Mitigation: Prioritize writing tests for critical or high-risk functions and aim for comprehensive test coverage over time.
