[_Back to Home_](Home)

Installation and configuratiom of XiPKI are really very simple. But if you would like to just feel it first, you can use the delivered demo scripts for the following tasks:

* Initialization the databases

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

* Retrieval the certificate status via OCSP

* Performance test of XiPKI CA

* Performance test of XiPKI OCSP responder

[_Back to Home_](Home)