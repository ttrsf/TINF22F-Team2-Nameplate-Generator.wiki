### Table of Contents
- [1 Introduction](#1-introduction)
  - [1.1 Overview](#11-overview)
  - [1.2 Glossary](#12-glossary)

# Changelog
| Version | Date       | Author     | Comment                                                               |
| ------- | ---------- | ---------- | --------------------------------------------------------------------- |
| 1.0     | 28.05.2024 | Tristan Kopp | Created User Manual                                                 |

# 1 Introduction
## 1.1 Overview
This project is an API for the nameplate generation for assets of the Asset Administration Shell, also known as `AAS`, and for assets where the user provides the data. The application is able to create graphical illustrations based on the properties provided by the AAS including the ability to generate QR codes according to the IEC 63365 standard. 

## 1.2 Glossary
- **API** - Application Programming Interface
- **AAS** - Asset Administration Shell
- **AASX** - file format to store an asset
- **[AASX server]** - server, that can store AAS assets and has a standardized API specified in the GitHub repository

# 2 Installation
## 2.1 Software Requirements
To make an installation, the requirements are:
- a working device, where Node.js is installed
- the latest version of the server

To use the API as a user, it is recommended to use:
- [Postman](https://www.postman.com/)

## Installation Process
The API is a Node-Server without a frontend. 
1. For installation download the `SERVER`-Directory.
2. Direct into the  `SERVER`-Directory.
3. Run `npm i`
4. Run `npm start`

# 3 Usage of the API

## 3.1 Verify Connection
To verify if the installation worked properly or to verify the connection to the API 