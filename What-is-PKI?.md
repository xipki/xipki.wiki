[_Back to Home_](Home)

The comprehensive system required to provide public-key encryption and digital signature services is known as a public-key infrastructure.The purpose of a public-key infrastructure is to create, manage, distribute, use, store, and revoke digital certificates.

A PKI centers on, but is not limited to, the Certification Authority (CA), the Registration Authority (RA), and the Certificate Status Validation Service.

## Certification Authority (CA)
The Certification Authority (CA) is the heart of the PKI. It is responsible for issuing public key
certificate that binds a subscriber's identity to his public key cryptographically. Public key certificates are digitally signed by the issuing CA. 
The trust level of a ceritifate depends on the applied security policies, including the check of bindings, key generation, signature generation, etc. These policies are based on an enterprise’s risk assessment of their business environment.

The CA is also responsible for the revocation of certificates. Although most certificates remain valid for their lifetime, there are numerous reasons why a certificate may need to be revoked prior to the end of its validity period. The revocation may be resulted by normal activities like change of affiliation, or the abnormal activities like potential compromise of the private key.

The CA may also be reponsible for the issuing of Certification Revocation List (CRL). The CRL contains the list of certificates that are revoked but still within their liftime.

## Registration Authority (RA)
A Registration Authority (RA) can be used to offload many of the administrative functions from the CA, including end-user registration. Since the protection level of a CA is much higher than a RA, equipment of a RA simplifies the protection mechanism, reduces the cost, and increases the security.

## Certificate Status Validation Service

The public key certificate may be revoked within its lifetime. So it is necessary to check whether it is still valid at the given time. This can be archieved by two widely applied technologies:

* Certicate Revocation List (CRL)
The CRL contains the list of revoked certificates. Typically, the CA that issues a given set of certificates is also responsible for issuing CRL. However, it is possible for a CA to delegate that function to another entity. CRLs that are issued by another entity are referred to as indirect CRLs.
Due to the fact that the CRL is large and issued in long interval, like one month. To increase the accuracy，deltaCRL is introduced. It contains the list of revoked certificate since the issue of last last CRL. The detalCRL can be issued in short interval, like one day. The accuracy of certificate status depends on the interval of the CRL (and deltaCRL).

* Online Certificate Status Protocol (OCSP)
The OCSP provides up-to-date status of a certificate. The client ask an OCSP responder about status of given certificates. The responder answers immediately with the corresponding certificate status (revoked, unkown, good).

## External Links
* [PKI and Financial Return on Investment (pdf)](http://www.oasis-pki.org/pdfs/Financial_Return_on_Investment.pdf)
* [PKI Deployment - Business Issues (pdf)](http://www.oasis-pki.org/whitepaper/deployment.pdf)
* [PKI Basics - A Business Perspective (pdf)](http://www.oasis-pki.org/pdfs/PKI_Basics-A_business_perspective.pdf)
* [PKI Basics - A Technical Perspective (pdf)](http://www.oasis-pki.org/pdfs/PKI_Basics-A_technical_perspective.pdf)


[_Back to Home_](Home)