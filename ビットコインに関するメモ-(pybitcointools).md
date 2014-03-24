インストール(cygwin)
https://github.com/vbuterin/pybitcointools
% python setup.py install

インポート
from bitcoin import *

関数
> sha256(文字列) => SHA256-16進数文字列、Bitcoin秘密鍵相当
> hash160(16進数文字列) => RIPEMD160-16進数文字列
> privtopub(秘密鍵16進数文字列) => 公開鍵16進数文字列
> pubtoaddr(公開鍵16進数文字列) => アドレス文字列(base58checkエンコード)


