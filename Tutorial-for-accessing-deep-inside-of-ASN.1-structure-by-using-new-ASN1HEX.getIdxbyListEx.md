ASN.1 DER encoded data parsing by [ASN1HEX](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html) class is one of powerful feature in jsrsasign library. Most of other ASN.1 libraries require to parse whole ASN.1 structured data to access deep inside of the structure such as SEQUENCE or SET. However it's not necessary for jsrsasign. Jsrsasign can easily point a ASN.1 object by a list of object index. From jsrsasign 8.0.21, more flexible methods [getIdxbyListEx](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html#.getIdxbyListEx), [getTLVbyListEx](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html#.getTLVbyListEx) and [getVbyListEx](https://kjur.github.io/jsrsasign/api/symbols/ASN1HEX.html#.getVbyListEx) have been provided.

## What is ASN.1?
ASN.1 is a structured binary data representation defined in [ITU-T X.680](https://www.itu.int/rec/T-REC-X.680/en) standard.

# TBD