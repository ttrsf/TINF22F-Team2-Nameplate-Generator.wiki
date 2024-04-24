# MOD04 Application Programming Interface
### Table of Contents
- [1 Scope](#1-scope)
- [2 Glossary](#2-glossary)
- [3 Module Requirements](#3-module-requirements)
  - [3.1 User View](#31-user-view)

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