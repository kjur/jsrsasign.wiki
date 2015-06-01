[TOP(jsrsasign)](http://kjur.github.io/jsrsasign/) | [WIKI](https://github.com/kjur/jsrsasign/wiki/) | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases/) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](http://kjur.github.io/jsrsasign/api/) | [DEMOS](http://kjur.github.io/jsrsasign/index.html#demo)

***
To generate a [RFC 7515 JSON Web Signature(JWS)](https://tools.ietf.org/html/rfc7515), first you may prepare 'Header' and 'Payload'. The header will be an JSON object which has signed properties such like 'alg' for signature algorithm. As for payload, any string can be used.

    var oHeader = {alg: "HS256"};
    var sHeader = JSON.stringify(oHeader);
    var sPayload = "aaa";

Then you should prepare HMAC shared key or private key for public key cryptography. For example, to generate HS256 HMAC JWS signature, you should prepare HMAC key in hexadecimal string. In this example, the key is '616161' which is 'aaa' string. Then you can sign JWS.

    var sJWS = KJUR.jws.JWS.sign("HS256", sHeader, sPayload, "616161");

In order to use RSA algorithm or RSA-PSS algorithm for signing, you may prepare RSAKey object of private key.

