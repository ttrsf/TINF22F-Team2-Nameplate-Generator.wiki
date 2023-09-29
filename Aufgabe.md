Das sog. „Digitale Typenschild“ [1] und der „Digitale Produktpass“ [2] sollen die Identifikation von
Produkten und die digitale Bereitstellung von Produktdokumentationen erleichtern. In der Norm IEC
63365 [3] und der EU-Richtlinie [4] werden die zu beachtenden Voraussetzungen beschrieben. Ein
studentisches Vorgängerprojekt [5] hat bereits einen rudimentären Typenschild-Generator
entwickelt, der aus dem AAS-Submodel „Digital Nameplate“ [6] eine grafische Abbildung mit QR-
Code erzeugt und in diesem Projekt weiterentwickelt werden soll.
Im Rahmen dieser Aufgabe soll dInsbesondere soll der Generator unabhängig vom Viewer-Frontend
als webbasierter Microservice bereitgestellt werden, der über eine REST-API angesprochen wird und
als Ergebnis das erzeugte Typenschild als Grafikdatei zurückgibt.
Als wesentliche funktionale Ergänzung soll die Platzierung der Datenelemente auf dem Typenschild
und dessen Größe soll durch eine bei der Generierung übergebene Konfigurationsdatei flexibel
einstellbar gemacht werden.
* [1] Digitales Typenschild: Grundlage für Industrie 4.0 (dke.de)
* [2] industrialdigitaltwin.org (IDTA)
* [3] DIN EN IEC 63365 (VDE 0170-100):2022-06 (dke.de)
* [4] https://eur-lex.europa.eu/eli/dir/2006/42/oj
* [5] mk28/TINF21C_Team2_AAS_digital_nameplate: Generator for digital nameplates (github.com)
* [6] submodel-templates/published/Digital nameplate/2/0 (github.com)
* [7] AAS_openapi_specification
## Folgende Teilaufgaben müssen im Wesentlichen bearbeitet werden:
1. Definition eines webbasierten Microservices, welcher basierend auf den Properties des AAS-
Submodells „Digital Nameplate“ eine grafische Darstellung erzeugt und als SVG oder PNG
zurückliefert.
2. Definition eines Template-Formats zur Platzierung der Elemente auf dem Digitalen Typenschild.
3. Erstellung und Verlinkung einer strukturierten Online-Benutzerdokumentation mit mkDocs
4. Hosting der Funktionalität im Github-Projekt
5. Intensiver Test der Applikation gegen diverse AAS-Typ- und Instanzmodelle auf verschiedenen
AAS-Servern.