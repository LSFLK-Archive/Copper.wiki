## Cant send mail with TLS (587 port)

Even though it is possible to send messages using port 25 configuration, it is not possible to send email with TLS activated port 587.

### How to Test it command line.
```
root@email-b6c7d4c7f-5t87l:/var/log# openssl s_client -connect email:587 -starttls smtp
CONNECTED(00000003)
depth=0 C = US, ST = Oregon, L = Portland, O = lsf, OU = Org, CN = mail.copper.test.lk
verify error:num=18:self signed certificate
verify return:1
depth=0 C = US, ST = Oregon, L = Portland, O = lsf, OU = Org, CN = mail.copper.test.lk
verify return:1
---
Certificate chain
 0 s:/C=US/ST=Oregon/L=Portland/O=lsf/OU=Org/CN=mail.copper.test.lk
   i:/C=US/ST=Oregon/L=Portland/O=lsf/OU=Org/CN=mail.copper.test.lk
---
Server certificate
-----BEGIN CERTIFICATE-----
MIIFrDCCA5SgAwIBAgIJAN+f6wFnoARaMA0GCSqGSIb3DQEBCwUAMGsxCzAJBgNV
BAYTAlVTMQ8wDQYDVQQIDAZPcmVnb24xETAPBgNVBAcMCFBvcnRsYW5kMQwwCgYD
VQQKDANsc2YxDDAKBgNVBAsMA09yZzEcMBoGA1UEAwwTbWFpbC5jb3BwZXIudGVz
dC5sazAeFw0xOTAzMjEwODA3NDZaFw0yMDAzMjAwODA3NDZaMGsxCzAJBgNVBAYT
AlVTMQ8wDQYDVQQIDAZPcmVnb24xETAPBgNVBAcMCFBvcnRsYW5kMQwwCgYDVQQK
DANsc2YxDDAKBgNVBAsMA09yZzEcMBoGA1UEAwwTbWFpbC5jb3BwZXIudGVzdC5s
azCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBALVwvL82WL89Plo/sZNG
R+5/Oe3WS4dSfLi8PWxbVEa2MMLqo7if/bGA6LaL4dn8L3NKfxEfEhv6Mv+GIwOu
pLu9fgW5Z9zT12OjGLQFrSYo/UukM8/Qm+T6vTDm/VtAQYPtJbDej8L++CXKBi7I
uBaWE7etHPggjj/tV6xLzOsGQpIUdHvGkvhMXh69123wyzU+qp2JA6+7viQ62w2W
YDQbFWavQgLZWDA+/0QA0a9pGCKiLxG783XqZwd38G2m50pMjoC4N+2/PyJQ6Gsz
yHXtrOJni0atGZ5BZfUakjLOWg6N8IMTmP9g3g1BJ2a3bwnmTOSpC2/4mxbNoaRG
jltlvxHXCcSGBLeOn8tHNzVblXGF1biKCODy0MyGoWrgJVXV5zEb4HTP7FWF+nxq
4aHoNNxPla2DrGIbNKzLfnrzHREF4hGj87V2IaEJD5w5JJxLnb/5wVFx5/cInJG+
eN28FgvAuQCymc4yi62c3GG+RzggxWq9CaMw/OxqMJQH4kNPZfJMBBGX8JV8gQyu
SKVyKrqj88iW0DGnc+AXT7G50IQA/tvxAw4UolaQjC2Eek/T27wFmi0Ov7tT5LtU
g7IlxzZiu8cMiaFYGO4Kg0sGbnju0tw2IanVwCUaP0KTt6UTJbEIU95wDZYtIiSi
5ICZaRulmzHELM1WKo392Y//AgMBAAGjUzBRMB0GA1UdDgQWBBQ1SbCoBL8feufX
1F2mhdMcGnG5UDAfBgNVHSMEGDAWgBQ1SbCoBL8feufX1F2mhdMcGnG5UDAPBgNV
HRMBAf8EBTADAQH/MA0GCSqGSIb3DQEBCwUAA4ICAQAeZmhL6UshpDFuA0/Pymn8
Iy+ZOtV3CCor7FqqcWTBi7PtI0VLssS9ppgtsfYBOCXlj5XsAqN8Vz/cK9aMk87E
XnqQ/6rw0iptJlKsyVYtPSb2o0gFmqtu+nT7sPYkPI1jfTgGOijTi0Z8OrsbSf5z
2r7vIin/2tf+b2rmCxslr2B06WKIy666Qus1FFpPSmecPRg8IfzBIS8NumY/mVYT
23A47rjRkD93/nEn4ISWNpjC0++5UQxrnaxI0cCP7+5axAX9EZmNP0gIn8sex85d
Zebny6wAqSrQRNkcrnBYDyDpqpUL3VmAoHYQ4ikeXmheSzJwaXPszRRbl9l7VDKv
MUR7S5+XuZssEvdRToDPRz0AqyNfj4O8DfEUnIUqXnmfgxTZ7jHtCn+Qvp6ELyDg
H3PddLtSyk/RloPVl1CTagG/+16sgOqZgOxNV23UMWytYbHhN/43/N1gd76ZEb+A
UDJTsI2692Kcdq21Nbn95hAgYRh1V16xNkx+2OO44z6tNTSekRZu7N9Gj4eX2Ra5
1kcNTDFiDeY0F8m/L4C9wUyYA5Ebi5tJGc/Gz4AcAFcgF1Kxt9I3//rQl8Kp0X6D
djw8jiiXJMI82MGgUvJqYvYzAXwYin7aed+7PDkbC7hljlnJXEsnAMBROvQ++zHX
1dAf5AxeMj+YDFm6kiX/lg==
-----END CERTIFICATE-----
subject=/C=US/ST=Oregon/L=Portland/O=lsf/OU=Org/CN=mail.copper.test.lk
issuer=/C=US/ST=Oregon/L=Portland/O=lsf/OU=Org/CN=mail.copper.test.lk
---
No client certificate CA names sent
Peer signing digest: SHA512
Server Temp Key: X25519, 253 bits
---
SSL handshake has read 2559 bytes and written 302 bytes
Verification error: self signed certificate
---
New, TLSv1.2, Cipher is ECDHE-RSA-AES256-GCM-SHA384
Server public key is 4096 bit
Secure Renegotiation IS supported
Compression: NONE
Expansion: NONE
No ALPN negotiated
SSL-Session:
    Protocol  : TLSv1.2
    Cipher    : ECDHE-RSA-AES256-GCM-SHA384
    Session-ID: 971757A8240C0495552B360CCFACF8A2FBF00411A5B30605100F19E54D1722E9
    Session-ID-ctx: 
    Master-Key: 9380516DC2C86E8E67EABDB62A256DBEE2290A24D515646008C854DB737BB2AEA3C62E35AC6C484EB5A71814B1ED8AC4
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 7200 (seconds)
    TLS session ticket:
    0000 - 5e 8b 3a 7a 5f 7f 2f 21-9a 8c e4 44 0f 08 28 dd   ^.:z_./!...D..(.
    0010 - bb fe 97 6d b8 04 2f 6c-4e 4a d9 86 b5 34 8e ee   ...m../lNJ...4..
    0020 - 86 df f3 f8 b4 98 9d 67-62 00 54 94 59 57 ad 48   .......gb.T.YW.H
    0030 - 58 50 d8 66 72 c3 04 e7-cb 8e 74 0a db da e6 9b   XP.fr.....t.....
    0040 - 06 d6 d3 db f2 6e f0 32-e0 a0 18 a0 d4 db d6 f1   .....n.2........
    0050 - 4d 97 fc 51 03 2e bb 20-1e 52 4e c6 41 34 38 32   M..Q... .RN.A482
    0060 - fb d9 7a 8d 01 af a5 45-5c 69 9a 93 87 fc af 27   ..z....E\i.....'
    0070 - e1 97 0b 77 f1 04 dd 15-65 15 3a 0a d3 dd bb 3c   ...w....e.:....<
    0080 - 5f de a4 23 4b 3e 4b 2a-d0 41 12 f4 04 83 7c 3b   _..#K>K*.A....|;
    0090 - a0 51 11 2b 71 69 a5 d1-f8 b6 26 51 2e fe 2b 1c   .Q.+qi....&Q..+.
    00a0 - 84 e9 6c 74 59 4c 46 11-a5 a9 fe c0 f1 b4 b2 46   ..ltYLF........F

    Start Time: 1553159047
    Timeout   : 7200 (sec)
    Verify return code: 18 (self signed certificate)
    Extended master secret: yes
---
250 SMTPUTF8
mail from:test@copper.test.lk
250 2.1.0 Ok
rcpt to:test@copper.test.lk
554 5.7.1 <unknown[10.1.0.1]>: Client host rejected: Access denied
quit
221 2.0.0 Bye
closed
root@email-b6c7d4c7f-5t87l:/var/log# 

```

### Check the postfix log file
```

Mar 21 08:47:22 email-b6c7d4c7f-5t87l postfix/submission/smtpd[395]: connect from unknown[10.1.7.188]
Mar 21 08:47:22 email-b6c7d4c7f-5t87l postfix/submission/smtpd[395]: NOQUEUE: reject: RCPT from unknown[10.1.7.188]: 554 5.7.1 <unknown[10.1.7.188]>: Client host rejected: Access denied; from=<test@copper.test.lk> to=<test@copper.test.lk> proto=ESMTP helo=<localhost>
Mar 21 08:47:22 email-b6c7d4c7f-5t87l postfix/submission/smtpd[395]: disconnect from unknown[10.1.7.188] ehlo=2 starttls=1 mail=1 rcpt=0/1 data=0/1 quit=1 commands=5/7
Mar 21 08:50:42 email-b6c7d4c7f-5t87l postfix/anvil[398]: statistics: max connection rate 1/60s for (submission:10.1.7.188) at Mar 21 08:47:22
Mar 21 08:50:42 email-b6c7d4c7f-5t87l postfix/anvil[398]: statistics: max connection count 1 for (submission:10.1.7.188) at Mar 21 08:47:22
Mar 21 08:50:42 email-b6c7d4c7f-5t87l postfix/anvil[398]: statistics: max cache size 1 at Mar 21 08:47:22


```

### check the dovecot log file

```

Mar 21 08:48:28 imap-login: Info: Login: user=<test>, method=PLAIN, rip=10.1.7.188, lip=10.1.7.185, mpid=404, TLS, session=<pX9RzZaECtYKAQe8>
Mar 21 08:48:28 imap(test): Info: Logged out in=54 out=768
Mar 21 08:50:02 auth: Error: ldap_unbind
Mar 21 08:50:02 auth: Error: ldap_free_connection 1 1
Mar 21 08:50:02 auth: Error: ldap_send_unbind
Mar 21 08:50:02 auth: Error: ldap_free_connection: actually freed
```


***