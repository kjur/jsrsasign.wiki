[TOP](https://kjur.github.io/jsrsasign/) | [[Wiki|Home]] | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](https://kjur.github.io/jsrsasign/api/) | [Online Tool](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Online-Tools) | [DEMO](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Demo) | [[NODE TOOL|Sample Node Tool List]]
***
ITU-T X.690 ASN.1 DER format is used for network protocol, digital certificate or signature format. The [KJUR.asn1.DER* classes](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.html) are used for hexadecimal encode of such ASN.1 DER objects.

KJUR.asn1 ASN.1 DER classes are very similar to [ASN.1 classes of BouncyCastle JCE Library](http://www.bouncycastle.org/docs/docs1.6/index.html?org/bouncycastle/asn1/package-summary.html). If you know it you can learn KJUR.asn1 classes easily.

### Getting Started
When you want to generate this data structure:

    SEQUENCE {
        INTEGER 3
        UTF8String 'apple'
        OBJECT IDENTIFIER serialNumber (2 5 4 5) }

you can get its hexadecimal encoded data by following code:

    var seq =
        new KJUR.asn1.DERSequence({'array': 
                                   [new KJUR.asn1.DERInteger({'int':3}),
                                    new KJUR.asn1.DERUTF8String({'str':'apple'}),
                                    new KJUR.asn1.DERObjectIdentifier({'oid':'2.5.4.5'})]});
    var hDATA = seq.getEncodedHex(); // result will be 300f0201030c056170706c650603550405

ASN.1 primitive classes constructor may have a argument as initial parameters such like {'int': 3}. Superclass of the ASN.1 primitive class is KJUR.asn1.ASN1Object and it has getEncodedHex() method. It returns a hexadecimal encoded string of the ASN1Object.

### ASN.1 TLV structure
ASN.1 has tag(T), length(L) and value(V) structure. For example, above hexadecimal data has following TLV structure.

    [30][0f] - SEQUENCE len=0f
        [02][01][03]         - INTEGER len=1 Val=3
        [0c][05][6170706c65] - UTF8STRING len=5 Val=apple
        [06][03][550405]     - OID len=3 Val=2.5.4.5

### Supported ASN.1 DER Primitive Classes
Here is the list of tag value and ASN.1 DER primitive class API documents. See API documents for what parameters can specified for each class.

* 0x01 [KJUR.asn1.DERBoolean](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERBoolean.html)
* 0x02 [KJUR.asn1.DERInteger](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERInteger.html)
* 0x03 [KJUR.asn1.DERBitString](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERBitString.html)
* 0x04 [KJUR.asn1.DEROctetString](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DEROctetString.html)
* 0x05 [KJUR.asn1.DERNull](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERNull.html)
* 0x06 [KJUR.asn1.DERObjectIdentifier](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERObjectIdentifer.html)
* 0x0c [KJUR.asn1.DERUTF8String](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERUTF8String.html)
* 0x12 [KJUR.asn1.DERNumericString](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERNumericString.html)
* 0x13 [KJUR.asn1.DERPrintableString](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERPrintableString.html)
* 0x14 [KJUR.asn1.DERTeletexString](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERTeletexString.html)
* 0x16 [KJUR.asn1.DERIA5String](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERIA5String.html)
* 0x17 [KJUR.asn1.DERUTCTime](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERUTCTime.html)
* 0x18 [KJUR.asn1.DERGeneralizedString](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERGeneralizedStringn.html)
* 0x30 [KJUR.asn1.DERSequence](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERSequence.html)
* 0x31 [KJUR.asn1.DERSet](http://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERSet.html)

### Context Specific Tagged Object
When you find tag such like '[0]' or '[3]' it is called as 'Context Specific Tag'. A ASN.1 tag will differ if it is implicit or explicit and structured or simple. Here is examples.

    IMPLICIT [4] INTEGER 3               -> 860103 (value part is 03 and integer type can be found implicitly) 
      new DERTaggedObject({'explicit':false,'tag':'84','obj':new DERInteger({'int':3})});
    EXPILCIT [4] INTEGER 3               -> 8603020103 (value part is INTEGER 3 explicitly->020103)
      new DERTaggedObject({'explicit':true,'tag':'84','obj':new DERInteger({'int':3})});
    IMPLICIT [4] SEQUENCE { INTEGER 3 }  -> a403020103
      var seq = new DERSequence({'array':[new DERInteger({'int':3})]});
      new DERTaggedObject({'explicit':false,'tag':'a4','obj':seq});
    EXPLICIT [4] SEQUENCE { INTEGER 3 }  -> a4053003020103
      var seq = new DERSequence({'array':[new DERInteger({'int':3})]});
      new DERTaggedObject({'explicit':true,'tag':'a4','obj':seq});

Tag will be 'a?' if value is structured. And tag will be '8?' if value is not structured type.

***