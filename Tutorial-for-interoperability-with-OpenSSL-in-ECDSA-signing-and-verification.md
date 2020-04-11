[TOP](https://kjur.github.io/jsrsasign/) | [DOWNLOADS](https://github.com/kjur/jsrsasign/tags/) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](https://kjur.github.io/jsrsasign/api/) | [DEMOS](http://kjur.github.io/jsrsasign/index.html#demo)
***
This tutorial shows ECDSA signing and verification interoperability between jsrsasign and OpenSSL.
[datasign](https://github.com/kjur/jsrsasign/blob/master/sample_node/datasign) and [dataverify](https://github.com/kjur/jsrsasign/blob/master/sample_node/dataverify) are sample Node.js script of [Signature](https://kjur.github.io/jsrsasign/api/symbols/KJUR.crypto.Signature.html) class.

## EC key generation with OpenSSL
Generate private key and public key for secp256r1 elliptic curve by openssl command.

Generate PKCS#5 PEM private key file for EC secp256r1 curve:
```
% openssl ecparam -genkey -name secp256r1 -out private.key
```

Export PKCS#8 PEM public key of private.key
```
% openssl ec -in private.key -pubout -out public.key
```

Then private key file "private.key" and public key file "public.key" have been generated. They can be used by OpenSSL and jsrsasign.

## Sign with datasign and verify with openssl
Please prepare any data file to be signed. I'll use "aaa.txt" file. Sign "aaa.txt" file with EC private key:
```
% datasign aaa.txt private.key sigout1 SHA256withECDSA
successfully signed
```
Signature file "sigout1" will be created.

Then verify it with openssl command and it will be verified successfully:
```
% openssl dgst -sha256 -verify public.key -signature sigout1 aaa.txt
Verified OK
```

