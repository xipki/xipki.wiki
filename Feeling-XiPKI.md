[_Back to Home_](Home)

Installation and configuratiom of XiPKI are really very simple. But if you would like to just feel it first, you can use the delivered demo scripts for the following tasks:

* Initialization of databases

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

* Performance test of XiPKI CA

* Performance test of XiPKI OCSP responder

## Prepare environments
 Make sure that the [requirements of JRE](Supported Environments) are satisfied and the environment variable 'JAVA_HOME' points to the JRE installation folder.

## Downdload XiPKI
 Download the binary of XiPKI (xipki-<version>.zip for Windows and xipki-<version>.tar.gz for other operation systems)

## Install XiPKI
 Just unpack the downloaded binary of XiPKI.

## Start XiPKI
 In the installation directory of XiPKI, call

`bin\karaf` (windows) or `bin/karaf` (other OS)

## Run the demo scripts
In the OSGi console, call `source <OSGi batch script file>`, the demo script files are in folder `xipki/demo` and can be retrieved from the following table.

|Signature Algorithm \ Key container |  PKCS#12  | PKCS#11 (HSM simulator)|
|:----------------:|:------------------:|:-----------------------:|
|RSA PKCS#1v1.5    | rsa-demo.script    | hsm-rsa-demo.script     |
|RSA PSS           | rsapss-demo.script | hsm-rsapss-demo.script  |
|DSA               | dsa-demo.script    | hsm-dsa-demo.script     |
|ECDSA             | ec-demo.script     | hsm-ec-demo.script      |
|PlainECDSA (BSI)  | plainec-demo.script| hsm-plainec-demo.script |


* CA key in PKCS#12 file and certificates are 
      ```sh
      xipki/demo/rsa-demo.script
      ```
       
* For EC key in PKCS#12 file
      ```sh
      xipki/demo/ec-demo.script
      ```

* For DSA key in PKCS#12 file
      ```sh
      xipki/demo/dsa-demo.script`
      ``` 
* For RSA key in PKCS#11 device (simulator)
      ```sh
      xipki/demo/hsm-rsa-demo.script
      ```
       
* For EC key in PKCS#11 device (simulator)
      ```sh
      xipki/demo/hsm-ec-demo.script
      ```
* For DSA key in PKCS#11 device (simulator)
      ```sh
      xipki/demo/hsm-dsa-demo.script
      ```
The generated keys, certificates, CRLs are saved in folder `output`

[_Back to Home_](Home)