## Cant send mail with TLS (587 port)

Even though it is possible to send messages using port 25 configuration, it is not possible to send email with TLS activated port 587. /var/log/mail.log has following logs.

`connect from unknown[10.1.7.77]

NOQUEUE: reject: RCPT from unknown[10.1.7.77]: 554 5.7.1 <unknown[10.1.7.77]>: Client host rejected: Access denied; from=<test$$=<test@copper.test.lk> to=<test@copper.test.lk> proto=ESMTP helo=<localhost>

Mar 18 16:50:53 email-b6c7d4c7f-vp7xr postfix/submission/smtpd[1529]: disconnect from unknown[10.1.7.77] ehlo=2 starttls=1 mail=1 rcpt=0/1 data=0/1 quit=1 commands=$`



***
