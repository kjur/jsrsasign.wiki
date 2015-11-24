[TOP](http://kjur.github.io/jsrsasign/) | [GITHUB](https://github.com/kjur/jsrsasign) | [DOWNLOADS](https://github.com/kjur/jsrsasign/releases) | [TUTORIALS](https://github.com/kjur/jsrsasign/wiki#programming-tutorial) | [API REFERENCE](http://kjur.github.io/jsrsasign/api/) | [DEMOS](http://kjur.github.io/jsrsasign/index.html#demo) | [NODE SAMPLE](https://github.com/kjur/jsrsasign/tree/master/sample_node)
***

## CODE

## DESCRIPTION

## USAGE

## COMMAND LINE HELP

Script supports '-h' or '--help' option for help:

    % jwtverify -h
  
    Usage: jwtverify [options] <JWT/JWS file or string to verify>
  
    verify JWT/jWS file or string
  
    Options:
  
      -h, --help                       output usage information
      -V, --version                    output the version number
      -s, --hmacpassstr <pass string>  Hmac(HS*) pass string (ex. passwd)
      -x, --hmacpasshex <pass hex>     Hmac(HS*) pass hex (ex. 7e5f...)
      -b, --hmacpassb64u <pass b64u>   Hmac(HS*) pass base 64 url encoding)
      -k, --pubkey <file>              public key file (ex. PKCS#8 PEM or JWK)
      -v, --verbose                    show header and payload
      --accept_iss <iss1,...>          check iss is in the iss list (ex. a@a.com,b@b.com)
      --accept_sub <sub1,...>          check sub is in the sub list (ex. a@a.com,b@b.com)
      --verify_at <YYYYMMDDHHmmSSZ>    verify at specified UTC time(ex. 20151123235959Z)
