[TOP](https://kjur.github.io/jsrsasign/) | [[Wiki|Home]] | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](https://kjur.github.io/jsrsasign/api/) | [Online Tool](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Online-Tools) | [DEMO](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Demo) | [[NODE TOOL|Sample Node Tool List]]
***
Some useful online tools using "jsrsasign" are provided. You can also see them as sample codes for "jsrsasign". You can copy them to your web server or local file then they works on your browser.

## String Converters
* [String Converter](https://kjur.github.io/jsrsasign/tool/tool_string.html)
    * Any strings such as Base64, Base64URL, hexadecimal and UTF-8 string can be converted to those string. This also provides ASN.1 dump.
* [Base64URL Decoder](https://kjur.github.io/jsrsasign/tool/tool_b64udec.html)
    * decode Base64URL encoded string. This may be useful for JOSE such like JWS or JWK.
* [Base64URL Encoder](https://kjur.github.io/jsrsasign/tool/tool_b64uenc.html)
    * encode from any string to Base64URL encoded string. This may be useful for JOSE such like JWS or JWK.

## ASN.1 Utilities
* [ASN.1 Dumper](https://kjur.github.io/jsrsasign/tool/tool_asn1dumper.html)
    * dump a PEM string or a hexadecimal string as ASN.1 data.
* [ASN.1 Encoder](https://kjur.github.io/jsrsasign/tool/tool_asn1encoder.html) *NEW!!*
    * generate ASN.1 data structure by JSON. Then save its ASN.1 DER data to local file.

## PKI Utilities
* [Simple Certification Authority (Certificate Issuer)](https://kjur.github.io/jsrsasign/tool/tool_ca.html)
    * simple certification authority which issues a certificate using CA private key.
* [Certificate Viewer](https://kjur.github.io/jsrsasign/tool/tool_certview.html)
    * simple PEM formatted X.509 certificate viewer
* [Keypair and Certificate Signing Request(CSR/PKCS#10) Generator](https://kjur.github.io/jsrsasign/tool/tool_csr.html)
    * generate public key pair and certificate signing request(CSR/PKCS#10) and get them with PEM format.
* [PKCS#5 Encrypted RSA private key viewer](https://kjur.github.io/jsrsasign/tool/tool_pkcs5view.html)
    * This tool decrypts PEM formatted PKCS#5 encrypted RSA private key and shows modulus(n), public exponent(e), prime1(p), prime2(q), prime1 exponent(dp), prime2 exponent(dq) and coefficient(co).
* [For Factrable Checker(DEPRECATED)](https://kjur.github.io/jsrsasign/tool/tool_forfact.html)
    * <a href="https://factorable.net/">https://factorable.net/</a> site is used to check certificate public key is vulnerable for randomness. However this site can check only existing certificate. In other word, site can't check a key before certificate issuance. This tool can generate fake certificate to check key by factorable site from CSR. That's mean a public key can be check before certificate issuance. Now factorable.net site had stopped providing checking service so that this tool is now DEPRECATED.

## CMS and CAdES Signature Utilities
* [CAdES signer](https://kjur.github.io/jsrsasign/tool/tool_cades.html)
    * This tool generates RFC 5126 CAdES long term signature format data. Currently, this only supports CAdES-BES and CAdES-EPES.
* [CMS SignedData generator](https://kjur.github.io/jsrsasign/tool/tool_cmssign.html)
    * This tool generates RFC 5652 Cryptography Message Syntax(CMS) SignedData format data.

## RFC 3161 Timestamp Utilities
* [Timestamp Request Generator](https://kjur.github.io/jsrsasign/tool/tool_tsreq.html)
    * This tool generates RFC 3161 TimeStampReq data from specified hash value for data to be timestamped.
* [Timestamp Token and Response Generator](https://kjur.github.io/jsrsasign/tool/tool_tsres.html)
    * This tool generates RFC 3161 TimeStampToken and TimeStampResp data by specifying signing private key for TSA(timestamp authority), TSA certificate and time stamp request. This works like TSA.

## JSON Web Token(JWT) Utilities
* [JWT generator and verifier](https://kjur.github.io/jsrsasign/tool/tool_jwt.html)
    * This tool can generate and verify JWT.
* [JWT Verifier](https://kjur.github.io/jsrsasign/tool/tool_jwtveri.html)
    * This tool verifies JWT token by specifying shared secret or public key and some claimed attributes such as validation time or issuer.
