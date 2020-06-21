[TOP](https://kjur.github.io/jsrsasign/) | [[Wiki|Home]] | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](https://kjur.github.io/jsrsasign/api/) | [Online Tool](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Online-Tools) | [DEMO](https://github.com/kjur/jsrsasign/wiki/jsrsasign-Demo) | [[NODE TOOL|Sample Node Tool List]]
***

The 'jsrsasign' uses "[OpenSSL compat](https://www.openssl.org/docs/man1.0.2/man1/openssl-x509.html#NAME-OPTIONS)" format (ex. /C=US/O=Test) for X.500 directory name string representation which is used in subject or issuer name of certificate, server name of OCSP or TSA.

_(21-Jun-2020) I've misunderstood that DN like "/C=US/O=Test" is oneline format however it is 'compat' format_

There are two major representation for it:

### standard form(LDAP, RFC 1779, [2253](https://tools.ietf.org/html/rfc2253) or [4514](https://tools.ietf.org/html/rfc4514))

 * ex. CN=example.com,O=TEST,C=US

 * RDN(relative distinguished name) is separated by ','

 * RDNs are shown in reverse order.

### [OpenSSL compat](https://www.openssl.org/docs/man1.0.2/man1/openssl-x509.html#NAME-OPTIONS) form

 * ex. /C=US/O=TEST/CN=example.com

 * RDN(relative distinguished name) is separated by '/'

 * RDNs are shown in non-reverse order.

 * Used by OpenSSL and OpenSSL based web servers like Apache, nginx.

LDAP string representation for distinguished name is fully supported since jsrsasign 6.2.2.

## GENERATORS

    dn = new KJUR.asn1.x509.X500Name({str: "/C=JP/O=Test/CN=john+E=john@example.com"}); // OpenSSL compat format(default)
    dn = new KJUR.asn1.x509.X500Name({ldapstr: "CN=john+E=john@example.com,O=Test,C=JP"}); // LDAP(RFC 2253) format

## CONVERTERS

To convert from LDAP to OpenSSL compat representation, [X500Name.ldapToOneline](https://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.x509.X500Name.html#.ldapToOneline) static method can be used.

    KJUR.asn1.x509.X500Name.ldapToOneline("O=test,C=US") => /C=US/O=test


To convert from OpenSSL online to LDAP representation, [X500Name.onelineToLdap](https://kjur.github.io/jsrsasign/api/symbols/KJUR.asn1.x509.X500Name.html#.onelineToLdapldap) static method can be used.

    KJUR.asn1.x509.X500Name.onelineToLdap("/C=US/O=test") &rarr; => O=test,C=US

## REFERENCES

* [Java example source code file (X500Name.java)](http://alvinalexander.com/java/jwarehouse/openjdk-8/jdk/src/share/classes/sun/security/x509/X500Name.java.shtml)
* [OpenSSL X509 command manual](https://www.openssl.org/docs/man1.0.1/apps/x509.html);
* [stackoverflow: Why does Nginx Provide the Client SSL DN in reverse order?](http://stackoverflow.com/questions/33769978/why-does-nginx-provide-the-client-ssl-dn-in-reverse-order)
* [LShift: What's in a Distinguished Name?](http://www.lshift.net/blog/2007/10/30/whats-in-a-distinguished-name/)
* [IETF RFC 2253 Lightweight Directory Access Protocol (v3): UTF-8 String Representation of Distinguished Names](https://tools.ietf.org/html/rfc2253)
