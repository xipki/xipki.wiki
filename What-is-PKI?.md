The comprehensive system required to provide public-key encryption and digital signature services is known as a public-key infrastructure.The purpose of a public-key infrastructure is to create, manage, distribute, use, store, and revoke digital certificates.

A PKI centers on, but is not limited to, the Certification Authority (CA), the Registration Authority (RA), and the Certificate Status Validation Service.

## Certification Authority (CA)
The Certification Authority (CA) is the heart of the PKI. It is responsible for issuing digital
certificate that binds a subscriber's identity to his public key cryptographically.
The trust level of a ceritifate depends on the applied security policies, including the check of bindings, key generation, signature generation, etc. These policies are based on an enterprise’s risk assessment of their business environment.

The CA is also responsible for the revocation of certificates. Although most certificates remain valid for their lifetime, there are numerous reasons why a certificate may need to be revoked prior to the end of its validity period. The revocation may be resulted by normal activities like change of affiliation, or the abnormal activities like potential compromise of the private key.

## Registration Authority (RA)


## Certificate Status Validation Service

* CRL
* OCSP

