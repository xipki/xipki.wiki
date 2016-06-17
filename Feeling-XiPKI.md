[_Back to Home_](Home)

Installation and configuratiom of XiPKI are really very simple. But if you would like to just feel it first, you can use the delivered demo scripts for the following tasks:

* Initialization of databases

* Generation of keys

* Addition of a root CA named 'RCA1'
 * issues certificates for sub CA
 * issues cross certificates

* Addition of a sub CA named 'SubCA1'
 * issues certificates for TLS connections
 * issues certificates for gematik gSMC_K

* Addition of a sub CA named 'SubCAwithCRL1'
 * issues certificates for OCSP responder
 * issues certificates with multiple OUs in certificate subject

* Enrollment of certificates from

 * root CA 'RCA1'
    * sub CA certificate 'SubCA1.der'
    * sub CA certificate 'SubCAwithCRL1.der'
    * cross certificate 'Cross1.der'

 * sub CAs 'SubCA1'
    * end entity certificates

 * sub CA 'SubCAwithCRL1'
    * end entity certificates

* Revocation of certificates

* Generatation of CRL

* QA: negative enrollment of certificates

* QA: check the generated Certificates
 
* Set up XiPKI OCSP responder

* Retrieval certificate status via OCSP

## Prepare environments
 Make sure that the [requirements of JRE](Supported Environments) are satisfied and the environment variable 'JAVA_HOME' points to the JRE installation folder.

## Downdload xipki PKI
 Download the binary of XiPKI `xipki-pki-<version>.tar.gz`

## Install xipki PKI
 Just unpack the downloaded binary of xipki PKI.

## Start xipki PKI
 In the installation directory of xipki PKI, call

`bin\karaf` (windows) or `bin/karaf` (other OS)

## Run the demo scripts
In the OSGi console, call `source xipki/demo/demo.script` to demonstrate the whole life-cycle (key generation, database initialization, CA installation, certificate enrollment, OCSP server installation, OCSP status, etc.). The generated keys, certificates and CRLs are saved in folder `output`, and the log files are located in the folder data/log.

[_Back to Home_](Home)