[TOP](http://kjur.github.io/jsrsasign/) | [GITHUB](https://github.com/kjur/jsrsasign) | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](http://kjur.github.io/jsrsasign/api/) | [DEMOS](http://kjur.github.io/jsrsasign/index.html#demo) | [[NODE TOOL|Sample Node Tool List]]
***

To see github folder of sample node tools, visit [here](https://github.com/kjur/jsrsasign/tree/master/sample_node). You may find some tools not listed here. Also you can find some tool usage description in its source code.

# JWS, JWT tools

* [[jwtverify|Sample Node Tool   jwtverify]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/jwtverify) - JWT(JSON Web Token) verifier using [JWS class](https://kjur.github.io/jsrsasign/api/symbols/KJUR.jws.JWS.html)
* [[jwssign|Sample Node Tool   jwssign]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/jwssign) - JWS(JSON Web Signatures) signer using [JWS class](https://kjur.github.io/jsrsasign/api/symbols/KJUR.jws.JWS.html)
* [[jwsview|Sample Node Tool   jwsview]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/jwsview) - JWS(JSON Web Signatures) viewer

# Crypto tools

* [[dataencrypt|Sample Node Tool   dataencrypt]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/dataencrypt) - RSA/RSAOAEP encryptor using [Cipher.encrypt method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.Cipher.html#encrypt)
* [[datadecrypt|Sample Node Tool   datadecrypt]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/datadecrypt) - RSA/RSAOAEP decryptor using [Cipher.decrypt method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.Cipher.html#decrypt)
* [[datasign|Sample Node Tool   datasign]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/datasign) - sign data with private key using [Signature.sign method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.Signature.html#sign)
* [[dataverify|Sample Node Tool   dataverify]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/dataverify) - verify signature with public key using [Signature.verify method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.Signature.html#verify)

# PKI tools

* [[genkey|Sample Node Tool   genkey]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/genkey) - keypair generation tool `NEW`
* [[gencsr|Sample Node Tool   gencsr]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/gencsr) - RSA/ECDSA keypair and CSR(certificate signing request) generator using [CSRUtil.newCSRPEM method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.csr.CSRUtil.html#newCSRPEM)
* [[pemtobin|Sample Node Tool   pemtobin]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/pemtobin) - convert from any PEM format file to binary file using [KEYUTIL.getHexFromPEM method](https://kjur.github.io/jsrsasign/api/symbols/KEYUTIL.html#getHexFromPEM)
* [[showcert|Sample Node Tool   showcert]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/showcert) - PEM or DER binary X.509 certificate file viewer
* [[tsr2certs|Sample Node Tool   tsr2certs]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/tsr2certs) - extract certificate files from RFC 3161 timestamp response or token `NEW`
* [[eckey2hex|Sample Node Tool   eckey2hex]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/eckey2hex) - show EC private key and public key in hexadecimal string `NEW`

# Key tools

* [[jwktopkcs8|Sample Node Tool   jwktopkcs8]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/jwktopkcs8) - convert from JWK(JSON Web Key) format public or private key to PKCS#8 using [KEYUTIL class](https://kjur.github.io/jsrsasign/api/symbols/KEYUTIL.html)
* [[pemtojwk|Sample Node Tool   pemtojwk]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/pemtojwk) - convert from PEM formatted RSA/DSA/ECDSA private/public PKCS#1/#5/#8 key to JWK(JSON Web Key) file using [KEYUTIL class](https://kjur.github.io/jsrsasign/api/symbols/KEYUTIL.html)

# ASN.1 tools

* [[asn1dump|Sample Node Tool   asn1dump]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/asn1dump) - ASN.1 data dumper using [ASN1HEX.dump method](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html#dump)
* [[asn1extract|Sample Node Tool   asn1extract]] [(src)](https://github.com/kjur/jsrsasign/blob/master/sample_node/asn1extract) - extract specified position (i.e. nested indexes) of ASN.1 data using [ASN1HEX.getDecendantHexTLVByNthList method](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html#getDecendantHexTLVByNthList)

# REQUIRED NPMS

To execute above scripts some npm packages are reuiqred:

    % npm install -g commander
    % npm install -g jsrsasign
    % npm install -g jsrsasign-util
