# UNDER CONSTRUCTION

Extensions can be specified as JSON object when generating a certificate.

This document describes samples for extensions.

### Common to extensions

"extname" member shall be specified. "critical" flag is OPTION.

```JavaScript
{ extname: "NAME-OF-EXTENSION",
  critical: true, // OPTION: critical flag can be specified
  ... extension values ... }
```

### Basic Constraints
```JavaScript
{ extname: "basicConstraints",
  critical: true,
  cA: true,     // OPTION. "false" can also be specified.
  pathLen: 2 }  // OPTION
```

### Key Usage
```JavaScript
{ extname: "keyUsage", names: ["digitalSignature", "nonRepudiation"] } // don't need to care ordering
```
Key usage value can also be specified by [DERBitString](https://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DERBitString.html) parameters.
```JavaScript
{ extname: "keyUsage", bit: "11" }
{ extname: "keyUsage", array: [true, true, false, true] }
```

### CRL Distribution Points
```JavaScript
{ extname: "cRLDistributionPoints",
  array: [
    {fulluri: "http://repository.example.com/CA1.crl"}
  ] }
```

### Authority Info Access
```JavaScript
{ extname: "authorityInfoAccess",
  array: [
    {ocsp: 'http://ocsp.example.org'},
    {caissuer: 'https://repository.example.org/ca1.crt'}  
  ] }
```

### Subject Key Identifier
You can specify "kid" by PEM string of certificate or public key or key object which can be accepted by [KEYUTIL.getKey](https://kjur.github.io/jsrsasign/api/symbols/KEYUTIL.html#.getKey) method. Its key ID value will be calculated automatically by the method specified in [RFC 5280 section 4.2.1.2 (1)](https://tools.ietf.org/html/rfc5280#section-4.2.1.2).
```JavaScript
{ extname: "subjectKeyIdentifier", kid: ...PEM-OF-CERT-OR-PUBKEY... }
{ extname: "subjectKeyIdentifier", kid: ...KEYOBJECT... }
```
Otherwise you can explicitly specify key identifier value by hexadecimal or raw string which can be accepted by [DEROctetString class](
https://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.DEROctetString.html).
```JavaScript
{ extname: "subjectKeyIdentifier", hex: "1abd23f..." }
{ extname: "subjectKeyIdentifier", str: "\x3f\xa1..." }
```
