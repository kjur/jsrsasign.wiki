The [KJUR.crypto.MessageDigest](http://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.MessageDigest.html) class is a very similar to Java [java.security.MessageDigest] (http://docs.oracle.com/javase/7/docs/api/index.html?java/security/MessageDigest.html) class for cryptographic  hash algorithm calculation.

### Getting Started
Here is a basic example for 'SHA1' hash calculation.

    // initialize
    var md = new KJUR.crypto.MessageDigest({"alg": "sha1", "prov": "cryptojs"});
    // update data
    md.updateString('aaa')
    // SHA1 hash result of string aaa which will be 7e240de74fb1ed08fa08d38063f6a6a91462a815
    var hashValueHex = md.digest()

### for hexadecimal input
You can also update a hexadecimal string as hash input.

    var md = new KJUR.crypto.MessageDigest({"alg": "sha1", "prov": "cryptojs"});
    md.updateHex('5f6de0');
    var hashValueHex = md.digest();

### progressive hashing
The 'updateHex' and 'updateString' method can be called one or more times.

    var md = new KJUR.crypto.MessageDigest({"alg": "sha1", "prov": "cryptojs"});
    md.updateHex('9a3bcd345793173');
    md.updateHex('5f6de0');
    md.updateString('abcdefg');
    md.updateHex('01341571fg56ab');
    md.updateString('apple');
    var hashValueHex = md.digest();

### in short
To update and digest in a one method you can use 'digestHex' or 'digestString' method.

    var md = new KJUR.crypto.MessageDigest({"alg": "sha1", "prov": "cryptojs"});
    var hashValueHex = md.digestHex('1afcdd');
    
    var md = new KJUR.crypto.MessageDigest({"alg": "sha1", "prov": "cryptojs"});
    var hashValueHex = md.digestString('orange');

