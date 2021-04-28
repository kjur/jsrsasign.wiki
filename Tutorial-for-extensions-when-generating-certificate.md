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
