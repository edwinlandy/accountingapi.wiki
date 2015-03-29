### Overview  
The aim of this project is to create an open-source web API, which exposes an accounting service. The API should structured in such a way that it is easy for a programer to write an accounting interface similar to GnuCash's, without having to include any business logic.  The API shall be easy to use and standards-based where practical.  

### Authentication and Authorization
Access security is an important part of this project.  All requests shall be authenticated (signed).  A facility needs to be in place to issue temporary security credentials.  All requests to receive API credentials shall be as or more secure than a two-factor authentication scheme or than a newer non-password-based authentication system such as [SQRL](https://www.grc.com/sqrl/sqrl.htm).  The ability to implement segregation of duties controls should be planned for, but actual implementation of this functionality is not an immediate requirement.

### Security
Efforts to secure the system should be focused on maintaining control of access, preventing unauthorized code changes, and maintaining privacy of data while in transit. Adequate physical security is assumed, and encryption at rest is not necessary.

### Backup
The capability to backup and restore the full state of the accounting system is essential.  This functionality will be available via API, just like other aspects of the system.  Its access should be logged in a manner sufficient for security logging and for the ability to bill for bandwidth usage.  

### Accounting System
The project will use the double-entry system of bookkeeping.