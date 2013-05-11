[TOP](http://kjur.github.io/jsrsasign/) | [DOWNLOAD](https://github.com/kjur/jsrsasign/tags/) | [TUTORIAL](https://github.com/kjur/jsrsasign/wiki#programming-tutorial)

The name space [KJUR.asn1.x509](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.x509.html) concludes ASN.1 DER structure classes to issue a X.509 certificate.

### Getting Started
To issue or generate X.509 certificate using KJUR.asn1.x509 classes you will take following procedure.

1. prepare CA private key to sign the certficate.
2. generate TBSCertificate which concludes properties of certificate such like name or validity period.
3. sign the certificate.
4. get issued certificate data by PEM or hexadecimal string.



***