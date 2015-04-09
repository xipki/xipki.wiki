[_Back to Home_](Home)

XiPKI can issue certificates signed with the following algorithms.

* For CA key of type RSA

Hash \ encoding | PKCS#1v1.5    | MGF1
:---------------|--------------:|--------------------:
SHA1            | SHA1withRSA   | SHA1withRSAandMGF1   
SHA224          | SHA224withRSA | SHA224withRSAandMGF1 
SHA256          | SHA256withRSA | SHA256withRSAandMGF1 
SHA384          | SHA384withRSA | SHA384withRSAandMGF1 
SHA512          | SHA512withRSA | SHA512withRSAandMGF1 

* For CA key of type DSA

Hash \ encoding | -
:---------------|--------------:
SHA1            | SHA1withDSA   
SHA224          | SHA224withDSA 
SHA256          | SHA256withDSA 
SHA384          | SHA384withDSA 
SHA512          | SHA512withDSA 

* For CA key of type EC

Hash \ encoding |      X.962      | BSI Plain
:---------------|----------------:|--------------------:
SHA1            | SHA1withECDSA   | SHA1withPlainECDSA   
SHA224          | SHA224withECDSA | SHA224withPlainECDSA 
SHA256          | SHA256withECDSA | SHA256withPlainECDSA
SHA384          | SHA384withECDSA | SHA384withPlainECDSA 
SHA512          | SHA512withECDSA | SHA512withPlainECDSA 

[_Back to Home_](Home)