[TOP](https://kjur.github.io/jsrsasign/) | [[Wiki|Home]] | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](https://kjur.github.io/jsrsasign/api/) | [Online Tool](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Online-Tools) | [DEMO](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Demo) | [[NODE TOOL|Sample Node Tool List]]
***
Welcome to the jsrsasign wiki! Project top page is [here](http://kjur.github.io/jsrsasign/).

## INSTALLATION
The 'jsrsasign' provides bower package and can be installed as following:

    % bower install jsrsasign

It also provides npm packages for Node.js and can be installed as following ('-g' for global installation):

    % npm install -g jsrsasign

Off course, you can also clone it by git:

    % git clone https://github.com/kjur/jsrsasign.git

## PROGRAMMING TUTORIAL

* [MessageDigest class tutorial](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-MessageDigest-class)
* [Signature class tutorial](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-Signature-class)
* [ASN.1 DER primitive encoder tutorial](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-ASN1-DER-Primitive-Encoder)
* [ASN.1 structure classes for X.509 certificate tutorial](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-ASN.1-structure-classes-of-X.509-certificate)
* [Turtorial for parsing X.509 certificate](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-parsing-X.509-certificate)
* [Tutorial for interoperability with Java signing](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-interoperability-with-java-signing)
* [[Tutorial for interoperability with OpenSSL in ECDSA signing and verification]] ![new page][newbadge]
* [[Tutorial for accessing deep inside of ASN.1 structure by using new ASN1HEX.getIdxbyListEx]] ![under construction][underconstruction]
* [Tutorial for signing and verification with extended RSAKey class](https://github.com/kjur/jsrsasign/wiki/Tutorial-to-sign-and-verify-with-RSAKey-extension) (DEPRECATED)
* [Tutorial for reading PKCS#5 RSA private key with password](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-reading-PKCS%235-RSA-private-key-with-password) (class DELETED)

You can also find more sample codes in [Node.js sample codes](https://github.com/kjur/jsrsasign/tree/master/sample_node), [tool web pages](https://github.com/kjur/jsrsasign/tree/master/tool), [test codes](https://github.com/kjur/jsrsasign/tree/master/test) and [API documents](https://kjur.github.io/jsrsasign/api/).

## VERSION MIGRATION GUIDE

* [jsrsasign JWS API 4.9.2 to 5.0.0 migration guide](https://github.com/kjur/jsrsasign/wiki/jsrsasign-JWS-API-4.9.2-to-5.0.0-migration-guide)

## NOTES

* [[DN(distinguished name) representation in jsrsasign (06-Nov-2016)|NOTE distinguished name representation in jsrsasign]]
* [[jsrsasign subset package|NOTE jsrsasign subset package]]
* [[PKCS5 private key ASN.1 structure|NOTE PKCS5 private key ASN.1 structure]]

## JSON Web Signature/Token PROGRAMMING TUTORIAL
* [Tutorial for JWS generation](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-JWS-generation)
* [Tutorial for JWS verification](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-JWS-verification)
* [Tutorial for JWT generation](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-JWT-generation)
* [Tutorial for JWT verification](https://github.com/kjur/jsrsasign/wiki/Tutorial-for-JWT-verification)

## Sample Node script tools
NOTE: Before using there tools, please install "jsrsasign", "jsrsasign-util" and "commander" npm packages since "jsrsasign 6.0.0".
* [jwssign - sign JWS(JSON Web Signature)](https://github.com/kjur/jsrsasign/wiki/Sample-Node-Tool---jwssign)
* [jwtverify - verify JWT/JWS signature](https://github.com/kjur/jsrsasign/wiki/Sample-Node-Tool---jwtverify)
* [[more sample tools in Node.JS|Sample Node Tool List]]

[newbadge]: https://img.shields.io/static/v1?label=<&message=new&color=brightgreen "new page"
[underconstruction]: https://img.shields.io/static/v1?label=!&message=under-construction&color=yellow "under construction"