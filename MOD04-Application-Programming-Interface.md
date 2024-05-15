# MOD04 Application Programming Interface
### Table of Contents
- [1 Scope](#1-scope)
- [2 Glossary](#2-glossary)
- [3 Module Requirements](#3-module-requirements)
  - [3.1 User View](#31-user-view)
  - [3.2 Requirements](#32-requirements)
  - [3.3 Module Context](#33-module-context)

# Changelog
| Version | Date       | Author     | Comment                                         |
| ------- | ---------- | ---------- | ----------------------------------------------- |
| 1.0     | 24.04.2024 | Tristan Kopp | Chapter 1-3 
# 1 Scope
This module provides a application programming interface (API) which delivers a generated nameplate by the information, delivered directly by the user or by a reference to a product on an AASX-server. 

# 2 Glossary
- **AAS** - asset administration shell
- **AASX** - file format to store an asset
- **[AASX-server](https://github.com/admin-shell-io/aasx-server)** - server, that can store AAS assets and has a standardized API specified in the GitHub repository
- **API** - Application Programming Interface
- **HTTP** - Hypertext Transfer Protocol
- **JSON** - JavaScript Object Notation

# 3 Module Requirements 
## 3.1 User View
When the User sends a GET-HTTP-request with a reference of a product in an AASX-server the API returns a namplate with the data of the product deposited in the AASX-server. Otherwise if the user sends a POST-HTTP-Request the user must deliver the necessary data by himself in a JSON-format. 

## 3.2 Requirements

### FR.001 application type
The application shall be developed as server application. It should be usable on all common OS. The application shall provide a machine readable interface.

### FR.002 data source for nameplate generation
The application shall use AAS data for nameplate generation. The user shall be able to choose how AAS data is provided. It shall be possible to provide AAS data directly as input or provide a reference to AAS data. When a reference to AAS data is given, the application shall use the referenced AAS data for nameplate generation

### FR.003 QR-code generator
The application is able to generate QR-codes for the nameplates.

### FR.004 Nameplate generator
It can create nameplates for the chosen asset.

### FR.005 Error handling
The system has sufficient error handling.

## 3.3 Moule Context
The nameplate generation is realized in MOD03. 
When the user chooses to generate a nameplate with his own data the nameplate generator directly uses the JSON that is deliverd in the request.

