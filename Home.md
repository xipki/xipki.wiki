What is XiPKI?

XiPKI (eXtensible and sImple Public Infrastructure) is an opensource software that implements the complete PKI system with following components:
* Certification authority (CA),
* OCSP responder,
* CA client SDK,
* CA client shell,
* OCSP client SDK,
* OCSP client shell,
* QA component of CA,
* QA component of OCSP responder,
* toolkits to manages keys based on HSM and file-system,
* database tool to initialize database
* database tool to update XiPKI and change backend database system
* audit system for file system and syslog

Security is the heart spirit of XiPKI. All passwords, like passwords for database, HSM and Keystore, can be configured in an encrypted format. Passwords will not be logged and displayed in plain text.

XiPKI is programmed in Java and is OSGi-based. It runs on almost every operation systems with Java Runtime Environment 7 and 8, e.g. Linux, Unix, Windows and Mac OS X. 

XiPKI is very compact, it contains only about 80,000 line java code. 

XiPKI is opensource, this simplifies the security audit. 

XiPKI is very stable, both CA and OCSP responder can be driven by multiple software instances in load-balance mode.

XiPKI accesses the database directly via SQL. Thus XiPKI is very performant and is able to execute very complex database operations. An XiPKI CA can issue up to thousand certificates per second. And an XiPKI OCSP responder can answers multiple thousand OCSP requests per second.

For more details please refer to the following pages:
* [What is PKI?](What is PKI%3F)
* [Why XiPKI?]
* [Supported standards]
* [Supported system]
* [Download and Install XiPKI]
* [Basic technologies]
* [Configure CA]
* [Configure OCSP]
* [FAQ](FAQ)