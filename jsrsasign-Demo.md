[TOP](https://kjur.github.io/jsrsasign/) | [[Wiki|Home]] | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](https://kjur.github.io/jsrsasign/api/) | [Online Tool](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Online-Tools) | [DEMO](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Demo) | [[NODE TOOL|Sample Node Tool List]]
***
jsrsasign provides following demonstrations to learn jsrsasign programming.

## Crypto 

* [ECDSA](https://kjur.github.io/jsrsasign/sample/sample-ecdsa.html) - ECDSA sample application to generate ECC keypair, sign message and verify signature.
* [RSA signing](https://kjur.github.io/jsrsasign/sample/sample-rsasign.html) - RSA sample application to sign message and verify signature.

## JWS(JSON Web Signatures)

* [JWS signing sample](https://kjur.github.io/jsrsasign/sample/sample_jwsgenerate.html) - RS256 JWS signing sample in [JWS Internet Draft 04 Annex.2](https://tools.ietf.org/html/draft-jones-json-web-signature-04#appendix-A.2) where RSA private key is represented by N, E and D.
* [JWS signing sample2](https://kjur.github.io/jsrsasign/sample/sample_jwsgenerate2.html) - RS256 JWS signing sample in [JWS Internet Draft 04 Annex.2](https://tools.ietf.org/html/draft-jones-json-web-signature-04#appendix-A.2) where RSA private key is PEM PKCS#1 private key.
* [JWS signing sample3](https://kjur.github.io/jsrsasign/sample/sample_jwsgenerate3.html) - PS256 RSA-PSS JWS signing sample in [JWS Internet Draft 04 Annex.2](https://tools.ietf.org/html/draft-jones-json-web-signature-04#appendix-A.2) where RSA private key is PEM PKCS#1 private key.
* [JWS verify sample](https://kjur.github.io/jsrsasign/sample/sample_jwsverify.html) - RS256 JWS verify sample in [JWS Internet Draft 04 Annex.2](https://tools.ietf.org/html/draft-jones-json-web-signature-04#appendix-A.2) where RSA public key is represented by bare N and E.
* [JWS verify sample2](https://kjur.github.io/jsrsasign/sample/sample_jwsverify2.html) - RS256 JWS verify sample in [JWS Internet Draft 04 Annex.2](https://tools.ietf.org/html/draft-jones-json-web-signature-04#appendix-A.2) where RSA private key is PEM X.509 certificate.
* [JWS verify sample3](https://kjur.github.io/jsrsasign/sample/sample_jwsverify3.html) - PS256 RSA-PSS JWS sample in [JWS Internet Draft 04 Annex.2](https://tools.ietf.org/html/draft-jones-json-web-signature-04#appendix-A.2) where RSA private key is PEM X.509 certificate.

## JWS-JS(JSON Web Signatures JSON Serialization aka parallel signatures)

* [JWS-JS generation1](https://kjur.github.io/jsrsasign/sample/sample_jwsjsgen1.html) - This generates JWS-JS signature first time. Then it add signatures.
* [JWS-JS generation2](https://kjur.github.io/jsrsasign/sample/sample_jwsjsgen2.html) - This loads a JWS first time and convert it to JWS-JS. Then it add signatures. 
* [JWS-JS verification1](https://kjur.github.io/jsrsasign/sample/sample_jwsjsveri1.html) - This verifies multiple parallel JWS-JS signatures.

