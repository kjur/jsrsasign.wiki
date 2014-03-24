インストール(cygwin)
https://github.com/vbuterin/pybitcointools
% python setup.py install

インポート
from bitcoin import *

関数
* sha256(文字列) => SHA256-16進数文字列、Bitcoin秘密鍵相当、64文字
* hash160(16進数文字列) => RIPEMD160-16進数文字列、40文字
* privtopub(秘密鍵16進数文字列) => 公開鍵16進数文字列
* pubtoaddr(公開鍵16進数文字列) => アドレス文字列(base58checkエンコード)
* random_key() => 16進数64文字秘密鍵相当
* encode_pubkey(公開鍵16進数文字列, 'bin') => バイナリ形式公開鍵
* bin_to_b58check(bin_hash160(pubbin1), 0) => アドレス文字列

