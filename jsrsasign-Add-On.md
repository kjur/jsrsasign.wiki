Jsrsasign starts to support Add-On feature from 10.5.2. When you need extra OID definitions, private extensions or functions, you may use add-on's.

# CAUTION: New Add On architecture was introduced from 10.7.0. Please see [[jsrsasign Add On2]].

# Current List of Add-On NPM packages
- [jsrsasign-oid-jpki](https://www.npmjs.com/package/jsrsasign-oid-jpki) - extra object identifier definitions for JPKI Japanese citizen card
- [jsrsasign-oid-jpcomreg](https://www.npmjs.com/package/jsrsasign-oid-jpcomreg) - extra object identifier definitions for Japanese Commercial Registry certificate
- [jsrsasign-oid-eidas](https://www.npmjs.com/package/jsrsasign-oid-eidas) - extra object identifier definitions for EU eIDAS and qualified certificates
- [jsrsasign-oid-psd2](https://www.npmjs.com/package/jsrsasign-oid-psd2) - extra object identifier definitions for EU Payment Services Directive(PSD2)
- [jsrsasign-oid-ru](https://www.npmjs.com/package/jsrsasign-oid-ru) - extra object identifier definitions for Russia
- [jsrsasign-oid-ms](https://www.npmjs.com/package/jsrsasign-oid-ms) - extra object identifier definitions for Microsoft
- [jsrsasign-oid-all](https://www.npmjs.com/package/jsrsasign-oid-all) - all of extra object identifier definitions above

If you find or develop "add-on", please let me know. I'll add it to this list.

# Sample usage for add-on
```
% npm install -g jsrsasign-oid-jpki
```
In your Node script, you can add "jsrsasign-oid-jpki" add-on like this:
```JavaScript
var jsrsasign = require("jsrsasign");
require("jsrsasign-oid-jpki").addon(jsrsasign);
// Then you can use JPKI OID definitions
console.log(jsrsasign.KJUR.asn1.x509.OID.name2oid("jpki-pd-commonName"));
// -> "1.2.392.200149.8.5.5.1"
```
You can see JPKI OID definitions by [the code](https://github.com/kjur/jsrsasign-oid-jpki/blob/main/lib/index.js).