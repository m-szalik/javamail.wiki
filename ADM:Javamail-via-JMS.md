## How does it work?
This extension add special mail transport named ***smtpjms***. This transport saves your email messages in JMS queue (jsm/mailQueue) which is a lot faster than sending via remote smtp.

There is also an EJB module that takes messaes from __jms/mailQueue__ and sends them via real smtp server (configured in javax.mail.Session on your application server).
![Diagram](https://github.com/m-szalik/javamail/blob/master/docs/javamail-jms.png)
