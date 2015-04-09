For details of XiPKI please refer to the following pages:
* [What is PKI?](What is PKI%3F)
* [Supported Standards] (Supported Standards)
* [Supported Certificate Signature Algorithms] (Supported Certificate Signature Algorithms)
* [Supported Environments] (Supported Environments)
* [Feeling XiPKI](Feeling XiPKI)
* [Install XiPKI](Install XiPKI)
* [Basic Technologies](Basic Technologies)
* [Configure CA](Configure CA)
* [Configure OCSP](Configure OCSP)
* [FAQ](FAQ)

What is XiPKI?

Extensible, simple, fast, reliable. XiPKI (eXtensible and sImple Public Infrastructure) is a zero-overhead production PKI. XiPKI consists of following components:
* Certification authority (CA),
* OCSP responder,
* CA client SDK,
* CA client shell,
* OCSP client SDK,
* OCSP client shell,
* QA component of CA,
* QA component of OCSP responder,
* toolkits to manages keys based on HSM and file-system,
* database tool to initialize database, update XiPKI and change backend database system
* audit system for file system and syslog

Security is the heart spirit of XiPKI. All passwords, like passwords for database, HSM and Keystore, can be encrypted by the master password. Passwords will not be logged and displayed in plain text. The master password is entered in a secure manner, this gives the keylogger no chance.

An XiPKI CA instance can manage multiple CAs, and an XiPKI OCSP responder can serve multiple CAs.

XiPKI is programmed in Java and is OSGi-based. It runs on almost every operation systems with Java Runtime Environment 7 and 8, e.g. Linux, Unix, Windows and Mac OS X.

XiPKI is very stable and provides high availability, both CA and OCSP responder can be driven by multiple software instances in load-balancing mode.

XiPKI accesses the database directly via SQL. Thus XiPKI is very performant and is able to execute very complex database operations. An XiPKI CA can issue up to thousand certificates per second. And an XiPKI OCSP responder can answers several thousand OCSP requests per second.

XiPKI is very compact and is opensource, the java code is only of about 80,000 lines. The required dependencies are very restricted. Only about 5 external jars are required if audit over syslog is not activated, and only about 5 additional jars for support of audit over syslog. The whole runtime environment including the underlying apache karaf container is only of about 30 MB. This simplifies the security audit.

All configurations of XiPKI CA except those of database are stored centrally in database. This enables the change of software and addition of new instance without reconfiguration.

The embedded database tool enables smoothy change of backend database system and change of database schemata

XiPKI OCSP responder supports the germany Common PKI standard.

The embedded health check reports whether the underlying component, either CA or OCSP responder, is still healthy. This enables the external monitor system to control the healthy status of the CAs and OCSP responders, and helps the fail-over mananger and load-balancing manager to route the requests.