### Determine version of TLS & SSL 
openssl ciphers -v | awk '{print $2}' | sort | uniq


***

Result 19-March-18

    SSLv3 
    TLSv1.2