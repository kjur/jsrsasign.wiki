Some users said that jsrsasign-latest-all-min.js package is too large with 290kb size to work on browsers. So I will start to provide subsets of package after jsrsasign 7.1.0 release.

## full package (250kb) [JSURL](https://kjur.github.io/jsrsasign/jsrsasign-all-min.js)

This is full package of jsrsasign with backword compatibility and deprecated codes.

## jwths subset package (62kb) [JSURL](https://kjur.github.io/jsrsasign/jsrsasign-jwths-min.js)

This package is to sign and verify JSON Web Signatures(JWS) and JSON Web Token(JWT) with HS* signature algorithm. Please see [this test code](https://kjur.github.io/jsrsasign/test/qunit-do-package-jwths.html).

## rsa subset package (97kb) [JSURL](https://kjur.github.io/jsrsasign/jsrsasign-rsa-min.js)

This package is to sign and verify with RSA algorithm. It can load RSA private and public key. Please see [this test code](https://kjur.github.io/jsrsasign/test/qunit-do-package-rsa.html).

![graph of jsrsasign-all-min.js file size](https://docs.google.com/spreadsheets/d/1wBOK8pwkJurilK9x97RgYXMUJO8Sr8i-1-rFoJqIQXk/pubchart?oid=531274246&format=image)

In jsrsasign 8.0.0, most of deprecated methods, classes and files are removed so that "jsrsasign-all-min.js" get smaller than before.

## in npm package
In the npm package of jsrsasign, you can also find 
* jsrsasign-jwths-min.js
* jsrsasign-rsa-min.js
in the 'lib' directory.

