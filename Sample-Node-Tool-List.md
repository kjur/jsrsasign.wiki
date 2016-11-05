[TOP](http://kjur.github.io/jsrsasign/) | [GITHUB](https://github.com/kjur/jsrsasign) | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](http://kjur.github.io/jsrsasign/api/) | [DEMOS](http://kjur.github.io/jsrsasign/index.html#demo) | [[NODE TOOL|Sample Node Tool List]]
***

To see github folder of sample node tools, visit [here](https://github.com/kjur/jsrsasign/tree/master/sample_node). You may find some tools not listed here.

# JWS, JWT tools

* [[jwtverify|Sample Node Tool   jwtverify]] - JWT(JSON Web Token) verifier using [JWS class](https://kjur.github.io/jsrsasign/api/symbols/KJUR.jws.JWS.html)
* [[jwssign|Sample Node Tool   jwssign]] - JWS(JSON Web Signatures) signer using [JWS class](https://kjur.github.io/jsrsasign/api/symbols/KJUR.jws.JWS.html)

# Crypto tools

* [[dataencrypt|Sample Node Tool   dataencrypt]] - RSA/RSAOAEP encryptor using [Cipher.encrypt method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.Cipher.html#.encrypt)
* [[datadecrypt|Sample Node Tool   datadecrypt]] - RSA/RSAOAEP decryptor using [Cipher.decrypt method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.Cipher.html#.decrypt)

# PKI tools

* [[gencsr|Sample Node Tool   gencsr]] - RSA/ECDSA keypair and CSR(certificate signing request) generator using [CSRUtil.newCSRPEM method](https://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.csr.CSRUtil.html#.newCSRPEM)

# ASN.1 tools

* [[asn1dump|Sample Node Tool   asn1dump]] - ASN.1 data dumper using [ASN1HEX.dump method](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html#.dump)
* [[asn1extract|Sample Node Tool   asn1extract]] - extract specified position (i.e. nested indexes) of ASN.1 data using [ASN1HEX.getDecendantHexTLVByNthList method](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html#.getDecendantHexTLVByNthList)

# REQUIRED NPMS

To execute above scripts some npm packages are reuiqred:

    % npm install -g commander
    % npm install -g jsrsasign
    % npm install -g jsrsasign-util
